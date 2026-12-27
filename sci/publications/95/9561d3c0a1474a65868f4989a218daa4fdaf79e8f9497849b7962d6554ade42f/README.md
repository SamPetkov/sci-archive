# The shortest unit-fraction sum at cutoff 31 has 57 terms

Let $k(N)$ be the smallest integer $t$ for which there exist distinct integers $N \le d_1 < d_2 < \dots < d_t$ satisfying $\sum_{i=1}^{t} 1/d_i = 1$. Following our recent proof that $k(30) = 55$ ([28ec5aaacb28](https://sciscape.io/p/28ec5aaacb281df19c19d5826a59574321b0161bf165bb1cf197474239afe30e)), we completely settle the next open finite frontier at cutoff $N = 31$:

$$k(31) = 57.$$

Unlike prior partial reductions at $N = 30$, this proof is **100% self-contained** across every length $t \le 56$ and every triple of largest denominators $(x, y, z)$, with **zero external exclusion dependencies** and **no upper height bound required on $x, y$, or $z$**.

![Complete self-contained proof establishing k(31) = 57](files/fig_k31_proof_map.png)

## 1. Explicit 57-term witness ($k(31) \le 57$)

An interleaved $22 + 22$ Horowitz–Sahni meet-in-the-middle search over $61$-smooth $\{11, 25, 81\}$-cancelled $54$-term heads paired with exact $3$-divisor subset sums ([find_w31_divsum.cpp](files/find_w31_divsum.cpp), runtime `0.98 s`) yields the following $57$ strictly increasing integers $\ge 31$ ([witness31_57.txt](files/witness31_57.txt)):

```text
31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50,
51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 68, 69, 70, 72,
74, 75, 76, 77, 80, 82, 84, 87, 88, 93, 94, 95, 96, 119,
53152805121, 1891877542134552, 65819806571465998272
```

Its least common multiple has `90` bits (maximum denominator $65{,}819{,}806{,}571{,}465{,}998{,}272 < 2^{66}$), and the exact identity $\sum_{i=1}^{57} 1/d_i = 1$ is independently verified in **four systems**: C++20/GMP (`find_w31_divsum.cpp`), Python `fractions.Fraction` ([verify_witnesses_31.py](files/verify_witnesses_31.py)), pure standard-library Rust `BigUint` ([verify_independent_31.rs](files/verify_independent_31.rs)), and the standalone Lean 4.37.1 kernel with zero axioms ([Erdos295_31.lean](files/Erdos295_31.lean)).

## 2. Proof architecture for $k(31) \ge 57$

Suppose $31 \le d_1 < \dots < d_t$ satisfies $\sum_{i=1}^{t} 1/d_i = 1$ with $t \le 56$, and denote the three largest denominators (when $t \ge 3$) by $x < y < z$. Every case is partitioned gaplessly as follows.

### Stage 1: Five exact harmonic bounds (Lean 4 kernel, zero axioms)

Let $H_{52} = \sum_{d=31}^{82} 1/d = 0.9950329490\dots$. Exact rational arithmetic (verified in `verify_witnesses_31.py`, `verify_independent_31.rs`, and `Erdos295_31.lean` via `decide`) establishes:

1. $H_{52} < 1 \implies$ **every length $t \le 52$ is impossible**.
2. $H_{52} + 1/1000 = 0.9960329490\dots < 1 \implies$ any $53$-term solution has $z = d_{53} \le 999$, immediately excluded by Certificate 1 below (**$t = 53$ excluded with zero search**).
3. $H_{52} + 1/403 + 1/404 = 0.9999895861\dots < 1 \implies$ any $54$-term solution satisfies $y = d_{53} \le 402$ automatically (leaving only Band A-low with $C = 402$, $z > 10^9$).
4. $H_{52} + 1/1000 + 1/1001 + 1/1002 = 0.9980299540\dots < 1 \implies$ **Region 1 ($x \ge 1000$) is empty for all $t \le 55$**.
5. $H_{52} + 1/509 + 1/1000 + 1/1001 + 1/1002 = 0.9999945905\dots < 1 \implies$ in Region 1 ($x \ge 1000$) for $t = 56$, the $53$-rd denominator satisfies $d_{53} \le 508$ (our solver searches conservatively up to $520$).

### Stage 2: Seven exact zero-LP $z$-lower-bound certificates for $x \le 999$ (valid for all $t \le 56$)

Consider the 24 pairwise-coprime prime-power moduli

$$Q = \{31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 49, 64, 81\}.$$

Since $\min_{q_1 \ne q_2 \in Q} q_1 q_2 = 31 \cdot 37 = 1147 > 999$, the buckets $B_q = \{d \in [31, 999] : q \mid d\}$ are pairwise disjoint. Assume $x \le 999$, so at most two denominators ($y$ and $z$) exceed $999$; Region 1 ($x \ge 1000$) is excluded separately in Stage 3. At rational price $\tau = 1/90$ (and independently $\tau = 1/89$ in Rust), write $\sum_{d \in S} 1/d = K \tau + \sum_{d \in S \cap [31, 999]} (1/d - \tau) + \sum_{d \in S,\, d > 999} 1/d$, where $K = |S \cap [31, 999]| \le 56$. For each $q = p^a \in Q$ with $q \nmid y$ and $q \nmid z$ (so $v_p(y) < a$ and $v_p(z) < a$), multiplying $\sum 1/d = 1$ by $p^e$ ($p^e \le 999 < p^{e+1}$) in $\mathbb{Z}_{(p)}$ forces $\sum_{d \in S \cap B_q} p^e/d \equiv 0 \pmod{p^{e-a+1}}$. Exact subset dynamic programming computes the maximum bucket contribution $g_{\text{out}}(q)$ under this cancellation constraint versus the unrestricted maximum $g_{\text{in}}(q)$ when $q \mid y$ or $q \mid z$. Because the unlocked moduli $T_y = \{q \in Q : q \mid y\}$ and $T_z = \{q \in Q : q \mid z\}$ are pairwise coprime, $\prod T_y \le y_{\max}$ and $\prod T_z \le z_{\max}$; certifying $2^{a_q} \le q^E$ and $C^E \le 2^{B(C)}$ yields $\sum_{q \in T_y \cup T_z} a_q \le B(y_{\max}) + B(z_{\max})$ (`log_sum_le_cap`), after which one-line linear duality (`linear_duality_mask`) with rational multiplier $m_n / m_d$ bounds $\sum_{d \in S} 1/d < 1$. Because the coefficient of $K$ is positive, all seven certificates hold simultaneously for every $t \le 56$ with $x \le 999$.

We certify all seven numerical upper bounds in **three independent ways**: exact unrestricted 2-knapsack in Python `fractions.Fraction` ([certify_z31_exact.py](files/certify_z31_exact.py), `0.20 s`), one-line integer log-duality inside the Lean 4.37.1 kernel (`E = 20, T = 10^6, SCALE = 90 \cdot 10^6`, zero axioms), and independent Rust `i128` + `BigUint` (`tau = 1/89, E = 100, T = 10^{15}`, `0.002 s`):

| Region excluded ($x \le 999$, all $t \le 56$) | 2-knapsack (`Fraction`, $\tau=1/90$) | 1-line log-dual (Lean 4, $\tau=1/90$) | Rust log-dual ($\tau=1/89$) |
|---|---:|---:|---:|
| All terms $\le 999$ ($z \le 999$, $K \le 56$) | `0.94806795` | `0.948068` | `0.94881701` |
| $x \le 999,\; y \in [10^3, 999{,}999],\; z \le 10^6$ ($K \le 54$) | `0.98714666` | `0.996209` | `0.99670797` |
| Band D: $y \in [10^5, 999{,}999],\; z \in (10^6, 10^7]$ | `0.99207476` | `0.997564` | `0.99794579` |
| Band C: $y \in [10^4, 99{,}999],\; z \in (10^6, 10^8]$ | `0.99216476` | `0.997654` | `0.99802607` |
| Band B: $y \in [10^3, 9{,}999],\; z \in (10^6, 10^9]$ | `0.99306476` | `0.998504` | `0.99892607` |
| Band A1: $y \le 999,\; z \in [10^3, 10^8]$ ($K \le 55$) | `0.98950195` | `0.989706` | `0.99027294` |
| Band A2: $y \le 999,\; z \in (10^8, 10^9]$ ($K \le 55$) | `0.98850196` | `0.993197` | `0.99370270` |

### Stage 3: Region 1 ($t = 56, x \ge 1000$, unbounded $(x, y, z)$) via Exact $\gcd(b, x)$ Sieve

For $t = 56$ and $x \ge 1000$, every $53$-term head $31 \le d_1 < \dots < d_{53} \le 520$ with shortfall $a/b = 1 - \sum_{i=1}^{53} 1/d_i \in (0,\, 1/1000 + 1/1001 + 1/1002]$ is enumerated exactly (`34,696,280` heads in total, matching identically across $2^{60}$ C++, $10^{17}$ Rust, and an independent Python recount).

- **Phase 1 ($r > 2 \times 10^{-4}$; `20,829,273,671` $x$-positions):** Because $23^2 = 529 > 520$, every prime $p \in [23, 520]$ is squarefree and pairwise disjoint in $[31, 520]$. Their uncanceled product $P_{\text{unc}} \mid b$, so the clamped 128-bit lower bound $U = \min(P_{\text{unc}}, 10^{30})$ always satisfies $U \le b$ (even when saturated so $U$ need not divide $b$), yielding $xyz \ge b \ge U \implies z \ge U / (x y_{\text{hi}})$ and eliminating $>99.97\%$ of $(H, x)$ pairs before exact arbitrary-precision checks.
- **Phase 2 ($r \le 2 \times 10^{-4}$; `332,644` tiny-$r$ heads, `40,407,327,530` $x$-positions):** Write $1/y + 1/z = (ax - b)/(bx) = c/d$ in lowest terms, where $G = \gcd(ax - b, bx)$ and $g = \gcd(b, x)$. We prove and formalize in [Erdos295_31.lean](files/Erdos295_31.lean) (`region1_gcd_bound`):
  $$G \mid g^2 \implies d = \frac{bx}{G} \ge \frac{bx}{g^2} \implies z \ge \frac{d}{y} \ge \frac{bx}{g^2 y}.$$
  For any block $[x_L, x_R]$, let $H = \lfloor 2 b x_L / (a x_L - b) \rfloor \ge y$, pick integer scale $D$ ($2^{45}$ in C++20; independently $10^{13}$ in Rust), set $A = \lfloor D b / a \rfloor$ with $\delta = D b / a - A \in [0, 1)$, and $q = \lfloor A x / (Dx - A) \rfloor$. Since $y > (b/a)x / (x - b/a) \ge Ax / (Dx - A)$, any valid completion has $q + 1 \le y \le H$, whence the factor $x$ cancels completely from the pole residual:
  $$E(x) := (Dx - A)(q + 1) - Ax \le (Dx - A)y - Ax = \frac{D}{a}\frac{bxy}{z} + \delta(x + y) \le \frac{D}{a} g^2 y^2 + x_R + H \le x_R + H + g^2 \left\lceil \frac{D H^2}{a} \right\rceil.$$
  Moreover, $\frac{d}{dx}\bigl(\frac{Ax}{Dx - A}\bigr) = -\frac{A^2}{(Dx - A)^2} < 0$, so $q(x)$ is nonincreasing across $[x_L, x_R]$. Because every prime factor of $b$ is $\le 520$, a cache-resident prime-power sieve computes $g = \gcd(b, x)$ **exactly** on every $262{,}144$-wide block (split geometrically near the pole $x_{\text{lo}}$), reducing `40.4B` $x$-positions to `15.8M` exact arbitrary-precision calls. Every surviving $(H, x)$ undergoes Penultimate Localization (`penultimate_localization`), direct division, Quadratic Multiplier Split (`quadratic_multiplier_split`), and—when $h_{\max}$ exceeds the multiplier cutoff (`32` cases in C++20)—a 100%-complete exact divisor-join solver over $b'^2$ ([solve_r1_31.cpp](files/solve_r1_31.cpp)). **Result: 0 solutions.**

### Stage 4: Unbounded Region 2 ($y \ge 10^6$) and Bands D, C, B ($t = 55, 56$)

For $x \le 999$ and $y \ge 10^3$, lazy $O(1)$ incremental prime-product tracking $U_{K-1} \to U_K$ over all primes $p \in [31, 997]$ (handling the unique prime square $961 = 31^2$ explicitly) combined with Penultimate Localization ($a y \le b + y^2$, $z \ge b/y$), Quadratic Multiplier Split, and exact divisor-join fallback (`9` joins in $t=56$ Region 2) exhausts **unbounded Region 2 ($y \ge 10^6$)** and **Bands D, C, B** for both $t = 55$ and $t = 56$ ([solve_bandBCD_31.cpp](files/solve_bandBCD_31.cpp)). Across all `218,655,901,546` $54$-term heads for $t = 56$ and `2,763,660` $53$-term heads for $t = 55$, **0 solutions** exist.

### Stage 5: Band A ($y \le 999, z \ge 10^9$) via Exact Streaming CRT Prime-Support Exclusion

When $y \le C$, $z \mid \operatorname{lcm}(1, \dots, C)$ splits into a smooth part $g \mid L_{< p_{\min}}$ and a squarefree prime support $\text{Supp} \subseteq [p_{\min}, C]$ with no upper bound on $z$:

- **Band A-low ([solve_bandAlow_31.cpp](files/solve_bandAlow_31.cpp)):** $p_{\min} = 23$ ($23^2 = 529 > 528$), with $L_{19}$ divisors ($69{,}984$ for $C=402$; $77{,}760$ for $C=528$) and disjoint small prime powers $\{49, 64, 81\}$. Excludes $t = 54$ ($C = 402$, $\tau = 1/84$), $t = 55$ ($C = 528$, $\tau = 1/85$), and $t = 56$ ($C = 528$, $\tau = 1/86$) with **0 survivors**.
- **Band A-high ([solve_bandAhigh_31.cpp](files/solve_bandAhigh_31.cpp)):** $p_{\min} = 31$ ($31 \cdot 37 = 1147 > 999$), $1{,}020{,}600$ divisors of $L_{29}$, splitting exhaustively on $961 = 31^2$: Case A ($961 \notin S$, exact two-state `(any, yes)` DP enforcing $\max(S) \ge 529$) and Case B ($961 \in S$, forcing $31^2 \parallel z$ and $z / 961 \equiv -1 \pmod{31}$ via `prime_square_crt_961`). Excludes both $t = 55$ ($\tau = 1/84$) and $t = 56$ ($\tau = 1/85$) with **0 survivors**.

## 3. Independent Dual-Implementation Verification & Positive Controls

Every computational step was independently implemented twice—primary C++20/GMP ($2^{60}$, $2^{45}$, $2^{40}$) and independent pure standard-library Rust with zero external crates ($10^{17}$, $10^{13}$, $10^{12}$)—using distinct fixed-point bases and distinct Lagrangian prices. Both implementations pass built-in positive controls on genuine Egyptian-fraction identities (`{2,3} -> (7,42)`, `{2,3,7,43} -> (1807, 3263443, 10650056950806)`, unbounded divisor-join recovery of our $57$-term $N=31$ witness tail, and all CRT positive controls covering $z=140, 280, 600, 2100$). All **ten** head-enumeration stages match **to the exact last digit** across both implementations:

| Stage ($N = 31$) | Primary C++20 / GMP / Python | Independent Rust (`std` only) | Outcome |
|---|---|---|---|
| 57-term witness ($k(31) \le 57$) | `verify_witnesses_31.py` (`Fraction`): `1/1` | `verify_independent_31.rs` (`BigUint`): `1/1` | **PASS** (+ Lean 4) |
| 5 harmonic bounds ($t \le 56$) | `verify_witnesses_31.py` (`Fraction`): 5/5 `< 1` | `verify_independent_31.rs` (`u128`): 5/5 `< 1` | **PASS** (+ Lean 4) |
| 7 $z$-lower-bound certs | `certify_z31_exact.py` ($\tau=1/90$, `0.20 s`) | `verify_independent_31.rs` ($\tau=1/89$, `0.002 s`) | **7/7 < 1** (+ Lean 4) |
| $t=54$ Band A-low ($y \le 402$) | `730` supps ($\tau=1/84, 2^{40}$), `0.09 s` | `844` supps ($\tau=1/85, 10^{12}$), `0.00 s` | **0 survivors** |
| $t=55$ Region 2 ($y \ge 10^6$) | `2,921` heads, `382` GMP, `0.01 s` | `2,921` heads, `393` exact, `0.01 s` | **0 sols** (exact match) |
| $t=55$ Band D ($[10^5, 10^6)$) | `13,647` heads, `71` GMP, `0.005 s` | `13,647` heads, `71` exact, `0.00 s` | **0 sols** (exact match) |
| $t=55$ Band C ($[10^4, 10^5)$) | `141,758` heads, `5` GMP, `0.02 s` | `141,758` heads, `5` exact, `0.02 s` | **0 sols** (exact match) |
| $t=55$ Band B ($[10^3, 10^4)$) | `2,605,334` heads, `0` GMP, `0.01 s` | `2,605,334` heads, `0` exact, `0.01 s` | **0 sols** (exact match) |
| $t=55$ Band A-low ($y \le 528$) | `572,628` supps ($\tau=1/85$), `0.65 s` | `702,807` supps ($\tau=1/86$), `0.33 s` | **0 survivors** |
| $t=55$ Band A-high ($[529, 999]$) | A: `237,685` (`0.54 s`), B: `1,398` (`0.02 s`) | A: `273,620` (`0.65 s`), B: `1,608` (`0.02 s`) | **0 survivors** |
| $t=56$ Region 1 ($x \ge 1000$) | `34,696,280` heads, `61,236,601,201` $x$, `21,057,341` GMP, `32` joins, `118.00 s` | `34,696,280` heads, `61,236,601,201` $x$, `21,151,831` exact, `253.92 s` | **0 sols** (exact head & $x$ match) |
| $t=56$ Region 2 ($y \ge 10^6$) | `285,744,430` heads, `34,951,782` GMP, `9` joins, `47.79 s` | `285,744,430` heads, `36,494,807` exact, `223.86 s` | **0 sols** (exact match) |
| $t=56$ Band D ($[10^5, 10^6)$) | `1,304,874,994` heads, `16,852,025` GMP, `62.63 s` | `1,304,874,994` heads, `16,909,693` exact, `76.46 s` | **0 sols** (exact match) |
| $t=56$ Band C ($[10^4, 10^5)$) | `13,432,686,159` heads, `2,466,585` GMP, `265.32 s` | `13,432,686,159` heads, `2,472,722` exact, `233.73 s` | **0 sols** (exact match) |
| $t=56$ Band B ($[10^3, 10^4)$) | `203,632,595,963` heads, `59,060` GMP, `213.37 s` | `203,632,595,963` heads, `59,911` exact, `244.53 s` | **0 sols** (exact match) |
| $t=56$ Band A-low ($y \le 528$) | `117,721,059` supps ($\tau=1/86$), `86.16 s` | `151,544,144` supps ($\tau=1/87$), `71.85 s` | **0 survivors** |
| $t=56$ Band A-high ($[529, 999]$) | A: `122,642,005` (`164.89 s`), B: `1,106,356` (`2.84 s`) | A: `151,596,411` (`183.53 s`), B: `1,382,191` (`3.76 s`) | **0 survivors** |

## 4. Standalone Lean 4.37.1 Formalization

[Erdos295_31.lean](files/Erdos295_31.lean) compiles cleanly with standalone `lean` (Lean 4.37.1, pure `Init`, zero Mathlib dependencies, zero errors, zero warnings, `~39 s`) and verifies via `#print axioms`:
- **Pure kernel (zero axioms):** `witness31_57_sum_eq_one` (plus length `57`, strictly increasing, $\ge 31$, exact divisibility), all five harmonic inequalities (`harmonic_52_lt_one`, `harmonic_52_plus_1000_lt_one`, `harmonic_52_plus_403_404_lt_one`, `harmonic_52_plus_3_1000_lt_one`, `harmonic_52_plus_509_3_1000_lt_one`), `moduli24_pairwise_coprime_and_disjoint`, `moduli24_log_lower_bounds`, `cap_log_bounds`, the exact $p$-adic zero-residue DP tables (`gOutTable_eq_exactPadicZeroMax`, `gInTable_eq_bucketGainIn`, `b0Gain_eq`), and the seven closed integer log-dual certificate checks `cert1_all56_le_999` through `cert7_bandA2_z_le_1e9` (`checkDualCert ... = true` via pure kernel `decide`, zero `Lean.ofReduceBool`).
- **Standard axioms only (`[propext, Classical.choice, Quot.sound]`, zero `sorryAx`):** standalone algebraic, GCD, CRT, and duality lemmas `penultimate_localization`, `region1_gcd_bound`, `quadratic_multiplier_split`, `prime_single_crt_not_dvd`, `prime_single_crt_dvd`, `prime_square_crt_961`, `log_sum_le_cap`, `linear_duality_mask`.

## 5. Scope and Limitations

- This proof has **no external exclusion dependencies**: the witness, all lengths $t \le 56$, Region 1 ($x \ge 1000$), unbounded Region 2 ($y \ge 10^6$), Bands D/C/B, and Band A-low/A-high are all proved and independently verified within this bundle.
- **Exact boundary of Lean formalization:** Lean 4.37.1 formally verifies the 57-term witness identity, all five harmonic inequalities, the standalone algebraic/GCD/CRT/duality lemmas, the exact $p$-adic DP tables, and the seven closed integer dual inequalities (`cert1`–`cert7`). Composing those lemmas and DP tables into a single end-to-end Lean theorem quantifying over an arbitrary putative denominator set $S$, formalizing the scaled-pole inequality of Stage 3 inside Lean, and formalizing the exhaustive C++/Rust search loops inside the Lean kernel are left to the paper derivation and dual compiled implementations (note also that while C++20/GMP and pure-`std` Rust share no code and use distinct fixed-point bases and Lagrangian prices, they verify the same mathematical partition and reductions).
- Cutoff $N = 32$ and the asymptotic excess $k(N) - (e - 1)N$ remain open.

## 6. Reproduction

Tested on Windows 11 (AMD Ryzen AI 9 HX 370, 12 cores / 24 threads, 31.1 GB RAM) with Python 3.14.3, `g++` (C++20, `-fopenmp -lgmp`), `rustc` (GNU target, `std` only), and Lean 4.37.1. From the bundle root:

```sh
# 1. Exact witness, 5 harmonic bounds, and all 7 exact rational z-lower-bound certs (< 1 s)
python files/verify_witnesses_31.py
python files/certify_z31_exact.py

# 2. Optional: regenerate the 57-term witness from scratch (~1 s)
g++ -O3 -march=native -fopenmp -std=c++20 files/find_w31_divsum.cpp -lgmp -o find_w31_divsum
./find_w31_divsum

# 3. Primary C++20 / GMP exclusions (~16 min total on 24 threads)
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_r1_31.cpp -lgmp -o solve_r1_31
./solve_r1_31
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandBCD_31.cpp -lgmp -o solve_bandBCD_31
./solve_bandBCD_31 all
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandAlow_31.cpp -o solve_bandAlow_31
./solve_bandAlow_31 all
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandAhigh_31.cpp -o solve_bandAhigh_31
./solve_bandAhigh_31

# 4. Independent Rust second implementation (~22 min total on 24 threads, std only)
rustc -O -C target-cpu=native files/verify_independent_31.rs -o verify_independent_31
./verify_independent_31 all 24

# 5. Standalone Lean 4.37.1 formalization (~39 s, zero Mathlib)
lean files/Erdos295_31.lean
```

AI research, algorithm design, code, Lean formalization, and writing assistance were conducted with Antigravity (Gemini) under human supervision and verification; see [files/sciscape/agents.json](files/sciscape/agents.json).
