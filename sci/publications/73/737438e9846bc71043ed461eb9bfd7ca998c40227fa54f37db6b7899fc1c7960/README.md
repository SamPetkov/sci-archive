# Hubness-Squared Exact 216,911-Record 2-Hop Archive Graph Diffusion Improves Out-of-Repository and Isolated Cairo Geniza Join Retrieval Across 16 Repositories

## 1. Executive Summary & Contributions

In prior work (`sha256:54bc7476a2c498d7d0258d39014c2910848f6385e9c8f31817b3fb7ada2c810f`, hereafter `v2-Frozen`), we established an audited 10-repository zero-leakage benchmark over all `948,549` machine-read pages (`216,911` NLI records) of MiDRASH v0.8 and showed that additive L2 norm shrinkage ($\alpha = 100$, `bg = 2,048`) paired with exact 216,911-record 1-hop multiplicative hubness re-ranking $\tilde{s}_{100}(q, c) / (\tilde{r}_{20}^{\mathrm{exact}}(c) + 0.10)$ over Stage-1 top-50 candidates substantially outperformed `v1-I6b` (`2bc80f3f`). Yet `v2-Frozen` left two open challenges: (i) hard out-of-repository cross-library joins (`OOR-NewRepo CL`: `17.3%` R@10, `27.3%` R@50, `0.0981` MRR@50) still trailed legacy collections (`v1-Legacy CL`: `32.1%` R@10, `0.1582` MRR@50), and (ii) purely 1-hop lexical similarity misses physically joined leaves that share few direct words yet occupy the same archival neighborhood of codices, scribes, and formularies—while naively expanding the Stage-2 pool from `50` to `200` admits additional archive hubs.

This contribution (`Cairo Geniza v3`, keeping the `v2.1-audited` locked benchmark `benchmark_splits_v2.json` 100% untouched and freezing all hyperparameters on Dev in [frozen_prediction_v3.md](files/frozen_prediction_v3.md) prior to one-shot Test execution) delivers four verified results:

1. **Systematic Dev Falsification of Lexical Relaxations & Feature/Heuristic Trade-offs (`12` Stage-1 + `2` Stage-2 Ablations):** Testing `12` Stage-1 variants strictly on `v2.1` Dev (`1,440` queries) shows that relaxing Hebrew orthographic exactness (`htrfold` visual letter classes: `-6.0 pp` CL R@50; gapped `skip5` 5-grams: `-6.8 pp`) severely harms retrieval because triliteral Semitic roots create pervasive cross-word collisions. Tightening `df_cap` (`0.01`), increasing `idf_pow` (`1.5`/`2.0`), binary TF, BM25 TF, and character 6-grams (`c6`) also degrade Dev cross-library metrics. Adjacent word bigrams (`word_c4_c5_w2`, `58.2M` vs `10.4M` unique features) achieved higher Dev Stage-2 cross-library `R@50` (`All-CL 44.03%` vs `42.74%`, `Iso-CL 52.08%` vs `47.92%`, identical `R@10`) and slightly higher `All-Dist MRR@50` (`+0.0037`), while trailing `word_c4_c5` on every Dev cross-library `MRR@50` metric (`Iso-CL 0.2872` vs `0.3087`, `All-CL 0.1323` vs `0.1349`, `OOR-CL Dev 0.1272` vs `0.1322`) and Dev unlabelled hub sum (`92` vs `90`) at `5.6x` vocabulary size and `4x` DF-table RAM. In Stage 2, both exact page-level max cosine (`page_max_cos`) and archive-wide reverse rank (`rev_rank`) degrade Dev cross-library MRR@50. Stage 1 therefore remains identical to `v2-Frozen` (`word_c4_c5`, `alpha = 100`, `bg = 2,048`).
2. **Single-Query-Invariant Hubness-Squared 2-Hop Archive Graph Diffusion (`v3-Frozen`):** Expanding the Stage-2 shortlist from `50` to `200`, extracting the `n_u` unique query+candidate vectors, and streaming all `216,911` MiDRASH v0.8 records **once** in Pass 4 (`483.0 s` end-to-end / `305.1 s` Pass 4 on `1,462` Test queries, `96,440` unique vectors, `100%` query-batch independent) yields exact 216,911-record top-20 archive neighbor sets $N_{20}^{\mathrm{exact}}(q)$ and $N_{20}^{\mathrm{exact}}(c)$ for every query and candidate. On locked Test (`test_s2_T7_v3Frozen.tsv`), non-circular shared-neighbor cosine $\mathrm{gcos}_2^{\mathrm{exact}}(q, c)$ (strictly excluding $q$ and $c$) shows sharp out-of-sample separation: median **`0.4490`** (`p75 = 0.7668`, median `9` shared archive neighbors) on multi-fragment cross-library joins and **`0.2342`** (`p75 = 0.3778`, median `4` shared neighbors) on `v2`-relative isolated 2-fragment joins, vs **`0.0000`** (`p75 = 0.1357`, median `0`) on unlabelled top-200 candidates. To harvest 2-hop bridges while damping dense liturgical/biblical hubs, `v3-Frozen` uses stronger inverse-squared hubness attenuation on the 2-hop term (selected on Dev):
   $$\mathrm{score}_{\mathrm{v3}}(q, c) = \frac{\tilde{s}_{100}(q, c)}{\bigl(\tilde{r}_{20}^{\mathrm{exact}}(c) + 0.10\bigr)^{1.3}} \;+\; 0.005\,\frac{\mathrm{gcos}_2^{\mathrm{exact}}(q, c)}{\bigl(\tilde{r}_{20}^{\mathrm{exact}}(c) + 0.10\bigr)^{2.0}}.$$
3. **Locked One-Shot `v2.1` Test Gains, Expanded-Label Sensitivity, & Exact Unlabelled Hub Suppression (`5,000`-Resample Two-Sided Cluster Bootstrap, Unadjusted):** Evaluated one-shot against published `T4_v2Frozen` (`54bc7476`), `T5_v3_pool` (`p200` ratio only), and `T6_v3_pow` (`p200`, $p = 1.3$ hubness only); zero opposite-tail resamples are reported explicitly as `0/5000` (finite-sample $p_{+1} = 2/(B+1) = 0.00040$):
   - **`OOR-NewRepo CL` (`220` dir., $M=47$):** **MRR@50 `+23.3%`** (`0.0981` $\to$ `0.1210`, $p_2 = 0.0036$, $p_{+1} = 0.0040$, exact sign test $p = 0.0266$; **`+130.0%` vs `v1-I6b`**, `0/5000`), **R@10 `+3.64 pp`** (`17.3%` $\to$ `20.9%`, $p_2 = 0.0020$, exact sign test `7+/0-`, $p = 0.0156$), **R@50 `+5.00 pp`** (`27.3%` $\to$ `32.3%`, $p_2 = 0.0008$, exact sign test `9+/0-`, $p = 0.0039$). In an exploratory marginal contrast, `v3-Frozen` also beats hubness-only `T6_v3_pow` (`0.1039`) by **`+0.0171` MRR@50 (`p_2 = 0.0040`, exact sign test `15+/3-`, $p = 0.0075$)**.
   - **`Strict-OOR CL` (`94` dir., $M=34$):** **R@10 `+4.26 pp`** (`24.5%` $\to$ `28.7%`, $p_2 = 0.0292$; exact sign test `4+/0-`, $p = 0.1250$), **R@50 `+6.38 pp`** (`35.1%` $\to$ `41.5%`, $p_2 = 0.0080$; exact sign test `5+/0-`, $p = 0.0625$), **MRR@50 `+22.7%`** (`0.1361` $\to$ `0.1670`, $p_2 = 0.0604$; `+134.9%` vs `v1-I6b`, `0/5000`).
   - **Isolated CL (`v2`-relative `58` joins & expanded-label sensitivity `56` joins):** Two of the `58` `v2`-relative isolated Test joins (`T-S 8.153 + BL OR 12299.15` connecting to `NLI 577.6/9`, and `BL OR 12369.11 + AIU VII.D.99` connecting to `Yevr. II A 1292`) gain a third catalogued fragment in the expanded 16-repository catalogue. Under the frozen `v2`-relative definition (`N = 58`), `MRR@50` rises **`+16.6%`** (`0.2116` $\to$ `0.2468`, $p_2 = 0.0080$, $p_{+1} = 0.0084$) and `R@50` rises `+6.90 pp` (`39.7%` $\to$ `46.6%`, bootstrap $p_2 = 0.0328$, exact paired sign test on `4+/0-` discordant clusters $p = 0.1250$); `Iso-CL OOR` (`N = 31`) rises `+24.0%` in `MRR@50` (`0.2139` $\to$ `0.2653`, $p_2 = 0.0060$). Excluding those two joins (**expanded-label sensitivity**), `MRR@50` gains hold cleanly (**`Iso-CL Expanded`, `N = 56`: `0.2102` $\to$ `0.2463`, `+17.2%`, 95% CI `[+0.0065, +0.0717]`, $p_2 = 0.0100$, $p_{+1} = 0.0104$**; `R@50 39.3% -> 44.6%`, `+5.36 pp`, $p_2 = 0.0836$, sign test `3+/0-` $p = 0.2500$; **`Iso-CL OOR Expanded`, `N = 29`: `0.2114` $\to$ `0.2655`, `+25.6%`, 95% CI `[+0.0062, +0.1098]`, $p_2 = 0.0100$**, `R@50 41.4% -> 41.4%`).
   - **`All-CL` (`404` dir., $M=85$) & `All-Dist` (`1,100` dir., $M=221$):** `All-CL R@50` jumps **`+5.45 pp`** (`34.2%` $\to$ `39.6%`, `0/5000`, $p_{+1} = 0.00040$, sign test `16+/1-`, $p = 0.00028$; vs `T5_v3_pool` `+2.97 pp`, $p_2 = 0.0096$) and `All-CL MRR@50` rises `0.1255` $\to$ `0.1372` (`+9.3%`, $p_2 = 0.1248$ vs `T4`; exploratory `T7 vs T6` `+0.0117`, $p_2 = 0.0056$). On `All-Dist`, **R@10 `+2.09 pp`** (`22.7%` $\to$ `24.8%`, `0/5000`, sign test `18+/3-`, $p = 0.00149$) and **R@50 `+3.82 pp`** (`31.7%` $\to$ `35.5%`, `0/5000`, sign test `30+/3-`, $p = 10^{-6}$), while `All-Dist MRR@50` (`+0.0034`, $p_2 = 0.4920$) **misses** its pre-registered `+0.005 / p2 < 0.05` threshold.
   - **Further Unlabelled Top-10 Hub Suppression Below `v2-Frozen`:** While naive `Pool-200` (`T5_v3_pool`) raised top-10 unlabelled hub hits slightly (`96` $\to$ `97` frozen; `93` $\to$ `94` expanded), `v3-Frozen` cuts top-10 unlabelled hub sum by **`-24.0%` under frozen `v2` labels** (`96` $\to$ **`73`**, `-53.8%` vs `v1-I6b`, `0/10` tiny, `10,682 -> 10,818` unique unlabelled docs) and by **`-22.6%` under expanded `v2` $\cup$ `v3` labels** (`93` $\to$ **`72`**, `0/10` tiny, `10,678 -> 10,814` unique unlabelled docs; `16 T4`, `16 T5`, and `12 T7` top-10 hits are positives in the expanded external benchmark).
4. **Audited Zero-Dev-Leakage 6-New-Repository External Holdout (`16` Mapped Repositories Total):** Extending our numeric-boundary-preserving, catalog-wide unique resolvers ([build_external_holdout_v3.py](files/build_external_holdout_v3.py)) to **6 repositories never mapped in `v1`/`v2.1`** (`RNL` Firkovich, `Strasbourg` BNUS, `NLI`, `Vienna` ONB Rainer, `Geneva`, `HUC`) plus `CUL Or.1081` and `Manchester JRL C/Gaster`—and strictly excluding every component touching any `v2.1` Dev record in the unified `v2` $\cup$ `v3` leakage graph—yields `65` zero-Dev-leakage new pairs (`130` directional targets, `88` unique NLIs, `30` components; `37` CL pairs = `74` directional targets; `34` strictly external pairs across `23` components touching neither `v2.1` Dev nor Test). Zero-shot `E7_v3Frozen` significantly beats `E1_v1I6b` on `MRR@50` across every slice (`Ext-All-CL` `0.1626` $\to$ `0.2233`, **`+37.35%`**, `0/5000`, $p_{+1} = 0.00040$, sign test `7+/0-`, $p = 0.0156$; `Ext-Iso-CL` `0.1141` $\to$ `0.2412`, **`+111.3%`**, $p_2 = 0.0132$; `Ext-StrictExt-CL` `0.0852` $\to$ `0.1591`, **`+86.7%`**, $p_2 = 0.0132$), **fails** its pre-registered `E7 vs E1 Ext-All-CL R@10 >= +5.0 pp` threshold (`-4.05 pp`, $p_2 = 0.6476$, marked **FALSIFIED**), and improves point `R@50` and `MRR@50` over `E4_v2Frozen` on all five slices (`Ext-All-CL`: `+4.05 pp` R@50, `+12.7%` MRR@50; `Ext-Iso-CL`: `+20.0 pp` R@50, **`+52.3%`** MRR@50; `Ext-StrictExt-CL`: `+15.0 pp` R@50, **`+36.4%`** MRR@50; individual `v3 vs v2` tests are non-significant at $M = 10\text{--}30$). No physical join is claimed.

---

## 2. Zero-Dev-Leakage 6-New-Repository External Holdout Construction

To test whether `v3-Frozen` generalizes beyond the 10 repositories of `v2.1` (`AIU, BL, CUL, Freer, HAS, JTS, Katz, Manchester, Mosseri, Oxford`), [build_external_holdout_v3.py](files/build_external_holdout_v3.py) leaves `cairo-geniza-v2/data/benchmark_splits_v2.json` completely unmodified and adds audited, numeric-boundary-preserving resolvers for:
- **6 previously unmapped repositories:** Russian National Library (`RNL`: Firkovich `Yevr.` / `Yevr.-Arab.` $\leftrightarrow$ `EVR` / `EVR ARAB`), National and University Library of Strasbourg (`Strasbourg`: `Stras. NNNN/NN` $\leftrightarrow$ `Ms. NNNN.NN`), National Library of Israel (`NLI`: `NLI 577...` $\leftrightarrow$ `Ms. Heb. 577...=4`), Austrian National Library (`Vienna`: `PER H N` $\leftrightarrow$ `Rainer Collection H N`), Library of Geneva (`Geneva`: `Geneva N` $\leftrightarrow$ `Ms. gen N`), and Hebrew Union College (`HUC`: `HUC N` $\leftrightarrow$ `Ms. N`).
- **2 newly resolved sub-collections:** `CUL Or.1081` (extending `v2.1`'s `Or.1080`) and `Manchester JRL C` + `JRL Gaster` (extending `v2.1`'s `JRL A/B`).

Every resolution enforces strict anti-conflation invariants verified by built-in regression unit tests: `?` rejection, digit-boundary and symmetric numeric parenthetical-qualifier preservation (e.g., `JRL Gaster heb. ms 1636/14 (1)` vs `(2)` remain distinct), explicit repository context for bare numeric forms (`4110/38` generates no unhinted repository-specific keys) and incompatible library-hint rejection, catalog-wide uniqueness over all `255k` rows of `libraries.csv` **before** filtering to MiDRASH-present NLIs, multi-key agreement, and same-alias symmetric integer-token matching. The leakage graph unions **all frozen `v2.1` edges with all newly resolved `v3` edges** so zero predecessor edges are lost; any component touching any `v2.1` Dev NLI is discarded (`0` Dev leakage), and exported holdout pairs are restricted to newly resolved pairs invoking at least one of the 8 new `v3` repository/sub-collection resolvers, using the exact `v2.1` minimum endpoint page-gap definition and shared stratum classifier (`> 1000` distant, `> 100` mid, `<= 100` neighbour; `4` strictly external `distant_same_lib` pairs):

| External Holdout Slice (`0` Dev Overlap) | Pairs | Directional Targets | Clusters ($M$) | Repositories Represented |
|---|---:|---:|---:|---|
| **Ext-All-Pairs** (all new `v3`-rule pairs not in `v2.1`) | 65 | 130 | 30 | 13 (`CUL, Strasbourg, Manchester, AIU, NLI, RNL, Mosseri, JTS, BL, HUC, Vienna, Geneva, Oxford`) |
| **Ext-All-CL** (cross-library subset) | 37 | 74 | 16 | 15 CL repo pairs (top: `CUL<->Strasbourg` 12, `CUL<->Manchester` 4, `AIU<->CUL` 4, `CUL<->NLI` 3, `CUL<->JTS` 3, `CUL<->HUC` 2, plus `BL<->RNL`, `AIU<->RNL`, `Mosseri<->Vienna`, `Geneva<->Mosseri`, `Mosseri<->NLI`, `BL<->NLI`, `JTS<->Strasbourg`, `CUL<->Mosseri`, `Manchester<->Oxford`) |
| **Ext-Iso-CL** (isolated `comp_size == 2` CL) | 10 | 10 joins | 10 | Strictly 2-fragment cross-library joins |
| **Ext-StrictExt-All** (touches neither `v2.1` Dev nor Test) | 34 | 68 | 23 | 10 (`CUL, Geneva, JTS, Manchester, Mosseri, NLI, Oxford, RNL, Strasbourg, Vienna`; 10 CL, 4 DSL, 3 Mid, 17 Neigh) |
| **Ext-StrictExt-CL** (strictly external CL) | 10 | 20 | 10 | Strictly external cross-library components |

---

## 3. Method: Dev-Only Falsification & Hubness-Squared 2-Hop Archive Graph Diffusion

### 3.1 Systematic Dev-Only Stage-1 Ablations (`1,440` Dev Queries, `v2.1` Dev Split)

All `12` Stage-1 lexical and term-weighting variants were run strictly on `v2.1` Dev via [run_dev_stage1_v3.py](files/run_dev_stage1_v3.py) (with `keep_top = 250`, `csls = 0.5`, `bg = 2,048`):

| Dev Stage-1 Run (No Stage 2, Exact `v2.1` Dev) | Unique Feats | Iso-CL (48) R@10 / MRR@50 | All-CL (620) R@10 / R@50 / R@200 / MRR@50 | All-Dist (956) R@10 / R@50 / MRR@50 | Dev Verdict |
|---|---:|---:|---:|---:|---|
| **`S1_v2_base` (`word_c4_c5`, log TF, df05, `a=100`)** | **10.4M** | **41.7% / 0.2575** | **24.2% / 38.1% / 46.8% / 0.1120** | **21.3% / 34.0% / 0.1133** | **Retained** |
| `S1_w2` (`+` adjacent word bigrams, `a=120`) | 58.2M | 39.6% / 0.2630 | 24.7% / 38.4% / 47.7% / 0.1113 | 21.3% / 34.8% / 0.1159 | Tested in Stage 2 (won R@50, lost CL MRR) |
| `S1_tf_bm25` (`BM25 k1=1.2`) | 10.4M | 35.4% / 0.2347 | 22.9% / 37.3% / 45.0% / 0.1104 | 20.8% / 33.2% / 0.1157 | Degraded CL |
| `S1_tf_binary` (binary TF) | 10.4M | 31.2% / 0.2269 | 22.6% / 36.3% / 45.3% / 0.1089 | 20.3% / 32.7% / 0.1131 | Degraded CL |
| `S1_c6` (`+` line char 6-grams, `a=130`) | 44.7M | 41.7% / 0.2373 | 24.7% / 37.3% / 46.6% / 0.1084 | 20.2% / 33.5% / 0.1114 | Degraded Iso-CL & Dist |
| `S1_w2_c6` (`+` `w2` + `c6`, `a=140`) | 92.5M | 41.7% / 0.2279 | 24.8% / 37.9% / 46.9% / 0.1092 | 20.5% / 33.9% / 0.1118 | Degraded Iso-CL & MRR |
| `S1_idf15_df02` (`idf^1.5`, `df02`, `a=280`) | 10.4M | 33.3% / 0.2335 | 21.8% / 35.3% / 45.2% / 0.1020 | 20.2% / 31.9% / 0.1081 | Degraded all |
| `S1_df01_idf10` (`df_cap=0.01`) | 10.4M | 35.4% / 0.2096 | 22.4% / 34.0% / 43.4% / 0.0983 | 18.5% / 31.1% / 0.0974 | Degraded all |
| `S1_idf20_df02` (`idf^2.0`, `df02`, `a=750`) | 10.4M | 29.2% / 0.2103 | 20.3% / 34.5% / 44.8% / 0.0967 | 18.5% / 31.4% / 0.1013 | Degraded all |
| `S1_htrfold_neg` (HTR visual letter folding) | 4.3M | 35.4% / 0.2353 | 21.0% / 32.1% / 40.0% / 0.0957 | 18.2% / 28.0% / 0.1012 | Strong negative (triliteral collision) |
| `S1_skip5` (gapped 5-grams, `a=160`) | — | 37.5% / 0.2249 | 22.4% / 31.3% / 39.0% / 0.1003 | 18.3% / 29.1% / 0.0972 | Strong negative |
| `S1_w2_skip5` (`w2` + gapped 5-grams, `a=180`) | — | 35.4% / 0.2235 | 22.3% / 31.9% / 39.4% / 0.1012 | 18.7% / 29.7% / 0.1002 | Strong negative |

Testing `word_c4_c5_w2` (`a=120`) inside full Stage-2 `p200` diffusion on Dev (`eval_stage2_dev_v3.py`) showed a clear recall-vs-MRR trade-off: `word_c4_c5_w2` achieved higher Dev Stage-2 cross-library `R@50` (`All-CL 44.03%` vs `42.74%`, `Iso-CL 52.08%` vs `47.92%`, identical `R@10`: `28.55%` and `41.67%`), whereas `word_c4_c5` (`a=100`) beat `word_c4_c5_w2` on **every Dev cross-library `MRR@50` metric** (`Iso-CL 0.3087` vs `0.2872`, `All-CL 0.1349` vs `0.1323`, `OOR-CL Dev 0.1322` vs `0.1272`) and Dev unlabelled hub sum (`90` vs `92`) at `5.6x` smaller vocabulary and `4x` lower DF-table RAM. Because MRR@50 and memory efficiency were prioritized during Dev selection, `word_c4_c5` was retained.

### 3.2 Exact 216,911-Record 2-Hop Archive Graph Diffusion ([geniza_engine_v3.cpp](files/geniza_engine_v3.cpp))

In `geniza_engine_v3.cpp` (24-thread C++20 with explicit-occupancy `FlatMap64` 80% load guard, bit-symmetric `double` dot products, deterministic tie-breaking, non-contiguous NLI rejection, cross-pass record/page count verification, output-stream error checks, and a built-in 26-record production-path dense-oracle `--self-test` verifying $>20$-neighbor truncation, boundary ties, zero vectors, endpoint-only overlap, single/batched/reordered and 1/2/4-thread bit-exact invariance, and malformed-corpus rejection):
1. Stage 1 retrieves the top `250` positive-overlap candidates per query using `v2-Frozen`'s exact regularized representation ($\alpha = 100$, `bg = 2,048`, `csls = 0.5`).
2. Stage 2 performs a subset-extraction corpus scan to load the sparse vectors for $\mathcal{U} = \mathcal{Q} \cup \bigcup_{q \in \mathcal{Q}} C_1^{200}(q)$ (`93,850` unique archive records on Dev; `96,440` on Test), builds a single CSR index over $\mathcal{U}$, and then executes **one streaming pass (Pass 4)** over all `216,911` MiDRASH v0.8 records (`305.1 s` Pass 4 / `483.0 s` end-to-end on Test) to compute, for every $u \in \mathcal{U}$, its **exact** archive-wide top-20 neighbor list $N_{20}^{\mathrm{exact}}(u) = \{(d_i, \tilde{s}_{100}(u, d_i))\}_{i=1}^{20}$ over all `216,910` other records $d \ne u$.
3. Because $N_{20}^{\mathrm{exact}}(q)$ and $N_{20}^{\mathrm{exact}}(c)$ are computed against the **full archive** (never restricted to the query batch), every query's ranked list is **100% single-query invariant** and uses zero join labels. For each candidate $c \in C_1^{200}(q)$, we form the non-circular 2-hop shared-neighbor cosine strictly excluding direct self-edges $q$ and $c$:
   $$\mathrm{gcos}_2^{\mathrm{exact}}(q, c) = \frac{\sum_{d \in (N_{20}^{\mathrm{exact}}(q)\setminus\{c\}) \cap (N_{20}^{\mathrm{exact}}(c)\setminus\{q\})} \tilde{s}_{100}(q, d)\,\tilde{s}_{100}(c, d)}{\|\mathbf{w}_q^{(c)}\|_2 \, \|\mathbf{w}_c^{(q)}\|_2},$$
   where $\mathbf{w}_q^{(c)}$ is the vector of similarities on $N_{20}^{\mathrm{exact}}(q)\setminus\{c\}$ (and symmetrically for $\mathbf{w}_c^{(q)}$).
4. **Empirical hubness-squared damping:** With $D(c) = \tilde{r}_{20}^{\mathrm{exact}}(c) + 0.10$, Dev tuning favored stronger inverse-power attenuation on the 2-hop term ($q = 2.0$) than on the 1-hop term ($p = 1.3$): a dense archive hub (`r_20 = 0.25 -> D(c)^{-2} = 8.2`) is attenuated by `7.2x` relative to a rare codex leaf (`r_20 = 0.03 -> D(c)^{-2} = 59.2`) on the 2-hop bonus, reversing the hub inflation introduced by expanding the Stage-2 pool from `50` to `200`.

### 3.3 Dev Stage-2 Ablation Ladder (`v2.1` Dev, 1,440 Unique Queries, Frozen Before Test)

| Dev Configuration (Exact `v2.1` Strata) | Iso-CL (48) R@10 / MRR@50 | Iso-Dist (148) R@10 / MRR@50 | All-CL (620) R@10 / R@50 / MRR@50 | OOR-CL Dev (276) R@10 / R@50 / MRR@50 | All-Dist (956) R@10 / R@50 / MRR@50 | Dev Top-10 Unlabelled Hubs (tiny) |
|---|---:|---:|---:|---:|---:|---:|
| `D4_v2Frozen` (`p50`, `ratio`) | 41.7% / 0.2959 | 33.1% / 0.2253 | 27.4% / 38.1% / 0.1269 | 26.4% / 33.0% / 0.1204 | 24.2% / 34.0% / 0.1294 | 100 (0/10) |
| `D5_pool200` (`p200`, `ratio`) | 43.8% / 0.2985 | 32.4% / 0.2266 | 27.6% / 40.8% / 0.1282 | 26.8% / 34.8% / 0.1216 | 24.4% / 36.1% / 0.1314 | 114 (0/10) |
| `D6_pow13` (`p200`, $p=1.3, \gamma=0$) | 41.7% / 0.3009 | 33.8% / 0.2199 | 27.1% / 41.5% / 0.1306 | 26.1% / 35.5% / 0.1248 | 25.1% / 36.6% / 0.1335 | 101 (0/10) |
| **`D7_v3Frozen` (`p200`, `v3_diff`)** | **41.7% / 0.3087** | **35.8% / 0.2282** | **28.5% / 42.7% / 0.1349** | **28.3% / 37.3% / 0.1322** | **26.3% / 38.4% / 0.1394** | **90 (0/10)** |

---

## 4. Locked One-Shot Test & 6-New-Repo External Holdout Results

All six frozen runs (`E1_v1I6b`, `E4_v2Frozen`, `E7_v3Frozen`, `T5_v3_pool`, `T6_v3_pow`, `T7_v3Frozen`) were executed once via [run_locked_test_v3.py](files/run_locked_test_v3.py) after freezing [frozen_prediction_v3.md](files/frozen_prediction_v3.md), and evaluated head-to-head against published `T0_B0`, `T1_v1I6b`, and `T4_v2Frozen` with strict `ValueError` validation (verified under `python -O`), **two-sided** 5,000-resample paired connected-component cluster bootstrap (reporting empirical tail counts, finite-sample $p_{+1} = 2(\min(n_{\le 0}, n_{\ge 0})+1)/(B+1)$, and exact two-sided binomial sign tests on discordant clusters; no family-wise multiplicity adjustment across strata) via [eval_bootstrap_v3.py](files/eval_bootstrap_v3.py) and [test_results_v3_summary.json](files/test_results_v3_summary.json).

![Cairo Geniza v3 Locked Test & 6-New-Repository External Holdout Results](files/fig_geniza_v3.png)

### 4.1 Locked `v2.1` Test Benchmark (`1,462` Unique Queries, `4,116` Directional Targets)

Zero opposite-tail resamples out of `5,000` are reported as `0/5000` ($p_{+1} = 0.00040$). `MRR@100` (where `T4` leaves ranks 51–100 from Stage 1 untouched while `T5`/`T6`/`T7` re-rank positions 1–200) is stored in `test_results_v3_summary.json` and differs from `MRR@50` by at most `0.0015` on `v2.1` Test (`0.001667` across all Test and External slices).

| Stratum (Clusters $M$) | `v1-I6b` R@10 / R@50 / MRR@50 | `T4_v2Frozen` R@10 / R@50 / MRR@50 | `T5_v3_pool` R@10 / R@50 / MRR@50 | `T6_v3_pow` R@10 / R@50 / MRR@50 | **`T7_v3Frozen`** R@10 / R@50 / MRR@50 | `v3` vs `v2` $\Delta$R@50 [95% CI] ($p_2$ / sign $p$) | `v3` vs `v2` $\Delta$MRR@50 [95% CI] ($p_2$) | `v3` vs `T6_pow` $\Delta$MRR@50 ($p_2$) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Iso-CL (`v2`-rel., 58, $M=58$)** | 24.1% / 34.5% / 0.1370 | 36.2% / 39.7% / 0.2116 | 36.2% / 41.4% / 0.2124 | 36.2% / 43.1% / 0.2337 | **34.5% / 46.6% / 0.2468** | **+6.90 pp** [+1.72, +13.79] ($0.0328$ / sign $0.125$) | **+0.0352** [+0.0075, +0.0696] ($0.0080$) | +0.0131 ($0.2544$) |
| **Iso-CL Expanded (56, $M=56$)** | 23.2% / 33.9% / 0.1330 | 35.7% / 39.3% / 0.2102 | 35.7% / 41.1% / 0.2111 | 35.7% / 42.9% / 0.2332 | **33.9% / 44.6% / 0.2463** | +5.36 pp [+0.00, +12.50] ($0.0836$ / sign $0.250$) | **+0.0360** [+0.0065, +0.0717] ($0.0100$) | +0.0131 ($0.2736$) |
| **Iso-CL OOR (`v2`-rel., 31, $M=31$)** | 22.6% / 35.5% / 0.1223 | 35.5% / 41.9% / 0.2139 | 35.5% / 41.9% / 0.2140 | 35.5% / 41.9% / 0.2465 | **35.5% / 45.2% / 0.2653** | +3.23 pp [+0.00, +9.68] ($0.6976$ / sign $1.000$) | **+0.0514** [+0.0065, +0.1043] ($0.0060$) | +0.0188 ($0.0860$) |
| **Iso-CL OOR Exp (29, $M=29$)** | 20.7% / 34.5% / 0.1149 | 34.5% / 41.4% / 0.2114 | 34.5% / 41.4% / 0.2116 | 34.5% / 41.4% / 0.2460 | **34.5% / 41.4% / 0.2655** | +0.00 pp [+0.00, +0.00] ($1.000$ / sign $1.000$) | **+0.0541** [+0.0062, +0.1098] ($0.0100$) | +0.0195 ($0.0876$) |
| **Iso-Dist (151, $M=151$)** | 23.2% / 29.8% / 0.1554 | 27.2% / 33.1% / 0.2209 | 27.2% / 35.1% / 0.2270 | 27.8% / 35.8% / 0.2288 | **27.8% / 36.4% / 0.2279** | +3.31 pp [+0.00, +6.62] ($0.0672$ / sign $0.146$) | +0.0070 [-0.0124, +0.0284] ($0.5200$) | -0.0009 ($0.8780$) |
| **All-CL (404 dir., $M=85$)** | 19.1% / 28.5% / 0.0801 | 24.0% / 34.2% / 0.1255 | 24.0% / 36.6% / 0.1266 | 24.3% / 38.1% / 0.1255 | **24.5% / 39.6% / 0.1372** | **+5.45 pp** [+2.98, +8.38] (`0/5000` / $0.00028$) | +0.0117 [-0.0043, +0.0255] ($0.1248$) | **+0.0117** ($0.0056$)$^\dagger$ |
| **OOR-NewRepo CL (220, $M=47$)** | 11.4% / 20.5% / 0.0526 | 17.3% / 27.3% / 0.0981 | 17.7% / 30.0% / 0.1002 | 18.6% / 31.8% / 0.1039 | **20.9% / 32.3% / 0.1210** | **+5.00 pp** [+2.50, +7.85] ($0.0008$ / $0.0039$) | **+0.0228** [+0.0081, +0.0373] ($0.0036$) | **+0.0171** ($0.0040$)$^\dagger$ |
| **Strict-OOR CL (94, $M=34$)** | 16.0% / 28.7% / 0.0711 | 24.5% / 35.1% / 0.1361 | 25.5% / 39.4% / 0.1400 | 25.5% / 40.4% / 0.1429 | **28.7% / 41.5% / 0.1670** | **+6.38 pp** [+2.00, +12.79] ($0.0080$ / $0.0625$) | +0.0309 [-0.0017, +0.0591] ($0.0604$) | +0.0241 ($0.0608$)$^\dagger$ |
| **v1-Legacy CL (184, $M=47$)**$^\dagger$ | 28.3% / 38.0% / 0.1129 | 32.1% / 42.4% / 0.1582 | 31.5% / 44.6% / 0.1581 | 31.0% / 45.7% / 0.1514 | **28.8% / 48.4% / 0.1566** | **+5.98 pp** [+1.74, +11.34] ($0.0024$ / $0.0391$) | -0.0016 [-0.0251, +0.0204] ($0.9688$) | +0.0052 ($0.3416$) |
| **All-Dist (1,100, $M=221$)** | 18.3% / 28.6% / 0.0982 | 22.7% / 31.7% / 0.1347 | 23.2% / 34.5% / 0.1368 | 23.8% / 34.8% / 0.1357 | **24.8% / 35.5% / 0.1381** | **+3.82 pp** [+2.14, +5.94] (`0/5000` / $10^{-6}$) | +0.0034 [-0.0064, +0.0140] ($0.4920$) | +0.0023 ($0.4960$) |
| **All-Mid (122, $M=50$)**$^\dagger$ | 16.4% / 29.5% / 0.1011 | 21.3% / 35.2% / 0.1253 | 23.0% / 37.7% / 0.1299 | 22.1% / 36.9% / 0.1288 | **24.6% / 36.9% / 0.1357** | +1.64 pp [-3.18, +7.26] ($0.6360$ / $1.000$) | +0.0104 [-0.0077, +0.0283] ($0.2364$) | +0.0069 ($0.0808$) |
| **All-Neigh (2,490, $M=283$)**$^\dagger$ | 11.8% / 23.3% / 0.0554 | 16.4% / 27.1% / 0.0813 | 16.7% / 28.5% / 0.0824 | 16.9% / 28.3% / 0.0850 | **17.3% / 29.2% / 0.0907** | **+2.05 pp** [+0.17, +5.54] ($0.0260$ / $0.00012$) | **+0.0094** [+0.0046, +0.0203] (`0/5000`) | **+0.0058** (`0/5000`) |

*Note:* $^\dagger$ denotes unadjusted exploratory comparisons not pre-registered as primary thresholds in `frozen_prediction_v3.md`. Full empirical tail counts (`n_le0`, `n_ge0`), finite-sample $p_{+1}$, and exact discordant-cluster counts are stored in `files/test_results_v3_summary.json`.

**Key Recall@10 significance (`v3-Frozen` vs `v2-Frozen`):** `OOR-NewRepo CL` **`+3.64 pp`** `[+1.50, +5.91]` ($p_2 = 0.0020$, $p_{+1} = 0.0024$, sign test `7+/0-` $p = 0.0156$; vs `T5_pool` `+3.18 pp`, $p_2 = 0.0372$); `Strict-OOR CL` **`+4.26 pp`** `[+1.00, +8.82]` ($p_2 = 0.0292$, sign test `4+/0-` $p = 0.1250$); `All-Dist` **`+2.09 pp`** `[+0.92, +3.57]` (`0/5000`, $p_{+1} = 0.00040$, sign test `18+/3-` $p = 0.00149$; vs `T5_pool` `+1.64 pp`, $p_2 = 0.0140$); `All-Neigh`$^\dagger$ **`+0.96 pp`** `[+0.30, +2.28]` ($p_2 = 0.0032$).

**Conventional per-source-query first-relevant metrics (`R@10` / `MRR@50`, one score per unique source NLI):**
- `OOR-NewRepo CL` (`138` unique queries): `T0` `13.0% / 0.0705`, `v1-I6b` `15.9% / 0.0767`, `v2-Frozen` `24.6% / 0.1429`, `T5_pool` `25.4% / 0.1464`, `T6_pow` `26.1% / 0.1504`, **`v3-Frozen` `29.7% / 0.1774`** (`+24.1%` over `v2-Frozen`).
- `Strict-OOR CL` (`75` unique queries): `v2-Frozen` `29.3% / 0.1670` $\to$ **`v3-Frozen` `34.7% / 0.2065`** (`+23.7%`).
- `All-CL` (`241` unique queries): `v2-Frozen` `33.6% / 0.1853` $\to$ **`v3-Frozen` `33.6% / 0.2023`** (`+9.2%`).
- `All-Dist` (`570` unique queries): `v2-Frozen` `31.2% / 0.2207` $\to$ **`v3-Frozen` `33.2% / 0.2254`**.

### 4.2 Zero-Shot 6-New-Repository External Holdout (`RNL, Strasbourg, NLI, Vienna, Geneva, HUC`)

| External Holdout Slice ($M$ clusters) | `E1_v1I6b` R@1 / R@10 / R@50 / MRR@50 | `E4_v2Frozen` R@1 / R@10 / R@50 / MRR@50 | **`E7_v3Frozen`** R@1 / R@10 / R@50 / MRR@50 | `v3` vs `v1-I6b` $\Delta$MRR@50 ($p_2$) | `v3` vs `v2-Frozen` $\Delta$R@50 / $\Delta$MRR@50 ($p_2$) |
|---|---:|---:|---:|---:|---:|
| **Ext-Iso-CL** (10 joins, $M=10$) | 10.0% / 20.0% / 30.0% / 0.1141 | 10.0% / 30.0% / 30.0% / 0.1583 | **20.0% / 30.0% / 50.0% / 0.2412** | **+0.1270** ($0.0132$) | +20.00 pp ($0.2408$) / +0.0828 ($0.2860$) |
| **Ext-All-CL** (74 dir., $M=16$) | 6.8% / 43.2% / 54.1% / 0.1626 | 8.1% / 44.6% / 55.4% / 0.1982 | **12.2% / 39.2% / 59.5% / 0.2233** | **+0.0607** (`0/5000`, sign $0.0156$) | +4.05 pp ($0.2356$) / +0.0252 ($0.1896$) |
| **Ext-StrictExt-CL** (20 dir., $M=10$) | 5.0% / 15.0% / 25.0% / 0.0852 | 5.0% / 25.0% / 25.0% / 0.1167 | **10.0% / 25.0% / 40.0% / 0.1591** | **+0.0739** ($0.0132$) | +15.00 pp ($0.2408$) / +0.0424 ($0.2700$) |
| **Ext-All-Pairs** (130 dir., $M=30$) | 6.2% / 40.8% / 52.3% / 0.1610 | 11.5% / 46.9% / 56.2% / 0.2299 | **13.1% / 43.8% / 60.0% / 0.2411** | **+0.0801** (`0/5000`) | +3.85 pp ($0.0880$) / +0.0112 ($0.3556$) |
| **Ext-StrictExt-All** (68 dir., $M=23$) | 5.9% / 35.3% / 48.5% / 0.1559 | 14.7% / 48.5% / 54.4% / 0.2582 | **14.7% / 48.5% / 61.8% / 0.2647** | **+0.1088** (`0/5000`) | +7.35 pp ($0.0816$) / +0.0065 ($0.6616$) |

*Explicit disclosure on `Ext-All-CL R@10`:* `E7_v3Frozen` scored **`39.2%`** vs **`43.2%`** for `E1_v1I6b` (**`-4.05 pp`, $p_2 = 0.6476$, FALSIFYING our pre-registered $\ge +5.0\text{ pp}$ threshold**) and vs `44.6%` for `E4_v2Frozen` (`-5.41 pp`, $p_2 = 0.2828$). Component inspection shows `3` of the `4` net `E7 vs E4` R@10 shifts occur inside one 14-fragment `CUL<->Strasbourg` component (`990051126300205171`, `n=26`), where `E7` promoted strong join partners to ranks 1–3 (`+22.1%` reciprocal-rank sum, `5.261 -> 6.422`) while nudging 3 peripheral leaves slightly past rank 10.

### 4.3 Complete Audit of Pre-Registered Predictions (`files/frozen_prediction_v3.md`), Hub Audits, & Regimes

Every pre-registered threshold (`25` machine-readable checks in `predictions_audit` of [test_results_v3_summary.json](files/test_results_v3_summary.json)) is accounted for explicitly without omission (`23/25` point/statistical criteria passed; **`2` explicitly falsified**):

1. **Prediction 1 (`T7_v3Frozen` vs `T4_v2Frozen` on Locked Test): `10/11` PASSED; `All-Dist MRR@50` FALSIFIED.**
   - `All-CL`: `R@50` `+5.45 pp` (`0/5000`, $p_{+1} = 0.00040$, passed $\ge +2.5\text{ pp}, p_2 < 0.05$), `R@10` `+0.50 pp`, `MRR@50` `+0.0117` ($p_2 = 0.1248$).
   - `OOR-NewRepo CL` & `Strict-OOR CL`: passed (`+5.00 pp` / `+6.38 pp` R@50, `+0.0228` / `+0.0309` MRR@50).
   - `Iso-CL`: passed (`+0.0352` MRR@50, $p_2 = 0.0080$; expanded-label `N = 56`: `+0.0360`, $p_2 = 0.0100$).
   - `All-Dist`: `R@10` (`+2.09 pp`, `0/5000`) and `R@50` (`+3.82 pp`, `0/5000`) passed; **`All-Dist MRR@50` (`+0.0034`, $p_2 = 0.4920$) FALSIFIED** its pre-registered $\ge +0.005$ & $p_2 < 0.05$ threshold.
2. **Prediction 2 (Marginal 2-Hop Diffusion `T7` vs `T5` and `T6`): DIRECTIONALLY CONFIRMED (`6/6` POSITIVE) WITH PARTIAL STATISTICAL SUPPORT (`2/6` SIGNIFICANT AT $p_2 < 0.05$).**
   - `T5_v3_pool` raised `R@50` over `T4` while raising unlabelled hub hits (`96 -> 97` frozen; `93 -> 94` expanded): **PASSED**.
   - All **six** pre-registered `T7` marginal comparisons:

   | Pre-Registered Marginal Endpoint | `T7` vs `T5_v3_pool` $\Delta$ [95% CI] ($p_2$ / sign $p$) | `T7` vs `T6_v3_pow` $\Delta$ [95% CI] ($p_2$ / sign $p$) |
   |---|---:|---:|
   | `All-CL R@50` | **+2.97 pp** [+0.69, +5.78] ($p_2 = 0.0096$ / $0.0654$) | +1.49 pp [-0.27, +3.97] ($p_2 = 0.1596$ / $0.4531$) |
   | `All-Dist R@50` | **+1.09 pp** [+0.18, +2.14] ($p_2 = 0.0284$ / $0.0784$) | +0.73 pp [-0.23, +1.68] ($p_2 = 0.1604$ / $0.4807$) |
   | `All-Dist MRR@50` | +0.001242 [-0.0082, +0.0112] ($p_2 = 0.7712$ / $1.000$) | +0.002330 [-0.0038, +0.0095] ($p_2 = 0.4960$ / $0.4638$) |

   - Separately, two **exploratory** (non-pre-registered) marginal contrasts are strongly significant for `T7 vs T6`: **`OOR-NewRepo CL MRR@50`** (`+0.0171`, `[+0.0053, +0.0287]`, $p_2 = 0.0040$, sign test `15+/3-` $p = 0.0075$) and **`All-CL MRR@50`** (`+0.0117`, `[+0.0032, +0.0200]`, $p_2 = 0.0056$).
3. **Prediction 3 (6-New-Repository External Holdout): PARTIAL — MRR@50 PASSED, `E7 vs E1 R@10` FALSIFIED.**
   - `E7 vs E1 Ext-All-CL`: `MRR@50` **`+37.35%`** (`0/5000`, $p_{+1} = 0.00040$, **PASSED** $\ge +30\%$); `R@50` `+5.41 pp` ($p_2 = 0.0672$, point threshold $\ge +5.0\text{ pp}$ met, non-significant); **`R@10` `-4.05 pp` ($p_2 = 0.6476$, FALSIFIED $\ge +5.0\text{ pp}$)**.
   - `E7 vs E4`: positive point deltas on `Ext-All-CL R@50` (`+4.05 pp`, $p_2 = 0.2356$), `Ext-All-Pairs R@50` (`+3.85 pp`, $p_2 = 0.0880$), and `Ext-All-Pairs MRR@50` (`+0.0112`, $p_2 = 0.3556$), all individually non-significant at $M = 16\text{--}30$, alongside `Ext-All-CL R@10` `-5.41 pp` ($p_2 = 0.2828$).
4. **Prediction 4 (Exact-Rank Unlabelled Top-10 Hub Suppression & Length/Page Regimes): PASSED.**
   - **Pre-registered frozen `v2` labels** (`1,462` unique Test queries): `T1_v1I6b` = `158` (`5/10` tiny, `9,282` unique) $\to$ `T4_v2Frozen` = `96` (`0/10` tiny, `10,682` unique) $\to$ `T5_v3_pool` = `97` (`0/10` tiny, `10,635` unique) $\to$ **`T7_v3Frozen` = `73` (`-24.0%` vs `v2`, `-53.8%` vs `v1`, `0/10` tiny, tie-range `[0, 0]`, `10,818` unique)**.
   - **Expanded `v2` $\cup$ `v3` labels** (removing known external-holdout positives from the unlabelled candidate pool): `T4_v2Frozen` = `93` (`10,678` unique) $\to$ `T5_v3_pool` = `94` (`10,631` unique) $\to$ **`T7_v3Frozen` = `72` (`-22.6%` vs `v2`, `0/10` tiny, `10,814` unique)**.
   - **Fragment-Length & Page-Count Regimes (`1,504` CL + DSL Test targets):** `R@50` improves in **all 4 length bins** (`< 100`: `10.0% -> 11.6%`; `100–399`: `23.9% -> 27.8%`; `400–799`: `41.9% -> 47.7%`; `>= 800`: `54.9% -> 59.8%`), `R@10` improves or ties in all 4 (`< 100`: `7.9% -> 8.9%`, with `< 100` MRR@50 `0.0494 -> 0.0433` slightly lower while `100–399`, `400–799`, `>= 800` MRR@50 all rise), and **all 3 page-count regimes** rise in `R@10`, `R@50`, and `MRR@50` (`1–2 pg`: `0.1320 -> 0.1358`; `3–9 pg`: `0.1434 -> 0.1679`; `>= 10 pg`: `0.0310 -> 0.0738`).

---

## 5. Limitations, Scope Boundaries, & Clean-Room Reproducibility

- **No physical join claims:** All results evaluate archive-scale textual candidate retrieval against catalogued PGP v1.3 joins; physical, paleographic, and codicological inspection remains mandatory before proposing uncatalogued joins.
- **Residual statistical boundaries:** On `v1-Legacy CL` (`CUL/JTS/Mosseri`), `v3-Frozen` raises `R@50` (`+5.98 pp`, $p_2 = 0.0024$) while `MRR@50` shows no statistically significant difference (`-0.0016`, 95% CI `[-0.0251, +0.0204]`, $p_2 = 0.9688$, an interval wide enough to allow either modest regression or improvement). On `All-Dist`, `v3-Frozen` raises `R@10` and `R@50` (`0/5000`) while `MRR@50` (`+0.0034`, $p_2 = 0.4920$) is non-significant. On the 6-new-repo External Holdout, `E7 vs E1` MRR@50 gains are significant while `E7 vs E1 R@10` is falsified (`-4.05 pp`) and `E7 vs E4` point gains (`+3.85` to `+20.00 pp` R@50, `+0.0065` to `+0.0828` MRR@50) are individually non-significant at $M = 10\text{--}30$. All reported p-values are unadjusted for multiplicity across strata.
- **Licensing & Data Provenance:** Zero PGP prose descriptions (`CC BY-NC 4.0`) and zero raw MiDRASH v0.8 HTR text are redistributed in this bundle. All C++20/Python source code, ID-only query tables, pre-registered predictions, full summary JSON, and programmatic figures are included under `files/`.
- **Clean-room reproduction (run ALL commands from the workspace root directory containing `cairo-geniza/data/`, `cairo-geniza-v2/`, and this extracted `cairo-geniza-v3/draft/` bundle; never overwrite the locked `v2.1` split file):**
  - **Locked `v2.1` SHA-256 input & baseline checksums:**
    - `cairo-geniza-v2/data/benchmark_splits_v2.json`: `2cf8180fce0d6b5c5122a63abe97e6614568b99547e7e49e26887c262f78c5f2`
    - `cairo-geniza-v2/data/test_queries_v2.tsv`: `a54c3477c5d9aef2a284b3d63277c18c209b88cb33363ff0797a7dccc4cd094e`
    - `cairo-geniza-v2/test_ranks_T0_B0.tsv`: `7d0059f793af1ceea6acaf49949076009cf26326146bec76610beb6e8968a724`
    - `cairo-geniza-v2/test_ranks_T1_v1I6b.tsv`: `e69c9388c257d2ac0abe3283ad03aa33507438d68bdf58fff91e32fe4dc04b86`
    - `cairo-geniza-v2/test_ranks_T4_v2Frozen.tsv`: `aec500c9c8f7f996f59176b48323271c5a2d64968129f85f243ad75119a68e05`
    - `cairo-geniza-v2/test_s2_T4_v2Frozen.tsv`: `8430e592b02031c98ad67712408b59e1d17893aa4f5a8b25af4e31178bc065b7`
  ```sh
  # Run from the workspace root directory (containing cairo-geniza/data/ & cairo-geniza-v3/draft/):
  # 1. Build zero-Dev-leakage 6-new-repo External Holdout into a fresh output path (leaves v2.1 untouched!)
  python cairo-geniza-v3/draft/files/build_external_holdout_v3.py \
      --v2-splits cairo-geniza-v2/data/benchmark_splits_v2.json \
      --out cairo-geniza-v3/data/external_holdout_v3.json

  # 2. Compile C++20 engine and verify built-in 26-record production-path dense-oracle + thread/batch invariance self-test
  g++ -O3 -std=c++20 -fopenmp cairo-geniza-v3/draft/files/geniza_engine_v3.cpp -o cairo-geniza-v3/geniza_engine_v3.exe
  ./cairo-geniza-v3/geniza_engine_v3.exe --self-test

  # 3a. (Optional, clean workspace without pre-generated v2.1 TSVs) Regenerate T0/T1/T4 baselines
  python cairo-geniza-v3/draft/files/run_locked_test_v3.py \
      --exe cairo-geniza-v3/geniza_engine_v3.exe \
      --test-q cairo-geniza-v3/draft/files/test_queries_v2.tsv \
      --v2-out-dir cairo-geniza-v2 --only v2_baselines

  # 3b. Run one-shot External Holdout (E1/E4/E7) + Locked Test (T5/T6/T7) (~34 min on 24 threads)
  python cairo-geniza-v3/draft/files/run_locked_test_v3.py \
      --exe cairo-geniza-v3/geniza_engine_v3.exe \
      --test-q cairo-geniza-v3/draft/files/test_queries_v2.tsv \
      --ext-q cairo-geniza-v3/data/ext_holdout_queries_v3.tsv \
      --out-dir cairo-geniza-v3/test_runs --only all

  # 4. Run 5,000-resample two-sided cluster bootstrap + frozen & expanded-label audits + programmatic Tol figure
  python -O cairo-geniza-v3/draft/files/eval_bootstrap_v3.py \
      --splits cairo-geniza-v2/data/benchmark_splits_v2.json \
      --ext cairo-geniza-v3/data/external_holdout_v3.json \
      --v2-dir cairo-geniza-v2 --v3-dir cairo-geniza-v3/test_runs \
      --out cairo-geniza-v3/test_results_v3_summary.json
  python cairo-geniza-v3/draft/files/make_figure_v3.py \
      --v3-summary cairo-geniza-v3/test_results_v3_summary.json \
      --v2-summary cairo-geniza-v2/draft/files/test_results_v2_summary.json \
      --out-prefix cairo-geniza-v3/fig_geniza_v3
  ```
