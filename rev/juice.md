# Rev Juice

**Category:** Reversing | **Difficulty:** Hard | **Flag:** `srdnlen{I9C_SP6_CNL_I2C_SP2_I6C_SP6_SP6_SP5_CNL_I4C_SP1}`

## Overview
A Verilog vending machine design where product 8 ("rev_juice") can't be selected directly but is unlocked by manipulating the coin history to satisfy a hidden constraint.

## Solution

The challenge provides Verilog source for a vending machine with 5 modules: `vending_machine` (top), `selector`, `money_manager`, `multiplexer`, and `product`. A `help_me.txt` explains the interface and timing rules.

### Key Discovery: The Hidden Constraint

In `selector.v`, product 8 can't be selected via the keyboard (CHOICE is 3-bit: 1-7). Instead, ENABLE bit 7 is set when a 12-equation constraint on `COINS_HISTORY` (an 85-entry shift register) is satisfied. This constraint checks specific history indices for exact values.

### Solving the Constraint System

Using Z3, the unique solution is:
```
h[0]=1, h[7]=4, h[19]=0, h[21]=0, h[28]=6, h[33]=6, h[38]=6,
h[56]=0, h[63]=2, h[69]=0, h[73]=2, h[80]=9
```

### Timeline Analysis

Converting to a forward CI (coins inserted) timeline and matching operation cycle counts:

| Offset | CI | Transition | Operation | Cycles |
|--------|-----|-----------|-----------|--------|
| 0      | 9   | —         | (stable after I9C) | — |
| 0→7    | 9→2 | -7        | SP6 (buy P6, cost 7) | 7 |
| 7→11   | 2→0 | reset     | CNL (cancel, refund 2 coins) | 4 |
| 11→17  | 0→2 | +2        | I2C (insert 2 coins) | 6 |
| 17→24  | 2→0 | -2        | SP2 (buy P2, cost 2) | 7 |
| 24→42  | 0→6 | +6        | I6C (insert 6 coins) | 18 |
| 42→47  | 6→6 | 0         | SP6 (failed, 6 < 7) | 5 |
| 47→52  | 6→6 | 0         | SP6 (failed, 6 < 7) | 5 |
| 52→59  | 6→0 | -6        | SP5 (buy P5, cost 6) | 7 |
| 59→61  | 0→0 | 0         | CNL (cancel from 0) | 2 |
| 61→73  | 0→4 | +4        | I4C (insert 4 coins) | 12 |
| 73→80  | 4→1 | -3        | SP1 (buy P1, cost 3) | 7 |

### The "19 Coins" Trick

Physical coins inserted: 9+2+6+4 = 21. But the cancel after SP6 refunds 2 coins (CI was 2 at that point), making the **net cost 19 coins** (21 - 2 = 19).

### Timing Details

Cycle-accurate simulation verified:
- Coin insert: 3 cycles (1 insert + 2 settle)
- Successful select: 7 cycles
- Failed select: 5 cycles (no money_manager subtraction = fewer changes)
- Cancel from non-zero: 4 cycles
- Cancel from zero: 2 cycles
- Failed selects require SP6 (only product with price > 6)

The constraint fires at cycles 107-109 of the 113-cycle sequence, enabling product 8 for dispensing.

## Key Takeaways
- Verilog reversing requires understanding non-blocking assignment (`<=`) timing — values update at end of time step, reads see old values
- Shift register history creates a "fingerprint" of past operations that must match exactly
- Z3 is invaluable for solving multi-equation constraint systems
- Cycle-accurate simulation is essential for hardware challenges — timing matters down to individual clock cycles
- The "19 coins" hint refers to NET cost after cancel refunds, not physical insertions
