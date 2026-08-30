# Noise Codex — HTB Crypto (Easy)

**Challenge:** Noise Codex / Affine Noise Cipher (Hack The Box, Crypto, Easy)
**Solved by:** r8thi
**XP:** 260
**Actual difficulty for someone bad at maths:** felt like Hard

> *"This code once circulated through the cyber-underground circles of the crew known only as ECHO MIRAGE. Their doctrine was simple: 'Let corporations hoard data, we'll bury truth beneath untrackable noise.' Don't trust it. Don't worship it. Just run it."*

---

## real talk before the writeup starts

This one's rated "Easy" on HTB and I still got wrecked, mostly by my own maths. Not the coding part — the coding part was fine. It's the "wait, why does this number theory trick even work" part that had me stuck for way longer than I want to admit. If you're also bad at maths and staring at a wall of 600-digit numbers wondering what you're even supposed to do with them — same, I was you a few hours ago.

---

## the setup

Downloaded the challenge zip, got `source.py` and `output.txt`. Opened `output.txt` first like an idiot, expecting something readable.

It's a Python list of 328 integers. Each one is roughly 600 to 925 digits long. Not a typo. Six hundred digits. My first genuine thought was "how am I supposed to do anything with a number that doesn't even fit on the screen."

## wall #1: actually reading source.py

Opened `source.py` to see what generated all this. The flag gets turned into bits — every character becomes 8 bits (`ord(char)` → binary), so a 41-character flag becomes 328 individual bits, one bit per giant number in `output.txt`.

For every single bit, the script does this:

```
c_i = p * q_i + 2*r_i + b_i
```

Where:
- `p` — one secret **1024-bit prime**, generated ONCE and reused for all 328 bits. Never shown to you directly.
- `q_i` — a fresh random number per bit, size `random.randint(p, p**2)`. Since `p` is ~1024 bits, `p**2` is ~2048 bits, so `q_i` lands somewhere between 1024 and 2048 bits. Massive, and different every single time.
- `r_i` — another fresh random number per bit, `random.randint(2**256, 2**512)`. So 256 to 512 bits. Still huge in absolute terms, but tiny next to `q_i`.
- `b_i` — the actual bit, 0 or 1, the thing I actually want.

I stared at this for a genuinely long time not understanding why it mattered that `p` was reused. Turns out that's the entire vulnerability, but I didn't see it yet.

## wall #2: the "these numbers are unbreakable" trap

My first reaction was defeatist — 1024-bit prime, numbers with hundreds of digits, this looked like something you'd need a supercomputer for. I almost gave up and looked at a different challenge.

What actually clicked eventually: I did the bit-length arithmetic on paper, piece by piece.

```
p        ≈ 2^1024
q_i      ≈ 2^1024 to 2^2048
p * q_i  ≈ 2^2048 to 2^3072      ← the dominant term, by a mile

r_i      ≈ 2^256 to 2^512
2*r_i    ≈ 2^257 to 2^513
b_i      ∈ {0, 1}                ← basically zero next to everything else
```

So `2*r_i + b_i` tops out around `2^513`, while `p*q_i` starts at `2^2048`. That's not a small gap — that's `p*q_i` being at minimum `2^1535` times bigger than the noise sitting on top of it. In decimal terms, roughly 460 orders of magnitude apart.

**The lesson that actually matters:** big numbers don't automatically mean unbreakable crypto. What matters is the *relationship* between the pieces, not how many digits are on your screen. A 900-digit number can still be "small noise plus one dominant term" under the hood, and that structure is exactly what breaks it.

## wall #3: okay but HOW do I get p out of this

If I had `p`, decrypting is stupid simple — I worked this part out on paper and it actually made sense once I wrote it as two separate modular reductions instead of trying to do it all at once.

**Step A — reduce mod p.**

```
c_i mod p = (p*q_i + 2*r_i + b_i) mod p
```

`p*q_i` is a multiple of `p`, so it's congruent to 0 mod `p` — it just disappears:

```
c_i mod p = (2*r_i + b_i) mod p
```

And since `2*r_i + b_i` (max ~2^513) is way smaller than `p` (~2^1024), it doesn't wrap around at all. The mod operation just hands it back untouched:

```
c_i mod p = 2*r_i + b_i
```

**Step B — reduce mod 2.**

```
(2*r_i + b_i) mod 2
```

`2*r_i` is a multiple of 2 no matter what `r_i` is, so it vanishes the same way `p*q_i` did:

```
b_i = (c_i mod p) mod 2
```

Two lines. That's it. The entire challenge is just "recover this one 1024-bit prime, then run these two lines 328 times."

Getting `p` is where I actually got stuck for hours.

## wall #4: my first idea was wrong (continued fractions)

Tried the thing that felt obvious: with two ciphertexts, `c1/c0` should be *close* to `q1/q0`, since the noise is tiny compared to the giant `p*q` part:

```
c1/c0 = (p*q1 + ε1) / (p*q0 + ε0) ≈ q1/q0
```

(where `ε` is my shorthand for the noise, `2*r+b`). Python has `Fraction(c1, c0).limit_denominator(...)` for exactly this kind of "find the nearby simple fraction" problem, so I tried it, hoping to pull `q0` out of the denominator and then get `p ≈ c0 // q0`.

Didn't work. At all. Got a completely unrelated fraction back.

Took me a while to find out *why*, and once I did the math, it wasn't close. There's an actual theorem (**Legendre's theorem**) about when continued fractions can recover a fraction like this: it only works if

```
| c1/c0 - q1/q0 | < 1 / (2 * q0^2)
```

`q0` can be up to 2048 bits, so the right-hand side is roughly `1 / 2^4097` — an absurdly tight requirement. But my actual approximation error, worked out from the noise terms, comes out around `1 / 2^2560`. That's over **1500 bits too loose**. I wasn't unlucky — the approach was mathematically doomed before I even ran it, by a margin the size of a small solar system. Wish I'd known that before burning an hour on it instead of just doing the arithmetic first.

## wall #5: my second idea was also wrong (just gcd it)

Next attempt: subtract two ciphertexts and hope the noise cancels, then gcd with a third to fish `p` out:

```
c_i - c_j = p*(q_i - q_j) + 2*(r_i - r_j) + (b_i - b_j)
```

This is the kind of trick that works in easier crypto challenges where the noise actually is shared or structured. Here it isn't — `r_i` and `r_j` are independent random draws, so `2*(r_i - r_j) + (b_i - b_j)` is just some arbitrary nonzero number, not a multiple of `p`. So `gcd(c_i - c_j, c_0)` collapses straight to 1, every time. In hindsight this was a five-minute dead end, not a real path forward, but I needed to actually try it and watch it fail to fully believe that.

## wall #6: the actual answer — lattices

This is where I had to just accept I needed new vocabulary. Two ciphertexts at a time wasn't enough information — the noise was too big relative to any pairwise comparison. The real move: use *several ciphertexts at once* (I used 8) and look for a hidden relationship across all of them simultaneously.

Here's the trick, worked out properly this time. Pick a base ciphertext `c0` and compare it against each of the others:

```
q0*c_i - q_i*c0 = q0*(p*q_i + ε_i) - q_i*(p*q0 + ε0)
                = p*q0*q_i - p*q_i*q0 + q0*ε_i - q_i*ε0
                = q0*ε_i - q_i*ε0
```

Look at that — the giant `p*q0*q_i` terms cancel each other out *exactly*. What's left, `q0*ε_i - q_i*ε0`, is built entirely from the small noise terms and the (still large, but bounded) `q` values. Roughly:

```
|q0*ε_i - q_i*ε0| ≈ 2^2048 * 2^513 ≈ 2^2561
```

Small relative to the lattice we're about to build — and finding unusually small combinations like this, hidden inside a big grid of numbers, is *exactly* what an algorithm called **LLL** (Lenstra–Lenstra–Lovász) is built to do.

I built a `(d+1) × (d+1)` matrix (`d = 8` ciphertexts, so 9×9) like this:

```
[ 2^600   c1   c2   c3  ...  c8 ]
[   0    -c0    0    0  ...   0 ]
[   0     0   -c0    0  ...   0 ]
[   0     0     0  -c0  ...   0 ]
[   ...                         ]
[   0     0     0    0  ... -c0 ]
```

The `2^600` in the corner is a scaling factor — just there to balance the size of the coordinates so LLL doesn't get thrown off by one column being astronomically bigger than the rest. The idea is that the unknown vector `(q0, q1, ..., q8)`, multiplied against this matrix, produces something like:

```
(q0 * 2^600, q0*c1 - q1*c0, q0*c2 - q2*c0, ...)
```

— and because every one of those coordinates is small (thanks to the cancellation above), that whole row is an unusually *short* vector sitting inside the lattice. LLL's entire job is to dig around a big messy basis and surface exactly this kind of short vector. Run it, and `q0` drops straight out of the first coordinate. From there:

```
p ≈ c0 // q0
```

(refined with a small search window to correct for rounding, then double-checked by making sure `c0 mod p` and `c1 mod p` actually come out small — if they don't, the candidate `p` is wrong and you widen the search).

I will be honest — I did not derive any of this myself from scratch. What I *did* do was recognize the shape of the problem: "many numbers secretly sharing one hidden factor, each one distorted by something huge and something small" is a known problem type, called the **Approximate Common Divisor (ACD) problem**, and lattice reduction is the standard textbook tool for it. Knowing the *name* of the problem was genuinely 90% of the battle — once I had that, finding the matrix construction and understanding why it works was just reading, not inventing.

## wall #7: python broke trying to do the maths

Even with the right idea, my first LLL implementation kept throwing:

```
OverflowError: (34, 'Result too large')
```

The reason: LLL needs to do Gram-Schmidt orthogonalization, which involves computing vector norms — squaring each coordinate and summing. My matrix coordinates were derived from numbers with 2000+ bits. Square one of those and you're well past `2^1024`, and a regular Python `float` (IEEE-754 double) caps out around `1.8 × 10^308` (`2^1024`-ish). Instant overflow.

First instinct was to switch everything to `fractions.Fraction` to stay exact — no overflow that way. That "worked," in the sense that it didn't crash, but multiplying and reducing thousands of 2000-bit-derived exact fractions made the whole thing grind to a near-halt. It just sat there.

The actual fix: keep the lattice basis itself as exact Python integers (arbitrary precision, no overflow risk there), but before converting anything to `float` for the Gram-Schmidt comparisons, **right-shift** every number down — basically chop off enough of the least-significant bits so the biggest number in the basis lands safely under `2^250`:

```python
shift = max(0, max_bitlength_in_basis - 250)
fB[i][j] = float(B[i][j] >> shift)
```

Squaring something around `2^250` gives you something around `2^500`, way under the float ceiling, so no overflow — and because *every* coordinate gets shifted by the same amount, all the relative size comparisons LLL actually cares about stay meaningful. You lose some low-order precision, but LLL doesn't need exact values for the orthogonalization step, just good enough proportions to decide which vectors to swap. Took some trial and error to land on 250 as a shift target that didn't wreck the precision instead.

## running it

Once the lattice code actually ran without crashing, it spat out `q0` inside a couple of seconds. From there:

```python
p = c0 // q0
```

(with a small search window to correct for rounding), then the two-line decryption trick from wall #3, run across all 328 numbers, packed back into bytes.

Ran in well under a second once it actually worked. All that struggle for something that solves near-instantly once you have the right idea.

## the actual solve.py

This is the exact script I ran, unedited — included as `solve.py` in this folder alongside `output.txt`:

```python
import ast

# ==============================================================================
# STEP 1: Load ciphertexts from output.txt
# ==============================================================================
with open("output.txt", "r") as f:
    c = ast.literal_eval(f.read().strip())

print(f"[*] Loaded {len(c)} ciphertexts.")
print(f"[*] Flag length: {len(c) // 8} characters.")

# ==============================================================================
# Fast, Exact Integer LLL (Safe Floating-Point Orthogonalization)
# ==============================================================================
def lll_reduction(B):
    n = len(B)
    m = len(B[0])
    
    def get_float_gs():
        # Keep floating numbers safely around 2^250 so (val**2) never exceeds float max (2^1024)
        max_b = max(abs(x) for row in B for x in row if x != 0)
        shift = max(0, max_b.bit_length() - 250)
        fB = [[float(x >> shift) for x in row] for row in B]
        
        ortho = [[0.0] * m for _ in range(n)]
        mu = [[0.0] * n for _ in range(n)]
        
        for i in range(n):
            ortho[i] = list(fB[i])
            for j in range(i):
                den = sum(ortho[j][k] ** 2 for k in range(m))
                if den > 1e-15:
                    num = sum(fB[i][k] * ortho[j][k] for k in range(m))
                    mu[i][j] = num / den
                    for k in range(m):
                        ortho[i][k] -= mu[i][j] * ortho[j][k]
        return ortho, mu

    delta = 0.75
    k = 1
    ortho, mu = get_float_gs()
    
    while k < n:
        # Size reduction
        for j in range(k - 1, -1, -1):
            if abs(mu[k][j]) > 0.5:
                q = round(mu[k][j])
                if q != 0:
                    for col in range(m):
                        B[k][col] -= q * B[j][col]
                    ortho, mu = get_float_gs()
                
        # Lovasz condition
        norm_k = sum(ortho[k][col] ** 2 for col in range(m))
        norm_prev = sum(ortho[k - 1][col] ** 2 for col in range(m))
        
        if norm_k >= (delta - mu[k][k - 1] ** 2) * norm_prev:
            k += 1
        else:
            B[k], B[k - 1] = B[k - 1], B[k]
            ortho, mu = get_float_gs()
            k = max(k - 1, 1)
            
    return B

# ==============================================================================
# STEP 2 & 3: Construct Lattice (d=8) & Recover Secret Prime Anchor p
# ==============================================================================
print("[*] Building Simultaneous Diophantine Approximation lattice...")
sorted_c = sorted(c)

# Use 8 smallest samples for maximum mathematical advantage
c0 = sorted_c[0]
samples = sorted_c[1:9]
d = len(samples)

# Scale factor 2^600 to balance q*noise against q*scale
scale = 1 << 600

matrix = []
matrix.append([scale] + samples)
for i in range(d):
    row = [0] * (d + 1)
    row[i + 1] = -c0
    matrix.append(row)

print("[*] Running LLL reduction...")
reduced_matrix = lll_reduction(matrix)

secret_p = None

for row in reduced_matrix:
    q0_cand = abs(row[0]) // scale
    if q0_cand > 0:
        p_cand = c0 // q0_cand
        for delta in range(-10, 11):
            test_p = p_cand + delta
            if test_p > 0 and 1000 <= test_p.bit_length() <= 1040:
                # Lie detector test: (c % test_p) must leave small noise (< 2^530)
                if (c[0] % test_p) < (1 << 530) and (c[1] % test_p) < (1 << 530):
                    secret_p = test_p
                    print(f"[+] SUCCESS! Found secret prime anchor p ({secret_p.bit_length()} bits)")
                    break
    if secret_p:
        break

if not secret_p:
    print("[-] Failed to isolate p. Checking candidates with broader delta...")
    for row in reduced_matrix:
        for val in row[1:]:
            if val != 0:
                q = abs(val)
                p_cand = c0 // q
                for delta in range(-50, 51):
                    test_p = p_cand + delta
                    if test_p > 0 and 1000 <= test_p.bit_length() <= 1040:
                        if (c[0] % test_p) < (1 << 530):
                            secret_p = test_p
                            print(f"[+] SUCCESS! Found secret prime anchor p ({secret_p.bit_length()} bits)")
                            break
            if secret_p:
                break
        if secret_p:
            break

if not secret_p:
    print("[-] Could not find p.")
    exit()

# ==============================================================================
# STEP 4: Noise Removal & Decrypt Bits
# ==============================================================================
bits = []
for number in c:
    # 1. Modulo secret_p eliminates (anchor * distortion)
    # 2. Modulo 2 eliminates even entropy (2*r)
    b = (number % secret_p) % 2
    bits.append(str(b))

bit_string = "".join(bits)

# ==============================================================================
# STEP 5: ASCII Reconstruction
# ==============================================================================
flag = "".join(
    chr(int(bit_string[i:i+8], 2))
    for i in range(0, len(bit_string), 8)
    if len(bit_string[i:i+8]) == 8
)

print("\n" + "=" * 50)
print(f"FLAG: {flag}")
print("=" * 50)
```

## flag

Recovered by reconstructing the bits and packing them back into ASCII characters — flag format `HTB{...}`, revealed after the full run.

---

## what I actually walked away knowing

- Digit count is not a measure of security. What breaks this scheme is that one secret got reused across 328 samples, not the size of the numbers.
- Continued fractions only work within a precise mathematical bound (Legendre's theorem) — worth checking that bound *before* spending an hour on the attempt, not after.
- "Many things secretly sharing one hidden value" is a named problem class (Approximate Common Divisor), and lattice reduction (LLL) is the standard tool for it. Recognizing the pattern matters more than deriving the algorithm from scratch.
- Pure Python has real limits with huge numbers — float overflow is a genuine engineering wall, not just a math one, and the fix (scaling down before comparing) is a reusable trick.
- Being bad at the underlying maths doesn't block you from solving crypto challenges — it just means more time looking things up and more dead ends before the real path shows up. That's still solving it.