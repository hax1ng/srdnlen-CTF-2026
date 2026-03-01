# The Trilogy of Death - Chapter III - The Poisoned Apple

**Category:** Forensics | **Difficulty:** Hard | **Flag:** `srdnlen{b3h0ld_th3_d34dl1_APFS!}`

## Overview
A 3GB DMG containing an APFS volume with 500,000 key files, one of which is the correct decryption key for an encrypted flag file. Each decryption attempt takes ~90 seconds due to 140M PBKDF2 iterations, so brute force is infeasible.

## Solution

### Step 1: Initial Recon
The DMG contains an APFS partition ("PoisonedApple") with:
- `keys/` directory: 500,000 files (`key_000000.txt` through `key_499999.txt`), each containing a 64-char hex string
- `encrypted_flag.bin`: encrypted flag with PBKDF2-SHA256 (140M iterations)
- `.fseventsd/`: macOS filesystem event logs

### Step 2: Find the Modified File via FSEvents
The `.fseventsd/` directory contains macOS Filesystem Events logs in DLS3 format. Parsing all 186 gzipped event files revealed that every key file was created with flags `0x00800211`, **except one**:

- `key_449231.txt` had a second event with flags `0x00800014` (file modification), indicating it was modified after creation.

7z's detailed listing confirmed: `key_449231.txt` had `Written Size = 130` (2x65 bytes = written twice), `Generation = 4` (vs 2 for all others), and different Modified vs Created timestamps.

### Step 3: Recover the Original Key from APFS Copy-on-Write
The current content of `key_449231.txt` (`b1a64c6e...`) was the **modified** value — not the correct key. Since APFS uses copy-on-write, the original data block persists on disk in old B-tree nodes.

Parsing the APFS filesystem B-tree directly, the inode key for `key_449231.txt` appeared in three B-tree leaf nodes:
- **Block 500654** (old version, `write_gen=2`): pointed to physical block 520651, containing the ORIGINAL key
- **Blocks 550441 & 552743** (current version, `write_gen=4`): pointed to physical block 552732, containing the modified key

The original key from the old B-tree node: `39f520679fd68654500f9cd44e8caed2bc897a3227dc297c4520336de2a59dd7`

### Step 4: Decrypt
```bash
python3 decrypt_flag.py encrypted_flag.bin 39f520679fd68654500f9cd44e8caed2bc897a3227dc297c4520336de2a59dd7
```

## Key Takeaways
- **APFS copy-on-write**: When a file is modified, old B-tree nodes containing the previous extent mappings may persist on disk. The old physical data blocks are freed but not zeroed.
- **macOS FSEvents**: The `.fseventsd/` logs use DLS3 format (gzipped) and track per-file events with flags distinguishing creation (`0x00800211`) from modification (`0x00800014`).
- **APFS B-tree forensics**: The filesystem B-tree stores inode, xattr, dstream, and file extent records. Old versions of B-tree nodes remain on disk after updates, revealing historical file states including previous physical block assignments.
- **Multiple B-tree node versions**: A single inode can have records in multiple B-tree leaf blocks at different transaction IDs (xids), preserving the file's state before and after modification.
