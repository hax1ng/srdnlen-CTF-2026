# The Legendary Armory (Trilogy of Death - Chapter II)

**Category:** Forensics | **Difficulty:** Medium-Hard | **Flag:** `srdnlen{rdvr4md1sk_h1d3s_th3_s3cret_4rmory!}`

## Overview
A Windows process minidump of 86Box (retro x86 emulator) contains a Windows 98 guest VM's RAM, where a RAMDRIVE filesystem holds two XOR "relics" that decrypt into a modified ZZT game with the flag hidden in the Armory board.

## Solution

### 1. Identify the dump
The file is a Windows MiniDump (`MDMP` magic) with full memory (flags `0x221806`). The crashed process is **86Box.exe**, a retro PC emulator.

### 2. Extract guest RAM
Using Python's `minidump` library, we identify 1139 memory segments. The 128MB segment at VA `0x1540b1a0000` matches the emulated machine's RAM size (confirmed via `mem_size = 131072` in 86Box config strings).

### 3. Find the RAMDRIVE
The guest Windows 98 has `RAMDRIVE.SYS 4096 /E` in its CONFIG.SYS, creating a 4MB FAT12 RAM disk. Searching for "RDV 1.20" (RAMDRIVE's OEM signature) locates the boot sector at guest RAM offset `0x172000`.

### 4. Parse FAT12 and extract the "two relics"
The RAMDRIVE's root directory at `0x172e00` contains:
- **File K** (8 bytes, cluster 2): The XOR key `f414a53117020b84`
- **File T** (176,578 bytes, cluster 3+): The encrypted payload

### 5. XOR decrypt
XOR'ing file T with the repeating 8-byte key from file K produces a valid ZIP archive.

### 6. Find the flag in ZZT
The ZIP contains a full copy of **ZZT** (Epic MegaGames, 1991). The `TOWN.ZZT` file was modified after the others (Feb 25 vs Feb 21). Parsing the ZZT board format reveals the flag spelled out in colored text tiles on the **Armory** board:

```
srdnlen{rdvr4md1sk_h1d3s_th3_s3cret_4rmory!}
```

## Key Takeaways
- 86Box process dumps contain the full emulated guest RAM as a contiguous allocation — look for the segment matching the configured memory size
- RAMDRIVE.SYS creates FAT12 filesystems with OEM string "RDV 1.20" — searchable even in raw memory
- ZZT's tile format uses element IDs 47+ for colored text where the "color" byte is actually the ASCII character
- "Two relics" = two files (key + ciphertext), "XOR" = the operation, "volatile memory" = RAM disk
