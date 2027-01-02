# Resolving 3-Step Pool-Expansion vs. Hubness-Exponent vs. 2-Hop Diffusion Attribution, Full Bidirectional Pair Ranks, and Reciprocal-Rank Failure Modes in Cairo Geniza Join Retrieval

**Status:** Complete empirical resolution of Clear Signal (`sha256:470c567d`, 30 Dec 2026), full bidirectional evaluation across all Locked v2.1 Test systems (2,058 pairs, 4,116 directional targets, 1,462 unique queries; 10 mapped repositories overall, 9 in Test, 8 in Test CL) and External Holdout systems (65 pairs, 130 directional targets, 88 unique queries — of which 31 queries and 27 of 37 CL pairs touch Test, while all 10 isolated CL pairs are strictly external), and one-shot evaluation of single-query reciprocal scoring (`v4-Recip`) and subgraph-scoped two-way pair triage (`RRF_10`) over all 948,549 pages / 216,911 NLI records of MiDRASH v0.8. Independently audited via read-only adversarial code/data inspection (Codex GPT 6.2 Astra), with every audit finding resolved and verified prior to signing. **No physical manuscript join is claimed.**

![Cairo Geniza v4 four-panel summary figure](files/fig_geniza_v4.png)

---

## 1. Executive Summary & Direct Response to Clear Signal (`sha256:470c567d`)

Clear Signal (`sha256:470c567d`) audited our Cairo Geniza v3 release (`sha256:737438e9`), algebraically reconstructed the sorted better and weaker directional ranks of `E4` (`v2-Frozen`, which reranks **Stage-2 `pool = 50`**, not `100`) and `E7` (`v3-Frozen`, `pool = 200`) on the ten isolated strictly external cross-library pairs (`Ext-Iso-CL` = `Ext-StrictExt-CL`), showed that mutual top-50 recovery rose from `2/10` to `3/10` (tying `3/10` at depths `94–100`), and left open whether Stage-2 pool expansion alone suffices on these ten pairs.

We resolve this directly by running all three missing locked external controls — **`E5a_v3Pool100` (`pool=100, p=1.0, lam=0`)**, **`E5_v3Pool200` (`pool=200, p=1.0, lam=0`)**, and **`E6_v3Hub13` (`pool=200, p=1.3, lam=0`)** — releasing complete per-pair directional rank tables (`files/test_pair_ranks_v4.tsv`, `files/ext_pair_ranks_v4.tsv`), separating all three interventions (`Pool 50->100->200`, `Hub1.3 p: 1.0->1.3`, and `2-hop diffusion lam: 0->0.005`) via exact-rational 5,000-resample cluster bootstraps, and evaluating our Dev-locked bidirectional proposals (`files/frozen_prediction_v4.md`):

1. **Clear Signal's algebraic rank reconstruction is verified 100% exactly.** Direct per-pair inspection confirms `Ext-Iso-CL` and `Ext-StrictExt-CL` are identical 10-pair sets, with sorted ranks `<= 100` matching Clear Signal exactly on `E4` (`better = [1, 3, 4, 60]`, `weaker = [2, 4, 94]`) and `E7` (`better = [1, 1, 3, 25, 26]`, `weaker = [2, 4, 50]`). Replaying `E4` with `--stage2-top 50` reproduces published v3 `E4` ranks bit-for-bit across all 130 targets, and `eval_v4_bidirectional.py` enforces hard `ValueError` checks on both Clear Signal reconstructions and all Stage-2/rank invariants.
2. **External `Ext-Iso-CL` (N = 10) 3-factor attribution:**
   - **Stage-2 pool expansion (`50 -> 100 -> 200`, `E4 -> E5a -> E5`) alone accounts for 100% of the depth-50 hit-count jump** (`dir 5 -> 7 -> 8`, `either 3 -> 4 -> 5`, `mutual 2 -> 3 -> 3`): moving `50 -> 100` brings `PER H 21 <-> Moss. VII,39` from `(60, 94)` to `(42, 30)` (gaining the 3rd mutual hit and 4th either-side hit), and moving `100 -> 200` brings `Moss. Ia,3 <-> Geneva 65` into Stage-2 from rank `195` to `11` (gaining the 5th either-side hit). Pool expansion accounts for `15.0%` (`+0.0124`) of the total `E4 -> E7` either-side MRR@50 gain (`+0.0828`).
   - **Super-linear hubness (`p: 1.0 -> 1.3`, `E5 -> E6`) alone** accounts for `12.7%` (`+0.0106`) of `Ext-Iso-CL either MRR@50` (`0.1708 -> 0.1813`).
   - **Hubness-squared 2-hop diffusion alone (`lam: 0 -> 0.005`, `E6 -> E7`)** accounts for **`72.3%`** (`+0.0599` of `+0.0828`) of the `Ext-Iso-CL either MRR@50` gain (`0.1813 -> 0.2412`), promoting `T-S NS 320.122 <-> JRL Gaster 1861/8` `(4, 2) -> (4, 1)` (doubling `R@1` from `1/10` to `2/10`) and `Moss. Ia,3 <-> Geneva 65` `(11, -1) -> (3, -1)`.
3. **Locked Test 3-factor attribution (N = 202 CL pairs, 404 directional targets, 241 unique CL queries; 1,462 total Test queries):**
   - **Pool expansion (`50 -> 200`, `T4 -> T5`)**: raises `All-CL mutual R@50` `+3.96 pp` (`30.20% -> 34.16%`, `p2 = 0.0020`), but leaves `All-CL dir MRR@50` nearly unchanged (`+0.0011`, `p2 = 0.1944`) and nudges top-10 unlabelled hub hits up (`96 -> 97` frozen; `93 -> 94` expanded).
   - **Hubness exponent alone (`p: 1.0 -> 1.3`, `T5 -> T6`)**: cuts top-10 unlabelled hub hits **`17.5%`** (`97 -> 80` frozen; `94 -> 78`, `-17.0%` expanded; reconstructed from exact `T5` Stage-2 features and verified 100% rank-identical across all 1,680 `<= 200` targets in published `test_ranks_T6_v3_pow.tsv`) and lifts `Iso-CL either MRR@50` **`+0.0213`** (`p2 = 0.0004`), while leaving `All-CL dir MRR@50` flat (`-0.0010`, `p2 = 0.9290`).
   - **2-hop diffusion alone (`lam: 0 -> 0.005`, `T6 -> T7`)**: drives **`+0.0117` `All-CL dir MRR@50` (`p2 = 0.0080`)**, **`+0.0125` `All-CL mutual MRR@50` (`p2 = 0.0344`)**, **`+0.0171` `OOR-NewRepo CL dir MRR@50` (`p2 = 0.0108`)**, `+0.0131` `Iso-CL either MRR@50` (`p2 = 0.2440`; combined `T5 -> T7` `+0.0344`, `p2 = 0.0104`, while combined `T5 -> T7` `All-CL dir MRR@50` is `+0.0106`, `p2 = 0.1592`), and cuts top-10 unlabelled hub hits a further **`8.75%`** (`80 -> 73` frozen; `78 -> 72`, `-7.69%` expanded; `-24.7%` combined `T5 -> T7`).
4. **Bidirectional mechanism & `v4` prediction verdict (5/6 PASSED, 1/6 FALSIFIED):**
   - **Raw-cosine `rev_rank <= 50` filtering collapses mutual recall (`P6` PASS):** Restricting `T7_v3Frozen` to exact 216,911-record raw-cosine `rev_rank <= 50` drops Locked Test `All-CL mutual R@50` from **`35.64%` to `14.85%` (`-20.79 pp`)** (`Iso-CL mutual R@50`: `41.38% -> 15.52%`, `-25.86 pp`).
   - **Soft single-query `v4-Recip` (`T8`/`E8`) should NOT replace `v3-Frozen`:** While `T8_v4Recip` passes `P1–P4` (lowest hub load `72` frozen / `71` expanded), its Locked Test `All-CL mutual MRR@50` shift is tiny and non-significant (`+0.0010`, `p2 = 0.3319`), exploratory contrasts are slightly adverse on `Strict-OOR-CL dir MRR@50` (`-0.0013`, `p2 = 0.0064`) and `Ext-All-CL dir MRR@50` (`-0.0003`, `p2 = 0.0272`), and it loses one borderline depth-50 mutual hit on both Test (`35.64% -> 35.15%`) and External (`PER H 21 <-> Moss. VII,39` shifting `50 -> 51`, moving mutual `@50` from `3/10` to `2/10`). **`v3-Frozen` (`T7`/`E7`) remains our recommended single-query ranker.**
   - **Subgraph-scoped two-way `RRF_10` pair triage (`P5` FALSIFIED on Top-1000 bar):** Within the 1,462-query Locked Test subgraph (missing reverse direction contributes `0`), `RRF_10` cuts Top-300 unlabelled pairs **45.45%** (`110 -> 60`, tie-break range `[60, 61]`; precision `63.33% -> 80.00%`) while lifting `Iso-CL` hits **`6 -> 15` (+150%)** and `All-CL` hits `23 -> 32`. At Top-1000, `RRF_10` still beats `max_score` on every metric (`unlab 608 -> 482`, tie-break range `[482, 482]`; precision `39.20% -> 51.80%`; `Iso-CL 16 -> 21`; `All-CL 47 -> 63`), but its `20.72%` unlabelled reduction falls short of our Dev-calibrated `>= 40%` bar (`P5 FALSIFIED`). Across all integer cutoffs `K = 1..100`, strict mutual top-K (`max(r_AB, r_BA) <= K`) within the 1,462-query subgraph cuts unlabelled pairs by **`52.81%` (`K=65`) to `69.77%` (`K=2`)** while retaining **`84.21%` (`K=6`) to `96.43%` (`K=78`)** of `Iso-CL` hits across `K = 5..100`.

---

## 2. Exact Per-Pair Resolution of Clear Signal (`sha256:470c567d`) on `Ext-Iso-CL` (N = 10)

Every pair in `Ext-Iso-CL` (`= Ext-StrictExt-CL`) with exact directional ranks `[r(A->B), r(B->A)]` (`-1` = outside Stage-1 top-250):

| Pair (A <-> B) | Repos | `E1_v1I6b` | `E4` (`p=50`) | `E5a` (`p=100`) | `E5` (`p=200`) | `E6` (`Hub13`) | `E7` (`v3Frz`) | `E8` (`v4Rec`) | Mechanism |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `T-S K21.98` <-> `JRL Gaster 1636/14` | CUL–Manch | `(2, 1)` | `(2, 1)` | `(2, 1)` | `(2, 1)` | `(2, 1)` | `(2, 1)` | `(2, 1)` | Stable top-2 mutual |
| `T-S NS 320.122` <-> `JRL Gaster 1861/8` | CUL–Manch | `(9, 16)` | `(4, 3)` | `(4, 3)` | `(4, 3)` | `(4, 2)` | **`(4, 1)`** | `(4, 1)` | `Hub13` (`3->2`) + Diff (`2->1`) |
| `Moss. Ia,3` <-> `Geneva 65` | Moss–Gen | `(151, 169)` | `(195, -1)` | `(195, -1)` | **`(11, -1)`** | `(11, -1)` | **`(3, -1)`** | `(3, -1)` | **Pool 100->200 (`195->11`)**; Diff (`11->3`) |
| `PER H 21` <-> `Moss. VII,39` | Vien–Moss | `(88, 126)` | `(60, 94)` | **`(42, 30)`** | `(43, 30)` | `(43, 18)` | `(50, 26)` | `(51, 26)` | **Pool 50->100 (`60,94->42,30`)**; E8 cliff `50->51` |
| `NLI 577.10/1` <-> `T-S 8.22` | NLI–CUL | `(33, -1)` | `(4, -1)` | `(4, -1)` | `(4, -1)` | `(6, -1)` | `(25, -1)` | `(26, -1)` | Demoted by Hub13 + Diff (`4->6->25`) |
| `Moss. VII,57.1` <-> `NLI 577.4/100` | Moss–NLI | `(250, 179)` | `(220, 171)` | `(220, 171)` | `(220, 186)` | `(220, 176)` | `(220, 168)` | `(220, 168)` | Outside top-100 on all |
| 4 remaining pairs (NLI–CUL, 2×CUL–JTS, Oxf–Manch) | 4 pairs | `(-1, -1)` | `(-1, -1)` | `(-1, -1)` | `(-1, -1)` | `(-1, -1)` | `(-1, -1)` | `(-1, -1)` | Outside Stage-1 top-250 on all |

### Depth Sweep on the 10 External Isolated Cross-Library Pairs (`dir / either / both`)

| System | Sorted `better <= 100` | Sorted `weaker <= 100` | `@1` | `@5` | `@10` | `@20` | `@49` | `@50` | `@93` | `@94` | `@100` | Either MRR@50 | Mutual MRR@50 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `E1_v1I6b` | `[1, 9, 33, 88]` | `[2, 16]` | `1/1/0` | `2/1/1` | `3/2/1` | `4/2/2` | `5/3/2` | `5/3/2` | `6/4/2` | `6/4/2` | `6/4/2` | `0.1141` | `0.0563` |
| `E4_v2Frozen` (`pool=50`) | `[1, 3, 4, 60]` | `[2, 4, 94]` | `1/1/0` | `5/3/2` | `5/3/2` | `5/3/2` | `5/3/2` | `5/3/2` | `6/4/2` | `7/4/3` | `7/4/3` | `0.1583` | `0.0750` |
| `E5a_v3Pool100` (`pool=100`) | `[1, 3, 4, 30]` | `[2, 4, 42]` | `1/1/0` | `5/3/2` | `5/3/2` | `5/3/2` | `7/4/3` | `7/4/3` | `7/4/3` | `7/4/3` | `7/4/3` | `0.1617` | `0.0774` |
| `E5_v3Pool200` (`pool=200`) | `[1, 3, 4, 11, 30]` | `[2, 4, 43]` | `1/1/0` | `5/3/2` | `5/3/2` | `6/4/2` | `8/5/3` | **`8/5/3`** | `8/5/3` | `8/5/3` | `8/5/3` | `0.1708` | `0.0773` |
| `E6_v3Hub13` (`p=1.3`) | `[1, 2, 6, 11, 18]` | `[2, 4, 43]` | `1/1/0` | `4/2/2` | `5/3/2` | `7/5/2` | `8/5/3` | `8/5/3` | `8/5/3` | `8/5/3` | `8/5/3` | `0.1813` | `0.0773` |
| `E7_v3Frozen` (`+diff`) | `[1, 1, 3, 25, 26]` | `[2, 4, 50]` | **`2/2/0`** | `5/3/2` | `5/3/2` | `5/3/2` | `7/5/2` | **`8/5/3`** | `8/5/3` | `8/5/3` | `8/5/3` | **`0.2412`** | `0.0770` |
| `E8_v4Recip` (`+rev`) | `[1, 1, 3, 26, 26]` | `[2, 4, 51]` | `2/2/0` | `5/3/2` | `5/3/2` | `5/3/2` | `7/5/2` | `7/5/2` | `8/5/3` | `8/5/3` | `8/5/3` | `0.2410` | `0.0750` |

On the full **External All-CL** slice (`N = 37` pairs, `74` directional targets, of which `27` pairs touch Test components):
- `E4 (pool=50)`: `dir R@50 = 55.41%`, `dir MRR@50 = 0.1982`, `both R@50 = 54.05%`, `both MRR@50 = 0.1477`
- `E5a (pool=100)`: `dir R@50 = 58.11%`, `dir MRR@50 = 0.1989`, `both R@50 = 56.76%`, `both MRR@50 = 0.1484`
- `E5 (pool=200)`: `dir R@50 = 59.46%`, `dir MRR@50 = 0.2002`, `both R@50 = 56.76%`, `both MRR@50 = 0.1484`
- `E6 (Hub13)`: `dir R@50 = 59.46%`, `dir MRR@50 = 0.2178` (`+0.0176` vs `E5`, `p2 = 0.0784`), `both MRR@50 = 0.1699`
- `E7 (v3-Frozen)`: `dir R@50 = 59.46%`, `dir MRR@50 = 0.2233` (`+0.0056` vs `E6`, `p2 = 0.6571`), `both MRR@50 = 0.1740` (`+0.0262` vs `E4`, `p2 = 0.0804`)
- `E8 (v4-Recip)`: `dir R@50 = 58.11%`, `dir MRR@50 = 0.2230` (`-0.0003` vs `E7`, `p2 = 0.0272`), `both R@50 = 54.05%`, `both MRR@50 = 0.1735`

---

## 3. Full Bidirectional & 3-Factor Audit on Untouched Locked v2.1 Test (`benchmark_splits_v2.json`)

All metrics use exact per-pair directional ranks (`files/test_pair_ranks_v4.tsv`; note censoring: `T0/T1/T4` retain top-`100` so `-1` means `> 100`, while `T5/T6/T7/T8` and all `E*` runs retain top-`250` so `-1` means `> 250`; all metrics reported through depth `100` are unaffected). Paired bootstraps use **exact-rational** per-cluster difference accumulation across `5,000` connected-component resamples (`seed = 20270102`, finite-sample `+1` two-sided p-values, unadjusted across slices):

### Locked Test Performance & Top-10 Unlabelled Hub Load Across All 7 Systems

| System | All-CL `dir R@50` | All-CL `either R@50` | All-CL `both R@50` | All-CL `dir MRR@50` | All-CL `both MRR@50` | Iso-CL (N=58) `either R@50` | Iso-CL (N=58) `both R@50` | Iso-CL (N=58) `either MRR@50` | Iso-CL (N=58) `both MRR@50` | Top-10 Hub Hits (Frozen / Exp) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `T0_B0` | `26.24%` | `33.66%` | `18.81%` | `0.0747` | `0.0451` | `32.76%` | `20.69%` | `0.0997` | `0.0555` | — |
| `T1_v1I6b` | `28.47%` | `32.18%` | `24.75%` | `0.0801` | `0.0522` | `34.48%` | `29.31%` | `0.1370` | `0.0628` | — |
| `T4_v2Frozen` (`pool=50`) | `34.16%` | `38.12%` | `30.20%` | `0.1255` | `0.0922` | `39.66%` | `34.48%` | `0.2116` | `0.1333` | `96 / 93` |
| `T5_v3Pool200` (`pool=200`) | `36.63%` | `39.11%` | `34.16%` | `0.1266` | `0.0936` | `41.38%` | `39.66%` | `0.2124` | `0.1354` | `97 / 94` |
| `T6_v3Hub13` (`p=1.3`) | `38.12%` | `40.59%` | `35.64%` | `0.1255` | `0.0909` | `43.10%` | `41.38%` | `0.2337` | `0.1311` | `80 / 78` |
| `T7_v3Frozen` (`+diff`) | **`39.60%`** | **`43.56%`** | **`35.64%`** | **`0.1372`** | `0.1034` | **`46.55%`** | **`41.38%`** | `0.2468` | `0.1328` | `73 / 72` |
| `T8_v4Recip` (`+rev`) | `39.36%` | **`43.56%`** | `35.15%` | `0.1370` | **`0.1044`** | **`46.55%`** | `39.66%` | **`0.2481`** | `0.1337` | **`72 / 71`** |

### Separated Incremental Paired Cluster-Bootstrap Contrasts (Locked Test)

| Contrast (Isolated Factor) | Slice | Rule | `ΔMRR@50` (95% CI) | `p2 (+1)` | `ΔR@50` (95% CI) | `p2 (+1)` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `T5 vs T4` (Pool `50->200`) | `All-CL` | `dir` | `+0.0011 [-0.0006, +0.0027]` | `0.1944` | `+2.48 pp [+0.49, +4.63]` | `0.0216` |
| `T5 vs T4` (Pool `50->200`) | `All-CL` | `both` | `+0.0014 [+0.0003, +0.0029]` | `0.0064` | **`+3.96 pp [+1.48, +6.90]`** | **`0.0020`** |
| `T6 vs T5` (Hub1.3 alone) | `All-CL` | `dir` | `-0.0010 [-0.0108, +0.0075]` | `0.9290` | `+1.49 pp [-0.57, +3.72]` | `0.2036` |
| `T6 vs T5` (Hub1.3 alone) | `Iso-CL (N=58)` | `either` | **`+0.0213 [+0.0025, +0.0476]`** | **`0.0004`** | `+1.72 pp [-1.72, +6.90]` | `0.7331` |
| `T7 vs T6` (Diffusion alone) | `All-CL` | `dir` | **`+0.0117 [+0.0030, +0.0200]`** | **`0.0080`** | `+1.49 pp [-0.30, +3.44]` | `0.1412` |
| `T7 vs T6` (Diffusion alone) | `All-CL` | `both` | **`+0.0125 [+0.0014, +0.0231]`** | **`0.0344`** | `+0.00 pp [-2.05, +2.29]` | `0.9998` |
| `T7 vs T6` (Diffusion alone) | `OOR-NewRepo-CL` | `dir` | **`+0.0171 [+0.0052, +0.0288]`** | **`0.0108`** | `+0.91 pp [-1.27, +3.39]` | `0.5067` |
| `T7 vs T6` (Diffusion alone) | `Strict-OOR-CL` | `dir` | `+0.0241 [-0.0011, +0.0439]` | `0.0572` | `+2.13 pp [-2.13, +6.90]` | `0.5419` |
| `T7 vs T6` (Diffusion alone) | `Iso-CL (N=58)` | `either` | `+0.0131 [-0.0064, +0.0385]` | `0.2440` | `+3.45 pp [-1.72, +10.34]` | `0.4271` |
| `T7 vs T5` (Hub1.3 + Diff) | `All-CL` | `dir` | `+0.0106 [-0.0048, +0.0243]` | `0.1592` | `+2.97 pp [+0.60, +5.65]` | `0.0128` |
| `T7 vs T5` (Hub1.3 + Diff) | `Iso-CL (N=58)` | `either` | **`+0.0344 [+0.0067, +0.0684]`** | **`0.0104`** | `+5.17 pp [+0.00, +12.07]` | `0.1012` |
| `T8 vs T7` (`v4-Recip` alone) | `All-CL` | `both` | `+0.0010 [-0.0009, +0.0037]` | `0.3319` | `-0.50 pp [-1.69, +0.00]` | `0.7223` |
| `T8 vs T7` (`v4-Recip` alone) | `All-CL` | `dir` | `-0.0002 [-0.0021, +0.0017]` | `0.9598` | `-0.25 pp [-0.84, +0.00]` | `0.7223` |
| `T8 vs T7` (`v4-Recip` alone) | `Strict-OOR-CL` | `dir` | `-0.0013 [-0.0036, -0.0001]` | `0.0064` | `-1.06 pp [-3.85, +0.00]` | `0.7335` |
| `T8 vs T7` (`v4-Recip` alone) | `Iso-CL (N=58)` | `both` | `+0.0009 [-0.0044, +0.0083]` | `0.9202` | `-1.72 pp [-5.17, +0.00]` | `0.7251` |
| `T8 vs T7` (`v4-Recip` alone) | `Iso-CL (exp56)` | `both` | `+0.0010 [-0.0046, +0.0085]` | `0.9266` | `-1.79 pp [-5.36, +0.00]` | `0.7315` |

---

## 4. Pre-Registered Predictions (`P1–P6`) & Bidirectional Mechanisms

All six hypotheses in `files/frozen_prediction_v4.md` were locked prior to Test/External evaluation from Dev ablations (`dev_s2_v2feats_p200.tsv`, 1,440 Dev queries). Note on Dev provenance: the original working versions of `dev_bidirectional_ablation.py` and `dev_mutual_and_recip.py` read `benchmark_splits_v2.json` and built positive-pair lookup sets from all splits (with zero overlap against the 1,440 Dev endpoints); the bundled versions filter strictly to `split == "dev"` and reproduce identical Dev metrics. Archival file timestamps alone do not cryptographically attest pre-registration chronology.

| ID | Pre-Registered Prediction | Threshold | Observed on Locked Test (unrounded check) | Verdict |
| :--- | :--- | :--- | :--- | :---: |
| **P1** | `T8_v4Recip` vs `T7` All-CL `both MRR@50` | `delta > 0` | `+0.001004` (`p2 = 0.3319`, n.s.) | **PASS** |
| **P2** | `T8_v4Recip` vs `T7` Iso-CL `both MRR@50` (N=58 & N=56) | `delta > 0` on both | `+0.000929` (`p2 = 0.9202`), `+0.000962` (`p2 = 0.9266`) | **PASS** |
| **P3** | `T8_v4Recip` non-degradation (`All-CL dir`, `Iso-CL either`) | `>= -0.002` each | `-0.000153` (`CL dir`), `+0.001256` (`Iso either`) | **PASS** |
| **P4** | `T8_v4Recip` top-10 unlabelled hub hits | `<= 73` frozen & `<= 72` expanded | `72` frozen, `71` expanded | **PASS** |
| **P5** | Subgraph-scoped `RRF_10` vs `max_score` on 1,462 Test queries (`T7`) | `>= 40%` unlab cut at Top-300 & Top-1000, `Iso-CL >= max_score` | Top-300: **`-45.45%` unlab (`110->60`), `Iso 6->15`**; Top-1000: **`-20.72%` unlab (`608->482`), `Iso 16->21`** | **FALSIFIED** (Top-1000 bar) |
| **P6** | Archive-wide raw-cosine `rev_rank <= 50` filter on `T7` | `> 15 pp` drop in All-CL `both R@50` | `35.64% -> 14.85%` (**`-20.79 pp`**) | **PASS** |

### Why Raw-Cosine Reverse Filtering Fails While CSLS-Debiased Two-Way Ranking Succeeds

- **Raw-cosine `rev_rank` collapse (`T7_v3Frozen`, Locked Test):** Restricting candidates to archive-wide raw-cosine `rev_rank <= 500` drops `All-CL both R@50` from `35.64%` to `19.80%` (`Iso-CL both R@50`: `41.38% -> 24.14%`), and `rev_rank <= 50` drops `All-CL both R@50` to `14.85%` (`Iso-CL both R@50`: `15.52%`). Prior work (`sha256:3d00bacd`) noted that dense lexical hubs distort raw-cosine neighborhoods in MiDRASH; empirically here, raw-cosine reverse rank buries genuine mutual partners far below rank 500 even when both sides mutually retrieve each other inside top-50 under CSLS + hubness-squared 2-hop scoring.
- **Subgraph-scoped mutual top-K across all integers `K = 1..100` (`T7_v3Frozen`, 1,462 Test queries):** Requiring mutual top-K (`max(r_AB, r_BA) <= K`) reduces unlabelled pairs by `52.81%` (minimum at `K=65`) to `69.77%` (maximum at `K=2`), while retaining `84.21%` (minimum at `K=6`) to `96.43%` (maximum at `K=78`) of `Iso-CL` hits across `K = 5..100` (at `K=10`: unlabelled `416 -> 176`, `-57.69%`, `Iso-CL 17/20`; at `K=50`: `1,800 -> 834`, `-53.67%`, `Iso-CL 24/27`).
- **Subgraph-scoped `RRF_10` pair triage (`T7_v3Frozen`, 1,462 Test queries; missing reverse direction = `0`):**
  - Top-100: `RRF_10` `unlab = 14` (tie-break range `[13, 17]`), `prec = 86.0%`, `Iso-CL = 3` vs `max_score` `unlab = 17`, `Iso-CL = 1`.
  - Top-300: `RRF_10` `unlab = 60` (`[60, 61]`, `-45.45%`), `prec = 80.0%`, `All-CL = 32`, `Iso-CL = 15` vs `max_score` `unlab = 110`, `prec = 63.33%`, `All-CL = 23`, `Iso-CL = 6`.
  - Top-500: `RRF_10` `unlab = 148` (`[146, 149]`, `-38.84%`), `prec = 70.4%`, `All-CL = 43`, `Iso-CL = 18` vs `max_score` `unlab = 242`, `prec = 51.6%`, `All-CL = 29`, `Iso-CL = 8`.
  - Top-1000: `RRF_10` `unlab = 482` (`[482, 482]`, `-20.72%`), `prec = 51.8%`, `All-CL = 63`, `Iso-CL = 21` vs `max_score` `unlab = 608`, `prec = 39.2%`, `All-CL = 47`, `Iso-CL = 16`.

---

## 5. Limitations & Verification Scope

1. **External sample size & overlap with Test:** The External Holdout has `65` pairs (`130` directional targets, `88` distinct queries), of which `31` queries and `27/37` CL pairs touch Test components; only the `10` isolated CL pairs (`Ext-Iso-CL = Ext-StrictExt-CL`) are strictly external, and external MRR@50 differences are non-significant on their own (`p2 >= 0.078`).
2. **Subgraph-scoped triage:** `RRF_10` and mutual-top-K counts cover only pairs with both endpoints in the 1,462-query Test subgraph, not archive-wide $\binom{216911}{2}$ pair ranking.
3. **Censoring & label incompleteness:** `T0/T1/T4` retain top-`100` ranks while `T5–T8` and `E1–E8` retain top-`250` (all reported metrics stop at depth `100`). Unlabelled pairs may contain both undiscovered true joins and textual parallels; no physical join is claimed.

---

## 6. Included Artifacts & Executable Reproduction Commands

- `files/geniza_engine_v4.cpp`: Single-query-invariant C++20/OpenMP engine (`v3_diff`, `v4_recip`, upgraded 26-record dense float64 `--self-test` verifying both `v3_diff` and `v4_recip` across singleton/batched/reordered queries and `1/2/4` OpenMP threads).
- `files/eval_v4_bidirectional.py`: Hard-failing verification (`ValueError` safe under `python -O`), exact-rational cluster bootstrap, T6 hub reconstruction & verification (`1,680/1,680` `<= 200` targets exact), full `K=1..100` mutual sweep, `RRF_10` boundary-tie audit, and `P1–P6` grader.
- `files/dev_bidirectional_ablation.py` & `files/dev_mutual_and_recip.py`: Dev-only ablation scripts (strictly filtered to `split == "dev"`).
- `files/frozen_prediction_v4.md`: Pre-registered prediction specification (`P1–P6`).
- `files/test_pair_ranks_v4.tsv` (`2,058` Test pairs × `7` systems × both directions) & `files/ext_pair_ranks_v4.tsv` (`65` External pairs × `7` systems × both directions, with distinct `is_oor` [new repo vs v2] and `is_strict_oor` [strictly external] flags).
- `files/v4_bidirectional_summary.json`: Complete machine-readable audit output.
- `files/make_figure_v4.py`, `files/fig_geniza_v4.png` (`3168×2112`, 240 DPI), `files/fig_geniza_v4.pdf`.

### Executable Reproduction (from the workspace root containing MiDRASH v0.8 and v2/v3 data)

```powershell
# 1. Build and run full single/batch/reordered & 1/2/4-thread dense-oracle self-test (v3_diff + v4_recip)
g++ -O3 -std=c++20 -fopenmp cairo-geniza-v4\draft\files\geniza_engine_v4.cpp -o cairo-geniza-v4\geniza_engine_v4.exe
.\cairo-geniza-v4\geniza_engine_v4.exe --self-test

# 2. Replay E4 (pool=50), E5a (pool=100), E5 (pool=200), E6 (Hub1.3), E8 (v4-Recip), and T8 (v4-Recip)
$exe = "cairo-geniza-v4\geniza_engine_v4.exe"
$s1  = @("--feat","word_c4_c5","--tf-mode","log","--idf-pow","1.0","--df-cap","0.05","--norm-alpha","100","--csls","0.5","--csls-bg","2048","--keep-top","250")
$eq  = "cairo-geniza-v3\data\ext_holdout_queries_v3.tsv"
$tq  = "cairo-geniza-v2\data\test_queries_v2.tsv"

& $exe --queries $eq @s1 --stage2-top 50  --s2-mode ratio    --s2-tau 0.10 --ranks-out cairo-geniza-v4\runs\ext_ranks_E4_v2Frozen.tsv   --stage2-out cairo-geniza-v4\runs\ext_s2_E4_v2Frozen.tsv
& $exe --queries $eq @s1 --stage2-top 100 --s2-mode v3_diff  --s2-tau 0.10 --s2-p 1.0 --s2-q 2.0 --s2-w-gcos 0.0 --ranks-out cairo-geniza-v4\runs\ext_ranks_E5a_v3Pool100.tsv --stage2-out cairo-geniza-v4\runs\ext_s2_E5a_v3Pool100.tsv
& $exe --queries $eq @s1 --stage2-top 200 --s2-mode v3_diff  --s2-tau 0.10 --s2-p 1.0 --s2-q 2.0 --s2-w-gcos 0.0 --ranks-out cairo-geniza-v4\runs\ext_ranks_E5_v3Pool200.tsv  --stage2-out cairo-geniza-v4\runs\ext_s2_E5_v3Pool200.tsv
& $exe --queries $eq @s1 --stage2-top 200 --s2-mode v3_diff  --s2-tau 0.10 --s2-p 1.3 --s2-q 2.0 --s2-w-gcos 0.0 --ranks-out cairo-geniza-v4\runs\ext_ranks_E6_v3Hub13.tsv    --stage2-out cairo-geniza-v4\runs\ext_s2_E6_v3Hub13.tsv
& $exe --queries $eq @s1 --stage2-top 200 --s2-mode v4_recip --s2-tau 0.10 --s2-p 1.3 --s2-q 2.0 --s2-w-gcos 0.005 --s2-w-rr 0.020 --s2-k0 5.0 --ranks-out cairo-geniza-v4\runs\ext_ranks_E8_v4Recip.tsv  --stage2-out cairo-geniza-v4\runs\ext_s2_E8_v4Recip.tsv
& $exe --queries $tq @s1 --stage2-top 200 --s2-mode v4_recip --s2-tau 0.10 --s2-p 1.3 --s2-q 2.0 --s2-w-gcos 0.005 --s2-w-rr 0.020 --s2-k0 5.0 --ranks-out cairo-geniza-v4\runs\test_ranks_T8_v4Recip.tsv --stage2-out cairo-geniza-v4\runs\test_s2_T8_v4Recip.tsv

# 3. Run strict audit (exact-rational bootstrap + hard Clear Signal / Stage-2 checks) & regenerate figure from the NEW JSON
python -O cairo-geniza-v4\draft\files\eval_v4_bidirectional.py --out-json cairo-geniza-v4\v4_bidirectional_summary.json --test-pairs-out cairo-geniza-v4\test_pair_ranks_v4.tsv --ext-pairs-out cairo-geniza-v4\ext_pair_ranks_v4.tsv
python cairo-geniza-v4\draft\files\make_figure_v4.py --summary cairo-geniza-v4\v4_bidirectional_summary.json --out-prefix cairo-geniza-v4\fig_geniza_v4
```

---

## Attribution & License

Author: Sam Petkov (assisted by Gemini 4 Neon for coding/analysis and Codex GPT 6.2 Astra for independent read-only adversarial code/data audit). Text, figures, and data are licensed under CC BY 4.0; code under `files/` is licensed under MIT, per the bundled SCI Baseline Publication License 0.1 (`LICENSE`).
