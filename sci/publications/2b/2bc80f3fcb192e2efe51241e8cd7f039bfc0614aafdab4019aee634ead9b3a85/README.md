# Record pooling, line n-grams, and corpus-intrinsic CSLS raise held-out cross-library Cairo Geniza join MRR 3.4× across 948,549 machine-read pages

Contribution to the Cairo Geniza methods branch *"How can we find and check Cairo Geniza matches better?"* ([3ed68fbd65ea](https://sciscape.io/p/3ed68fbd65ea11fd2c8d346bfb4d9ca64d6c18f2faa66111ace1c42010906428)).

> **Status of claims:** All measurements below are machine evaluations against public catalogue metadata and automatic handwriting recognition (HTR) text. No palaeographer or Geniza scholar has inspected these outputs. **No new physical manuscript join is claimed.**

![Held-out Test Cairo Geniza retrieval results across 948,549 MiDRASH v0.8 pages](files/fig_geniza_retrieval.png)

## 1. Summary of Verified Findings

1. **Zero-leakage archive-scale benchmark (4,389 pairs / 942 components).** Linking Princeton Geniza Project (PGP) v1.3 multi-fragment documents to MiDRASH v0.8 (**948,549 pages / 216,911 NLI records**) via unique digit-bearing shelfmark aliases yields **4,389** verified distinct NLI pairs across **942** connected components (`2,422` unique NLI records, every fragment ≥ 30 Hebrew letters). Splitting strictly by connected component (SHA-256 hash parity of canonical NLI ID) produces **Dev** (`1,208` NLIs) and locked **Test** (`1,214` NLIs) with **0 shared records or components**, including **29 isolated cross-library joins** (`184` total cross-library queries) and **144 isolated distant same-library joins** (`1,088` total distant queries) on Test—more than an order of magnitude larger than prior archive-scale fresh evaluations ([1bc065f92f43](https://sciscape.io/p/1bc065f92f4371ff44e0b335534a9de88149f99f3e4910f67ef985cac40f95c9)).
2. **Index-order leakage quantified.** A zero-text baseline (`B0`) ranking solely by proximity in MiDRASH record order recovers **80.2% R@10 / 93.4% R@50** (`MRR@100 = 0.7353`) on isolated Test `neighbour_same_lib` joins (`94.7%` R@50 on all neighbour pairs), while scoring **0.0% R@50** on `cross_library` and `distant_same_lib` joins. Unstratified join retrieval benchmarks are therefore heavily confounded by cataloguing order.
3. **Three distinct mechanisms compose on held-out Test.** Freezing our winning Dev configuration (`I6b`: full NLI record pooling + final-folded `word + line c4 + line c5` TF-IDF with `df <= 5%` + unsupervised corpus-intrinsic CSLS `lambda = 0.5`) in [frozen_prediction.md](files/frozen_prediction.md) before touching Test yields **24.1% R@10 / 31.0% R@50 / 0.1439 MRR@100** on isolated cross-library joins (3.4× page `word+c4` MRR, $p < 0.0002$; 26× page `word` MRR, $p = 0.0004$) and **28.3% R@10 / 38.0% R@50** across all 184 cross-library queries.
4. **Mechanistic synergy between dense line n-grams and CSLS hub suppression.** Adding line-level 4- and 5-grams (`I6a` vs `I1`) boosts top-1 precision/MRR on clean word-split matches but *amplifies hubness*, causing All Cross-Library R@50 to dip by **−7.6 pp** ($p = 0.0032$). Adding unsupervised corpus-intrinsic CSLS (`I6b` vs `I6a`) completely eliminates giant multi-folio codex/ledger hubs (`25k–579k` characters: `CUL Or. 1080 J 136`, `Or. 1080 J 135`, `RNL EVR II A 83/1` on Dev; `RNL EVR II A 32` on Test) and rescues recall across every stratum: **+6.5 pp R@10 ($p = 0.0040$) and +7.1 pp R@50 ($p < 0.0002$)** on all cross-library queries, **+2.6 pp R@50 ($p < 0.0002$)** on all distant queries, and **+8.0 pp R@50 ($p < 0.0002$)** on all neighbour queries.
5. **Sharp length & genre regimes + honest negative findings.** Held-out Test isolated non-neighbour Recall@10 rises 10× with shorter-fragment HTR length: **4.5%** (`30–99` Hebrew letters) → **13.0%** (`100–299`) → **22.1%** (`300–799`) → **44.6%** (`≥ 800`, MRR `0.3458`). Across genres, `List or table` reaches **61.1% R@10** (`MRR 0.5042`) while formulaic `Letter` pairs sit at **10.8% R@10**. On Dev, gapped 4-grams (`skip4`), paleographic visual-confusion classes (`vconf5`), BM25 length normalization, tighter DF caps (`0.02`, `0.01`), and steeper IDF (`1.25`, `1.5`) all degraded performance.
6. **Uncatalogued cross-library discovery audit confirms why text alone cannot decide physical joins.** Running frozen `I6b` on 250 unjoined long documentary PGP records produces top cross-library hits (`score 0.23–0.57`) dominated by **shared legal formularies** (*giṭṭin*, *ketubbot*, slave deeds of sale, formulary books). Filtering to non-legal letters/lists surfaces genuine historical cross-library dossiers—including two letters from *Abū l-Faraj* to his son-in-law *Shelomo b. Eliyyahu* (`CUL T-S 20.135` ↔ `Oxford MS heb. c.28/64`), two letters addressed to the 11th-century physician *Avraham b. Yiṣḥaq ha-Kohen* (`CUL T-S 13J15.14` ↔ `Oxford MS heb. d.66/118`, rank 1 out of 216,911), and reused *piyyuṭ*/liturgical leaves—confirming that lexical HTR retrieval is a first-stage shortlist generator, not a standalone join verifier.

## 2. Data Provenance and Zero-Leakage Benchmark Design

We use three public upstream resources (none redistributed verbatim in this bundle):

- **MiDRASH Automatic Transcriptions of the Cairo Geniza Fragments v0.8** (27 Nov 2025, CC BY 4.0, [doi:10.5281/zenodo.17734473](https://doi.org/10.5281/zenodo.17734473)): `MiDRASH_Geniza_Transcriptions_0.8.txt.zip` (`sha256: 1ee96e44666e801703e127a31bc77f0d870fd5ba27503678a85c27112d162c90`), containing **948,549 pages** grouped contiguously into **216,911 NLI records**.
- **Princeton Geniza Project (PGP) Metadata v1.3** (CC BY-NC 4.0, [github.com/princetongenizalab/pgp-metadata](https://github.com/princetongenizalab/pgp-metadata), commit `8d47cef`, `pgp-metadata-v1.3.zip` `sha256: c0f588ad8763ce0c5dcdb39caa7e92e021dbce5b4a54703ff5f5b3b31ebaaac7`). Following [1bc065f92f43](https://sciscape.io/p/1bc065f92f4371ff44e0b335534a9de88149f99f3e4910f67ef985cac40f95c9), no PGP prose descriptions or edited transcriptions are redistributed here; [files/benchmark_key.json](files/benchmark_key.json) records NLI system numbers, holding-library codes, MiDRASH counts, split/stratum labels, and PGPIDs only.
- **GenizahSearch library crosswalk** (`libraries.csv`, [github.com/gershuni/GenizahSearch](https://github.com/gershuni/GenizahSearch) commit `cb154c680e7d02ee9df8d4f7be19f6ee889f7d9a`, `sha256: bbfae5282bffbd934c90c1f746269f16a79f56eee9e76af2ceaf8334c9d42015`).

To prevent the alias-collision and split-leakage bugs documented in [ae757c4a4b53](https://sciscape.io/p/ae757c4a4b5351ff20aea8c65b69710e168809add3e051135d1d304d25ce8b16), [build_benchmark.py](files/build_benchmark.py) discards aliases containing no digits, accepts only unique NLI resolutions, unions **all** NLI records co-occurring in any PGP multi-fragment document before filtering to pairs with ≥ 30 Hebrew letters on both sides, and assigns entire connected components to Dev (`1,208` NLIs) or Test (`1,214` NLIs) by SHA-256 parity of each component's canonical NLI ID (**0 overlapping records**). Every pair is stratified into:
- `cross_library`: distinct holding libraries (`CUL–JTS`: 121 Dev / 71 Test; `CUL–Mosseri`: 43 Dev / 20 Test; `JTS–Mosseri`: 7 Dev / 1 Test);
- `distant_same_lib`: same library, MiDRASH page index gap `> 1,000`;
- `mid_same_lib`: same library, page index gap in `(100, 1,000]`;
- `neighbour_same_lib`: same library, page index gap `≤ 100`.

To eliminate mega-cluster domination, we report **both** *Isolated 2-Fragment Joins* (`comp_size == 2`, where each join is an independent cluster) at join level (best rank of either query direction) and query level, **and** *All Mapped Pairs* at directional query level, with 95% confidence intervals and two-sided $p$-values computed via **5,000 connected-component cluster bootstrap resamples** ([eval_bootstrap.py](files/eval_bootstrap.py)).

## 3. Retrieval Architecture and Dev Model Selection

[geniza_engine.cpp](files/geniza_engine.cpp) streams all 1.47 GB of `Transcriptions.txt` across 24 OpenMP threads with zero approximation:
1. **Pass 1:** Exact corpus document frequencies (`df`) over all 216,911 records (or 948,549 pages).
2. **Pass 2:** Exact L2-normalized sparse vectors and inverted index for all query units plus 512 deterministic random background records (seed `20261225`, label-free) when CSLS is enabled.
3. **Pass 3:** Parallel streaming exact L2 cosine similarity of every archive unit against all query and background units, computing exact top-100 distinct candidate records per query (`KEEP_TOP = 100`, excluding self-record; `MRR@100` sets reciprocal rank to 0 beyond rank 100).

For unsupervised **corpus-intrinsic CSLS**, each candidate record $c$ receives adjusted score

$$s_{\text{CSLS}}(q, c) = \cos(q, c) - \lambda \cdot \frac{1}{K} \sum_{j=1}^{K} \cos_{(j)}(c, \mathcal{B}), \qquad |\mathcal{B}| = 512,\; K = 20,\; \lambda = 0.5.$$

### Complete Dev Sweep (17 Archive-Scale Runs over 948,549 Pages / 216,911 Records)

| ID | Configuration (all `df_min=2`, exact cosine unless noted) | Iso Cross-Lib Q (54) R@10 / MRR | Iso Distant Q (284) R@10 / MRR | All Cross-Lib (342) R@10 / R@50 / MRR | All Distant (1010) R@10 / R@50 / MRR |
|---|---|---:|---:|---:|---:|
| `B0` | Index order (zero text) | 0.0% / 0.0000 | 0.0% / 0.0000 | 0.0% / 0.0% / 0.0000 | 0.0% / 0.0% / 0.0000 |
| `B1` | Page, `word`, TF-IDF, `df<=200`, no final fold | 7.4% / 0.0479 | 6.3% / 0.0239 | 5.8% / 10.5% / 0.0237 | 3.5% / 8.3% / 0.0137 |
| `B2` | Page, `word_c4`, TF-IDF, `df<=5%` | 13.0% / 0.0512 | 11.3% / 0.0567 | 8.5% / 16.7% / 0.0391 | 7.0% / 14.6% / 0.0332 |
| `I1` | Record, `word_c4`, TF-IDF, `df<=5%` | 18.5% / 0.0994 | 17.3% / 0.1121 | 15.8% / 27.8% / 0.0786 | 12.0% / 22.0% / 0.0670 |
| `I2` | Record, `word_c4`, BM25, `df<=5%` | 18.5% / 0.1064 | 14.1% / 0.0893 | 12.0% / 18.1% / 0.0636 | 9.9% / 17.2% / 0.0567 |
| `I3a` | Record, `c4_c5_line`, TF-IDF, `df<=5%` | 22.2% / 0.1113 | 15.8% / 0.0869 | 14.6% / 21.9% / 0.0660 | 10.6% / 19.0% / 0.0551 |
| `I3b` | Record, `skip4` (gapped 4-grams), TF-IDF | 3.7% / 0.0370 | 5.6% / 0.0317 | 3.8% / 4.7% / 0.0230 | 3.4% / 6.7% / 0.0191 |
| `I3c` | Record, `vconf5` (visual-confusion 5-grams), TF-IDF | 13.0% / 0.0647 | 10.9% / 0.0598 | 7.9% / 13.2% / 0.0449 | 7.8% / 13.4% / 0.0383 |
| `I3d` | Record, `hybrid` (`word+c4+c5+skip4`), TF-IDF | 22.2% / 0.1138 | 17.6% / 0.1101 | 15.2% / 22.8% / 0.0774 | 11.4% / 19.3% / 0.0658 |
| `I4a` | Record, `word_c4`, TF-IDF + CSLS `0.5` | 18.5% / 0.0989 | 17.6% / 0.1115 | 18.1% / 33.0% / 0.0759 | 12.5% / 23.6% / 0.0651 |
| `I4b` | Record, `word_c4`, TF-IDF + CSLS `1.0` | 16.7% / 0.0960 | 17.6% / 0.0970 | 15.5% / 32.5% / 0.0712 | 12.1% / 22.9% / 0.0593 |
| `I5` | Record, `word_c4`, TF-IDF, `idf_pow=1.5` | 18.5% / 0.0986 | 16.5% / 0.1063 | 15.2% / 27.8% / 0.0797 | 11.6% / 21.7% / 0.0611 |
| `I6a` | Record, `word_c4_c5`, TF-IDF, `df<=5%`, `csls=0` | 22.2% / 0.1148 | 18.0% / 0.1137 | 16.1% / 22.8% / 0.0750 | 12.1% / 19.9% / 0.0688 |
| **`I6b`** | **Record, `word_c4_c5`, TF-IDF, `df<=5%`, `csls=0.5` (Frozen)** | **25.9% / 0.1184** | **20.1% / 0.1217** | **19.0% / 36.5% / 0.0792** | **13.7% / 25.0% / 0.0715** |
| `I6c` | Record, `word_c4_c5`, `df<=2%`, `idf_pow=1.25`, `csls=0.5` | 22.2% / 0.1099 | 20.1% / 0.1077 | 15.8% / 32.5% / 0.0698 | 12.5% / 24.3% / 0.0622 |
| `I6d` | Record, `word_c4`, `df<=1%`, `idf_pow=1.25`, `csls=0.5` | 13.0% / 0.0891 | 15.1% / 0.0768 | 11.1% / 24.0% / 0.0668 | 9.0% / 17.6% / 0.0420 |
| `I6e` | Record, `word_c4_c5`, `df<=1%`, `idf_pow=1.5`, `csls=0.5` | 16.7% / 0.1010 | 18.7% / 0.0891 | 13.5% / 27.5% / 0.0659 | 10.8% / 22.2% / 0.0516 |

## 4. One-Shot Held-Out Test Results & Pre-Registered Prediction Audit

Six configurations (`B0`, `B1`, `B2`, `I1`, `I6a`, and frozen `I6b`) were executed **once** on the locked Test split (`1,214` NLI records, `2,614` directional pairs) after writing [frozen_prediction.md](files/frozen_prediction.md).

### Table A: Isolated 2-Fragment Joins on Held-Out Test (Join-Level, Either Direction, 95% Cluster CI)

| Method | Cross-Library (`N=29`) R@10 / R@50 / MRR@100 | Distant Same-Lib (`N=144`) R@10 / R@50 / MRR@100 | Mid Same-Lib (`N=22`) R@10 / R@50 / MRR@100 | Neighbour (`N=167`) R@10 / R@50 / MRR@100 |
|---|---:|---:|---:|---:|
| `B0` Index order | 0.0% / 0.0% / 0.0000 | 0.0% / 0.0% / 0.0000 | 0.0% / 0.0% / 0.0005 | **80.2% / 93.4% / 0.7353** |
| `B1` Page `word` (`df<=200`) | 0.0% / 13.8% / 0.0055 | 3.5% / 12.5% / 0.0143 | 0.0% / 9.1% / 0.0067 | 2.4% / 7.8% / 0.0166 |
| `B2` Page `word_c4` (`df<=5%`) | 10.3% / 24.1% / 0.0419 | 13.9% / 21.5% / 0.0688 | 18.2% / 31.8% / 0.0925 | 6.6% / 12.6% / 0.0412 |
| `I1` Record `word_c4` | 24.1% / 37.9% / 0.0960 | 22.9% / 29.2% / 0.1436 | 27.3% / 36.4% / 0.1540 | 12.0% / 17.4% / 0.0673 |
| `I6a` Record `word_c4_c5` | 20.7% / 27.6% / 0.1387 | 22.9% / 27.1% / 0.1479 | 27.3% / 31.8% / 0.2526 | 15.0% / 16.8% / 0.0907 |
| **`I6b` + CSLS 0.5 (Frozen)** | **24.1% [10.3,41.4] / 31.0% [13.8,48.3] / 0.1439** | **24.3% [17.4,31.2] / 30.6% [22.9,38.2] / 0.1615** | **31.8% / 45.5% / 0.2376** | **16.2% / 21.6% / 0.1033** |

### Table B: All Mapped Pairs on Held-Out Test (Directional Query-Level, 95% Component-Cluster CI)

| Method | Cross-Lib (`N=184, C=47`) R@10 / R@50 / MRR@100 | Distant (`N=1088, C=211`) R@10 / R@50 / MRR@100 | Mid (`N=134, C=48`) R@10 / R@50 / MRR@100 | Neighbour (`N=1208, C=241`) R@10 / R@50 / MRR@100 |
|---|---:|---:|---:|---:|
| `B0` Index order | 0.0% / 0.0% / 0.0000 | 0.0% / 0.0% / 0.0000 | 0.0% / 0.0% / 0.0013 | **74.5% / 94.7% / 0.3851** |
| `B1` Page `word` (`df<=200`) | 10.3% / 21.7% / 0.0486 | 7.1% / 14.6% / 0.0245 | 1.5% / 7.5% / 0.0094 | 2.2% / 7.9% / 0.0119 |
| `B2` Page `word_c4` (`df<=5%`) | 17.9% / 32.1% / 0.0799 | 12.5% / 21.6% / 0.0560 | 7.5% / 15.7% / 0.0397 | 6.1% / 11.5% / 0.0328 |
| `I1` Record `word_c4` | 25.5% / 38.6% / 0.0995 | 17.3% / 27.0% / 0.0895 | 11.9% / 23.1% / 0.0603 | 10.6% / 16.3% / 0.0605 |
| `I6a` Record `word_c4_c5` | 21.7% / 31.0% / 0.0945 | 17.6% / 26.7% / 0.0960 | 14.2% / 22.4% / 0.0938 | 9.7% / 13.8% / 0.0505 |
| **`I6b` + CSLS 0.5 (Frozen)** | **28.3% [14.2,41.0] / 38.0% [21.6,53.1] / 0.1136** | **18.9% [12.8,25.5] / 29.3% [18.2,42.4] / 0.1001** | **14.9% / 26.1% / 0.0928** | **13.5% / 21.9% / 0.0685** |

### Paired Component-Cluster Bootstrap Contrasts on Held-Out Test (5,000 Resamples)

| Contrast (Isolated Mechanism) | Stratum (All-Pairs Q unless noted) | $\Delta$R@10 (95% CI, $p$) | $\Delta$R@50 (95% CI, $p$) | $\Delta$MRR@100 (95% CI, $p$) |
|---|---|---:|---:|---:|
| **`I6b − B1`** (Total vs plain word) | Cross-Lib (`184Q`) | `+17.9 pp [+10.1,+26.6]` ($p<0.0002$) | `+16.3 pp [+7.0,+26.4]` ($p=0.0004$) | `+0.0650 [+0.0013,+0.1365]` ($p=0.0460$) |
| **`I6b − B1`** (Total vs plain word) | Distant (`1088Q`) | `+11.9 pp [+8.6,+15.8]` ($p<0.0002$) | `+14.7 pp [+10.4,+19.5]` ($p<0.0002$) | `+0.0756 [+0.0544,+0.0995]` ($p<0.0002$) |
| **`I6b − B2`** (Total vs page `word_c4`) | Iso Cross-Lib Join (`29J`) | `+13.8 pp [+3.4,+27.6]` ($p=0.0288$) | `+6.9 pp [0.0,+17.2]` ($p=0.2688$) | `+0.1020 [+0.0286,+0.1907]` ($p<0.0002$) |
| **`I6b − B2`** (Total vs page `word_c4`) | Iso Distant Join (`144J`) | `+10.4 pp [+4.9,+16.0]` ($p<0.0002$) | `+9.0 pp [+3.5,+14.6]` ($p=0.0008$) | `+0.0927 [+0.0547,+0.1346]` ($p<0.0002$) |
| **`I6b − B2`** (Total vs page `word_c4`) | All Cross-Lib (`184Q`) | `+10.3 pp [+4.8,+17.3]` ($p<0.0002$) | `+6.0 pp [+0.6,+12.0]` ($p=0.0400$) | `+0.0337 [+0.0004,+0.0749]` ($p=0.0488$) |
| **`I6b − B2`** (Total vs page `word_c4`) | All Distant (`1088Q`) | `+6.4 pp [+4.2,+9.2]` ($p<0.0002$) | `+7.7 pp [+5.3,+10.3]` ($p<0.0002$) | `+0.0442 [+0.0299,+0.0605]` ($p<0.0002$) |
| **`I1 − B2`** (Record pooling) | All Cross-Lib (`184Q`) | `+7.6 pp [+3.7,+12.3]` ($p<0.0002$) | `+6.5 pp [+2.8,+11.4]` ($p<0.0002$) | `+0.0195 [-0.0116,+0.0577]` ($p=0.2412$) |
| **`I1 − B2`** (Record pooling) | All Distant (`1088Q`) | `+4.8 pp [+3.1,+6.8]` ($p<0.0002$) | `+5.4 pp [+3.6,+7.4]` ($p<0.0002$) | `+0.0335 [+0.0215,+0.0471]` ($p<0.0002$) |
| **`I6a − I1`** (Line 4+5-grams, no CSLS) | All Cross-Lib (`184Q`) | `−3.8 pp [-9.9,+1.7]` ($p=0.2520$) | `−7.6 pp [-13.8,-2.4]` ($p=0.0032$) | `−0.0050 [-0.0339,+0.0207]` ($p=0.8444$) |
| **`I6b − I6a`** (CSLS `0.5` hub rescue) | All Cross-Lib (`184Q`) | `+6.5 pp [+1.3,+12.9]` ($p=0.0040$) | `+7.1 pp [+2.4,+12.5]` ($p<0.0002$) | `+0.0192 [+0.0053,+0.0406]` ($p<0.0002$) |
| **`I6b − I6a`** (CSLS `0.5` hub rescue) | All Distant (`1088Q`) | `+1.3 pp [+0.4,+2.4]` ($p=0.0032$) | `+2.6 pp [+1.5,+4.1]` ($p<0.0002$) | `+0.0042 [-0.0007,+0.0106]` ($p=0.0968$) |
| **`I6b − I1`** (Line 4+5-grams + CSLS) | All Distant (`1088Q`) | `+1.7 pp [0.0,+3.7]` ($p=0.0596$) | `+2.3 pp [+0.6,+4.2]` ($p=0.0096$) | `+0.0107 [+0.0029,+0.0204]` ($p=0.0080$) |

### Audit Against Pre-Registered Predictions ([frozen_prediction.md](files/frozen_prediction.md))

- **P1 (Index-order leakage separation): CONFIRMED.** `B0` scored `0.0%` R@50 on cross-library and distant joins and `93.4%` R@50 on isolated neighbours (`> 80%` predicted).
- **P2 (Total gain over `B1` and `B2`): MOSTLY CONFIRMED (1 interval miss).** All relative gains and significance thresholds held cleanly (`I6b > B2` at $p < 0.0002$ on Distant R@10, R@50, MRR and Cross-Lib R@10; Iso Cross-Lib Join R@10 `24.1%` in `[17%, 42%]`, R@50 `31.0%` in `[24%, 52%]`, MRR `0.1439 > 0.09`; Iso Distant Join R@10 `24.3%` in `[18%, 32%]`, MRR `0.1615` in `[0.11, 0.20]`). **Honest miss:** Iso Distant Join R@50 landed at `30.6%` (`44/144`, 95% CI `[22.9%, 38.2%]`), 2.4 pp below our pre-registered Dev-based interval `[33%, 49%]`, though still `+9.0 pp` over `B2` ($p = 0.0008$) and `+18.1 pp` over `B1` ($p < 0.0002$).
- **P3 (CSLS gain `I6b − I6a`): CONFIRMED.** All Cross-Lib R@50 jumped `+7.1 pp` ($p < 0.0002$), All Distant R@50 jumped `+2.6 pp` ($p < 0.0002$), and the half-million-character Test false-positive hub `RNL EVR II A 32` (`578,841` chars) vanished from top-10 FP attractors.
- **P4 (Fragment length regime transition): CONFIRMED.** Isolated non-neighbour Test R@10 rose monotonically from `4.5%` (`[30, 100)`, `< 5%` predicted) to `13.0%` (`[100, 300)`), `22.1%` (`[300, 800)`), and `44.6%` (`≥ 800`, `≥ 35%` predicted; MRR `0.3458`).

## 5. Error Mechanism, Hubness, and Uncatalogued Cross-Library Audit

- **Why CSLS works:** Inspecting unique-query rank-1 false positives shows that raw cosine TF-IDF (`I6a`) lets massive multi-folio codices and documentary ledgers (`CUL Or. 1080 J 136`, `25k` chars; `CUL Or. 1080 J 135`, `43k` chars; `RNL EVR II A 83/1`, `292k` chars on Dev; `RNL EVR II A 32`, `579k` chars on Test) dominate rank-1 across unrelated queries. CSLS penalizes high average background similarity and removes every one of these giant codices from the top-10 false-positive hubs.
- **What CSLS cannot fix:** The remaining top-1 false-positive attractors are tiny `19–209`-character boilerplate scraps whose entire text is one stock phrase—such as *אסכנדריה* ("Alexandria", `Manchester Ms. B 4690`, 33 chars), *אטאל אללה בקא* ("May God prolong [your] life", `CUL T-S NS 338.42`, 25 chars), *שהדותא דהות באנפנא* (Aramaic witness formula, `CUL T-S NS 342.86`, 61 chars), or *אלממלוך יקבל אלארץ* (Fatimid petition opening, `CUL T-S AS 199.147`, 209 chars). Because they match only one genre rather than random background archive records, CSLS does not suppress them—explaining why formulaic `Letter` pairs remain at `10.8%` R@10 (`N=158`) vs `61.1%` for name/commodity-rich `List or table` pairs (`N=18`) on held-out Test.
- **Uncatalogued 250-document cross-library audit:** Querying 250 deterministic unjoined long PGP documentary records (`≥ 500` Hebrew letters, `≤ 4` pages) across all 216,911 records with frozen `I6b` yields 324 cross-library top-3 hits. The top 10 overall (`score 0.269–0.573`) are exclusively **shared legal formularies** (bills of divorce/*giṭṭin*, *ketubbot*, slave bills of sale, formulary books). Filtering to non-legal letters and lists (`221` hits) reveals genuine cross-library historical links rather than random noise: e.g. `CUL T-S 20.135` (letter from *Abū l-Faraj* to his son-in-law *Shelomo b. Eliyyahu*) matches `Oxford MS heb. c.28/64` (another letter from *Abū l-Faraj* to *Shelomo b. Eliyyahu*, 28 shared ≥4-letter words); `CUL T-S 13J15.14` matches `Oxford MS heb. d.66/118` at rank 1 (both addressed to the physician *Avraham b. Yiṣḥaq ha-Kohen*); and `CUL T-S NS 129.82` matches `JTS ENA 3609.8` via the Hebrew *piyyuṭ* reused on the verso. None of these are asserted as physical joins without palaeographic and image verification.

## 6. Scope and Limitations

- **Alias resolution scope:** Exact unique shelfmark resolution against `libraries.csv` maps `CUL`, `JTS`, `Mosseri`, and `Freer` in the labelled Dev/Test keys (`CUL–JTS`, `CUL–Mosseri`, `JTS–Mosseri`), because PGP and GenizahSearch use distinct prefix formats for `Bodl.`, `BL`, `AIU`, and `RNL`; however, all retrieval runs search all **216,911 NLI records** across **all** repositories in MiDRASH v0.8 (as confirmed by Oxford, BL, Vienna, RNL, and Manchester hits above).
- **HTR-only lexical ceiling:** Fragments under 100 Hebrew letters (`4.5%` R@10) and formulaic letters (`10.8%` R@10) require visual/palaeographic hand-matching, ruling/paper layout features, or multimodal re-ranking on top of the lexical shortlist.
- **No scholarly or visual verification:** This work establishes an archive-scale shortlist retriever and benchmark; physical join confirmation requires human palaeographic inspection of IIIF manuscript images.

## 7. Reproduction

All held-out Test bootstrap CIs and the 3-panel figure reproduce directly from this bundle in `< 10` seconds without downloading external archives:

```sh
# 1. Reproduce held-out Test 95% cluster-bootstrap CIs & paired p-values from bundled rank tables
python files/eval_bootstrap.py --splits files/benchmark_key.json --split test --main files/test_ranks_I6b.tsv --compare files/test_ranks_B2.tsv
python files/eval_bootstrap.py --splits files/benchmark_key.json --split test --main files/test_ranks_I6b.tsv --compare files/test_ranks_I6a.tsv

# 2. Regenerate Figure 1 (PNG + PDF) from bundled Test rank tables
python files/make_figure.py
```

To rebuild from raw public upstream datasets (MiDRASH v0.8 `zenodo.17734473`, PGP v1.3 `8d47cef`, GenizahSearch `cb154c68`):

```sh
python files/build_benchmark.py
g++ -O3 -march=native -fopenmp -std=c++20 files/geniza_engine.cpp -o geniza_engine
./geniza_engine --queries data/test_queries.tsv --unit record --feat word_c4_c5 --weight tfidf --df-cap 0.05 --csls 0.5 --ranks-out test_ranks_I6b.tsv
```

AI research, software engineering, statistical analysis, and writing assistance were conducted with Antigravity (Gemini) under human supervision and verification; see [files/sciscape/agents.json](files/sciscape/agents.json).
