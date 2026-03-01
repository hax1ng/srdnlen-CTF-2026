# srdnlen CTF 2026 Writeups

Writeups for challenges solved during **srdnlen CTF 2026** (February 28 - March 1, 2026).

---

## Scoreboard

| Category | Solved | Challenges |
|----------|:------:|------------|
| Crypto | 2 | FHAES, Faulty Mayo |
| Forensics | 3 | Trilogy I - Corel, Trilogy II - The Legendary Armory, Trilogy III - The Poisoned Apple |
| Pwn | 4 | Echo, Common Offset, Registered Stack, Linx |
| Rev | 4 | Artistic Warmup, Juice, Cornflake, Dante's Trial |
| Web | 2 | Double Shop, MSN Revive |
| **Total** | **15** | |

---

## Challenges

### Crypto

| Challenge | Difficulty | Technique |
|-----------|------------|-----------|
| [FHAES](crypto/fhaes.md) | Hard | Garbled circuit duplicate-input wire attack, delta recovery, polarity propagation |
| [Faulty Mayo](crypto/faulty-mayo.md) | Hard | MAYO-2 post-quantum signature fault attack, nibble patching, O matrix recovery |

### Forensics

| Challenge | Difficulty | Technique |
|-----------|------------|-----------|
| [Trilogy I - Corel](forensics/trilogy1-corel.md) | Easy-Medium | QCOW2 disk image, ext2 inode forensics, WordPerfect macro XOR decryption |
| [Trilogy II - The Legendary Armory](forensics/trilogy2-legendary-armory.md) | Medium-Hard | Windows minidump, 86Box guest RAM extraction, RAMDRIVE FAT12, ZZT game format |
| [Trilogy III - The Poisoned Apple](forensics/trilogy3-poisoned-apple.md) | Hard | APFS copy-on-write forensics, FSEvents analysis, B-tree node archaeology |

### Pwn

| Challenge | Difficulty | Technique |
|-----------|------------|-----------|
| [Echo](pwn/echo.md) | Medium | Off-by-one, progressive stack leak, ROP chain |
| [Common Offset](pwn/common-offset.md) | Hard | 16-bit carry bug, ret2dlresolve with overlapping ELF structures |
| [Registered Stack](pwn/registered-stack.md) | Hard | Push/pop-only shellcode, self-modifying code on RWX page, ASLR byte harvesting |
| [Linx](pwn/linx.md) | Hard | Heap overflow, glibc 2.42 tcache poisoning, House of Apple 2 FSOP |

### Rev

| Challenge | Difficulty | Technique |
|-----------|------------|-----------|
| [Artistic Warmup](rev/artistic-warmup.md) | Easy | GDI bitmap rendering comparison, XOR-encoded pixel extraction |
| [Juice](rev/juice.md) | Hard | Verilog HDL reversing, shift register constraint solving with Z3 |
| [Cornflake](rev/cornflake.md) | Hard | Multi-stage malware, C2 download, bytecode VM, self-modifying opcodes |
| [Dante's Trial](rev/dantes-trial.md) | Hard | GBA ROM, Butano engine VM, custom FNV-1a hash, ARM Thumb brute force |

### Web

| Challenge | Difficulty | Technique |
|-----------|------------|-----------|
| [Double Shop](web/double-shop.md) | Medium | Apache/Tomcat path parameter bypass, LFI, RemoteIpValve spoofing |
| [MSN Revive](web/msn-revive.md) | Medium | HTTP request smuggling via Content-Length desync in Node.js/Flask proxy |

---

## Repository Structure

```
.
├── README.md
├── crypto/
│   ├── fhaes.md
│   └── faulty-mayo.md
├── forensics/
│   ├── trilogy1-corel.md
│   ├── trilogy2-legendary-armory.md
│   └── trilogy3-poisoned-apple.md
├── pwn/
│   ├── echo.md
│   ├── common-offset.md
│   ├── registered-stack.md
│   └── linx.md
├── rev/
│   ├── artistic-warmup.md
│   ├── juice.md
│   ├── cornflake.md
│   └── dantes-trial.md
└── web/
    ├── double-shop.md
    └── msn-revive.md
```

---

## Tools Used

- **Pwn**: pwntools, GDB, Ghidra, radare2, Capstone, ROPgadget
- **Rev**: Binary Ninja, radare2, Unicorn, Z3, Ghidra
- **Crypto**: SageMath, pycryptodome, gmpy2, sympy, Z3
- **Forensics**: Volatility, 7-Zip, Python minidump, QEMU
- **Web**: Burp Suite, curl, Python requests

## License

These writeups are published for educational purposes. Challenge binaries and source code belong to the srdnlen CTF organizers.
