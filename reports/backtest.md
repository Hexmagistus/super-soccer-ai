# SUPER SOCCER AI - walk-forward backtest

Model ssa-0.2.0. v0.2 combination (all chosen on the validation season, n=3205): {'alpha': 0.6, 'w_core': 0.7659961188039859, 'w_logit': 0.23400388119601412, 'T': 0.9032678956981768, 'd': 0.10611251112664781, 'val_log_loss': 1.0035420968935516, 'n_val': 3205, 'market': {'w_model': -0.2625802117515806, 'w_market': 1.3821709644432099, 'val_log_loss': 0.9673824456130709, 'n_val': 2304, 'val_market_only_log_loss': 0.9696827142157589, 'odds': 'average pre-closing odds (football-data Avg/BbAv columns), NOT closing'}}

v0.1 ensemble weights (kept as the 'before' baseline): {'poisson': 0.0, 'dc': 0.7, 'elo': 0.0, 'logit': 0.3}

Test matches: 8242. 95% bootstrap CIs in brackets.

| Model | n | Accuracy | Log loss | Brier | RPS |
|---|---|---|---|---|---|
| Ensemble v0.2 | 8242 | 0.5039 [0.4930, 0.5148] | 1.0115 [1.0023, 1.0203] | 0.6052 [0.5992, 0.6116] | 0.2081 [0.2054, 0.2107] |
| Ensemble v0.1 (before) | 8242 | 0.5021 [0.4916, 0.5125] | 1.0127 [1.0043, 1.0213] | 0.6061 [0.5996, 0.6123] | 0.2086 [0.2059, 0.2112] |
| Poisson | 8242 | 0.5008 [0.4896, 0.5104] | 1.0149 [1.0061, 1.0237] | 0.6077 [0.6011, 0.6140] | 0.2093 [0.2066, 0.2120] |
| Dixon-Coles | 8242 | 0.5008 [0.4903, 0.5108] | 1.0151 [1.0069, 1.0240] | 0.6078 [0.6012, 0.6142] | 0.2094 [0.2067, 0.2121] |
| Elo | 8242 | 0.5006 [0.4896, 0.5114] | 1.0155 [1.0064, 1.0240] | 0.6080 [0.6019, 0.6140] | 0.2094 [0.2069, 0.2121] |
| Logistic | 8242 | 0.4960 [0.4853, 0.5068] | 1.0224 [1.0131, 1.0324] | 0.6119 [0.6054, 0.6184] | 0.2107 [0.2080, 0.2134] |
| Base rates | 8242 | 0.4452 [0.4344, 0.4555] | 1.0703 [1.0643, 1.0753] | 0.6471 [0.6434, 0.6509] | 0.2284 [0.2265, 0.2301] |
| Bookmaker closing (subset) | 6133 | 0.5205 [0.5079, 0.5325] | 0.9884 [0.9783, 0.9988] | 0.5901 [0.5823, 0.5973] | 0.2013 [0.1981, 0.2042] |
| Ensemble v0.2 (same subset) | 6133 | 0.5073 [0.4945, 0.5201] | 1.0073 [0.9968, 1.0177] | 0.6024 [0.5958, 0.6092] | 0.2070 [0.2040, 0.2102] |
| Ensemble v0.1 (same subset) | 6133 | 0.5045 [0.4916, 0.5175] | 1.0087 [0.9983, 1.0187] | 0.6033 [0.5962, 0.6105] | 0.2075 [0.2044, 0.2106] |
| Model + market (pre-closing avg odds) | 4370 | 0.5211 [0.5073, 0.5355] | 0.9819 [0.9672, 0.9975] | 0.5858 [0.5758, 0.5960] | 0.1991 [0.1952, 0.2031] |
| Bookmaker pre-closing avg (market subset) | 4370 | 0.5233 [0.5078, 0.5378] | 0.9822 [0.9697, 0.9955] | 0.5857 [0.5764, 0.5942] | 0.1992 [0.1958, 0.2031] |
| Bookmaker closing (market subset) | 4370 | 0.5277 [0.5119, 0.5428] | 0.9801 [0.9673, 0.9933] | 0.5843 [0.5755, 0.5942] | 0.1986 [0.1952, 0.2022] |
| Home always | 8242 | 0.4452 [0.4347, 0.4558] | - | - | - |

v0.2 minus v0.1 (paired bootstrap 95% CI): {'log_loss': -0.0013, 'log_loss_ci': [-0.0024, -0.0001], 'rps': -0.00046, 'rps_ci': [-0.00077, -0.00015]}
v0.1 minus bookmaker closing log loss: {'mean': 0.0203, 'ci': [0.0162, 0.0245]}
v0.2 minus bookmaker closing RPS: {'mean': 0.00565, 'ci': [0.00429, 0.00695]}
Model+market minus closing log loss: {'mean': 0.0018, 'ci': [-0.0012, 0.0045]}; minus pre-closing: {'mean': -0.0003, 'ci': [-0.0024, 0.0018]}
Ensemble minus bookmaker log loss: {'mean': 0.0189, 'ci': [0.0144, 0.0234]}
Ensemble minus base-rate log loss: {'mean': -0.0588, 'ci': [-0.0663, -0.0518]}
Exact-score hit rate (top score): {'rate': 0.123, 'ci': [0.1157, 0.1302], 'mean_top_score_prob': 0.1303}
Total goals MAE: {'model': 1.3083, 'ci': [1.2877, 1.3294], 'baseline_train_mean': 1.3166}
ECE: 0.0068

## Calibration (all outcomes pooled)

| bin | n | mean predicted | observed |
|---|---|---|---|
| 0.0-0.1 | 449 | 0.0734 | 0.0802 |
| 0.1-0.2 | 2830 | 0.16 | 0.1707 |
| 0.2-0.3 | 9771 | 0.2579 | 0.2562 |
| 0.3-0.4 | 5039 | 0.3404 | 0.3314 |
| 0.4-0.5 | 3118 | 0.4476 | 0.458 |
| 0.5-0.6 | 1980 | 0.5461 | 0.5369 |
| 0.6-0.7 | 1082 | 0.6423 | 0.658 |
| 0.7-0.8 | 365 | 0.7437 | 0.7397 |
| 0.8-0.9 | 87 | 0.8409 | 0.8621 |
| 0.9-1.0 | 5 | 0.9092 | 0.4 |

## By league

| League | n | v0.2 log loss | v0.1 log loss | v0.2-v0.1 [95% CI] | v0.2 RPS | v0.1 RPS | Base LL | Book closing LL (subset) | v0.2-book [95% CI] | ECE |
|---|---|---|---|---|---|---|---|---|---|---|
| BRA | 1140 | 1.0099 [0.9861, 1.0329] | 1.0107 | -0.0008 [-0.0034, 0.0017] | 0.2052 | 0.2054 | 1.049 | 0.9804 | 0.0274 [0.0131, 0.0409] | 0.0085 |
| D1 | 720 | 0.9916 [0.9557, 1.0253] | 0.9939 | -0.0024 [-0.0066, 0.002] | 0.2025 | 0.2036 | 1.0776 | 0.9688 | 0.0254 [0.0107, 0.0403] | 0.0166 |
| E0 | 900 | 1.0057 [0.9772, 1.0309] | 1.0085 | -0.0029 [-0.0069, 0.0013] | 0.2048 | 0.2054 | 1.0842 | 0.9871 | 0.008 [-0.0038, 0.0193] | 0.0083 |
| E1 | 1344 | 1.0516 [1.0349, 1.0703] | 1.0552 | -0.0036 [-0.0062, -0.0007] | 0.2171 | 0.2181 | 1.0776 | 1.0377 | 0.0128 [0.0034, 0.0221] | 0.0189 |
| F1 | 729 | 0.9816 [0.9496, 1.0152] | 0.9834 | -0.0018 [-0.0057, 0.0021] | 0.206 | 0.2068 | 1.0585 | 0.9572 | 0.0195 [0.0052, 0.0336] | 0.0197 |
| I1 | 900 | 0.9691 [0.9412, 0.9979] | 0.9716 | -0.0025 [-0.006, 0.0011] | 0.1939 | 0.1947 | 1.0846 | 0.9533 | 0.0122 [0.0009, 0.0229] | 0.0229 |
| SP1 | 912 | 0.9700 [0.9420, 0.9996] | 0.9723 | -0.0023 [-0.0063, 0.0016] | 0.1967 | 0.1975 | 1.0642 | 0.9421 | 0.0202 [0.0111, 0.0299] | 0.0108 |
| USA | 1597 | 1.0522 [1.0315, 1.0720] | 1.0488 | 0.0034 [0.0011, 0.0056] | 0.2226 | 0.2219 | 1.0688 | 1.0281 | 0.0268 [0.0135, 0.0394] | 0.0184 |
| PSL | 690 | 1.0141 [0.9883, 1.0403] | - | - | 0.2029 | - | 1.0823 | n/a | - | 0.0096 |

## By league and season

| League season | n | Ens LL | Base LL | Book LL | Ens RPS | Book RPS |
|---|---|---|---|---|---|---|
| BRA 2024 | 380 | 1.0301 | 1.0574 | 0.9854 | 0.2116 | 0.1969 |
| BRA 2025 | 380 | 0.9901 | 1.0403 | 0.9748 | 0.2 | 0.1965 |
| BRA 2026 | 380 | 1.0095 | 1.0493 | n/a | 0.2042 | n/a |
| D1 2024-25 | 306 | 1.0158 | 1.0929 | 0.9882 | 0.209 | 0.2019 |
| D1 2025-26 | 306 | 0.9672 | 1.0712 | 0.9205 | 0.1943 | 0.1857 |
| D1 2026-27 | 108 | 0.992 | 1.0525 | 0.9803 | 0.2075 | 0.2047 |
| E0 2024-25 | 380 | 0.9842 | 1.0826 | 0.9664 | 0.2021 | 0.1961 |
| E0 2025-26 | 380 | 1.0186 | 1.0841 | 0.9875 | 0.2067 | 0.1994 |
| E0 2026-27 | 140 | 1.0288 | 1.0893 | 1.0426 | 0.207 | 0.2084 |
| E1 2024-25 | 552 | 1.0248 | 1.0714 | 1.0274 | 0.2067 | 0.2076 |
| E1 2025-26 | 552 | 1.065 | 1.0831 | 1.0502 | 0.2234 | 0.2198 |
| E1 2026-27 | 240 | 1.0825 | 1.0791 | 1.0472 | 0.2265 | 0.2148 |
| F1 2024-25 | 306 | 0.9757 | 1.0513 | 0.955 | 0.2075 | 0.2009 |
| F1 2025-26 | 306 | 0.9884 | 1.0655 | 0.9592 | 0.204 | 0.2018 |
| F1 2026-27 | 117 | 0.9792 | 1.0591 | 0.9603 | 0.2071 | 0.2011 |
| I1 2024-25 | 380 | 0.9631 | 1.0906 | 0.9513 | 0.1885 | 0.1841 |
| I1 2025-26 | 380 | 0.9964 | 1.0899 | 0.9907 | 0.2015 | 0.1933 |
| I1 2026-27 | 140 | 0.9113 | 1.0542 | 0.9057 | 0.1878 | 0.1885 |
| SP1 2024-25 | 380 | 0.9735 | 1.0713 | 0.9463 | 0.1953 | 0.1875 |
| SP1 2025-26 | 380 | 0.9738 | 1.0488 | 0.9484 | 0.1989 | 0.1867 |
| SP1 2026-27 | 152 | 0.9517 | 1.0849 | 0.9236 | 0.1946 | 0.1867 |
| USA 2024 | 522 | 1.064 | 1.0731 | 1.0296 | 0.2263 | 0.2165 |
| USA 2025 | 540 | 1.044 | 1.0742 | 1.0267 | 0.2194 | 0.2152 |
| USA 2026 | 535 | 1.0491 | 1.0592 | n/a | 0.2223 | n/a |

## Value rule ROI (test seasons, average pre-closing odds)

v0.2, all leagues: {'n_bets': 1719, 'roi': -0.108, 'roi_ci95': [-0.1766, -0.0382], 'profit_units': -185.68, 'mean_odds': 3.25, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

v0.1, all leagues: {'n_bets': 1954, 'roi': -0.1298, 'roi_ci95': [-0.1922, -0.0675], 'profit_units': -253.65, 'mean_odds': 3.202, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Model + market variant, all leagues: {'n_bets': 107, 'roi': 0.0997, 'roi_ci95': [-0.0811, 0.2801], 'profit_units': 10.67, 'mean_odds': 1.878, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Validated leagues only (['E0']): {'n_bets': 293, 'roi': 0.0149, 'roi_ci95': [-0.1694, 0.2033], 'profit_units': 4.36, 'mean_odds': 3.515, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

By league:

- BRA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- D1: {'n_bets': 192, 'roi': -0.2486, 'roi_ci95': [-0.4432, -0.0539], 'profit_units': -47.74, 'mean_odds': 3.101, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E0: {'n_bets': 293, 'roi': 0.0149, 'roi_ci95': [-0.1606, 0.201], 'profit_units': 4.36, 'mean_odds': 3.515, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E1: {'n_bets': 414, 'roi': -0.1465, 'roi_ci95': [-0.2874, 0.0049], 'profit_units': -60.65, 'mean_odds': 3.212, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- F1: {'n_bets': 248, 'roi': 0.0781, 'roi_ci95': [-0.1015, 0.2583], 'profit_units': 19.38, 'mean_odds': 3.103, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- I1: {'n_bets': 331, 'roi': -0.1483, 'roi_ci95': [-0.3074, 0.0139], 'profit_units': -49.09, 'mean_odds': 3.509, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- SP1: {'n_bets': 241, 'roi': -0.2155, 'roi_ci95': [-0.3678, -0.0422], 'profit_units': -51.94, 'mean_odds': 2.91, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- USA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

## South Africa PSL (season-ahead, separate method)

Season-ahead backtest (the source has no dates, so no in-season refits are possible): for each test season,
    fit Poisson and Dixon-Coles on ALL usable earlier seasons (season-level decay: weight 0.5 per season back),
    predict every match of the test season, and compare with base rates of the training seasons and 'always home'.
    Ensemble = fixed 50/50 Poisson/DC (no weight tuning, so no validation season is consumed).
    v0.2: also fits the joint Dixon-Coles with the promoted-team prior ('dcj'); teams new to the PSL get the jointly
    estimated promoted-team strength instead of the league average. 'ens_v2' = 50/50 Poisson/DCJ. It is adopted for
    PSL predictions only if it beats 'ens' on the FIRST test season (used as validation, reported as 'v2_gate').

Test matches: 690 (seasons ['2023-24', '2024-25', '2025-26']); data seasons used: ['2022-23', '2023-24', '2024-25', '2025-26', '2026-27']

- ens: log loss 1.0141 [0.9883, 1.0403], RPS 0.2029 [0.1950, 0.2107], Brier 0.6089 [0.5911, 0.6270], accuracy 0.4797 [0.4434, 0.5160]
- ens_v2: log loss 1.0125 [0.9865, 1.0390], RPS 0.2025 [0.1946, 0.2112], Brier 0.6081 [0.5908, 0.6266], accuracy 0.4638 [0.4275, 0.5014]
- poisson: log loss 1.0136 [0.9860, 1.0408], RPS 0.2029 [0.1941, 0.2117], Brier 0.6086 [0.5894, 0.6275], accuracy 0.4754 [0.4391, 0.5131]
- dc: log loss 1.0148 [0.9865, 1.0433], RPS 0.2030 [0.1941, 0.2116], Brier 0.6094 [0.5920, 0.6276], accuracy 0.4696 [0.4319, 0.5058]
- dcj: log loss 1.0133 [0.9866, 1.0403], RPS 0.2026 [0.1939, 0.2108], Brier 0.6089 [0.5898, 0.6270], accuracy 0.4594 [0.4203, 0.4971]
- base: log loss 1.0823 [1.0691, 1.0956], RPS 0.2248 [0.2182, 0.2313], Brier 0.6553 [0.6464, 0.6643], accuracy 0.4232 [0.3884, 0.4580]
- always home: accuracy 0.4232 [0.3841, 0.4623]
- ensemble minus base log loss: {'mean': -0.0682, 'ci': [-0.0919, -0.0446]}; ECE 0.0096
- v2 (Poisson/DCJ) minus v1: {'mean': -0.0016, 'ci': [-0.0045, 0.0013]}; gate: {'season': '2023-24', 'ens_v2_log_loss': 1.0272, 'ens_log_loss': 1.0273, 'adopted': True}
- missing: No odds (no bookmaker benchmark, no value backtest), no shots, no dates (no Elo/form/logit models).

Past performance does not guarantee future results. No betting outcome is guaranteed.