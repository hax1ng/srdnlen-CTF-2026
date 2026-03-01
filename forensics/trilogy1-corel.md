# The Trilogy of Death - Chapter I - Corel

**Category:** Forensics | **Difficulty:** Easy-Medium | **Flag:** `srdnlen{wh3n_c0r3l_w4s_4n_4lt3rn4t1v3}`

## Overview
A QCOW2 disk image containing a Corel Linux 1.2 installation with an encrypted flag hidden in a WordPerfect macro, and the decryption key concealed in a corrupted filesystem inode.

## Solution

1. **Convert and mount the image**: Convert the QCOW2 to raw format with `qemu-img convert`, then mount the ext2 Linux partition (offset 63 sectors).

2. **Find the modified file**: The filesystem was last written on Feb 27. Only one file has that timestamp: `/var/log/fc.wcm` — a WordPerfect macro disguised as a log file.

3. **Analyze the macro**: The macro defines:
   - Keys k1-k4 that spell "FAKE" (F=70, A=65, K=75, E=69)
   - A `docbody[38]` array of encrypted bytes
   - An `rh[24]` array (red herring)
   - Type() calls that output the hint: "The key is in what is left"
   - XOR decryption using `(bb + kb) - 2 * (bb & kb)` (which is just XOR)

4. **Follow the hint**: "The key is in what is left" — the FAKE key is not the real one. During filesystem exploration, the path `/usr/share/zoneinfo/posix/Atlantic/Jan_Mayen` shows "Structure needs cleaning" — a corrupted inode.

5. **Extract the real key from the inode**: Parsing inode 328566 (Jan_Mayen) manually reveals the bytes `BD 4A 6C EE` hidden in unused block pointer fields at offset 64. These bytes are exactly the XOR key that produces `srdnlen{` when applied to the first 8 bytes of docbody.

6. **Decrypt**: XOR each byte of `docbody` with the 4-byte key cycling: `docbody[i] ^ key[i % 4]` produces the flag.

See `solve.py` for the full exploit code.

## Key Takeaways
- In ext2 forensics, inode metadata fields (especially unused block pointers) can hide data — always check inode structures for anomalies.
- Filesystem errors like "Structure needs cleaning" can be intentional indicators of tampered inodes in CTFs.
- WordPerfect macros (`.wcm`) use a readable scripting language — the XOR pattern `(a + b) - 2*(a & b)` is just `a ^ b`.
- The challenge used Corel Linux 1.2, an obscure Y2K-era distro based on Debian, fitting the lore of "a dead world that nobody thought to search."
