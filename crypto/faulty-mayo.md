# Faulty Mayo

**Category:** Crypto | **Difficulty:** Hard | **Flag:** `srdnlen{M4YO+0n3_N1bBl3_F4ulT=Br0k3N}`

## Overview

A MAYO-2 post-quantum signature scheme binary allows you to patch ONE nibble (4 bits) per connection within the signature assembly loop (file offsets 0x5a84-0x687a). The goal is to collect enough faulted signatures to recover the secret O matrix, then forge a valid signature for a random server-chosen message.

## Solution

### Step 1: Understanding the Binary

The binary implements MAYO-2 (n=81, m=64, o=17, v=64, k=4, q=16 over GF(16)). The patchable region covers the unrolled signature assembly loop that computes `sig[j] = V[j] XOR (O*x)[j]` for j=0..63 (the vinegar part of each signature block).

### Step 2: Identifying the Fault Model

The key insight is the V displacement fault attack. Each element j (for j >= 2) in the unrolled loop has a `movzx edi, [r14+r12+disp]` instruction that loads V[j]. The displacement byte `disp = j-1` can be modified with one nibble change to make element j read V[v_ref] instead of V[j].

For j=2..16 (disp 1..15): zero the low nibble -> disp=0 -> reads V[1]
For j=17 (disp=16=0x10): zero the high nibble -> disp=0 -> reads V[1]
For j=18..63 (disp has both nibbles nonzero): zero the high nibble -> reads V[1 + (disp & 0x0f)]

### Step 3: Recovering Delta Values

When element j reads V[v_ref] instead of V[j]:
- `faulted_sig_i[j] = V_i[v_ref] + (O*x_i)[j]`
- `faulted_sig_i[v_ref] = V_i[v_ref] + (O*x_i)[v_ref]` (unchanged)

The difference: `faulted_sig_i[j] XOR faulted_sig_i[v_ref] = (O*x_i)[j] XOR (O*x_i)[v_ref] = delta_j . x_i`

where `delta_j = O[j] - O[v_ref]` (row-wise difference in GF(16)). Each sample gives 4 equations (k=4 blocks) in 17 unknowns (one delta vector). With 6 samples (24 equations), Gaussian elimination recovers delta_j uniquely.

62 elements * 6 samples = 372 remote connections (~25 minutes).

### Step 4: Recovering the Full O Matrix

With all delta_j values (j=2..63) relative to O[1], we know O up to two unknowns: u = O[1] and o0 = O[0].

The P3 diagonal equations provide the remaining constraints:
```
P3[a][l][l] = f(column l of O, P1[a], P2[a])
```
Each P3 diagonal element depends only on one column of O. For column l, the column values are: O[0][l] = o0[l], O[j][l] = D[j][l] + u[l] for j >= 1 (where D[j][l] = delta_j[l]).

Brute-forcing 16^2 = 256 candidates per column against 64 equations gives a unique solution. 17 columns take ~1.2 seconds.

### Step 5: Forging a Signature

With the complete O matrix, implement the standard MAYO-2 signing algorithm:
1. Compute L[a] = (P1[a] + P1[a]^T) * O + P2[a]
2. Generate random vinegar vectors v_i
3. Build the linear system matrix A using Horner-style polynomial evaluation in F16[z]/(f(z))
4. Solve the underdetermined system (64 equations, 68 unknowns) for oil variables x_i
5. Construct signature: s_i = (v_i + O*x_i, x_i), encode as sig || salt

### Step 6: Submitting the Signature

The server expects the signed message format: `sm = sig(186 bytes) || msg(32 bytes)` encoded as hex (436 hex chars). Initially sending just the signature (372 hex chars) caused "verify failed at decoding stage!" -- the key debugging insight was that check_solve calls mayo_open which expects the full sm format.

## Key Takeaways

- MAYO fault attacks can recover the secret O matrix through displacement faults in the unrolled signature assembly loop, where a single nibble change redirects V loads
- The P3 diagonal equations provide enough constraints to recover the remaining unknowns (u and o0) through brute force, since each diagonal element depends on only one column of O
- The MAYO NIST API uses signed message format (sm = sig || msg), not just the raw signature
- Element 63 has a different instruction layout (extra lea prefix) requiring special-case handling
- Caching intermediate results (deltas) is essential for the ~372-connection attack to be resumable
