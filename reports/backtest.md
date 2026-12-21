# SUPER SOCCER AI - walk-forward backtest

Model ssa-0.2.0. v0.2 combination (all chosen on the validation season, n=3205): {'alpha': 0.6, 'w_core': 0.7659961188039859, 'w_logit': 0.23400388119601412, 'T': 0.9032678956981768, 'd': 0.10611251112664781, 'val_log_loss': 1.0035420970671318, 'n_val': 3205, 'market': {'w_model': -0.2625802117515806, 'w_market': 1.3821709644432099, 'val_log_loss': 0.9673824455491911, 'n_val': 2304, 'val_market_only_log_loss': 0.9696827142157589, 'odds': 'average pre-closing odds (football-data Avg/BbAv columns), NOT closing'}}

v0.1 ensemble weights (kept as the 'before' baseline): {'poisson': 0.0, 'dc': 0.7, 'elo': 0.0, 'logit': 0.3}

Test matches: 8304. 95% bootstrap CIs in brackets.

| Model | n | Accuracy | Log loss | Brier | RPS |
|---|---|---|---|---|---|
| Ensemble v0.2 | 8304 | 0.5031 [0.4924, 0.5132] | 1.0118 [1.0033, 1.0206] | 0.6055 [0.5989, 0.6119] | 0.2082 [0.2056, 0.2112] |
| Ensemble v0.1 (before) | 8304 | 0.5016 [0.4894, 0.5117] | 1.0131 [1.0047, 1.0223] | 0.6064 [0.6003, 0.6127] | 0.2087 [0.2060, 0.2114] |
| Poisson | 8304 | 0.5005 [0.4894, 0.5114] | 1.0153 [1.0062, 1.0248] | 0.6080 [0.6017, 0.6146] | 0.2094 [0.2070, 0.2120] |
| Dixon-Coles | 8304 | 0.5005 [0.4896, 0.5110] | 1.0154 [1.0068, 1.0245] | 0.6080 [0.6020, 0.6143] | 0.2095 [0.2068, 0.2120] |
| Elo | 8304 | 0.5000 [0.4892, 0.5106] | 1.0159 [1.0074, 1.0246] | 0.6083 [0.6024, 0.6143] | 0.2096 [0.2071, 0.2121] |
| Logistic | 8304 | 0.4958 [0.4843, 0.5065] | 1.0229 [1.0130, 1.0325] | 0.6122 [0.6056, 0.6192] | 0.2108 [0.2080, 0.2138] |
| Base rates | 8304 | 0.4452 [0.4342, 0.4557] | 1.0702 [1.0648, 1.0755] | 0.6470 [0.6432, 0.6509] | 0.2284 [0.2266, 0.2301] |
| Bookmaker closing (subset) | 6193 | 0.5191 [0.5067, 0.5322] | 0.9890 [0.9794, 0.9992] | 0.5905 [0.5830, 0.5978] | 0.2015 [0.1984, 0.2045] |
| Ensemble v0.2 (same subset) | 6193 | 0.5062 [0.4935, 0.5177] | 1.0079 [0.9977, 1.0184] | 0.6028 [0.5954, 0.6098] | 0.2072 [0.2041, 0.2104] |
| Ensemble v0.1 (same subset) | 6193 | 0.5038 [0.4909, 0.5169] | 1.0093 [0.9990, 1.0194] | 0.6038 [0.5965, 0.6104] | 0.2076 [0.2047, 0.2107] |
| Model + market (pre-closing avg odds) | 4430 | 0.5192 [0.5047, 0.5336] | 0.9831 [0.9684, 0.9980] | 0.5867 [0.5775, 0.5966] | 0.1995 [0.1955, 0.2033] |
| Bookmaker pre-closing avg (market subset) | 4430 | 0.5212 [0.5059, 0.5361] | 0.9832 [0.9708, 0.9955] | 0.5865 [0.5776, 0.5959] | 0.1995 [0.1958, 0.2034] |
| Bookmaker closing (market subset) | 4430 | 0.5257 [0.5117, 0.5404] | 0.9812 [0.9688, 0.9938] | 0.5851 [0.5761, 0.5948] | 0.1989 [0.1952, 0.2025] |
| Home always | 8304 | 0.4452 [0.4341, 0.4563] | - | - | - |

v0.2 minus v0.1 (paired bootstrap 95% CI): {'log_loss': -0.0013, 'log_loss_ci': [-0.0024, -0.0001], 'rps': -0.00046, 'rps_ci': [-0.00074, -0.00015]}
v0.1 minus bookmaker closing log loss: {'mean': 0.0203, 'ci': [0.0162, 0.0245]}
v0.2 minus bookmaker closing RPS: {'mean': 0.00564, 'ci': [0.00437, 0.00697]}
Model+market minus closing log loss: {'mean': 0.0019, 'ci': [-0.0008, 0.0047]}; minus pre-closing: {'mean': -0.0001, 'ci': [-0.0021, 0.0019]}
Ensemble minus bookmaker log loss: {'mean': 0.0189, 'ci': [0.0144, 0.0232]}
Ensemble minus base-rate log loss: {'mean': -0.0584, 'ci': [-0.0657, -0.0509]}
Exact-score hit rate (top score): {'rate': 0.1228, 'ci': [0.1161, 0.1296], 'mean_top_score_prob': 0.1302}
Total goals MAE: {'model': 1.3079, 'ci': [1.2851, 1.3295], 'baseline_train_mean': 1.317}
ECE: 0.0072

## Calibration (all outcomes pooled)

| bin | n | mean predicted | observed |
|---|---|---|---|
| 0.0-0.1 | 453 | 0.0734 | 0.0817 |
| 0.1-0.2 | 2853 | 0.1599 | 0.1714 |
| 0.2-0.3 | 9838 | 0.2579 | 0.256 |
| 0.3-0.4 | 5086 | 0.3404 | 0.3315 |
| 0.4-0.5 | 3135 | 0.4476 | 0.4584 |
| 0.5-0.6 | 1995 | 0.5461 | 0.5363 |
| 0.6-0.7 | 1090 | 0.6423 | 0.6578 |
| 0.7-0.8 | 369 | 0.7438 | 0.7344 |
| 0.8-0.9 | 88 | 0.8407 | 0.8636 |
| 0.9-1.0 | 5 | 0.9092 | 0.4 |

## By league

| League | n | v0.2 log loss | v0.1 log loss | v0.2-v0.1 [95% CI] | v0.2 RPS | v0.1 RPS | Base LL | Book closing LL (subset) | v0.2-book [95% CI] | ECE |
|---|---|---|---|---|---|---|---|---|---|---|
| BRA | 1140 | 1.0099 [0.9861, 1.0334] | 1.0107 | -0.0008 [-0.0033, 0.0017] | 0.2052 | 0.2054 | 1.049 | 0.9804 | 0.0274 [0.0123, 0.0425] | 0.0085 |
| D1 | 729 | 0.9935 [0.9593, 1.0315] | 0.9959 | -0.0024 [-0.0063, 0.0016] | 0.2035 | 0.2046 | 1.0771 | 0.9692 | 0.0274 [0.0132, 0.0429] | 0.0172 |
| E0 | 910 | 1.0053 [0.9780, 1.0340] | 1.0077 | -0.0024 [-0.0065, 0.0016] | 0.2046 | 0.205 | 1.0843 | 0.9877 | 0.0072 [-0.0042, 0.0186] | 0.0069 |
| E1 | 1356 | 1.0512 [1.0324, 1.0681] | 1.0551 | -0.0039 [-0.0071, -0.0008] | 0.2171 | 0.2181 | 1.0773 | 1.037 | 0.013 [0.0038, 0.0227] | 0.0191 |
| F1 | 738 | 0.9831 [0.9513, 1.0173] | 0.9849 | -0.0018 [-0.0058, 0.0017] | 0.2068 | 0.2077 | 1.0576 | 0.9601 | 0.0186 [0.0041, 0.0326] | 0.0197 |
| I1 | 910 | 0.9720 [0.9424, 0.9962] | 0.9744 | -0.0024 [-0.0058, 0.0011] | 0.1947 | 0.1955 | 1.0847 | 0.9573 | 0.0119 [0.0011, 0.0239] | 0.0216 |
| SP1 | 922 | 0.9702 [0.9400, 0.9984] | 0.9728 | -0.0025 [-0.0063, 0.0014] | 0.196 | 0.1968 | 1.0655 | 0.9427 | 0.02 [0.0111, 0.0293] | 0.0105 |
| USA | 1599 | 1.0518 [1.0347, 1.0702] | 1.0484 | 0.0034 [0.0012, 0.0057] | 0.2226 | 0.2219 | 1.0685 | 1.0281 | 0.0268 [0.0151, 0.0384] | 0.0183 |
| PSL | 690 | 1.0141 [0.9884, 1.0420] | - | - | 0.2029 | - | 1.0823 | n/a | - | 0.0096 |

## By league and season

| League season | n | Ens LL | Base LL | Book LL | Ens RPS | Book RPS |
|---|---|---|---|---|---|---|
| BRA 2024 | 380 | 1.0301 | 1.0574 | 0.9854 | 0.2116 | 0.1969 |
| BRA 2025 | 380 | 0.9901 | 1.0403 | 0.9748 | 0.2 | 0.1965 |
| BRA 2026 | 380 | 1.0095 | 1.0493 | n/a | 0.2042 | n/a |
| D1 2024-25 | 306 | 1.0158 | 1.0929 | 0.9882 | 0.209 | 0.2019 |
| D1 2025-26 | 306 | 0.9672 | 1.0712 | 0.9205 | 0.1943 | 0.1857 |
| D1 2026-27 | 117 | 1.004 | 1.0512 | 0.9815 | 0.2132 | 0.2075 |
| E0 2024-25 | 380 | 0.9842 | 1.0826 | 0.9664 | 0.2021 | 0.1961 |
| E0 2025-26 | 380 | 1.0186 | 1.0841 | 0.9875 | 0.2067 | 0.1994 |
| E0 2026-27 | 150 | 1.0253 | 1.0896 | 1.0417 | 0.2057 | 0.2081 |
| E1 2024-25 | 552 | 1.0248 | 1.0714 | 1.0274 | 0.2067 | 0.2076 |
| E1 2025-26 | 552 | 1.065 | 1.0831 | 1.0502 | 0.2234 | 0.2198 |
| E1 2026-27 | 252 | 1.079 | 1.0777 | 1.0436 | 0.2258 | 0.2139 |
| F1 2024-25 | 306 | 0.9757 | 1.0513 | 0.955 | 0.2075 | 0.2009 |
| F1 2025-26 | 306 | 0.9884 | 1.0655 | 0.9592 | 0.204 | 0.2018 |
| F1 2026-27 | 126 | 0.9881 | 1.0537 | 0.9733 | 0.212 | 0.2072 |
| I1 2024-25 | 380 | 0.9631 | 1.0906 | 0.9513 | 0.1885 | 0.1841 |
| I1 2025-26 | 380 | 0.9964 | 1.0899 | 0.9907 | 0.2015 | 0.1933 |
| I1 2026-27 | 150 | 0.9326 | 1.0567 | 0.9281 | 0.1931 | 0.1941 |
| SP1 2024-25 | 380 | 0.9735 | 1.0713 | 0.9463 | 0.1953 | 0.1875 |
| SP1 2025-26 | 380 | 0.9738 | 1.0488 | 0.9484 | 0.1989 | 0.1867 |
| SP1 2026-27 | 162 | 0.9542 | 1.0911 | 0.9275 | 0.1905 | 0.1829 |
| USA 2024 | 522 | 1.064 | 1.0731 | 1.0296 | 0.2263 | 0.2165 |
| USA 2025 | 540 | 1.044 | 1.0742 | 1.0267 | 0.2194 | 0.2152 |
| USA 2026 | 537 | 1.0479 | 1.0582 | n/a | 0.2222 | n/a |

## Value rule ROI (test seasons, average pre-closing odds)

v0.2, all leagues: {'n_bets': 1739, 'roi': -0.1042, 'roi_ci95': [-0.1675, -0.0395], 'profit_units': -181.24, 'mean_odds': 3.254, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

v0.1, all leagues: {'n_bets': 1975, 'roi': -0.1261, 'roi_ci95': [-0.1924, -0.0606], 'profit_units': -248.99, 'mean_odds': 3.206, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Model + market variant, all leagues: {'n_bets': 109, 'roi': 0.0795, 'roi_ci95': [-0.0973, 0.2545], 'profit_units': 8.67, 'mean_odds': 1.877, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Validated leagues only (['E0']): {'n_bets': 296, 'roi': 0.0303, 'roi_ci95': [-0.1444, 0.2102], 'profit_units': 8.98, 'mean_odds': 3.518, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

By league:

- BRA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- D1: {'n_bets': 195, 'roi': -0.2602, 'roi_ci95': [-0.4322, -0.0693], 'profit_units': -50.74, 'mean_odds': 3.1, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E0: {'n_bets': 296, 'roi': 0.0303, 'roi_ci95': [-0.1449, 0.2042], 'profit_units': 8.98, 'mean_odds': 3.518, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E1: {'n_bets': 417, 'roi': -0.146, 'roi_ci95': [-0.2823, -0.0178], 'profit_units': -60.88, 'mean_odds': 3.212, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- F1: {'n_bets': 251, 'roi': 0.0858, 'roi_ci95': [-0.0987, 0.2649], 'profit_units': 21.54, 'mean_odds': 3.102, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- I1: {'n_bets': 337, 'roi': -0.1371, 'roi_ci95': [-0.2952, 0.0232], 'profit_units': -46.2, 'mean_odds': 3.521, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- SP1: {'n_bets': 243, 'roi': -0.222, 'roi_ci95': [-0.3691, -0.0537], 'profit_units': -53.94, 'mean_odds': 2.919, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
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

- ens: log loss 1.0141 [0.9884, 1.0420], RPS 0.2029 [0.1946, 0.2115], Brier 0.6089 [0.5909, 0.6279], accuracy 0.4797 [0.4420, 0.5174]
- ens_v2: log loss 1.0125 [0.9843, 1.0377], RPS 0.2025 [0.1941, 0.2108], Brier 0.6081 [0.5897, 0.6262], accuracy 0.4638 [0.4275, 0.5014]
- poisson: log loss 1.0136 [0.9888, 1.0388], RPS 0.2029 [0.1947, 0.2112], Brier 0.6086 [0.5889, 0.6263], accuracy 0.4754 [0.4391, 0.5130]
- dc: log loss 1.0148 [0.9883, 1.0428], RPS 0.2030 [0.1943, 0.2115], Brier 0.6094 [0.5900, 0.6253], accuracy 0.4696 [0.4333, 0.5072]
- dcj: log loss 1.0133 [0.9839, 1.0408], RPS 0.2026 [0.1946, 0.2115], Brier 0.6089 [0.5890, 0.6272], accuracy 0.4594 [0.4246, 0.4942]
- base: log loss 1.0823 [1.0697, 1.0945], RPS 0.2248 [0.2186, 0.2308], Brier 0.6553 [0.6460, 0.6647], accuracy 0.4232 [0.3841, 0.4595]
- always home: accuracy 0.4232 [0.387, 0.4594]
- ensemble minus base log loss: {'mean': -0.0682, 'ci': [-0.091, -0.0452]}; ECE 0.0096
- v2 (Poisson/DCJ) minus v1: {'mean': -0.0016, 'ci': [-0.0047, 0.0014]}; gate: {'season': '2023-24', 'ens_v2_log_loss': 1.0272, 'ens_log_loss': 1.0273, 'adopted': True}
- missing: No odds (no bookmaker benchmark, no value backtest), no shots, no dates (no Elo/form/logit models).

Past performance does not guarantee future results. No betting outcome is guaranteed.