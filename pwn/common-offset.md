# Common Offset

**Category:** Pwn | **Difficulty:** Hard | **Flag:** `srdnlen{DL-r35m4LLv3}`

## Overview
A 64-bit ELF binary with a 16-bit word carry vulnerability in buffer index validation, exploited via ret2dlresolve to call `system("sh")` in a single pass with only 2 controlled ROP slots.

## Solution

The binary (`common_offset`) has No PIE, Partial RELRO, NX, and no canary. It manages 4 BSS buffers and lets users write to them across 2 loop iterations. An `exit_flag` prevents re-entering the function after the first call.

### The Vulnerability

The offset for buffer writes is stored as a 16-bit word at `rsp+0x48`, but only the low byte is bounds-checked (`<= 0x1F`). The high byte at `rsp+0x49` stores the buffer index. By carefully adding offset values across two rounds, the low byte can carry into the high byte, corrupting the index from 3 to 4. Index 4 points to a stack pointer (`var_20`), redirecting the write to the stack and giving us control over the return address.

### The Constraint

We only get 2 loop iterations per function call, and `exit_flag` prevents a second call. This means we have exactly:
- 1 normal BSS buffer write (round 1)
- 1 stack overwrite with 2 controlled ROP slots (round 2)

No `pop rdi` gadget exists, so we can't set `rdi` for a libc call. However, the function epilogue sets `rdi = &name` (the user-supplied name). Setting name = `"sh"` gives us `rdi = &"sh"`.

### ret2dlresolve in 30 Bytes

The key insight is that the fake `Elf64_Rela` and `Elf64_Sym` structures can **overlap** because:
- `Sym.st_value` and `Sym.st_size` (16 bytes) are **never read** when `st_other` visibility is `STV_DEFAULT` -- the dynamic linker looks up the symbol by name instead.
- `Rela.r_addend` is **ignored** for `R_X86_64_JUMP_SLOT` relocations.

This allows packing everything into a single 30-byte fgets write to `buffer[0]+1`:

| Offset | Address | Content |
|--------|---------|---------|
| 0-5 | 0x4040a1 | `"system"` (function name string) |
| 6 | 0x4040a7 | `0x00` (null terminator) |
| 7-14 | 0x4040a8 | `Rela.r_offset` = writable BSS addr |
| 15-22 | 0x4040b0 | `Rela.r_info` = (646 << 32) \| 7 |
| 23-26 | 0x4040b8 | `Sym.st_name` = 0x3b41 (-> "system") |
| 27 | 0x4040bc | `Sym.st_info` = 0x12 |
| 28-29 | 0x4040bd | `Sym.st_other`=0, `st_shndx`=0 |

The Rela at `0x4040a8` is 24-byte aligned from `.rela.plt` (reloc_index=617). The Sym at `0x4040b8` is 24-byte aligned from `.dynsym` (sym_index=646). `VERSYM[646]` reads from past the actual versym table into zero-filled memory, satisfying the version check.

### Stack Overwrite

Round 2 corrupts the index (0->4) and writes 31 bytes starting at `cf_rsp+0x49`:
- 15 bytes padding to reach the return address at `cf_rsp+0x58`
- 8 bytes: `PLT[0]` (0x401020) -- pushes `link_map`, jumps to `_dl_runtime_resolve`
- 8 bytes: reloc_index (617) -- consumed by the resolver as the relocation to process

### Exploit Flow

1. Enter name `"sh"` so `rdi = &"sh"` at function return
2. Round 1: Write fake Rela + Sym + "system" string to BSS buffer[0]
3. Round 2: Overflow index to 4, write `PLT[0]` + reloc_index to stack
4. Function returns -> `_dl_runtime_resolve` resolves `system()` from libc
5. Calls `system("sh")` -> shell

See `solve.py` for the full exploit code.

## Key Takeaways
- When `Elf64_Sym.st_other` has `STV_DEFAULT` visibility, `st_value` and `st_size` are **never read** by `_dl_fixup` -- the symbol is looked up by name. This allows overlapping Sym with Rela.
- `Rela.r_addend` is unused for `JUMP_SLOT` relocations, allowing arbitrary data (like the Sym structure) to occupy those bytes.
- 16-bit carry bugs can corrupt adjacent byte fields even when each field is individually bounds-checked.
- ret2dlresolve doesn't require large payload space if structures are carefully overlapped.
