# Linx

**Category:** Pwn | **Difficulty:** Hard | **Flag:** `srdnlen{y0u_ve_l1nk3d_v3ry_h4rd}`

## Overview
A menu-driven link manager that stores URL-like `[src](dst)` pairs. It uses `calloc(1, 50)` for string storage (0x40 heap chunks) and `memcpy` with regex match lengths, creating a heap overflow vulnerability. An RWX page at `0x1337000` stores user-provided shellcode. The challenge runs glibc 2.42 on Ubuntu 25.10 with ASLR, PIE, and NX.

## Solution

### Vulnerability
The `do_link()` function allocates 50-byte buffers via `calloc(1, 50)` but copies `m[i].rm_eo - m[i].rm_so` bytes from the regex match -- unbounded. This allows overflowing adjacent heap chunks.

### glibc 2.42 Quirks
- **Inverted tcache count**: 7 = empty, 0 = full (opposite of older glibc)
- **calloc uses tcache**: Unlike some versions, glibc 2.42's calloc pops from tcache if the entries pointer is non-NULL, ignoring the count field
- **calloc zeroing**: Uses request-based zeroing (0x38 bytes for 0x40 chunks)
- **Safe-linking**: tcache fd pointers are mangled with `(chunk_addr >> 12) ^ next_ptr`

### Step 1: Leaks
Create 15 link pairs to populate the heap. Spam 52 additional links with matching strings to force realloc fragmentation, filling unsorted/small bins.

- **Heap leak**: Free D05, allocate `H*64 + S05`. The 64 H's fill the old D05 chunk. The tcache fd pointer at the end of the allocation (past the padding) is leaked via printf.
- **Libc leak**: Free S09, allocate `L*64 + D09`. Same technique -- the unsorted bin fd pointer (pointing into libc's main_arena) is leaked.

### Step 2: Plant Shellcode Pointer
The `read_int()` function does `malloc(16)` and `fgets(buf, 16, stdin)` without freeing. By sending `p64(0x1337000)[:15]` as the menu choice, we plant a pointer to the shellcode at a known heap offset (`heap_base + 0x90e0`). This becomes our fake vtable: `fake_vtable = heap_base + 0x90e0 - 0x68`, so `*(fake_vtable + 0x68) = 0x1337000`.

### Step 3: Three Tcache Poisoning Passes (House of Apple 2)

**P1 -- Write fake_vtable to `_wide_data->_wide_vtable`:**
Uses S08/S10 pair (128-byte overflow, since S08 and S10 are 128 bytes apart on the heap). Poisons the tcache fd of S10 to point to `wide_data_addr + 0xe0` (_wide_vtable field). Then writes 6 bytes of `fake_vtable` there.

**P2 -- Write 222-byte stderr body:**
Uses S06/D06 pair (64-byte overflow). Poisons D06 fd to point to `stderr_addr`. calloc returns stderr as a "chunk", and memcpy writes a 222-byte payload covering:
- `_flags` = 0xfbad8001 (ensures FSOP overflow condition)
- `_IO_write_base` = 0x0101... (non-zero)
- `_IO_write_ptr` = 0x0202... (greater than write_base)
- `_wide_data` at offset 0xa0 (6 correct bytes, but bytes 6-7 are corrupted to 0x0101)
- `vtable` at offset 0xd8 = `_IO_wfile_jumps`

**P3 -- Fix `_wide_data` at stderr+0xa0:**
P2 left `_wide_data` corrupted (upper bytes 0x0101 instead of 0x0000). P3 targets `stderr + 0xa0` (16-byte aligned). calloc at this address zeros 56 bytes (0xa0-0xd7), fixing the upper bytes to 0x00. Then memcpy writes the 6 correct lower bytes.

Uses S02/D02 pair (64-byte overflow, adjacent chunks). Poisons D02 fd to point to `stderr + 0xa0`.

### Step 4: Trigger FSOP
Send option 4 (Quit). The program calls `exit()`, which invokes `_IO_flush_all_lockp`. The corrupted stderr triggers the FSOP chain:

```
_IO_flush_all_lockp
  -> stderr: _mode=0, write_ptr > write_base
  -> _IO_OVERFLOW via _IO_wfile_jumps -> _IO_wfile_overflow
  -> _IO_wdoallocbuf (since _IO_write_base = NULL in wide_data)
  -> *(fake_vtable + 0x68) = 0x1337000
  -> execve("/bin/sh", NULL, NULL)
```

### Remote Considerations
- **PoW**: The server requires hashcash with 26 bits. Solved with 8-worker parallel SHA1 computation (~15-20 seconds).
- **30s timeout**: Pipelined the 52 spam link operations by blast-sending all commands at once instead of waiting for each response individually.
- **Different libc offsets**: Ubuntu 25.10 libc has different offsets from Kali's local libc. Extracted the exact libc from the Docker image to compute correct offsets (LIBC_LEAK_OFF = 0x234bd0, WIDE_DATA_OFF = 0x2346e0).

Reference `solve.py` (also `solve5.py`) for the full exploit code.

## Key Takeaways
- glibc 2.42's inverted tcache count is a major behavioral change that affects exploitation techniques
- calloc's tcache path ignores the count and only checks the entries pointer, creating exploitable inconsistencies
- House of Apple 2 via `_IO_wfile_overflow -> _IO_wdoallocbuf -> __doallocate` remains viable on glibc 2.42
- When a single write can't set all required FILE struct fields correctly (due to null byte constraints), a follow-up calloc at an overlapping address can fix corrupted bytes through zeroing
- Always check alignment requirements: glibc 2.42 enforces 16-byte alignment on tcache chunks
- Pipelining network I/O is essential when working with tight remote timeouts
