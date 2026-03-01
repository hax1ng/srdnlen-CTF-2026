# FHAES

**Category:** Crypto | **Difficulty:** Hard | **Flag:** `srdnlen{I_hope_you_didn't_slop_this_one...although_I_don't_know_if_you_can_slop_it...}`

## Overview
A "Fully Homomorphic AES" service implements AES encryption/decryption as garbled circuits, allowing the evaluator to run encrypt, decrypt, add, multiply, and custom boolean circuits on encrypted data — all garbled with the server's secret 128-bit AES key. Guess the key to get the flag.

## Solution

The challenge uses the **half-gate** garbled circuit technique with **free-XOR** optimization. The server (garbler) holds a secret AES key and lets us (evaluator) run circuits that operate on data encrypted under that key.

### The Vulnerability: Duplicate Input Wires

The `custom_circuit` function allows us to define arbitrary boolean circuits operating on decrypted plaintext. Crucially, we can create **AND gates with duplicate inputs** — `AND(x_i, x_i)`. This triggers the vulnerability described in [Nieminen & Schneider 2023](https://eprint.iacr.org/2023/1277) ("Breaking and Fixing Garbled Circuits When a Gate has Duplicate Input Wires").

In the half-gate technique, an AND gate with both inputs from the same wire leaks the global free-XOR offset **delta** to the evaluator. Specifically, when the evaluator's wire label has color bit = 1 (LSB = 1):

```
delta = gate0 XOR gate1 XOR eval_label
```

### Step 1: Recover Delta

We build a custom circuit with 128 AND(x_i, x_i) gates plus identity outputs (NOT(NOT(x_i)) = x_i). Roughly half the input wires will have color=1, giving us multiple consistent delta candidates.

### Step 2: Recover Key Bits via Polarity Propagation

With delta known, we can **decode every AND gate's garbled table**. For each AND gate, we try all 4 possible input polarity combinations (pa, pb) and check which produces the correct gate0, gate1 values using the garbler's half-gate formula. This uniquely determines whether each wire label is the zero label or the one label.

Starting from evaluator input wires (known polarity, since we chose the input bits via OT), we propagate polarities through:
- **XOR gates**: `p_out = p_left XOR p_right` (bidirectional)
- **NOT gates**: `p_out = p_in XOR 1` (bidirectional)
- **AND gates**: decoded from garbled tables + delta (resolves unknowns)
- **EQ constraints**: propagate polarity directly

Two forward passes suffice to resolve all 128 key wire polarities. Once we know each key wire's polarity `p`, the key bit is simply `key_bit = (key_label_LSB) XOR p`.

### Step 3: Submit Key

With all 128 key bits recovered, we reconstruct the key and submit it to the server.

The entire attack runs in a single circuit evaluation — no need for multiple server interactions.

## Key Takeaways

- **Garbled circuits with duplicate input wires are broken**: The half-gate AND gate construction assumes distinct input wires. When both inputs are the same wire, the evaluator can recover delta, breaking the entire scheme.
- **Delta recovery enables full key extraction**: With delta, every AND gate's garbled table becomes decodable, allowing complete circuit deobfuscation.
- **Polarity propagation through the circuit graph**: XOR/NOT gates preserve linear relationships between polarities, while AND gate tables provide nonlinear constraints that uniquely determine unknown polarities.
- **custom_circuit is the attack surface**: The ability to specify arbitrary boolean circuits (including duplicate-input AND gates) is what enables the exploit.
