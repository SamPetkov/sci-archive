# Exact 216,911-Record Archive-Wide Hubness Correction and L2 Norm Shrinkage Recover Held-Out Cross-Library Cairo Geniza Joins Across 10 Repositories

## 1. Executive Summary & Contributions

Automated textual join discovery across the Cairo Geniza requires retrieving true physical manuscript counterparts across hundreds of thousands of noisy machine-read fragments while resisting two pervasive archive-scale confounds: (i) catalog-index proximity in same-library shelfmark order, and (ii) dense non-join lexical attractors created by formulaic deeds, liturgical copies, and ultra-short boilerplate scraps. In prior work (`sha256:2bc80f3fcb192e2efe51241e8cd7f039bfc0614aafdab4019aee634ead9b3a85`, hereafter `v1-I6b`), we introduced a zero-leakage connected-component benchmark over all 948,549 pages (216,911 NLI records) of MiDRASH v0.8 and showed that record pooling, within-line space-stripped Hebrew character 4/5-grams, and a 512-document sampled CSLS hubness penalty improved cross-library join retrieval over page-level TF-IDF. However, `v1` mapped only four repositories (`CUL`, `JTS`, `Mosseri`, `Freer`; three in cross-library pairs: `CUL`, `JTS`, `Mosseri`) and left two mechanistically diagnosed failure modes unresolved: sparse `bg = 512` background sampling (0.24% of the archive) and unregularized unit L2 normalization of tiny boilerplate scraps.

This paper (benchmark revision `v2.1-audited`, incorporating post-audit shelfmark-resolver and evaluation fixes while keeping all five frozen system configurations unchanged; see `files/frozen_prediction_v2.md` §4) makes four verified contributions:

1. **Audited 10-Repository Zero-Leakage Benchmark (`v2.1`):** We build and audit numeric-boundary-preserving, catalog-wide canonical shelfmark resolvers across 11 repositories (`CUL`, `JTS`, `Oxford`, `Mosseri`, `BL`, `Manchester`, `AIU`, `Freer`, `Katz`, `HAS`, `Westminster`), mapping `5,960` catalogued $\ge 30$-Hebrew-letter PGP v1.3 join pairs across `10` distinct repositories (`9` in Test, `23` cross-library repository pairs overall, `18` in Test; Westminster yielded zero $\ge 30$-letter mapped join pairs; `Katz` appears in Dev) and `1,099` connected components (`1,440` Dev and `1,462` Test NLI records). Strict backward locking keeps every connected component touching any `v1` Test record in `v2.1` Test (`v1_test_in_v2_dev = 0`, `overlap_nli_count = 0`). Cross-library evaluation covers `512` pairs (`310` Dev, `202` Test = `404` directional targets across `241` unique source queries; `58` isolated 2-fragment Test joins), including `110` New-Repository OOR cross-library Test pairs (`220` directional targets across `5` repositories absent from `v1`: `Oxford`, `BL`, `Manchester`, `AIU`, `HAS`) and `47` strictly external `Strict-OOR` pairs (`94` directional targets sharing neither an NLI endpoint nor a PGP document ID with `v1`).
2. **Honest Zero-Shot OOR External Validation (Partial Falsification of `v1-I6b`):** Evaluating published `v1-I6b` (`2bc80f3f`) on `OOR-NewRepo CL` (`220` directional targets, `47` connected components) partially falsifies our pre-registered generalization hypothesis: `v1-I6b` reaches `11.4%` Recall@10 / `0.0526` MRR@50 vs `8.6%` / `0.0459` for lexical word TF-IDF `B0` (two-sided 5,000-resample cluster bootstrap $\Delta\text{R@10} = +2.73\text{ pp}$, $p_2 = 0.1388$; $\Delta\text{MRR@50} = +0.0067$, $p_2 = 0.4884$, not significant). On `Strict-OOR CL` (`94` directional targets, `34` components), `v1-I6b` is virtually indistinguishable from `B0` (`16.0%` vs `14.9%` R@10, $p_2 = 0.8144$; `0.0711` vs `0.0708` MRR@50, $p_2 = 0.9992$).
3. **Exact 216,911-Record Stage-2 Multiplicative Hubness Ratio + L2 Norm Shrinkage (`v2-Frozen`):** We address both failure modes via two unsupervised mechanisms frozen before touching Test: (a) additive L2 norm shrinkage $\tilde{v}_d = v_d / \sqrt{\|v_d\|_2^2 + \alpha^2}$ ($\alpha = 100$) with $4\times$ denser Stage-1 background sampling (`bg = 2,048`), and (b) exact archive-wide top-20 hubness $\tilde{r}_{20}^{\mathrm{exact}}(c)$ computed across all `216,910` other archive records for every unique Stage-1 top-50 candidate (`40,114` unique candidates on Test; `160.6 s` Pass 4; `331.3 s` end-to-end on CPU) with multiplicative ratio re-ranking:
   $$\text{score}_2(q, c) = \frac{\tilde{s}_{100}(q, c)}{\tilde{r}_{20}^{\mathrm{exact}}(c) + 0.10}.$$
   Evaluated at uniform top-50 depth (`MRR@50`; `MRR@100` also reported) with two-sided 5,000-resample connected-component cluster bootstrap, `v2-Frozen` substantially beats `v1-I6b` across primary strata: **+56.7% MRR@50** on `All-CL` (`0.0801` $\to$ `0.1255`, `0/5000` exceedances, $p_2 < 0.0004$; R@10 `+4.95 pp` to `24.0%`, $p_2 = 0.0060$), **+86.6% MRR@50** on `OOR-NewRepo CL` (`0.0526` $\to$ `0.0981`, `0/5000`, $p_2 < 0.0004$; R@10 `+5.91 pp` to `17.3%`, $p_2 = 0.0028$), **+91.4% MRR@50** on `Strict-OOR CL` (`0.0711` $\to$ `0.1361`, `0/5000`, $p_2 < 0.0004$; R@10 `+8.51 pp` to `24.5%`, $p_2 = 0.0024$), **+54.4% MRR@50** on `Iso-CL` (`0.1370` $\to$ `0.2116`, `0/5000`, $p_2 < 0.0004$; R@10 `+12.07 pp` to `36.2%`, $p_2 = 0.0024$), and **+37.1% MRR@50** on `All-Dist` (`0.0982` $\to$ `0.1347`, `0/5000`, $p_2 < 0.0004$; R@10 `+4.45 pp` to `22.7%`, $p_2 < 0.0004$).
4. **Ablation Nuance, Hub Suppression, Length-Regime Verification, & Reverse-Rank Finding:** Both single-mechanism ablations (`A1`: shrinkage + `bg = 2,048` alone; `A2`: exact 216k CSLS alone at $\alpha = 0$) strongly beat `v1-I6b`. Combining them (`v2-Frozen`) significantly beats `A1` on every primary stratum and beats `A2` on `All-CL R@10` (`+1.98 pp`, $p_2 = 0.0396$), `All-CL R@50` (`+5.69 pp`: `34.2%` vs `28.5%`), `v1-Legacy CL` (`+0.0096` MRR@50, $p_2 = 0.0164$), and `All-Dist MRR@50` (`+0.0104`, `0/5000`, $p_2 < 0.0004$), while `v2-Frozen` and `A2` achieve statistically indistinguishable MRR@50 on `OOR-NewRepo CL` (`-0.0021`, $p_2 = 0.8468$) and `All-CL` (`+0.0032`, $p_2 = 0.4896$) despite `v2-Frozen`'s higher Stage-1 top-50 recall ceiling (`+5.7` to `+6.8 pp` R@50). On `1,462` unique Test queries (using exact exported C++ ranks), top-10 FP hub query hits fall **`-39.2%`** (`158` $\to$ `96`), tiny-scrap hubs ($\|v\|_2 < 40$) drop from `5/10` (tie-range `[5, 7]`) to `0/10`, and MRR@50 rises in every fragment-length bin (`+57.6%` on `< 100` letters). Archive-wide reverse-rank (`rev_rank`) log-penalties and pure rank/RRF formulas underperformed continuous exact $\tilde{r}_{20}^{\mathrm{exact}}(c)$ on Dev and are reported as an informative negative result. No new physical join is claimed.

---

## 2. Benchmark Construction, Canonical Resolution, & Zero-Leakage Audit

Using Princeton Geniza Project metadata (PGP v1.3: `documents.csv`), GenizahSearch `libraries.csv`, and the complete MiDRASH v0.8 corpus (`948,549` pages / `216,911` NLI records in `Transcriptions.txt`), [build_benchmark_v2.py](files/build_benchmark_v2.py) extends shelfmark canonicalization beyond the four repositories mapped in `v1` (`CUL`, `JTS`, `Mosseri`, `Freer`) across 11 repositories (`CUL`, `JTS`, `Oxford`, `Mosseri`, `BL`, `Manchester`/`JRL`, `AIU`, `Freer`, `Katz`/`Halper`, `HAS`/`Kaufmann`, `Westminster`).

To prevent shelfmark conflation and split leakage:
- **Numeric-boundary preservation & catalog-wide disambiguation (`v2.1`):** Punctuation/spaces separating two digits are mapped to `.` rather than stripped (preventing false merges such as `T-S 8J4.11` vs `T-S 8J41.1` or `Moss. VII,43` vs `Moss. VII,4.3`), incomplete identifiers containing `?` (e.g., `ENA NS 77.?`) are rejected, uniqueness is checked against the **complete** `libraries.csv` catalog **before** filtering to MiDRASH-present records, all applicable canonical keys for a PGP shelfmark must agree on a single NLI record, and every accepted resolution must match the integer-token tuple of at least one `libraries.csv` alias (`rejected_ambig_catalog = 12`, `rejected_key_disagree = 0`, `rejected_numtok_mismatch = 0`).
- **Pre-filter connected components & backward lock:** All resolved fragments of every multi-fragment PGP document are unioned **before** filtering to $\ge 30$ Hebrew letters, recording both eligible component size (`comp_size`) and full resolved component size (`full_comp_size`). Any component intersecting any `v1` Test NLI record stays in `v2.1` Test (`473` forced Test components); any component intersecting only `v1` Dev stays in `v2.1` Dev (`457` forced Dev components); newly mapped components (`169`) are split 50/50 by SHA-256 of their **minimum eligible NLI member ID** (`min(members)`). Assertions verify `overlap_nli_count = 0` and `v1_test_in_v2_dev = 0`.
- **Exact repository coverage (computed directly from `benchmark_splits_v2.json`):** `10` distinct repositories appear overall (`AIU`, `BL`, `CUL`, `Freer`, `HAS`, `JTS`, `Katz`, `Manchester`, `Mosseri`, `Oxford`); `9` appear in Test (all except `Katz`); `5` Test repositories are absent from `v1` (`AIU`, `BL`, `HAS`, `Manchester`, `Oxford`). Cross-library pairs span `23` distinct repository pairs overall and `18` in Test (top Test pairs: `CUL<->JTS` 71, `CUL<->Oxford` 23, `CUL<->Mosseri` 20, `BL<->CUL` 19, `CUL<->Manchester` 14, `AIU<->CUL` 10, `AIU<->Manchester` 7, `AIU<->JTS` 6, `JTS<->Manchester` 5, `CUL<->HAS` 4).
- **Metric definitions:** Unless explicitly noted as per-query first-relevant MRR, multi-pair strata report **directional-pair-weighted** Recall@K and Mean Target Reciprocal Rank (both `a -> b` and `b -> a` evaluated separately, matching `v1`), while isolated-join strata (`Iso-CL`, `Iso-Dist`) evaluate eligible `comp_size == 2` pairs using the best rank of the two directions (in `v2.1` Test, all `58` eligible `Iso-CL` pairs also have `full_comp_size == 2`).

| Stratum | Dev Pairs (New-Repo OOR / Iso-2) | Test Pairs (New-Repo OOR / Strict-OOR / Iso-2) | Test Directional Targets (All / OOR / Strict-OOR) |
|---|---:|---:|---:|
| `cross_library` | 310 (138 / 48) | 202 (110 / 47 / 58) | 404 (220 / 94) |
| `distant_same_lib` (gap > 1,000 pp) | 478 (7 / 148) | 550 (17 / 17 / 151) | 1,100 (34 / 34) |
| `mid_same_lib` (gap 101–1,000 pp) | 220 (4 / 28) | 61 (2 / 2 / 24) | 122 (4 / 4) |
| `neighbour_same_lib` (gap $\le$ 100 pp) | 2,894 (705 / 187) | 1,245 (640 / 638 / 195) | 2,490 (1,280 / 1,276) |
| **Total ($\ge 30$ Hebrew letters)** | **3,902 (854 / 411)** | **2,058 (769 / 704 / 428)** | **4,116 (1,538 / 1,408)** |

---

## 3. Mechanistic Diagnosis & Method Design

### 3.1 Why Sampled CSLS (`bg = 512`) and Unregularized Unit Cosine Stall on Hard Repositories

Auditing `v1-I6b` (`bg = 512`, $\alpha = 0$) top-10 false positives reveals two distinct hub mechanisms:
1. **Unobserved medium-size formulary cliques:** A legal formulary or liturgical cluster of $M \approx 50\text{--}200$ near-duplicate records across $N = 216{,}911$ records has inclusion probability $M / N \approx 0.00023\text{--}0.00092$ per background draw, so `bg = 512` misses every clique neighbor 63%–89% of the time and underestimates true archive-wide hubness $r_{20}^{\mathrm{exact}}(c)$.
2. **Tiny-scrap L2 norm inflation:** Under unregularized unit cosine ($\|v_d\|_2$ normalization), boilerplate scraps with low raw TF-IDF norm ($\|v\|_2 < 40$, vs `200`–`1,000` for typical folios) achieve inflated cosine similarity on shared salutations and appear repeatedly in top-10 lists (e.g., on `v2.1` Test, 5 of `v1-I6b`'s top-10 FP hubs have $\|v\|_2 < 40$—tie-range `[5, 7]` at `freq = 13`—alongside medium-norm formulary hubs such as `990052166110205171` at `raw_norm = 59.5`, `exact_r20 = 0.2153`).

### 3.2 Two-Stage Engine Architecture ([geniza_engine_v2.cpp](files/geniza_engine_v2.cpp))

We implement a 24-thread C++20 engine with explicit-occupancy open-addressed hash tables (`FlatMap64` with 80% load guard), bit-symmetric `double` dot-product accumulation over sorted feature hashes (guaranteeing $s(q, c) = s(c, q)$ bit-for-bit), deterministic tie-breaking `(score desc, rec_id asc)` across all threads, positive-overlap candidate eligibility, and a built-in `--self-test` verifying all invariants against a dense `float64` oracle:

1. **Stage 1 — Regularized Representation & Denser Background CSLS:** Every NLI record $d$ is encoded with whole-word + within-line space-stripped Hebrew character 4/5-grams (`df_min = 2`, `df_cap = 0.05`, sublinear TF $1 + \ln \text{tf}$, smoothed IDF $1 + \ln((N+1)/(\text{df}+1))$, final-letter folded) normalized via additive L2 shrinkage $\tilde{v}_d = v_d / \sqrt{\|v_d\|_2^2 + \alpha^2}$. Stage 1 streams all `216,911` archive records against queries and `bg = 2,048` deterministic background records (`csls = 0.5`, `k = 20`), retaining up to top-100 positive-overlap candidates per query (`s1_rank`).
2. **Stage 2 — Exact 216,911-Record Archive-Wide Hubness & Multiplicative Ratio Re-Ranking:** Let $\mathcal{U}$ be the union of all unique Stage-1 top-50 candidates across queries (`|\mathcal{U}| = 38,985` on Dev; `40,114` on Test). Stage 2 extracts exact sparse vectors for $\mathcal{U}$ in one streaming corpus pass, builds a CSR index over $\mathcal{U}$, and streams all `216,911` archive records once (`160.6 s` Pass 4 on Test) to compute for every $c \in \mathcal{U}$ its **exact** top-20 mean archive similarity $\tilde{r}_{20}^{\mathrm{exact}}(c)$ across all `216,910` other archive records $d \ne c$ (zero-padded if fewer than 20 positive overlaps; transductive archive scoring including $q$ if $q$ lies in $c$'s archive top-20, with zero join-label access) and exact competition reverse rank $\mathrm{rev\_rank}(c \to q) = 1 + |\{d \ne c, d \ne q : \tilde{s}_\alpha(c, d) > \tilde{s}_\alpha(q, c)\}|$. Stage 2 re-ranks only the top-50 shortlist (`s2_rank`), leaving Stage-1 ranks 51–100 untouched below.

   Under $\alpha > 0$, $\tilde{s}_\alpha(q, c) = f_\alpha(q) f_\alpha(c) \cos(q, c)$ with $f_\alpha(d) = \|v_d\|_2 / \sqrt{\|v_d\|_2^2 + \alpha^2}$. Unlike subtractive CSLS, the multiplicative ratio $\tilde{s}_\alpha(q, c) / (\tilde{r}_{20}^{\mathrm{exact}}(c) + \tau)$ cancels the query scale factor $f_\alpha(q)$ across candidates up to any small indirect contribution of $q$ when $q$ falls inside $c$'s top-20 archive neighbors, while jointly down-weighting tiny-norm candidates (numerator $f_\alpha(c)$) and dense archive hubs (denominator $\tilde{r}_{20}^{\mathrm{exact}}(c)$).

### 3.3 Audited Dev Ablation & Reverse-Rank Finding (1,440 Dev Queries, MRR@50)

Re-running [eval_stage2_dev.py](files/eval_stage2_dev.py) on the clean `v2.1` Dev split (`1,440` unique queries, `72,000` Stage-2 rows; top-50 depth) confirms the Dev selection pattern (all hyperparameters remained fixed at their pre-Test values):

| Dev Configuration (`v2.1`, 1,440 Dev Queries, Top-50 Depth) | Iso-CL (48) R@10 / MRR@50 | Iso-Dist (148) R@10 / MRR@50 | All-CL (620) R@10 / MRR@50 | All-Dist (956) R@10 / MRR@50 | OOR-CL Dev (276) R@10 / MRR@50 |
|---|---:|---:|---:|---:|---:|
| `v1-I6b` (`alpha=0, bg=512`, exact `s1_rank`) | 35.4% / 0.1900 | 24.3% / 0.1473 | 18.2% / 0.0837 | 15.7% / 0.0800 | 17.4% / 0.0908 |
| `alpha=0` + Exact 216k CSLS (`lam20=0.50`) | 33.3% / 0.2324 | 30.4% / 0.2057 | 24.4% / 0.1144 | 21.0% / 0.1124 | 22.1% / 0.1062 |
| `alpha=0` + Exact CSLS + `0.05/(5+revR)` | 33.3% / 0.2248 | 30.4% / 0.2064 | 24.2% / 0.1126 | 20.9% / 0.1135 | 22.1% / 0.1072 |
| `alpha=0` + Exact CSLS `- 0.02 ln(1+revR)` | 29.2% / 0.2243 | 29.7% / 0.2068 | 21.0% / 0.1028 | 18.6% / 0.1046 | 20.7% / 0.1068 |
| `alpha=0` + Pure Mutual Rank `-ln(s1)-ln(revR)` | 29.2% / 0.2215 | 29.1% / 0.1762 | 18.4% / 0.0918 | 18.5% / 0.0957 | 18.1% / 0.0979 |
| `alpha=0` + RRF `1/(5+s1) + 1/(5+revR)` | 35.4% / 0.2220 | 27.0% / 0.1708 | 19.0% / 0.0930 | 18.4% / 0.0960 | 18.8% / 0.0979 |
| `alpha=100, bg=2048` (exact `s1_rank`, no Stage 2) | 41.7% / 0.2575 | 30.4% / 0.2039 | 24.2% / 0.1120 | 21.3% / 0.1133 | 22.8% / 0.1180 |
| **`v2-Frozen`: `alpha=100, bg=2048` + Exact 216k Ratio (`tau=0.10`)** | **41.7% / 0.2959** | **33.1% / 0.2253** | **27.4% / 0.1269** | **24.2% / 0.1294** | **26.4% / 0.1204** |

**Informative Negative Result — Archive-Wide Reverse Rank (`rev_rank`):** Even after fixing query self-exclusion in `rev_rank(c -> q)`, pure rank-based fusion (`Pure Mutual Rank`, `RRF`) and logarithmic reverse-rank penalties consistently trailed continuous exact $\tilde{r}_{20}^{\mathrm{exact}}(c)$ on `All-CL` and `All-Dist` (e.g., `All-CL R@10` dropped from `24.4%` to `21.0%` under `-0.02 ln(1 + revR)` and to `19.0%` under `RRF(k=5)`). Small additive reciprocal bonuses (`+0.05/(5+revR)`) produced negligible mixed shifts (`All-Dist MRR@50` `+0.0011`, `All-CL MRR@50` `-0.0018`, `Iso-CL MRR@50` `-0.0076`). Mechanistically, genuine counterparts in multi-folio codices or asymmetric-length joins legitimately incur moderate reverse ranks (`15`–`80`) against longer overlapping leaves, whereas continuous local-density normalization handles them smoothly.

---

## 4. Audited Test Results (`v2.1`), Pre-Registered Prediction Audit, & Statistical Verification

All five frozen configurations were evaluated in a single clean run via [run_locked_test_v2.py](files/run_locked_test_v2.py) and audited with strict key completeness and **two-sided** 5,000-resample paired connected-component cluster bootstrap ([eval_bootstrap_v2.py](files/eval_bootstrap_v2.py), [test_results_v2_summary.json](files/test_results_v2_summary.json)). Because `v2.1` resolves shelfmark-canonicalization defects discovered after initial Test evaluation, these figures are explicitly reported as a **post-audit re-evaluation** of the unchanged frozen configurations.

![Cairo Geniza v2.1 Audited Test Results](files/fig_geniza_v2.png)

### 4.1 Full Audited Test Table (1,462 Unique Test NLI Records, 4,116 Directional Targets, Two-Sided Bootstrap)

Primary MRR is reported at uniform top-50 depth (`MRR@50`); `MRR@100` (with untouched Stage-1 tail 51–100) differs by $\le 0.0015$ everywhere and is reported in `test_results_v2_summary.json`. Zero exceedances out of 5,000 resamples are reported as `0/5000` ($p_2 < 0.0004$).

| Stratum (Clusters $M$) | `B0` R@10 / MRR@50 | `v1-I6b` R@10 / MRR@50 | `A1` R@10 / MRR@50 | `A2` R@10 / MRR@50 | **`v2-Frozen`** R@10 / R@50 / MRR@50 (MRR@100) | `v2` vs `v1-I6b` $\Delta$R@10 [95% CI] ($p_2$) | `v2` vs `v1-I6b` $\Delta$MRR@50 [95% CI] ($p_2$) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Iso-CL** (58 joins, $M=58$) | 19.0% / 0.0997 | 24.1% / 0.1370 | 29.3% / 0.1618 | 32.8% / 0.2139 | **36.2% / 39.7% / 0.2116** (0.2129) | **+12.07 pp** [+3.45, +20.69] ($0.0024$) | **+0.0746** [+0.0331, +0.1264] (`0/5000`, $<0.0004$) |
| **Iso-CL OOR** (31 joins, $M=31$) | 19.4% / 0.1082 | 22.6% / 0.1223 | 29.0% / 0.1502 | 32.3% / 0.2189 | **35.5% / 41.9% / 0.2139** (0.2154) | **+12.90 pp** [+3.23, +25.81] ($0.0332$) | **+0.0916** [+0.0238, +0.1762] (`0/5000`, $<0.0004$) |
| **Iso-Dist** (151 joins, $M=151$) | 19.2% / 0.1373 | 23.2% / 0.1554 | 27.2% / 0.2020 | 24.5% / 0.2101 | **27.2% / 33.1% / 0.2209** (0.2215) | **+3.97 pp** [+0.66, +7.95] ($0.0332$) | **+0.0655** [+0.0358, +0.0996] (`0/5000`, $<0.0004$) |
| **All-CL** (404 dir., $M=85$) | 15.3% / 0.0747 | 19.1% / 0.0801 | 20.8% / 0.1061 | 22.0% / 0.1223 | **24.0% / 34.2% / 0.1255** (0.1264) | **+4.95 pp** [+1.56, +8.84] ($0.0060$) | **+0.0454** [+0.0264, +0.0670] (`0/5000`, $<0.0004$) |
| **OOR-NewRepo CL** (220 dir., $M=47$) | 8.6% / 0.0459 | 11.4% / 0.0526 | 13.6% / 0.0778 | 16.4% / 0.1003 | **17.3% / 27.3% / 0.0981** (0.0992) | **+5.91 pp** [+2.16, +10.19] ($0.0028$) | **+0.0455** [+0.0228, +0.0735] (`0/5000`, $<0.0004$) |
| **Strict-OOR CL** (94 dir., $M=34$) | 14.9% / 0.0708 | 16.0% / 0.0711 | 19.1% / 0.0945 | 22.3% / 0.1377 | **24.5% / 35.1% / 0.1361** (0.1374) | **+8.51 pp** [+2.63, +15.91] ($0.0024$) | **+0.0650** [+0.0300, +0.1109] (`0/5000`, $<0.0004$) |
| **v1-Legacy CL** (184 dir., $M=47$) | 23.4% / 0.1091 | 28.3% / 0.1129 | 29.3% / 0.1399 | 28.8% / 0.1486 | **32.1% / 42.4% / 0.1582** (0.1590) | +3.80 pp [-1.34, +9.69] ($0.1760$) | **+0.0452** [+0.0161, +0.0783] ($0.0004$) |
| **All-Dist** (1,100 dir., $M=221$) | 15.1% / 0.0813 | 18.3% / 0.0982 | 20.9% / 0.1210 | 21.6% / 0.1242 | **22.7% / 31.7% / 0.1347** (0.1353) | **+4.45 pp** [+2.69, +6.84] (`0/5000`, $<0.0004$) | **+0.0364** [+0.0244, +0.0522] (`0/5000`, $<0.0004$) |
| **All-Mid** (122 dir., $M=50$) | 11.5% / 0.0631 | 16.4% / 0.1011 | 18.0% / 0.1295 | 19.7% / 0.1181 | **21.3% / 35.2% / 0.1253** (0.1260) | **+4.92 pp** [+0.93, +9.65] ($0.0124$) | +0.0243 [-0.0010, +0.0532] ($0.0644$) |
| **All-Neigh** (2,490 dir., $M=283$) | 10.4% / 0.0546 | 11.8% / 0.0554 | 14.2% / 0.0721 | 14.9% / 0.0724 | **16.4% / 27.1% / 0.0813** (0.0822) | **+4.62 pp** [+2.74, +8.68] (`0/5000`, $<0.0004$) | **+0.0259** [+0.0129, +0.0528] (`0/5000`, $<0.0004$) |

**Conventional per-source-query first-relevant metrics (`MRR@50` / `R@10`, one score per unique source NLI):**
- `All-CL` (`241` unique queries): `B0` `19.9%` / `0.1071`, `v1-I6b` `25.7%` / `0.1179`, `A1` `27.8%` / `0.1534`, `A2` `29.9%` / `0.1812`, **`v2-Frozen` `33.6%` / `0.1853`**.
- `OOR-NewRepo CL` (`138` unique queries): `B0` `13.0%` / `0.0705`, `v1-I6b` `15.9%` / `0.0767`, **`v2-Frozen` `24.6%` / `0.1429`**.
- `Strict-OOR CL` (`75` unique queries): `B0` `17.3%` / `0.0843`, `v1-I6b` `18.7%` / `0.0869`, **`v2-Frozen` `29.3%` / `0.1670`**.
- `All-Dist` (`570` unique queries): `B0` `20.9%` / `0.1322`, `v1-I6b` `24.9%` / `0.1593`, **`v2-Frozen` `31.2%` / `0.2207`**.

### 4.2 Audit of Pre-Registered Predictions (`files/frozen_prediction_v2.md`)

1. **Prediction 1 — Zero-Shot OOR Generalization of `v1-I6b`: PARTIALLY FALSIFIED.** On `OOR-NewRepo CL`, `v1-I6b` missed both predicted ranges (`11.4%` R@10 vs `[12%, 25%]`; `0.0526` MRR@50 vs `[0.06, 0.14]`) and did not significantly beat `B0` ($\Delta\text{R@10} = +2.73\text{ pp}$, $p_2 = 0.1388$; $\Delta\text{MRR@50} = +0.0067$, $p_2 = 0.4884$). On `Strict-OOR CL`, `v1-I6b` and `B0` were indistinguishable ($p_2 = 0.9992$ MRR@50).
2. **Prediction 2 — Primary `v2-Frozen` Gains over `v1-I6b`: CONFIRMED ON ALL FOUR TARGETS.** Every pre-registered threshold was exceeded with two-sided $p_2 \le 0.0060$: `All-CL` `+4.95 pp` / `+0.0454` (target $\ge +3.5\text{ pp}$ / $+0.020$), `OOR-NewRepo CL` `+5.91 pp` / `+0.0455` (target $\ge +3.0\text{ pp}$ / $+0.015$), `All-Dist` `+4.45 pp` / `+0.0364` (target $\ge +3.5\text{ pp}$ / $+0.020$), and `Iso-CL` `+0.0746` MRR@50 (target $\ge +0.030$).
3. **Prediction 3 — Orthogonal Compounding (`A1`, `A2`, `v2-Frozen`): CONFIRMED FOR POINT ORDERING ON ALL-CL & ALL-DIST; NUANCED ON `v2` vs `A2` CROSS-LIBRARY MRR.** Both `A1` and `A2` strongly beat `v1-I6b`. `v2-Frozen` significantly beats `A1` on `All-CL` (`+3.22 pp` R@10, $p_2 = 0.0204$; `+0.0194` MRR@50, $p_2 < 0.0004$), `OOR-NewRepo CL` (`+3.64 pp`, $p_2 = 0.0008$; `+0.0203`, $p_2 < 0.0004$), and `All-Dist` (`+0.0136`, $p_2 < 0.0004$). Against `A2`, `v2-Frozen` significantly improves `All-CL R@10` (`+1.98 pp`, $p_2 = 0.0396$), `All-CL R@50` (`+5.69 pp`: `34.2%` vs `28.5%`), `v1-Legacy CL` (`+3.26 pp` R@10, $p_2 = 0.0308$; `+0.0096` MRR@50, $p_2 = 0.0164$), and `All-Dist MRR@50` (`+0.0104`, `0/5000`, $p_2 < 0.0004$), whereas on `All-CL MRR@50` (`+0.0032`, 95% CI `[-0.0077, +0.0115]`, $p_2 = 0.4896$) and `OOR-NewRepo CL MRR@50` (`-0.0021`, $p_2 = 0.8468$) the two systems tie within bootstrap noise while `v2-Frozen` expands Stage-1 top-50 recall (`+6.82 pp` R@50 on `OOR-NewRepo CL`, `+6.38 pp` on `Strict-OOR CL`).
4. **Prediction 4 — Exact Exported-Rank FP Hub Suppression (`1,462` Unique Test Queries): CONFIRMED.**
   - `v1-I6b` (`s1_rank`): `9,282` unique FP docs in top-10, top-10 FP hub sum = **`158`**, tiny (`raw_norm < 40`) hubs in top-10 = **`5 / 10`** (tie-range `[5, 7]` across documents tied at `freq = 13`).
   - `A2` (`s2_rank`): `11,097` unique FP docs, top-10 hub sum = **`87`**, tiny hubs = **`0 / 10`** (tie-range `[0, 0]` at `freq = 7`).
   - `v2-Frozen` (`s2_rank`): `10,682` unique FP docs (`+15.1%`), top-10 hub sum = **`96`** (**`-39.2%`**, surpassing `-30%`), tiny hubs = **`0 / 10`** (tie-range `[0, 0]` at `freq = 8`).

### 4.3 Fragment-Length Regime Check (Counter-Hypothesis Test)

Partitioning all `1,504` directional `cross_library` + `distant_same_lib` Test queries by `min(heb_a, heb_b)` (computed programmatically in `eval_bootstrap_v2.py`) confirms that additive L2 shrinkage ($\alpha = 100$) improves MRR@50 across every fragment-length regime:

| Minimum Pair Length (`heb` letters) | Test Directional Targets ($N$) | `v1-I6b` R@10 / MRR@50 | **`v2-Frozen` R@10 / MRR@50** | $\Delta$R@10 / $\Delta$MRR@50 |
|---|---:|---:|---:|---:|
| `< 100` letters | 190 | 8.4% / 0.0314 | **7.9% / 0.0494** | -0.5 pp / **+0.0181 (+57.6%)** |
| `100–399` letters | 652 | 9.8% / 0.0475 | **14.9% / 0.0920** | **+5.1 pp / +0.0445 (+93.8%)** |
| `400–799` letters | 396 | 19.9% / 0.0915 | **27.0% / 0.1288** | **+7.1 pp / +0.0373 (+40.8%)** |
| `>= 800` letters | 266 | 44.7% / 0.2528 | **48.1% / 0.2948** | **+3.4 pp / +0.0420 (+16.6%)** |

---

## 5. Limitations, Scope Boundaries, & Reproducibility

- **No physical join claims:** This study evaluates archive-scale textual candidate retrieval against catalogued PGP v1.3 joins; paleographic, codicological, and physical inspection remains essential for uncatalogued candidates.
- **Post-audit revision status:** As disclosed in `files/frozen_prediction_v2.md` §4, `v2.1` fixes shelfmark-resolver and evaluation defects caught during pre-signing audit after initial Test execution without altering any retrieval configuration or hyperparameter.
- **Residual OOR gap & `A2` parity on OOR MRR:** `OOR-NewRepo CL` (`17.3%` R@10, `0.0981` MRR@50) still trails `v1-Legacy CL` (`32.1%` R@10, `0.1582` MRR@50), and exact 216k CSLS (`A2`) accounts for most of the OOR MRR@50 gain while shrinkage (`A1`/`v2-Frozen`) drives the Stage-1 top-50 recall ceiling (`+5.7` to `+6.8 pp` R@50) and significant R@10 / distant-same-library gains.
- **Licensing & Data Provenance:** No PGP prose descriptions (`CC BY-NC 4.0`) or raw MiDRASH v0.8 HTR text are redistributed in this bundle. All code, ID-only query tables, pre-registered predictions + addendum, exact summary JSON, and programmatic figures are included under `files/`.
- **Clean-room reproduction (requires local MiDRASH v0.8 `Transcriptions.txt`, GenizahSearch `libraries.csv`, PGP v1.3 `documents.csv`, and `v1` `benchmark_splits.json` placed under `cairo-geniza/data/`):**
  ```sh
  # 1. Build audited v2.1 benchmark splits and query tables
  python files/build_benchmark_v2.py

  # 2. Compile C++20 retrieval engine and verify built-in dense-oracle self-test
  g++ -O3 -std=c++20 -fopenmp files/geniza_engine_v2.cpp -o cairo-geniza-v2/geniza_engine_v2.exe
  ./cairo-geniza-v2/geniza_engine_v2.exe --self-test

  # 3. Run full Dev + 5-system Test suite (~27 min total on 24 threads; Test alone ~16 min)
  python files/run_locked_test_v2.py --include-dev

  # 4. Reproduce Dev ablations, Test two-sided bootstrap + audits, and programmatic figure
  python files/eval_stage2_dev.py --s2 cairo-geniza-v2/dev_s2_alpha0.tsv
  python files/eval_stage2_dev.py --s2 cairo-geniza-v2/dev_s2_a100_bg2048.tsv
  python files/eval_bootstrap_v2.py --out files/test_results_v2_summary.json
  python files/make_figure_v2.py
  ```
