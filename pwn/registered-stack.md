# Registered Stack

**Category:** Pwn | **Difficulty:** Hard | **Flag:** `srdnlen{Pu5h1n6_4nd_P0pp1n6_6av3_m3_4_h34d4ch3}`

## Overview

An assembly jail challenge that only allows PUSH and POP instructions with register operands in your shellcode, validated by Capstone. The challenge asks "is it Turing-complete?" — and the answer is yes, through self-modifying code.

## Solution

### Binary Analysis

The binary:
1. `mmap`s an RWX page (0x1000 bytes) with `PROT_READ|PROT_WRITE|PROT_EXEC`
2. Reads hex-encoded shellcode (up to 256 bytes)
3. Validates every instruction is PUSH or POP with register-only operands (using Capstone 4)
4. Zeroes ALL registers (rax through r15, rbp, fs, gs)
5. Sets `RSP = mmap'd page address`
6. Executes `jmp rsp`

### The Core Problem

We need `syscall` (bytes `0x0F 0x05`) to make system calls, but byte `0x05` doesn't appear in ANY valid push/pop instruction encoding. The available bytes from push/pop register opcodes are: `0x0F, 0x26, 0x2E, 0x36, 0x3E, 0x40-0x5F, 0x64-0x67, 0x8F, 0xA0-0xA1, 0xA8-0xA9, 0xC0-0xC7, 0xF0-0xF7, 0xFF`.

### The Trick: ASLR + Self-Modifying Code

The mmap address is a real pointer like `0x7fXXYYZZWW00`. By extracting individual bytes of this address using 16-bit push/pop operations, we can sometimes find `0x05` in one of the random ASLR bytes. Specifically, if byte 4 of the address (bits 32-39) happens to be `0x05`, we can extract it and use it.

**Probability: ~1/256 per attempt.** We brute-force by reconnecting until we hit it.

### Exploit Flow

**Stage 1 (255 bytes, push/pop only):**
1. **34 x `pop rax`**: Advance RSP past our code to P+272 (RSP races ahead of EIP since each pop advances RSP by 8 but EIP by only 1)
2. **`push rsp` + 16-bit pops**: Push the full RSP address, then use `pop cx` (16-bit) to skip bytes 0-3, then `pop bx` (16-bit) to capture bytes 4-5. If byte 4 = `0x05`, then `bx = 0x7F05`
3. **Register setup**: Set up `read(0, P+264, count)` using push/pop sequences. `rax=0` (SYS_read), `rdi=0` (stdin), `rsi=P+264` (buffer), `rdx=low16(RSP)` (count, kept small via 16-bit pop)
4. **7 x `push bx` (16-bit)**: Write the `0x05, 0x7F` pattern descending from P+264 to P+250. This overwrites the `0xA0` byte at P+250 with `0x05`
5. **Padding**: `pop rcx` instructions to advance EIP to offset 249
6. **`push fs` at offset 249**: Encodes as `0x0F 0xA0`. But `0xA0` at P+250 was already overwritten to `0x05` by step 4. So the CPU sees `0x0F 0x05` = **`syscall`**!

The `read` syscall reads Stage 2 from stdin into P+264.

**Stage 2 (open/read/write shellcode):**
- First byte `0x05` ensures the `0x7F 0x05` boundary at P+263-264 decodes as `jg +5` (forward jump into NOP sled)
- NOP sled slides into `open("flag.txt") -> read(fd, buf, 0x100) -> write(1, buf, n)`

### Key Insights

- **Self-modifying code on RWX page**: Push/pop can write to memory that will be executed later, since the mmap page is RWX and EIP naturally advances past the push/pop instructions
- **16-bit push/pop**: The `0x66` prefix enables 2-byte stack operations, giving fine-grained control over memory writes and enabling extraction of individual address bytes
- **ASLR as a feature**: The random mmap address provides byte values outside the push/pop opcode range — specifically the `0x05` needed for syscall
- **JG chain**: The `0x7F 0x05` pattern between the syscall return and stage2 conveniently decodes as `jg +5` instructions that chain-jump into the NOP sled

## Key Takeaways

- Push/pop-only shellcode IS Turing-complete through self-modifying code on RWX memory
- 16-bit push/pop (0x66 prefix) is crucial for byte-level memory manipulation
- ASLR randomness can be exploited as a source of byte values when the instruction set is restricted
- When byte values are constrained, consider what data already exists in registers (addresses) rather than trying to construct values from scratch
