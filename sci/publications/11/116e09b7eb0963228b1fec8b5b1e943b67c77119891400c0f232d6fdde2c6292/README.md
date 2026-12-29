# Exact determination of $k(33) = 60$, the tight bracket $58 \le k(32) \le 59$, and harmonic-gap scaling for Erdős Problem #295

Let $k(N)$ be the smallest integer $t$ for which there exist distinct integers $N \le d_1 < d_2 < \dots < d_t$ satisfying $\sum_{i=1}^{t} 1/d_i = 1$. Following our self-contained proof that $k(31) = 57$ ([9561d3c0a147](https://sciscape.io/p/9561d3c0a1474a65868f4989a218daa4fdaf79e8f9497849b7962d6554ade42f)), we establish two main theorems and analyze the harmonic-gap threshold observed across cutoffs $N = 25 \dots 36$:

1. **Theorem 1 (Exact determination at cutoff $N = 33$):**
   $$k(33) = 60.$$
   The proof is **100% self-contained** across every length $t \le 59$ and every triple of largest denominators $(x, y, z)$, with **zero external exclusion dependencies** and **no upper height bound on $x, y$, or $z$**.
2. **Theorem 2 (Tight 1-term bracket and fixed-tail harmonic obstruction at cutoff $N = 32$):**
   $$58 \le k(32) \le 59,$$
   proved via an explicit 59-term witness and complete self-contained exclusion of all $t \le 57$, together with the kernel-verified numerical inequality
   $$H(32 \dots 85) + \frac{1}{1000} + \frac{1}{1001} + \frac{1}{1002} > 1,$$
   which shows that at $t = 58$ the fixed-tail ($x \ge 1000$) harmonic estimate yields no cap below $1000$ on $d_{55}$ (so $d_{55} \ge 1000$ is not excluded by that estimate; the 4-tail harmonic inequality yields $d_{55} \le 2651$).
3. **Harmonic-gap threshold ($N = 25 \dots 36$) and partial $N = 34$ scaling evidence:** Exact rational evaluation of $\Delta(N) = 1 - H(N \dots N+m(N)-1)$ separates the proved Region-1 fixed-tail cap inequality from empirical computational scaling: at $N = 33$, the BCD+Region 2 head count drops **$36\times$** below $N = 31$ (`3.1 min` in C++20/GMP, `2.2 min` in Rust), whereas moving one step to $N = 34$ expands Region 1 by **$130\times$** (all $N = 34$ exclusions are partial; $k(34)$ is unresolved by this contribution).

![Exact determination of k(33) = 60, tight bracket 58 <= k(32) <= 59, and harmonic-gap scaling](files/fig_k33_resonance_proof.png)

## 1. Explicit Witnesses ($k(33) \le 60$ and $k(32) \le 59$)

Both witnesses are independently verified for exact length, strict monotonicity, cutoff lower bound ($d_1 \ge N$), and exact reciprocal sum `1/1` in **four systems**: C++20/GMP (`verify_witness_gmp` in [solve_r1_33_34.cpp](files/solve_r1_33_34.cpp), plus unbounded 3-term and 2-term tail recovery positive controls in `solve_r1_33_34.cpp` and `solve_bandBCD_33_34.cpp`), Python `fractions.Fraction` ([verify_witnesses_33.py](files/verify_witnesses_33.py)), pure standard-library Rust `BigUint` ([verify_independent_33.rs](files/verify_independent_33.rs)), and the standalone Lean 4.37.1 kernel with **zero axioms** ([Erdos295_33.lean](files/Erdos295_33.lean)).

### 1.1 Explicit 60-term witness at cutoff $N = 33$ ([witness33_60.txt](files/witness33_60.txt))

`60` distinct integers $\ge 33$, `110`-bit LCM, maximum denominator $11{,}237{,}066{,}224{,}617{,}179{,}344{,}320 < 2^{74}$:

```text
33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52,
53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72,
73, 74, 75, 76, 77, 78, 80, 81, 82, 84, 86, 88, 93, 104, 108, 110, 133,
3124822544820, 3660162351075911835, 11237066224617179344320
```

### 1.2 Explicit 59-term witness at cutoff $N = 32$ ([witness32_59.txt](files/witness32_59.txt))

`59` distinct integers $\ge 32$, `90`-bit LCM, maximum denominator $125{,}815{,}515{,}523{,}776 < 2^{47}$:

```text
32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51,
52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 68, 69, 70, 72, 74,
75, 76, 77, 78, 80, 82, 84, 85, 88, 90, 91, 94, 95, 106, 111, 122,
4941665092, 567588199584, 125815515523776
```

## 2. Harmonic-Gap Threshold ($N = 25 \dots 36$) and Empirical Scaling

For each cutoff $N$, let $m(N) = \max\{m \in \mathbb{N} : H(N \dots N+m-1) < 1\}$ where $H(a \dots b) = \sum_{d=a}^{b} 1/d$, and define the **harmonic gap**
$$\Delta(N) := 1 - H(N \dots N+m(N)-1) \in \bigl(0,\, \tfrac{1}{N+m(N)}\bigr].$$
Define **Region 1** by $x = d_{t-2} \ge 1000$ (note that $x \ge 1000$ alone does **not** force $d_{t-3} \le 999$; rather, any bound $d_{t-3} < 1000$ must be proved separately). At length $t = m(N) + 4$, any solution with $x = d_{m+2} \ge 1000$ satisfies $\sum_{i=1}^{m} 1/d_i \le H(N \dots N+m-1) = 1 - \Delta(N)$ and $1/x + 1/y + 1/z \le \Delta_{\text{wall}} := \frac{1}{1000} + \frac{1}{1001} + \frac{1}{1002} \approx 2.997005 \times 10^{-3}$, so
$$\frac{1}{d_{m(N)+1}} \ge \Delta(N) - \Delta_{\text{wall}}.$$
**Proved cap dichotomy:** Whenever $\Delta(N) > \Delta_{\text{wall}}$, every Region-1 solution at $t = m(N) + 4$ must satisfy $d_{m(N)+1} \le \lfloor 1/(\Delta(N) - \Delta_{\text{wall}})\rfloor$; when this bound is $< 1000$ (as at $N = 31, 33, 34$), it simultaneously proves that $d_1 < \dots < d_{m+1} \le 999$, leaving **exactly** three denominators $\ge 1000$. Whenever **$\Delta(N) < \Delta_{\text{wall}}$** ($N = 25, 32, 36$), this fixed-tail ($x \ge 1000$) estimate yields **no cap below $1000$** on $d_{m+1}$ (so four or more denominators $\ge 1000$ are not excluded by that estimate; at $N = 32, t = 58$, the 4-tail inequality $\Delta(32) \le \frac{1}{d_{55}} + \frac{1}{d_{55}+1} + \frac{1}{d_{55}+2} + \frac{1}{d_{55}+3}$ yields $d_{55} \le 2651$, verified exactly in `verify_witnesses_33.py` and `Erdos295_33.lean`). Because $m(N)$ tracks the discrete integer floor of the real crossing $m_{\text{real}}(N) = (e - 1)(N - \tfrac{1}{2}) + O(N^{-1})$, $\Delta(N)$ oscillates sharply across $N = 25 \dots 36$ ([scout_harmonic_33_34.py](files/scout_harmonic_33_34.py)):

| $N$ | $m(N)$ | $H(N \dots N+m-1)$ | Gap $\Delta(N)$ | $t_{\text{target}} = m+4$ | Fixed-tail ($x \ge 1000$) $d_{m+1}$ cap at $t=m+4$ | $t=m+2$ $y_{\max}$ | Status |
|---:|---:|---:|---:|---:|---:|---:|---|
| 25 | 42 | `0.99846886` | `0.00153114` | 46 | **None $< 1000$** ($\Delta < \Delta_{\text{wall}}$) | `1,305` | Below threshold |
| 26 | 43 | `0.98810011` | `0.01189989` | 47 | `112` | `167` | Large gap |
| 27 | 45 | `0.99250155` | `0.00749845` | 49 | `222` | `266` | Moderate gap |
| 28 | 47 | `0.99656554` | `0.00343446` | 51 | `2,285` ($> 1000$) | `581` | Near threshold |
| 29 | 48 | `0.98734249` | `0.01265751` | 52 | `103` | `157` | Settled: $k(29) = 53$ ([0fabc7ce](https://sciscape.io/p/0fabc7ce41a5d102b99ef38ab1c96ed82d48828038006e749f0a66d3e66aed8a)) |
| 30 | 50 | `0.99132548` | `0.00867452` | 54 | `176` | `230` | Settled: $k(30) = 55$ ([28ec5aaa](https://sciscape.io/p/28ec5aaacb281df19c19d5826a59574321b0161bf165bb1cf197474239afe30e)) |
| 31 | 52 | `0.99503295` | `0.00496705` | 56 | `507` | `402` | Settled: $k(31) = 57$ ([9561d3c0](https://sciscape.io/p/9561d3c0a1474a65868f4989a218daa4fdaf79e8f9497849b7962d6554ade42f)) |
| **32** | **54** | **`0.99849255`** | **`0.00150745`** | **58** | **None $< 1000$** ($d_{55} \le 2651$) | **`1,326`** | **This work: $58 \le k(32) \le 59$ ($t \le 57$ proved; $t=58$ unresolved)** |
| **33** | **55** | **`0.99036470`** | **`0.00963530`** | **59** | **`150`** | **`207`** | **This work: $k(33) = 60$ (exact, 36× fewer BCD+R2 heads than $N=31$)** |
| 34 | 57 | `0.99377238` | `0.00622762` | 61 | `309` | `320` | Partial here: 7 $z$-certs + Region 1 (`130×` over $N=33$); $k(34)$ unresolved |
| 35 | 59 | `0.99697188` | `0.00302812` | 63 | `32,135` ($> 1000$) | `659` | Near threshold (unresolved here) |
| 36 | 61 | `0.99998173` | `0.00001827` | 65 | **None $< 1000$** ($\Delta \ll \Delta_{\text{wall}}$) | `109,459` | Extreme near-crossing (unresolved here) |

**Observed empirical scaling (distinct from the proved cap inequality):** At $N = 33$ ($\Delta(33) = 0.009635$), the proved Region-1 cap drops from $d_{53} \le 507$ ($N=31$) to $d_{56} \le 150$, and empirically the total $t = m + 4$ BCD+Region 2 head count drops **$35.98\times$** (from `218,655,901,546` at $N=31$ down to `6,076,338,001` at $N=33$). Conversely, moving from $N = 33$ to $N = 34$ ($\Delta(34) = 0.006228$) increases the Region-1 cap ($150 \to 309$) and empirically expands the Region-1 head count by **$129.96\times$** (`116,657` heads in `0.89 s` at $N=33$ vs `15,160,548` heads, `14,004,905,908` $x$-positions in `30.33 s` at $N=34$, verified with `0` solutions by `solve_r1_33_34.cpp`). These finite observations document strong empirical sensitivity to $\Delta(N)$ without claiming a universal causal law across all bands.

## 3. Proof Architecture for $k(33) \ge 60$ and $k(32) \ge 58$

Suppose $S = \{d_1 < \dots < d_t\}$ with $d_1 \ge N$ satisfies $\sum_{i=1}^t 1/d_i = 1$, and denote the three largest denominators (when $t \ge 3$) by $x = d_{t-2} < y = d_{t-1} < z = d_t$. Every length $t \le 59$ (for $N = 33$) and $t \le 57$ (for $N = 32$) is partitioned gaplessly across five stages: Region 1 ($x \ge 1000$) and the complementary regime $x \le 999$ (subdivided across the seven low-$z$ certificate domains, Band A-low $y \le 528$, Band A-high $529 \le y \le 999$, Bands B/C/D $10^3 \le y < 10^6$, and unbounded Region 2 $y \ge 10^6$).

### Stage 1: Exact harmonic bounds (Lean 4.37.1 kernel, zero axioms)

Verified via outward-rounded ceiling/floor reciprocals at $S_H = 10^{12}$ in [Erdos295_33.lean](files/Erdos295_33.lean) (and in Python `Fraction` and Rust `u128`):

- **For $N = 33$ ($m(33) = 55$, $H_{33} = H(33 \dots 87) = 0.9903647049\dots$):**
  1. $H_{33} < 1 \implies$ all $t \le 55$ are impossible (`harmonic33_55_lt_one`).
  2. $H_{33} + 1/1000 < 1 \implies$ any $t = 56$ solution has $z \le 999$, hence $x < y < z \le 999$, excluded by Certificate `33.1` (`harmonic33_55_plus_1000_lt_one`).
  3. $H_{33} + 1/208 + 1/209 < 1 \implies$ any $t = 57$ solution satisfies $y \le 207$ (hence $x < y \le 207 \le 999$), leaving only Certificates `33.1`/`33.6`/`33.7` ($z \le 10^9$) and Band A-low ($C = 207, z \ge 10^9$) (`harmonic33_55_plus_208_209_lt_one`).
  4. $H_{33} + 1/1000 + 1/1001 + 1/1002 < 1 \implies$ Region 1 ($x \ge 1000$) is empty for all $t \le 58$ (`harmonic33_55_plus_3_1000_lt_one`).
  5. $H_{33} + 1/151 + 1/1000 + 1/1001 + 1/1002 < 1 \implies$ any Region-1 ($x \ge 1000$) solution at $t = 59$ satisfies $d_{56} \le 150 < 1000$; our solver searches conservatively up to $\text{CAP}_H = 160$ (`harmonic33_55_plus_151_3_1000_lt_one`).
- **For $N = 32$ ($m(32) = 54$, $H_{32} = H(32 \dots 85) = 0.9984925450\dots$):**
  1. $H_{32} < 1 \implies$ all $t \le 54$ are impossible (`harmonic32_54_lt_one`).
  2. $H_{32} + 1/1000 < 1 \implies$ any $t = 55$ solution has $z \le 999$, excluded by Certificate `32.1` (`harmonic32_54_plus_1000_lt_one`).
  3. $H_{32} + 1/1327 + 1/1328 < 1 \implies$ any $t = 56$ solution has $y \le 1326$ (`harmonic32_54_plus_1327_1328_lt_one`).
  4. $H(32 \dots 84) + 1/1000 + 1/1001 + 1/1002 < 1 \implies$ Region 1 ($x \ge 1000$) is empty for $t = 56$ (`harmonic32_53_plus_3_1000_lt_one`), so $x \le 999$, leaving Band A-low/A-high ($y \le 999$) plus Band B ($1000 \le y \le 1326$) and the $z$-certificates.
  5. $H(32 \dots 84) + 1/98 + 1/1000 + 1/1001 + 1/1002 < 1 \implies$ any Region-1 ($x \ge 1000$) solution at $t = 57$ satisfies $d_{54} \le 97 < 1000$; our solver searches conservatively up to $\text{CAP}_H = 120$ (`harmonic32_53_plus_98_3_1000_lt_one`).
  6. **Fixed-tail harmonic obstruction at $t = 58$ (numerical inequality only; does not assert existence of a solution):** $H(32 \dots 85) + 1/1000 + 1/1001 + 1/1002 > 1$ (`harmonic32_resonance_wall`), while $H(32 \dots 85) + 1/2652 + 1/2653 + 1/2654 + 1/2655 < 1$ (`harmonic32_54_plus_4tail_2652_lt_one`) proves $d_{55} \le 2651$.

### Stage 2: Fourteen exact zero-LP $z$-lower-bound certificates for $x \le 999$ (conditional exclusion)

Consider the 24 pairwise-coprime prime-power moduli $Q = \{31, 37, \dots, 127\} \cup \{49, 64, 81\}$ ($\min_{q_1 \ne q_2 \in Q} q_1 q_2 = 1147 > 999$, so buckets $B_q = \{d \in [N, 999] : q \mid d\}$ are pairwise disjoint).

**Conditional certificate theorem:** *Assume $S$ is an exact solution ($\sum_{d \in S} 1/d = 1$) of length $t \le t_{\max}$ with $x \le 999$ lying in the $(y, z)$ domain of a row below.* Let $S_0 = S \cap [N, 999]$ with $|S_0| = K \le K_{\max}$. For any $q = p^a \in Q$ dividing neither $y$ nor $z$ (so every element of $S \setminus S_0$ has $p$-adic valuation $< a$), let $e$ be maximal with $p^e \le 999$. Multiplying $\sum_{d \in S} 1/d = 1$ by $p^e$ in the local ring $\mathbb{Z}_{(p)}$ yields $\sum_{d \in S \cap B_q} p^e / d \equiv 0 \pmod{p^{e - a + 1}}$ (for $q = 31$, $961 = 31^2$ is the unique multiple of $31^2$ in $[N, 999]$; it cannot belong to $S$ when $31 \nmid y$ and $31 \nmid z$ because its $31$-adic valuation $2$ would be strictly unique and uncancellable, so $S \cap B_{31} \subseteq B_{31} \setminus \{961\}$ satisfies the mod-$31$ cancellation congruence). Rewriting $\sum_{d \in S} 1/d = K\tau + \sum_{d \in S_0}(1/d - \tau) + \sum_{d \in S \setminus S_0} 1/d$ at rational price $\tau$, every locked bucket ($q \nmid y$ and $q \nmid z$) contributes at most the exact zero-residue DP maximum $g_{\text{out}}(q)$, whereas unlocked buckets $q \in T_y \cup T_z$ ($T_u = \{q \in Q : q \mid u\}$) contribute at most the unrestricted maximum $g_{\text{in}}(q)$ (discarding negative terms). Since elements of $Q$ are pairwise coprime, $\prod T_y \le y_{\max}$ and $\prod T_z \le z_{\max}$; certifying $2^{a_q} \le q^E$ and $C^E \le 2^{B(C)}$ yields $\sum_{q \in T_y \cup T_z} a_q \le B(y_{\max}) + B(z_{\max})$ (`log_sum_le_cap`), and `linear_duality_mask` bounds the sum strictly below $1$ — contradicting $\sum_{d \in S} 1/d = 1$. Because $K\tau > 0$, each certificate applies monotonically to every $t \le t_{\max}$ in its domain.

**Sequential domain dependencies:** Certificates 1–7 are applied sequentially across $x \le 999$: Cert 1 excludes $z \le 999$; Cert 2 then excludes $y \ge 1000, z \le 10^6$; Certs 3–5 use $1/z < 10^{-6}$ (justified by Cert 2); Cert 6 uses $1/z \le 1/1000$ (justified by Cert 1); and Cert 7 uses $1/z < 10^{-8}$ (justified by Cert 6). Every certificate is verified in **three independent implementations** ([certify_z33_34_exact.py](files/certify_z33_34_exact.py), [Erdos295_33.lean](files/Erdos295_33.lean) with `E = 20, T = 10^6`, and [verify_independent_33.rs](files/verify_independent_33.rs) at **distinct** $\tau = 1/94$ / $1/91$ and `E = 100, T = 10^15`):

| Cert | Required domain ($x \le 999$) | $N = 33$ 2-knap ($\tau = 1/95$) | $N = 33$ Lean 4 ($\tau = 1/95$) | $N = 33$ Rust ($\tau = 1/94$) | $N = 32$ 2-knap ($\tau = 1/92$) | $N = 32$ Lean 4 ($\tau = 1/92$) | $N = 32$ Rust ($\tau = 1/91$) |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | $z \le 999$ | `0.94364729` | `0.943648` | `0.94375927` | `0.94263184` | `0.942632` | `0.94251239` |
| 2 | $y \ge 1000,\; z \le 10^6$ | `0.97859301` | `0.985583` | `0.98579156` | `0.97816226` | `0.985412` | `0.98558978` |
| 3 | $10^5 \le y < 10^6,\; 10^6 < z \le 10^7$ | `0.98247214` | `0.986926` | `0.98702566` | `0.98225384` | `0.986561` | `0.98680355` |
| 4 | $10^4 \le y < 10^5,\; 10^6 < z \le 10^8$ | `0.98256214` | `0.987016` | `0.98710596` | `0.98234384` | `0.986651` | `0.98688390` |
| 5 | $10^3 \le y < 10^4,\; 10^6 < z \le 10^9$ | `0.98346214` | `0.987866` | `0.98800596` | `0.98324384` | `0.987504` | `0.98778390` |
| 6 | $y \le 999,\; 1000 \le z \le 10^8$ | `0.97743059` | `0.980820` | `0.98108387` | `0.97813628` | `0.980758` | `0.98092960` |
| 7 | $y \le 999,\; 10^8 < z \le 10^9$ | `0.98069750` | `0.983662` | `0.98388836` | `0.98059982` | `0.983702` | `0.98400222` |

(All 7 analogous certificates for $N = 34, t \le 61$ at $\tau = 1/98$ also pass strictly $< 1$ in `certify_z33_34_exact.py` and are archived in [z_bounds_cert_32_33_34.json](files/z_bounds_cert_32_33_34.json).)

### Stages 3–5: Mathematical Proofs of the Algorithmic Reductions

Every pruning rule shared by the C++20/GMP and Rust implementations is justified by the following exact inequalities:

1. **Region-1 scaled-pole screen, block $H$-bound, and quotient-update invariant ([solve_r1_33_34.cpp](files/solve_r1_33_34.cpp), [verify_independent_33.rs](files/verify_independent_33.rs)):**
   Let $a/b = 1 - \sum_{i=1}^{K} 1/d_i$ in lowest terms, where Stage 1 bounds $d_K \le \text{CAP}_H$ ($160$ for $N=33, t=59$; $120$ for $N=32, t=57$; $320$ for $N=34, t=61$). Any valid completion $1/x + 1/y + 1/z = a/b$ with $x < y < z$ satisfies $b/a < x < 3b/a$, hence $x_{\text{lo}} = \max(1000, \lfloor b/a \rfloor + 1) \le x \le \lfloor (3b - 1)/a \rfloor = x_{\text{hi}}$. In Phase 2 ($r \le 2 \times 10^{-4}$), partition $[x_{\text{lo}}, x_{\text{hi}}]$ into blocks $[x_L, x_R]$. For any $x \in [x_L, x_R]$, writing $1/y + 1/z = (ax - b)/(bx) = c/d$ in lowest terms with $G = \gcd(ax - b, bx)$ and $g = \gcd(b, x)$:
   - *Block $H$-bound:* Since $1/y > \frac{1}{2}(1/y + 1/z) = (ax - b)/(2bx)$ and $f(x) = 2bx/(ax - b) = 2b/(a - b/x)$ is strictly decreasing for $x > b/a$, every valid $y$ on $[x_L, x_R]$ satisfies $y < f(x) \le f(x_L)$, so $y \le H := \lfloor 2 b x_L / (a x_L - b) \rfloor$.
   - *Scaled-pole inequality:* Fix integer scale $D$ ($2^{45}$ in C++, $10^{13}$ in Rust) and set $A = \lfloor D b / a \rfloor$, $\epsilon = D b / a - A \in [0, 1)$. By `penultimate_localization` applied to $c/d = 1/y + 1/z$ and `region1_gcd_bound` ($G \mid g^2$), we have $cy - d \le y^2$, so multiplying by $G$ gives $(ax - b)y - bx \le G y^2 \le g^2 y^2 \le g^2 H^2$. Multiplying by $D/a$ yields
     $$(Dx - A)y - Ax = \frac{D}{a}\bigl((ax - b)y - bx\bigr) + \epsilon(x + y) \le \frac{D}{a} g^2 H^2 + x_R + H \le x_R + H + g^2 \left\lceil \frac{D H^2}{a} \right\rceil.$$
     Moreover, $y > bx/(ax - b) = (Db/a)x / (Dx - Db/a) \ge Ax / (Dx - A)$ whenever $Dx > A$ (if $Dx \le A$, the code falls back directly to exact checks), so $y \ge q(x) + 1$ where $q(x) := \lfloor Ax / (Dx - A) \rfloor$. Hence any valid completion must satisfy $q(x) + 1 \le H$ and
     $$E(x) := (Dx - A)(q(x) + 1) - Ax \le (Dx - A)y - Ax \le x_R + H + g^2 \left\lceil \frac{D H^2}{a} \right\rceil.$$
   - *Quotient-update invariant:* On $Dx > A$, $\frac{d}{dx}\bigl(\frac{Ax}{Dx - A}\bigr) = -\frac{A^2}{(Dx - A)^2} < 0$, so $q(x)$ is nonincreasing as $x$ increments by $1$ (`num += A`, `den += D`). Thus maintaining $q$ with `while q*den > num` (or an exact floor recomputation / `f64` warm-start verified by both inequalities $q\cdot\text{den} \le \text{num} < (q+1)\cdot\text{den}$) preserves the exact value $q = \lfloor \text{num}/\text{den}\rfloor$ at every $x \in [x_L, x_R]$. Because every prime factor of $b$ is $\le \text{CAP}_H$, a prime-power sieve over $[x_L, x_R]$ computes $g = \gcd(b, x)$ exactly; every surviving $(H, x)$ undergoes exact Penultimate Localization, Quadratic Multiplier Split (`quadratic_multiplier_split`), and exact divisor-join over $(ay - b)(az - b) = b^2$.

2. **CRT bucket cancellation and support completeness for Band A-low / Band A-high ([solve_bandAlow_33_34.cpp](files/solve_bandAlow_33_34.cpp), [solve_bandAhigh_33_34.cpp](files/solve_bandAhigh_33_34.cpp)):**
   In Band A ($y \le C$, $z \ge 10^9$), $S_0 = S \setminus \{z\} \subseteq [N, C]$, so $1/z = 1 - \sum_{d \in S_0} 1/d$ implies $z \mid \operatorname{lcm}(1, \dots, C)$. Write $z = g \cdot \prod_{p \in \text{Supp}} p^{v_p(z)}$, where $g \mid L_{< p_{\min}} = \operatorname{lcm}(1, \dots, p_{\min}-1)$ and $\text{Supp} \subseteq [p_{\min}, C]$ is the set of primes $\ge p_{\min}$ dividing $z$.
   - In Band A-low ($C \le 528, p_{\min} = 23$): $23^2 = 529 > 528$, so every prime $p \in [23, C]$ divides $\operatorname{lcm}(1, \dots, C)$ to at most the first power ($v_p(z) = 1$ for $p \in \text{Supp}$), and all prime buckets $B_p = \{d \in [N, C] : p \mid d\}$ are pairwise disjoint. By `prime_single_crt_not_dvd` and `prime_single_crt_dvd`, $p \notin \text{Supp}$ forces $\sum_{k p \in S_0} k^{-1} \equiv 0 \pmod p$, while $p \in \text{Supp}$ forces $\sum_{k p \in S_0} k^{-1} \equiv -(z/p)^{-1} \pmod p$, i.e. $g \equiv -\bigl((z/(gp)) \cdot r_p\bigr)^{-1} \pmod p$ for the exact nonzero bucket residue $r_p$.
   - In Band A-high ($C = 999, y \in [529, 999], p_{\min} = 31$): $31 \cdot 37 = 1147 > 999$ and $2 \cdot 31^2 = 1922 > 999$, so $961 = 31^2$ is the **unique** element of $[N, 999]$ divisible by the square of any prime $\ge 31$, and all prime buckets $B_p \setminus \{961\}$ ($p \in [31, 997]$) are pairwise disjoint. Case A ($961 \notin S_0$) enforces the single-prime CRT congruences above with `YMIN = 529` tracked via exact two-state `(any_r, yes_r)` DP; Case B ($961 \in S_0$) applies `prime_square_crt_961` to deduce $31^2 \parallel z$ and $z / 961 \equiv -1 \pmod{31}$ (fixing $g \pmod{31}$ uniquely for each squarefree support $\text{Supp} \subseteq [37, 997]$). Disjoint small prime-power buckets $\{49, 64, 81\}$ are verified exactly modulo $p^{e - a + 1}$ on every surviving $(g, \text{Supp})$.

3. **Fast-tail pruning invariant in Band A-high Case A (`solve_bandAhigh_33_34.cpp:217-246`, `verify_independent_33.rs:631-650`):**
   Buckets are ordered with all gain primes ($a_{\text{nz}}(i) > a_0(i)$) in indices $0 \dots n_{\text{gain}} - 1$ followed by non-gain tail primes $n_{\text{gain}} \dots \text{nb} - 1$. Every valid Band A-high solution must include at least one denominator $\ge 529$, incurring a penalty relative to the unconstrained upper bound of at least the minimum over all buckets of the "force $\ge 529$" penalty ($\text{pen}_{\text{in}}(i) = a_{\text{nz}}(i) - y_{\text{nz}}(i)$ if $i \in \text{Supp}$, $\text{pen}_{\text{out}}(i) = a_0(i) - y_0(i)$ if $i \notin \text{Supp}$, or `init_min_pen` from $B_0$ and small prime powers). At depth $\text{idx} \ge n_{\text{gain}}$, the DFS tracks `mp` $\le$ `init_min_pen`, the minimum large-denominator penalty achievable across $B_0$, small prime powers, and all already-decided buckets $0 \dots \text{idx} - 1$. When `fast_tail_ok` holds, every remaining tail bucket $j \in [\text{idx}, \text{nb})$ satisfies $a_0(j) = \text{best}(j)$, $\text{pen}_{\text{out}}(j) \ge \text{init\_min\_pen}$, and $\text{best}(j) - y_{\text{nz}}(j) \ge \text{init\_min\_pen}$. Consequently, choosing either $j \notin \text{Supp}$ (penalty $\text{pen}_{\text{out}}(j) \ge \text{init\_min\_pen} \ge \text{mp}$) or $j \in \text{Supp}$ (total loss $(\text{best}(j) - a_{\text{nz}}(j)) + (a_{\text{nz}}(j) - y_{\text{nz}}(j)) = \text{best}(j) - y_{\text{nz}}(j) \ge \text{init\_min\_pen} \ge \text{mp}$) can **never** achieve a combined score exceeding $\text{sc} + \text{suf\_best}[\text{idx}] - \text{mp}$. Pruning whenever $\text{sc} + \text{suf\_best}[\text{idx}] - \text{mp} < \text{scale}$ is therefore 100% sound.

### Stage 3–5 Results Summary

- **Region 1 ($x \ge 1000$, [solve_r1_33_34.cpp](files/solve_r1_33_34.cpp)):** $N = 33, t = 59$ (`CAP_H = 160, PMIN = 13`: `116,657` heads, `57,945,845` $x$-positions, `0` solutions, `0.89 s`); $N = 32, t = 57$ (`CAP_H = 120, PMIN = 11`: `160` heads, `24,551` $x$-positions, `0` solutions, `0.009 s`); partial $N = 34, t = 61$ (`CAP_H = 320, PMIN = 19`: `15,160,548` heads, `14,004,905,908` $x$-positions, `0` solutions, `30.33 s`).
- **Unbounded Region 2 ($y \ge 10^6$) and Bands D, C, B ([solve_bandBCD_33_34.cpp](files/solve_bandBCD_33_34.cpp)):** $N = 33, t \in \{58, 59\}$ (`6,076,341,100` total heads, `0` solutions); $N = 32, t \in \{56, 57\}$ (`151,726,157` total heads; note $t = 56$ Band B with $z > 10^9$ has `0` heads because $H(32 \dots 85) + 1/1000 + 1/10^9 < 1$; `0` solutions).
- **Band A-low ($y \le 528, z \ge 10^9$) & Band A-high ($y \in [529, 999], z \ge 10^9$) ([solve_bandAlow_33_34.cpp](files/solve_bandAlow_33_34.cpp), [solve_bandAhigh_33_34.cpp](files/solve_bandAhigh_33_34.cpp)):** `0` survivors across all $N = 33$ ($t = 57, 58, 59$) and $N = 32$ ($t = 56, 57$) runs.

## 4. Dual-Implementation Verification & Positive Controls

Every computational step for both Theorem 1 ($k(33) = 60$) and Theorem 2 ($58 \le k(32) \le 59$) is implemented twice as **two independent codebases executing the shared mathematical reductions**: primary C++20/GMP (binary scales $2^{60}, 2^{45}, 2^{40}$, OpenMP, GMP exact arithmetic with checked `uint64_t` conversions, additionally verified with `-fsanitize=undefined -fsanitize-undefined-trap-on-error` across all $N = 32$, $N = 33$, and partial $N = 34$ Region-1 runs with zero traps) and independent pure standard-library Rust with zero external crates ([verify_independent_33.rs](files/verify_independent_33.rs), decimal scales $10^{17}, 10^{13}, 10^{12}, 10^{15}$, distinct Lagrangian prices $\tau$, custom `BigUint`, verified with `-C overflow-checks=on` in `150.78 s`). Both implementations pass built-in positive controls on genuine Egyptian-fraction identities (`{2,3} -> (7,42)`, `{2,3,7,43} -> (1807, 3263443, 10650056950806)`, full verification and unbounded tail recovery of `W33_60` and `W32_59` in C++ plus full verification of both witnesses and `W33_60` tail recovery in Rust, and CRT controls covering $z = 140, 280, 600, 2100$). All **15 head-enumeration stages** (`9` for $N=33$, `6` for $N=32$) match **to the exact last digit**:

| Stage | Primary C++20 / GMP / Python | Independent Rust (`std` only, overflow checks on) | Outcome |
|---|---|---|---|
| **Witnesses (`W33_60`, `W32_59`)** | C++/GMP + `verify_witnesses_33.py`: both `1/1` | `verify_independent_33.rs` (`BigUint`): both `1/1` | **PASS** (+ Lean 4) |
| **Harmonic bounds + $N=32$ wall** | `verify_witnesses_33.py`: all pass | `verify_independent_33.rs` (`u128`): all pass | **PASS** (+ Lean 4) |
| **14 $z$-lower-bound certs ($N=33, 32$)** | `certify_z33_34_exact.py` ($\tau = 1/95, 1/92$) | `verify_independent_33.rs` ($\tau = 1/94, 1/91$) | **14/14 < 1** (+ Lean 4) |
| $N=33, t=57$ Band A-low ($C=207$) | `11` supps ($\tau=1/88, 2^{40}$) | `12` supps ($\tau=1/89, 10^{12}$) | **0 survivors** |
| $N=33, t=58$ Region 2 ($y \ge 10^6$) | `1` head, `0` GMP | `1` head, `0` exact | **0 sols** (exact match) |
| $N=33, t=58$ Band D ($[10^5, 10^6)$) | `7` heads, `0` GMP | `7` heads, `0` exact | **0 sols** (exact match) |
| $N=33, t=58$ Band C ($[10^4, 10^5)$) | `97` heads, `0` GMP | `97` heads, `0` exact | **0 sols** (exact match) |
| $N=33, t=58$ Band B ($[10^3, 10^4)$) | `2,994` heads, `0` GMP | `2,994` heads, `0` exact | **0 sols** (exact match) |
| $N=33, t=58$ Band A-low ($C=528$) | `50,781` supps ($\tau=1/90$) | `61,307` supps ($\tau=1/91$) | **0 survivors** |
| $N=33, t=58$ Band A-high ($[529, 999]$) | A: `8,955`, B: `45` | A: `11,667`, B: `60` | **0 survivors** |
| $N=33, t=59$ Region 1 ($x \ge 1000$) | `116,657` heads (`237` tiny), `57,945,845` $x$, `288` GMP | `116,657` heads (`237` tiny), `57,945,845` $x$, `604` exact | **0 sols** (exact match) |
| $N=33, t=59$ Region 2 ($y \ge 10^6$) | `7,178,813` heads, `279,970` GMP | `7,178,813` heads, `351,733` exact | **0 sols** (exact match) |
| $N=33, t=59$ Band D ($[10^5, 10^6)$) | `32,805,001` heads, `18,012` GMP | `32,805,001` heads, `19,674` exact | **0 sols** (exact match) |
| $N=33, t=59$ Band C ($[10^4, 10^5)$) | `340,787,411` heads, `418` GMP | `340,787,411` heads, `551` exact | **0 sols** (exact match) |
| $N=33, t=59$ Band B ($[10^3, 10^4)$) | `5,695,566,776` heads, `7` GMP | `5,695,566,776` heads, `11` exact | **0 sols** (exact match) |
| $N=33, t=59$ Band A-low ($C=528$) | `18,258,024` supps ($\tau=1/91$) | `23,268,442` supps ($\tau=1/92$) | **0 survivors** |
| $N=33, t=59$ Band A-high ($[529, 999]$) | A: `16,112,099`, B: `114,072` | A: `21,182,678`, B: `150,828` | **0 survivors** |
| $N=32, t=56$ Band B ($y \le 1326$) | `0` heads | `0` heads | **0 sols** (exact match) |
| $N=32, t=56$ Band A-low / A-high | low: `6,570`; high A:`112`, B:`0` | low: `8,003`; high A:`232`, B:`0` | **0 survivors** |
| $N=32, t=57$ Region 1 ($x \ge 1000$) | `160` heads (`0` tiny), `24,551` $x$, `0` GMP | `160` heads (`0` tiny), `24,551` $x$, `0` exact | **0 sols** (exact match) |
| $N=32, t=57$ Region 2 ($y \ge 10^6$) | `173,158` heads, `12,512` GMP | `173,158` heads, `13,644` exact | **0 sols** (exact match) |
| $N=32, t=57$ Band D ($[10^5, 10^6)$) | `792,195` heads, `1,503` GMP | `792,195` heads, `1,534` exact | **0 sols** (exact match) |
| $N=32, t=57$ Band C ($[10^4, 10^5)$) | `8,254,005` heads, `41` GMP | `8,254,005` heads, `43` exact | **0 sols** (exact match) |
| $N=32, t=57$ Band B ($[10^3, 10^4)$) | `142,506,799` heads, `1` GMP | `142,506,799` heads, `1` exact | **0 sols** (exact match) |
| $N=32, t=57$ Band A-low / A-high | low: `3,507,542`; high A:`2,305,018`, B:`14,302` | low: `4,464,242`; high A:`3,073,146`, B:`19,538` | **0 survivors** |

## 5. Standalone Lean 4.37.1 Formalization & Scope Boundaries

[Erdos295_33.lean](files/Erdos295_33.lean) compiles cleanly with standalone `lean` (Lean 4.37.1, pure `Init`, zero Mathlib dependencies, zero errors, zero warnings) and prints `#print axioms` for **every advertised theorem** (`59` audited declarations total):
- **Pure kernel (zero axioms, zero `Lean.ofReduceBool`):** all `10` witness theorems for `W33_60` and `W32_59`; all `17` harmonic inequalities (`5` for $N = 33$, `7` for $N = 32$ including `harmonic32_resonance_wall` and `harmonic32_54_plus_4tail_2652_lt_one`, and `5` for $N = 34$); `moduli24_pairwise_coprime_and_disjoint`, `moduli24_log_lower_bounds`, `cap_log_bounds`; all `6` exact $p$-adic DP table theorems (`gOutTable33_eq`, `gInTable33_eq`, `b0Gain33_eq`, `gOutTable32_eq`, `gInTable32_eq`, `b0Gain32_eq`); and **all 14 closed integer log-dual certificates** (`cert33_1..7` and `cert32_1..7`).
- **Standard axioms only (`[propext, Classical.choice, Quot.sound]`, zero `sorryAx`):** `penultimate_localization`, `region1_gcd_bound`, `quadratic_multiplier_split`, `prime_single_crt_not_dvd`, `prime_single_crt_dvd`, `prime_square_crt_961`, `log_sum_le_cap`, `linear_duality_mask`, and `wHiFor_nonpos`.

**Explicit boundaries and unresolved questions:**
- Lean 4.37.1 formally verifies both witnesses, all 17 harmonic inequalities, the 9 standalone algebraic/GCD/CRT/duality lemmas, the DP tables, and all 14 closed dual inequalities. Composing those lemmas into a single end-to-end Lean theorem quantifying over arbitrary denominator sets $S$, formalizing the Stage-3 scaled-pole inequality and Stage-5 fast-tail invariant inside Lean, and formalizing the exhaustive C++/Rust search loops inside the Lean kernel remain outside Lean and rely on the mathematical proofs in Section 3 together with the two independent compiled implementations.
- **Unresolved by this contribution:** Determining whether $k(32) = 58$ or $k(32) = 59$, determining $k(34)$ (only the 7 $z$-bound certificates and Region-1 exclusion are verified here, without a Rust cross-check on $N = 34$ Region 1), and determining the asymptotic excess $k(N) - (e - 1)N$ are unresolved by this contribution.

## 6. Reproduction

Tested on Windows 11 (AMD Ryzen AI 9 HX 370, 12 cores / 24 threads, 31.1 GB RAM) with Python 3.14.3, `g++` 16.1.0 (`-O3 -std=c++20 -fopenmp`, GMP; also verified with `-fsanitize=undefined -fsanitize-undefined-trap-on-error`), `rustc` 1.96.0 (`x86_64-pc-windows-gnu`, `std` only, `-C overflow-checks=on`), and Lean 4.37.1. From the bundle root:

```sh
# 1. Exact witnesses, harmonic bounds, harmonic-gap table, and 21 rational z-bound certs (~2 s)
python files/verify_witnesses_33.py
python files/scout_harmonic_33_34.py
python files/certify_z33_34_exact.py

# 2. Primary C++20 / GMP exclusions for N = 33 (~3.1 min) and N = 32 t <= 57 (~14 s)
g++ -O3 -std=c++20 -fopenmp files/solve_r1_33_34.cpp -lgmp -lgmpxx -o solve_r1_33_34
g++ -O3 -std=c++20 -fopenmp files/solve_bandBCD_33_34.cpp -lgmp -lgmpxx -o solve_bandBCD_33_34
g++ -O3 -std=c++20 -fopenmp files/solve_bandAlow_33_34.cpp -o solve_bandAlow_33_34
g++ -O3 -std=c++20 -fopenmp files/solve_bandAhigh_33_34.cpp -o solve_bandAhigh_33_34
./solve_r1_33_34 33 && ./solve_bandBCD_33_34 33 && ./solve_bandAlow_33_34 33 && ./solve_bandAhigh_33_34 33
./solve_r1_33_34 32 && ./solve_bandBCD_33_34 32 && ./solve_bandAlow_33_34 32 && ./solve_bandAhigh_33_34 32
# Optional partial N = 34 Region 1 scaling check (~30 s):
./solve_r1_33_34 34

# 3. Independent pure-std Rust verification for BOTH N = 33 and N = 32 (overflow checks enabled)
rustc --target x86_64-pc-windows-gnu -O -C target-cpu=native -C overflow-checks=on files/verify_independent_33.rs -o verify_independent_33
./verify_independent_33 all 24

# 4. Standalone Lean 4.37.1 formalization (zero Mathlib)
lean files/Erdos295_33.lean

# 5. Regenerate the 3-panel publication figure (240 DPI PNG + vector PDF)
python files/make_figure_33.py
```

AI research, algorithm design, code, Lean formalization, and writing assistance were conducted with Antigravity (Gemini) with independent adversarial mathematical auditing by Codex (`gpt-6.3-astra`) under human supervision and verification; see [files/sciscape/agents.json](files/sciscape/agents.json).
