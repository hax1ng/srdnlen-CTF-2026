# Echo

**Category:** Pwn | **Difficulty:** Medium | **Flag:** `srdnlen{1_Byt3_70_Rul3_7h3m_4ll,_1_Byt3_70_F1nd_7h3m,_1_Byt3_70_Br1n6_7h3m_4ll_4nd_1n_7h3_D4rkn355_B1nd_7h3m}`

## Overview
A simple echo program with an off-by-one bug in the custom `read_stdin` function, allowing progressive stack leaks and a ROP chain to get a shell.

## Solution

The binary is a 64-bit PIE executable with all protections enabled (Full RELRO, Stack Canary, NX, PIE). It implements a simple echo loop: read input, print it back, repeat until empty input.

### The Vulnerability

The `read_stdin(buf, size)` function has an off-by-one in its loop condition. It uses `jae` (unsigned >=) to compare `size >= counter`, meaning the loop body executes for counter values 0 through `size` inclusive — reading `size + 1` bytes total instead of `size`. When the loop exits via the counter check (not via newline), it does NOT null-terminate the buffer.

### Stack Layout

In `echo()`:
- `buf[0x00..0x3F]`: 64-byte input buffer
- `buf[0x40]`: size variable (initialized to 0x40)
- `buf[0x41..0x47]`: padding
- `buf[0x48..0x4F]`: stack canary
- `buf[0x50..0x57]`: saved RBP
- `buf[0x58..0x5F]`: return address (-> main)
- Further up: main's frame, including main's return address (-> libc)

### Exploitation Strategy

The off-by-one writes one byte past the buffer into the size variable. By setting it to a larger value, subsequent reads can write much further on the stack. The "no null termination" property means `puts()` will leak stack data beyond what we wrote.

**Step 1: Expand size** — Write 0x41 bytes with size=0x40, setting the size byte to 0x48.

**Step 2: Leak canary** — With size=0x48, write 0x49 bytes. The 73rd byte overwrites the canary's null LSB with a non-null value. Since `read_stdin` doesn't null-terminate, `puts()` prints through the canary, leaking bytes 1-7.

**Step 3: Leak PIE base** — Expand size further and fill through saved RBP with non-null bytes. `puts()` leaks the return address, revealing the PIE base.

**Step 4: Leak libc base** — Overflow even further into main's stack frame. Main has no canary, so we fill through main's saved RBP with non-null bytes, and `puts()` leaks main's return address (`__libc_start_call_main + 0x1ca` in glibc 2.39).

**Step 5: ROP to shell** — With canary, PIE base, and libc base known, build a ROP chain: `ret` (alignment) → `pop rdi; ret` → `"/bin/sh"` → `system()`. Write this as the return address with the correct canary. Set `buf[0]` to `\x00` so `echo()` exits the loop and returns through our chain.

The remote uses Ubuntu 24.04 with glibc `2.39-0ubuntu8.7`. Key offsets:
- `__libc_start_call_main` return: `0x2a1ca`
- `pop rdi; ret`: `0x10f78b`
- `system`: `0x58750`
- `"/bin/sh"`: `0x1cb42f`

See `solve.py` for the full exploit code.

## Key Takeaways
- Off-by-one in loop conditions (`>=` vs `>`) can be devastating even with all protections enabled.
- The "no null termination" behavior is critical — it turns a write primitive into a read primitive via `puts()`.
- Progressive overflow: use the size variable overwrite to gradually expand your reach on the stack.
- When the binary lacks useful gadgets (no `pop rdi; ret`), leak libc and use libc gadgets instead.
- Stack frames are contiguous: overflowing one function's frame can reach into the caller's frame to leak or corrupt its data.
