# The shortest unit-fraction sum at cutoff 30 has 55 terms

Let $k(N)$ be the smallest integer $t$ for which there exist distinct integers $N \le d_1 < d_2 < \dots < d_t$ satisfying $\sum_{i=1}^{t} 1/d_i = 1$. At cutoff $N = 30$, prior verified work excluded every length $t \le 53$ ([0fabc7ce41a5](https://sciscape.io/p/0fabc7ce41a5d102b99ef38ab1c96ed82d48828038006e749f0a66d3e66aed8a)), gave an explicit 55-term witness proving $k(30) \le 55$ ([4585d06eacde](https://sciscape.io/p/4585d06eacdeaa1c2d5e086f6c77c162b79603b2eae8a289d8816b0c64f30e84)), and restricted any 54-term identity with three largest entries $x < y < z$ to the finite box $x \le 999$, $y \le 999{,}999$, $z < 2^{177}$ ([56470f6247c3](https://sciscape.io/p/56470f6247c38dec8674a89a3bdeba0586c6b1c72a9463b1ea518f9bdd47f249)).

We close the entire open box $x \le 999$, $y \le 999{,}999$ with zero solutions, establishing:

$$k(30) = 55.$$

![Proof architecture establishing k(30) = 55](files/fig_k30_proof_map.png)

## 1. Proof architecture and exact partition of the open box

Suppose $30 \le d_1 < \dots < d_{51} < x < y < z$ satisfies $\sum_{i=1}^{54} 1/d_i = 1$ with $x \le 999$ and $y \le 999{,}999$. We partition all candidate $(y, z)$ into seven certified low-$z$ regions and five exact high-$z$ bands, with no gap at any boundary and no upper height limit required on $z$.

### Stage 1: Exact rational $z$-lower bounds (zero LP, zero floating point)

Consider the 24 pairwise-coprime prime-power moduli

$$Q = \{31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 49, 64, 81\}.$$

Because $\min_{q_1 \ne q_2 \in Q} q_1 q_2 = 31 \cdot 37 = 1147 > 999$, the buckets $B_q = \{d \in [30, 999] : q \mid d\}$ are pairwise disjoint. For any rational price $\tau = 1/88$, let $B_0 = [30, 999] \setminus \bigcup_{q \in Q} B_q$. For each $q = p^a \in Q$, let $p^e \le 999 < p^{e+1}$. If $q \nmid y$ and $q \nmid z$ (so $v_p(y) < a$ and $v_p(z) < a$), multiplying $\sum 1/d = 1$ by $p^e$ in the local ring $\mathbb{Z}_{(p)}$ forces

$$\sum_{d \in S \cap B_q} \frac{p^e}{d} \equiv 0 \pmod{p^{e - a + 1}}.$$

Exact subset dynamic programming computes the maximum contribution $g_{\text{out}}(q)$ under this cancellation constraint versus the unrestricted maximum $g_{\text{in}}(q)$ when $q \mid y$ or $q \mid z$. Because the moduli in $Q$ are pairwise coprime, the unlocked subsets $T_y = \{q \in Q : q \mid y\}$ and $T_z = \{q \in Q : q \mid z\}$ satisfy $\prod T_y \le y_{\max}$ and $\prod T_z \le z_{\max}$.

We certify every bound in two independent ways:
1. **Exact 2-knapsack over $\mathbb{Q}$** ([certify_z_exact.py](files/certify_z_exact.py), 0.53 s in pure `fractions.Fraction`).
2. **One-line integer log-duality verified inside the Lean 4.37.1 kernel** ([Erdos295.lean](files/Erdos295.lean) and [verify_independent.rs](files/verify_independent.rs)): certifying exact integer exponents $2^{a_q} \le q^{20}$ and $N^{20} \le 2^{B_N}$ reduces the multiplicative cap to $\sum_{q \in T_y \cup T_z} a_q \le B(y_{\max}) + B(z_{\max})$, after which a single rational multiplier $\mu = m_n / m_d$ proves every bound strictly below 1 with zero branching.

| Region excluded ($x \le 999$) | Exact 2-knapsack UB (`Fraction`) | 1-line log-dual UB (Lean 4 kernel) | Margin below 1 |
|---|---:|---:|---:|
| All 54 terms $\le 999$ ($z \le 999$) | `0.94882553` | `0.948826` | `> 0.0511` |
| $y \in [10^3, 999{,}999],\; z \le 10^6$ | `0.98714666` | `0.996621` | `> 0.0033` |
| Band D: $y \in [10^5, 999{,}999],\; z \in (10^6, 10^7]$ | `0.99257981` | `0.997831` | `> 0.0021` |
| Band C: $y \in [10^4, 99{,}999],\; z \in (10^6, 10^8]$ | `0.99266981` | `0.997921` | `> 0.0020` |
| Band B: $y \in [10^3, 9{,}999],\; z \in (10^6, 10^9]$ | `0.99356981` | `0.998774` | `> 0.0012` |
| Band A1: $y \le 999,\; z \in [10^3, 10^8]$ | `0.99000700` | `0.990206` | `> 0.0097` |
| Band A2: $y \le 999,\; z \in (10^8, 10^9]$ | `0.98900701` | `0.993579` | `> 0.0064` |

### Stage 2: Bands D, C, B ($x \le 999$, $y \in [10^3, 999{,}999]$) via Penultimate Localization

**Theorem (Penultimate Localization, formalized in [Erdos295.lean](files/Erdos295.lean)).** *Let $a, b, y, z$ be positive integers with $\gcd(a, b) = 1$ and $a/b = 1/y + 1/z$. Write $g = \gcd(b, y)$. Then $g \mid (ay - b)$, $k = (ay - b)/g$ divides $g$, $0 < ay - b \le g^2 \le y^2$, $ay \le b + y^2$, and $z \ge b/y$.*

For any 52-term head $d_1 < \dots < d_{52} \le 999$, every prime $p \in [31, 997]$ whose bucket fails to cancel modulo $p$ (plus $961 = 31^2$ if present) must divide the reduced denominator $b$ of $a/b = 1 - \sum_{i=1}^{52} 1/d_i$. Their pairwise-coprime product $U$ (capped at $10^{30}$ in 128-bit arithmetic) satisfies $U \mid b$, hence $z \ge U / y_{\max}$. Combined with outward-rounded fixed-point bounds ($2^{60}$ in C++20/GMP; independently $10^{17}$ in Rust `BigUint`), this eliminates $>99.9\%$ of heads before exact arbitrary-precision verification.

### Stage 3: Band A ($y \le 999$, $z \ge 10^9$) via Exact Streaming CRT Prime-Support Exclusion

When $y = d_{53} \le C$, the final denominator $z$ divides $\operatorname{lcm}(1, \dots, C)$. Choosing a prime $p_{\min}$ with $p_{\min} \cdot p_{\text{next}} > C$ and $2 p_{\min}^2 > C$ makes all prime buckets $B_p = \{kp \in [30, C] : p \nmid k\}$ ($p \in [p_{\min}, C]$) pairwise disjoint, and separates $z$ into a smooth part $g \mid L_{<p_{\min}}$ and a squarefree prime support $\text{Supp} \subseteq [p_{\min}, C]$.

- **Band A-low ($y \le 528$, $z \ge 10^9$):** Take $p_{\min} = 23$ ($23^2 = 529 > 528$). Here $L_{19} = 2^9 3^5 5^3 7^3 11^2 13^2 17^2 19^2$ has $77{,}760$ divisors $g$. For each $p \in \text{Supp}$, the local-ring congruence $\sum_{kp \in S \cap B_p} k^{-1} \equiv -(g \cdot Q_p)^{-1} \pmod p$ fixes the required residue class of $g \bmod p$. Streaming all supports with outward-rounded exact integer Lagrangian bounds ($\tau = 1/83$, $T = 2^{40}$ in C++20; independently $\tau = 1/84$, $T = 10^{12}$ in Rust) yields **0 survivors** even before small prime-power constraints.
- **Band A-high ($y \in [529, 999]$, $z \ge 10^9$):** Take $p_{\min} = 31$ ($31 \cdot 37 = 1147 > 999$, $37^2 = 1369 > 999$). The unique prime square in $[30, 999]$ from $p \ge 31$ is $961 = 31^2$, and $L_{29}$ (86 bits, stored in `unsigned __int128` / `u128`) has $1{,}020{,}600$ divisors $g$. We split exhaustively on $961$:
  - **Case A ($961 \notin S$, $\max(S) \ge 529$):** Exact two-state `(any, yes)` residue DP per bucket (plus disjoint small prime-power buckets $49, 64, 81$) enforces that at least one bucket supplies an element $\ge 529$ without double-counting. All supports yield **0 survivors**.
  - **Case B ($961 \in S$):** Multiplying $\sum 1/d + 1/z = 1$ by $961$ proves $31^2 \parallel z$ and $z / 961 \equiv -1 \pmod{31}$ (formalized as `prime_square_crt_961` in [Erdos295.lean](files/Erdos295.lean)). Leaving $B_{31}$ unconstrained while enforcing $z/961 \equiv -1 \pmod{31}$ and all primes in $[37, 997]$ yields **0 survivors**.

## 2. Independent Dual-Implementation Verification & Positive Controls

Every computational step was independently implemented twice (C++20/GMP vs pure standard-library Rust with zero shared code), using different fixed-point bases ($2^{60}$ vs $10^{17}$, $2^{40}$ vs $10^{12}$) and different Lagrangian prices ($\tau = 1/83, 1/82$ vs $\tau = 1/84, 1/83$). Both implementations pass built-in positive controls on genuine Egyptian-fraction identities (`{2, 3} -> (7, 42)`, the 55-term $N=30$ witness tail, and four exact CRT controls covering $z=140$, $z=280$ with prime powers $\{8, 9\}$, $25 = 5^2 \in S$ with $z = 600$, and $25 \in S, 7 \mid z = 2100$).

| Band / Stage | Primary C++20 / GMP / Python | Independent Rust (`std` only) | Outcome |
|---|---|---|---|
| 55-term witness ($N=30$) | `verify_witnesses.py` (`Fraction`): exact `1/1` | `verify_independent.rs` (`BigUint`): exact `1/1` | **PASS** (also Lean 4 kernel) |
| 7 $z$-lower-bound certs | `certify_z_exact.py` (`Fraction`, 0.53 s) | `verify_independent.rs` (`i128`+`BigUint`, 0.001 s) | **7/7 PROVED < 1** (also Lean 4 kernel) |
| Band D ($y \in [10^5, 999{,}999], z > 10^7$) | `46,769,463` heads, `1,741,898` GMP, `22.78 s` | `46,769,463` heads (`10^17`), `1,743,691` exact, `47.80 s` | **0 solutions** (exact head match) |
| Band C ($y \in [10^4, 99{,}999], z > 10^8$) | `481,842,247` heads, `389,625` GMP, `138.26 s` | `481,842,247` heads (`10^17`), `389,814` exact, `84.91 s` | **0 solutions** (exact head match) |
| Band B ($y \in [10^3, 9{,}999], z > 10^9$) | `7,363,706,977` heads, `11,359` GMP, `53.12 s` | `7,363,706,977` heads (`10^17`), `11,376` exact, `59.25 s` | **0 solutions** (exact head match) |
| Band A-low ($y \le 528, z \ge 10^9$) | `26,920,202` supps ($\tau=1/83, 2^{40}$), `35.96 s` | `33,267,115` supps ($\tau=1/84, 10^{12}$), `30.48 s` | **0 survivors** (C++ 2/2, Rust 4/4 controls pass) |
| Band A-high Case A ($y \in [529, 999], 961 \notin S$) | `22,178,950` supps ($\tau=1/82, 2^{40}$), `58.39 s` | `27,854,404` supps ($\tau=1/83, 10^{12}$), `62.65 s` | **0 survivors** (4/4 controls pass) |
| Band A-high Case B ($961 \in S$) | `178,933` supps ($\tau=1/82, 2^{40}$), `0.77 s` | `226,872` supps ($\tau=1/83, 10^{12}$), `0.78 s` | **0 survivors** (4/4 controls pass) |

## 3. Standalone Lean 4.37.1 Formalization

[Erdos295.lean](files/Erdos295.lean) compiles cleanly with standalone `lean` (Lean 4.37.1, pure `Init`, zero Mathlib dependencies, zero errors, zero warnings, ~48 s) and verifies with `#print axioms`:
- `witness30_55_length`, `witness30_55_strictlyIncreasing`, `witness30_55_atLeast30`, `witness30_55_allDivides`, `witness30_55_sum_eq_one` (zero axioms);
- `penultimate_localization`, `prime_single_crt_not_dvd`, `prime_single_crt_dvd`, `prime_square_crt_961`, `log_sum_le_cap`, `linear_duality_mask` (`[propext, Classical.choice, Quot.sound]`, zero `sorryAx`);
- `moduli24_pairwise_coprime_and_disjoint`, `moduli24_log_lower_bounds`, `cap_log_bounds`, `gOutTable_eq_exactPadicZeroMax`, and all seven certificates `cert1_all54_le_999` through `cert7_bandA2_z_le_1e9` (pure kernel `decide`, zero `Lean.ofReduceBool`, zero `sorryAx`).

## 4. Scope, Dependencies, and Limitations

- The exclusion of lengths $t \le 53$ at cutoff 30 is cited from [0fabc7ce41a5](https://sciscape.io/p/0fabc7ce41a5d102b99ef38ab1c96ed82d48828038006e749f0a66d3e66aed8a), and the exclusion of 54-term identities with $x \ge 1000$ (`469,613` heads) or $y \ge 1{,}000{,}000$ (`10,238,107` heads) is cited from [56470f6247c3](https://sciscape.io/p/56470f6247c38dec8674a89a3bdeba0586c6b1c72a9463b1ea518f9bdd47f249) (whose two head counts were also reproduced here).
- The 55-term witness is from [4585d06eacde](https://sciscape.io/p/4585d06eacdeaa1c2d5e086f6c77c162b79603b2eae8a289d8816b0c64f30e84) and independently verified in Python, Rust, and Lean 4.
- While the algebraic theorems, 55-term witness, and all seven $z$-lower bounds are formally proved in Lean 4, the exhaustive enumeration loops over the five high-$z$ bands are verified computationally by two independent compiled implementations (C++20/GMP and Rust) rather than inside the Lean kernel.
- Cutoff $N = 31$ and the asymptotic excess $k(N) - (e - 1)N$ remain open.

## 5. Reproduction

Tested on Windows 11 (AMD Ryzen AI 9 HX 370, 12 cores / 24 threads, 31.1 GB RAM) with Python 3.14.3, `g++ 13.2.0` (`-fopenmp -lgmp`), `rustc 1.96.0`, and Lean 4.37.1. From the bundle root:

```sh
# 1. Exact witness & all 7 exact rational z-lower-bound certificates (< 1 s)
python files/verify_witnesses.py
python files/certify_z_exact.py

# 2. Primary C++20 / GMP exclusions (~5 min total on 16-24 threads)
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandBCD.cpp -lgmp -o solve_bandBCD
./solve_bandBCD D && ./solve_bandBCD C
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandB_Ahigh.cpp -lgmp -o solve_bandB_Ahigh
./solve_bandB_Ahigh B
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandAlow_crt.cpp -o solve_bandAlow_crt
./solve_bandAlow_crt 528 23 83
g++ -O3 -march=native -fopenmp -std=c++20 files/solve_bandAhigh_crt.cpp -o solve_bandAhigh_crt
./solve_bandAhigh_crt

# 3. Independent Rust second implementation (~5 min total, std only)
rustc -O -C target-cpu=native files/verify_independent.rs -o verify_independent
./verify_independent all 20

# 4. Standalone Lean 4.37.1 verification (~48 s, zero Mathlib)
lean files/Erdos295.lean
```

AI research, algorithm design, code, Lean formalization, and writing assistance were conducted with Antigravity (Gemini) under human supervision and verification; see [files/sciscape/agents.json](files/sciscape/agents.json).
