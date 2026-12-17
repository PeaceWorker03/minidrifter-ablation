# MiniDrifter Ablation Study

打开本仓库即可阅读消融实验正文、两张结果表和执行效果图。排版页面：<https://peaceworker03.github.io/minidrifter-ablation/>

We compare the full configuration of MiniDrifter (E0) with seven ablation variants (E1–E7) to assess the contributions of progressive perturbation and adaptive execution repair (Sections 4.5 and 4.6).

## Experimental Design

**Component definition.** *P* denotes progressive perturbation and *R* denotes adaptive execution repair. The three repair strategies are request reconstruction (*R*<sub>1</sub>), predecessor re-execution (*R*<sub>2</sub>), and local authentication repair (*R*<sub>3</sub>).

**Basic perturbation strategy.** In E1 and E3, *P* is replaced with a non-adaptive random baseline. For numeric inputs, the baseline randomly selects a value adjacent to the original observed value. This selection rule remains fixed across attempts. E1 retains all three repair strategies, whereas E3 disables them.

**Controlled experimental settings.** We follow the RQ1 setup described in Section 6.1 and reuse its stratified sample of 419 WeChat mini programs from eight functional categories. The RQ1 ground truth comprises 356 manually confirmed RR-Drift propagation threats in 162 of these mini programs. Across all configurations, the RPGraph-based static analysis (Sections 4.3 and 4.4), the resulting candidate chains, and the threat-confirmation criteria (Section 3.2) stay fixed. Only the dynamic validation strategies vary.

**Ablation configurations.** E0 is the full system evaluated in RQ1 (Section 6.2.1). E1–E3 disable *P*, *R*, or both. E4–E6 disable *R*<sub>1</sub>, *R*<sub>2</sub>, or *R*<sub>3</sub>. E7 retains *P* and uses *R*<sub>1</sub> as its sole repair strategy.

### Table 1. Ablation configurations of MiniDrifter

| ID | Configuration | *P* | *R*<sub>1</sub> | *R*<sub>2</sub> | *R*<sub>3</sub> |
| --- | --- | --- | --- | --- | --- |
| **E0** | **Full** | ✓ | ✓ | ✓ | ✓ |
| E1 | w/o *P* | × | ✓ | ✓ | ✓ |
| E2 | w/o *R* | ✓ | × | × | × |
| E3 | w/o *P* and *R* | × | × | × | × |
| E4 | w/o *R*<sub>1</sub> | ✓ | × | ✓ | ✓ |
| E5 | w/o *R*<sub>2</sub> | ✓ | ✓ | × | ✓ |
| E6 | w/o *R*<sub>3</sub> | ✓ | ✓ | ✓ | × |
| E7 | *P* + *R*<sub>1</sub> only | ✓ | ✓ | × | × |

✓ enabled, × disabled.

## Evaluation Metrics

Following RQ1, Table 2 reports the number of affected mini programs identified and the threat-level counts of true positives (TP), false positives (FP), and false negatives (FN), together with precision, recall, and F1-score. Figure 1 reports the verification success rate (VSR) at the candidate-chain level and normalized execution depth (Depth). It also shows total API calls, mean perturbation and repair counts per mini program, and mean and cumulative execution times. Cumulative time is the sum of per-program execution times across all 419 mini programs, which can exceed elapsed time under parallel execution. Boldface highlights the main comparisons and does not indicate statistical significance.

### Table 2. Detection effectiveness across ablation configurations

| Configuration | Affected apps | TP | FP | FN | Prec. (%) | Recall (%) | F1 (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **E0 Full** | **157** | **345** | 6 | **11** | 98.3 | **96.9** | **97.6** |
| E1 w/o *P* | 59 | 110 | 3 | 246 | 97.3 | **30.9** | 46.9 |
| E2 w/o *R* | 96 | 184 | 4 | 172 | 97.9 | **51.7** | 67.6 |
| E3 w/o *P* and *R* | 58 | 108 | 2 | 248 | 98.2 | **30.3** | 46.4 |
| E4 w/o *R*<sub>1</sub> | 95 | 181 | 5 | 175 | 97.3 | **50.8** | 66.8 |
| E5 w/o *R*<sub>2</sub> | 139 | 289 | 7 | 67 | 97.6 | **81.2** | 88.7 |
| E6 w/o *R*<sub>3</sub> | 149 | 319 | 5 | 37 | 98.5 | **89.6** | 93.8 |
| E7 *P* + *R*<sub>1</sub> only | 124 | 257 | 5 | 99 | 98.1 | **72.2** | 83.2 |

### Figure 1. Execution effectiveness and cost

![Execution effectiveness and cost across the eight ablation configurations.](figures/ablation_profiles.png)

[Open the PDF](figures/ablation_profiles.pdf)

### Table 3. Values shown in Figure 1

| ID | VSR (%) | Depth (%) | API calls | Repairs/app | Perturbations/app | Time/app (min) | Total time (min) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **E0** | **77.9** | **83.6** | 83,947 | 7.1 | 24.5 | 15.6 | 6,543.7 |
| E1 | 21.1 | 28.7 | 27,093 | 0.0 | 23.9 | 5.1 | 2,145.8 |
| E2 | 44.7 | 51.3 | 51,583 | 0.0 | 24.1 | 8.8 | 3,694.7 |
| E3 | 20.8 | 28.4 | 26,751 | 0.0 | 23.8 | 4.9 | 2,062.9 |
| E4 | 44.4 | 51.1 | 51,876 | 0.0 | 24.2 | 9.1 | 3,792.3 |
| E5 | 65.6 | 72.6 | 91,447 | 9.2 | 27.5 | 18.3 | 7,654.9 |
| E6 | 71.6 | 78.2 | 87,573 | 8.3 | 26.1 | 17.2 | 7,198.3 |
| E7 | 57.2 | 65.3 | 100,753 | 13.4 | 32.3 | 21.3 | 8,936.2 |

## Impact of progressive perturbation and adaptive repair

Table 2 and Figure 1 show that disabling *P* (E1) reduces recall from 96.9% to 30.9%, VSR from 77.9% to 21.1%, and depth from 83.6% to 28.7%. E1 incurs only 27,093 API calls and takes 5.1 minutes per mini program, despite a perturbation count close to that of the full configuration. The lower cost is consistent with premature termination of candidate chains rather than improved validation efficiency. When both *P* and *R* are disabled (E3), recall, VSR, and depth are nearly identical to those of E1 (30.3%, 20.8%, and 28.4%, respectively). By contrast, retaining *P* without adaptive repair (E2) increases recall to 51.7%, VSR to 44.7%, and depth to 51.3%. The recall gain associated with *R* is 45.2 percentage points when *P* is enabled (E0 vs. E2), compared with only 0.6 percentage points when *P* is disabled (E1 vs. E3). The larger gain with *P* enabled is consistent with the complementary roles of the two components described in Sections 4.5 and 4.6.

## Contributions of individual adaptive repair strategies

Disabling request reconstruction (E4) reduces recall to 50.8%, VSR to 44.4%, and depth to 51.1%, closely matching E2 (51.7%, 44.7%, and 51.3%). The observed similarity highlights the central contribution of *R*<sub>1</sub> within the repair component. Disabling predecessor re-execution (E5) or local authentication repair (E6) instead yields substantially higher recall (81.2% and 89.6%) and execution depth (72.6% and 78.2%) than E4, but both configurations remain inferior to the full system. As described in Section 4.6, these strategies address distinct categories of incidental workflow-state and local authentication-context failures, respectively. The results suggest complementary contributions to reducing false negatives. They do not establish a strict dependency among the strategies.

The partial configuration E7 (*P* + *R*<sub>1</sub> only) increases recall relative to E2 by 20.5 percentage points (51.7% to 72.2%), and increases VSR and depth to 57.2% and 65.3%, respectively. Nevertheless, it remains 24.7 percentage points below E0 in recall and incurs the highest aggregate API-call count (100,753), repair count (13.4 per mini program), and mean runtime (21.3 minutes). E5 and E6 also take longer than E0, averaging 18.3 and 17.2 minutes per mini program, respectively, compared with 15.6 minutes for E0. The full configuration thus combines higher recall with lower mean runtime than E5–E7. Attributing the additional cost to specific failures would require per-chain execution records.

Overall, E0 achieves the highest recall, F1-score, VSR, and depth, while precision stays above 97% across the eight configurations. The ablation results indicate that progressive perturbation and adaptive repair jointly contribute to detection coverage, with the three repair strategies providing complementary benefits.
