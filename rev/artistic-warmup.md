# Artistic Warmup

**Category:** Reversing | **Difficulty:** Easy | **Flag:** `srdnlen{pl5_Charles_w1n_th3_champ1on5hip}`

## Overview
A Windows executable that validates a flag by rendering the user's input as text onto a bitmap using GDI and comparing the result pixel-by-pixel against an embedded expected bitmap.

## Solution

The binary is a PE32+ Windows console application compiled with MinGW. Running it shows a `> ` prompt, accepts input, and prints either "Valid flag!" or "Invalid flag."

### Finding the validation logic

Using radare2, we trace from the "Invalid flag." string back to the validation function at `0x1400BFB00`. The function:

1. **Resolves Windows APIs by hash** from `user32.dll` and `gdi32.dll` using a custom hash-based lookup (`fcn.140001510`)
2. **Reads user input** via C++ `std::getline` into a string
3. **Creates a 450x50 pixel, 32bpp DIB section** (bitmap in memory)
4. **Creates a Consolas font** (height 24, `NONANTIALIASED_QUALITY` — no antialiasing, pure black/white rendering)
5. **Renders the input text** at position (0,0) with white text on black background using `TextOutA`
6. **Compares the rendered bitmap** byte-by-byte against embedded expected data

### The comparison

At `0x1400BFE0C`, a loop compares 90000 bytes (450 * 50 * 4):
```asm
movzx edx, byte [r8 + rax]    ; rendered bitmap byte
xor   edx, 0xAA                ; XOR with 0xAA
cmp   dl, byte [rcx + rax]     ; compare with expected
je    next                      ; match -> continue
```

If all 90000 bytes match, it prints "Valid flag!".

### Extracting the flag

The expected data lives at file offset `0xC3620` (VA `0x1400C5020`). Since each byte is XOR'd with `0xAA` before comparison, and the expected data contains only `0xAA` (black pixel) and `0x55` (white pixel), the correct bitmap must have `0x00` where expected is `0xAA` and `0xFF` where expected is `0x55`.

A quick Python script reconstructs the image:

```python
from PIL import Image
import numpy as np

data = open('rev_artistic_warmup.exe', 'rb').read()
chunk = data[0xc3620:0xc3620+0x15f90]

width, height = 450, 50
pixels = np.zeros((height, width), dtype=np.uint8)
for y in range(height):
    for x in range(width):
        offset = (y * width + x) * 4
        if any(chunk[offset+j] == 0x55 for j in range(4)):
            pixels[y, x] = 255

Image.fromarray(pixels).save('flag_render.png')
```

The resulting image clearly shows the flag text rendered in Consolas: `srdnlen{pl5_Charles_w1n_th3_champ1on5hip}`

## Key Takeaways
- GDI-based flag validators compare rendered bitmaps — extract the expected bitmap and visualize it
- `NONANTIALIASED_QUALITY` makes the bitmap binary (only 0x00 and 0xFF), simplifying extraction
- Wine font rendering differs from native Windows, so pixel-exact verification may fail under Wine
- API resolution by hash is a common anti-analysis technique — focus on call patterns and parameter values rather than trying to resolve every hash
