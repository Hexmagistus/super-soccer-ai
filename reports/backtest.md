# SUPER SOCCER AI - walk-forward backtest

Model ssa-0.2.0. v0.2 combination (all chosen on the validation season, n=3205): {'alpha': 0.6, 'w_core': 0.7659961188039859, 'w_logit': 0.23400388119601412, 'T': 0.9032678956981768, 'd': 0.10611251112664781, 'val_log_loss': 1.0035420968935516, 'n_val': 3205, 'market': {'w_model': -0.2625802117515806, 'w_market': 1.3821709644432099, 'val_log_loss': 0.9673824456130709, 'n_val': 2304, 'val_market_only_log_loss': 0.9696827142157589, 'odds': 'average pre-closing odds (football-data Avg/BbAv columns), NOT closing'}}

v0.1 ensemble weights (kept as the 'before' baseline): {'poisson': 0.0, 'dc': 0.7, 'elo': 0.0, 'logit': 0.3}

Test matches: 8165. 95% bootstrap CIs in brackets.

| Model | n | Accuracy | Log loss | Brier | RPS |
|---|---|---|---|---|---|
| Ensemble v0.2 | 8165 | 0.5050 [0.4944, 0.5153] | 1.0107 [1.0015, 1.0197] | 0.6047 [0.5985, 0.6110] | 0.2080 [0.2055, 0.2107] |
| Ensemble v0.1 (before) | 8165 | 0.5029 [0.4923, 0.5138] | 1.0120 [1.0035, 1.0203] | 0.6056 [0.5996, 0.6119] | 0.2084 [0.2060, 0.2112] |
| Poisson | 8165 | 0.5020 [0.4910, 0.5127] | 1.0142 [1.0056, 1.0235] | 0.6073 [0.6006, 0.6138] | 0.2092 [0.2067, 0.2117] |
| Dixon-Coles | 8165 | 0.5020 [0.4914, 0.5123] | 1.0144 [1.0057, 1.0241] | 0.6073 [0.6012, 0.6136] | 0.2092 [0.2065, 0.2118] |
| Elo | 8165 | 0.5013 [0.4910, 0.5115] | 1.0146 [1.0054, 1.0235] | 0.6074 [0.6014, 0.6134] | 0.2092 [0.2067, 0.2116] |
| Logistic | 8165 | 0.4966 [0.4868, 0.5069] | 1.0213 [1.0117, 1.0311] | 0.6112 [0.6047, 0.6179] | 0.2104 [0.2075, 0.2133] |
| Base rates | 8165 | 0.4453 [0.4344, 0.4554] | 1.0701 [1.0648, 1.0755] | 0.6470 [0.6434, 0.6506] | 0.2284 [0.2267, 0.2304] |
| Bookmaker closing (subset) | 6060 | 0.5213 [0.5087, 0.5350] | 0.9870 [0.9764, 0.9974] | 0.5891 [0.5812, 0.5966] | 0.2011 [0.1982, 0.2042] |
| Ensemble v0.2 (same subset) | 6060 | 0.5087 [0.4965, 0.5208] | 1.0061 [0.9953, 1.0157] | 0.6016 [0.5948, 0.6085] | 0.2068 [0.2035, 0.2097] |
| Ensemble v0.1 (same subset) | 6060 | 0.5056 [0.4931, 0.5187] | 1.0075 [0.9972, 1.0186] | 0.6026 [0.5952, 0.6098] | 0.2072 [0.2045, 0.2103] |
| Model + market (pre-closing avg odds) | 4297 | 0.5222 [0.5069, 0.5369] | 0.9795 [0.9650, 0.9937] | 0.5841 [0.5744, 0.5947] | 0.1985 [0.1945, 0.2026] |
| Bookmaker pre-closing avg (market subset) | 4297 | 0.5246 [0.5094, 0.5397] | 0.9801 [0.9674, 0.9922] | 0.5842 [0.5750, 0.5930] | 0.1987 [0.1950, 0.2025] |
| Bookmaker closing (market subset) | 4297 | 0.5290 [0.5136, 0.5446] | 0.9781 [0.9643, 0.9913] | 0.5829 [0.5735, 0.5924] | 0.1982 [0.1946, 0.2018] |
| Home always | 8165 | 0.4453 [0.4344, 0.4555] | - | - | - |

v0.2 minus v0.1 (paired bootstrap 95% CI): {'log_loss': -0.0013, 'log_loss_ci': [-0.0024, -0.0002], 'rps': -0.00047, 'rps_ci': [-0.00076, -0.00017]}
v0.1 minus bookmaker closing log loss: {'mean': 0.0205, 'ci': [0.0162, 0.025]}
v0.2 minus bookmaker closing RPS: {'mean': 0.00569, 'ci': [0.00441, 0.00703]}
Model+market minus closing log loss: {'mean': 0.0013, 'ci': [-0.0015, 0.0044]}; minus pre-closing: {'mean': -0.0006, 'ci': [-0.0026, 0.0014]}
Ensemble minus bookmaker log loss: {'mean': 0.0191, 'ci': [0.015, 0.023]}
Ensemble minus base-rate log loss: {'mean': -0.0594, 'ci': [-0.0666, -0.0516]}
Exact-score hit rate (top score): {'rate': 0.1232, 'ci': [0.1166, 0.1302], 'mean_top_score_prob': 0.1303}
Total goals MAE: {'model': 1.3072, 'ci': [1.2865, 1.3283], 'baseline_train_mean': 1.3154}
ECE: 0.0076

## Calibration (all outcomes pooled)

| bin | n | mean predicted | observed |
|---|---|---|---|
| 0.0-0.1 | 444 | 0.0733 | 0.0788 |
| 0.1-0.2 | 2800 | 0.16 | 0.1707 |
| 0.2-0.3 | 9679 | 0.258 | 0.2557 |
| 0.3-0.4 | 4997 | 0.3403 | 0.3308 |
| 0.4-0.5 | 3099 | 0.4476 | 0.4601 |
| 0.5-0.6 | 1954 | 0.5461 | 0.5363 |
| 0.6-0.7 | 1070 | 0.6423 | 0.6607 |
| 0.7-0.8 | 362 | 0.744 | 0.7403 |
| 0.8-0.9 | 85 | 0.8411 | 0.8588 |
| 0.9-1.0 | 5 | 0.9092 | 0.4 |

## By league

| League | n | v0.2 log loss | v0.1 log loss | v0.2-v0.1 [95% CI] | v0.2 RPS | v0.1 RPS | Base LL | Book closing LL (subset) | v0.2-book [95% CI] | ECE |
|---|---|---|---|---|---|---|---|---|---|---|
| BRA | 1140 | 1.0099 [0.9864, 1.0321] | 1.0107 | -0.0008 [-0.0034, 0.0018] | 0.2052 | 0.2054 | 1.049 | 0.9804 | 0.0274 [0.0117, 0.0427] | 0.0085 |
| D1 | 711 | 0.9931 [0.9587, 1.0257] | 0.9954 | -0.0023 [-0.0067, 0.002] | 0.2026 | 0.2036 | 1.0785 | 0.9703 | 0.026 [0.0116, 0.0418] | 0.0175 |
| E0 | 890 | 1.0040 [0.9731, 1.0310] | 1.007 | -0.003 [-0.0068, 0.0013] | 0.2047 | 0.2053 | 1.0833 | 0.983 | 0.0099 [-0.0025, 0.0215] | 0.0082 |
| E1 | 1320 | 1.0494 [1.0327, 1.0667] | 1.0531 | -0.0037 [-0.0066, -0.0011] | 0.2168 | 0.2179 | 1.0767 | 1.0352 | 0.0125 [0.0032, 0.0211] | 0.0177 |
| F1 | 720 | 0.9808 [0.9489, 1.0115] | 0.9828 | -0.002 [-0.0058, 0.0023] | 0.2057 | 0.2066 | 1.0581 | 0.9557 | 0.02 [0.0061, 0.0357] | 0.0201 |
| I1 | 890 | 0.9657 [0.9383, 0.9934] | 0.968 | -0.0023 [-0.0057, 0.0011] | 0.193 | 0.1938 | 1.0851 | 0.9498 | 0.0114 [-0.0002, 0.023] | 0.0248 |
| SP1 | 901 | 0.9699 [0.9397, 1.0011] | 0.9723 | -0.0024 [-0.0063, 0.0011] | 0.1965 | 0.1973 | 1.0643 | 0.942 | 0.02 [0.0097, 0.0298] | 0.0119 |
| USA | 1593 | 1.0527 [1.0349, 1.0718] | 1.0493 | 0.0034 [0.0012, 0.0057] | 0.2226 | 0.2219 | 1.0692 | 1.0281 | 0.0268 [0.0143, 0.0383] | 0.0186 |
| PSL | 690 | 1.0141 [0.9881, 1.0407] | - | - | 0.2029 | - | 1.0823 | n/a | - | 0.0096 |

## By league and season

| League season | n | Ens LL | Base LL | Book LL | Ens RPS | Book RPS |
|---|---|---|---|---|---|---|
| BRA 2024 | 380 | 1.0301 | 1.0574 | 0.9854 | 0.2116 | 0.1969 |
| BRA 2025 | 380 | 0.9901 | 1.0403 | 0.9748 | 0.2 | 0.1965 |
| BRA 2026 | 380 | 1.0095 | 1.0493 | n/a | 0.2042 | n/a |
| D1 2024-25 | 306 | 1.0158 | 1.0929 | 0.9882 | 0.209 | 0.2019 |
| D1 2025-26 | 306 | 0.9672 | 1.0712 | 0.9205 | 0.1943 | 0.1857 |
| D1 2026-27 | 99 | 1.0033 | 1.0567 | 0.9898 | 0.2081 | 0.205 |
| E0 2024-25 | 380 | 0.9842 | 1.0826 | 0.9664 | 0.2021 | 0.1961 |
| E0 2025-26 | 380 | 1.0186 | 1.0841 | 0.9875 | 0.2067 | 0.1994 |
| E0 2026-27 | 130 | 1.0194 | 1.0831 | 1.0245 | 0.2065 | 0.2059 |
| E1 2024-25 | 552 | 1.0248 | 1.0714 | 1.0274 | 0.2067 | 0.2076 |
| E1 2025-26 | 552 | 1.065 | 1.0831 | 1.0502 | 0.2234 | 0.2198 |
| E1 2026-27 | 216 | 1.0726 | 1.0738 | 1.0362 | 0.2258 | 0.214 |
| F1 2024-25 | 306 | 0.9757 | 1.0513 | 0.955 | 0.2075 | 0.2009 |
| F1 2025-26 | 306 | 0.9884 | 1.0655 | 0.9592 | 0.204 | 0.2018 |
| F1 2026-27 | 108 | 0.9738 | 1.0561 | 0.9524 | 0.2054 | 0.1987 |
| I1 2024-25 | 380 | 0.9631 | 1.0906 | 0.9513 | 0.1885 | 0.1841 |
| I1 2025-26 | 380 | 0.9964 | 1.0899 | 0.9907 | 0.2015 | 0.1933 |
| I1 2026-27 | 130 | 0.8836 | 1.0549 | 0.8832 | 0.1815 | 0.1832 |
| SP1 2024-25 | 380 | 0.9735 | 1.0713 | 0.9463 | 0.1953 | 0.1875 |
| SP1 2025-26 | 380 | 0.9738 | 1.0488 | 0.9484 | 0.1989 | 0.1867 |
| SP1 2026-27 | 141 | 0.9496 | 1.0871 | 0.9216 | 0.193 | 0.1853 |
| USA 2024 | 522 | 1.064 | 1.0731 | 1.0296 | 0.2263 | 0.2165 |
| USA 2025 | 540 | 1.044 | 1.0742 | 1.0267 | 0.2194 | 0.2152 |
| USA 2026 | 531 | 1.0504 | 1.0604 | n/a | 0.2223 | n/a |

## Value rule ROI (test seasons, average pre-closing odds)

v0.2, all leagues: {'n_bets': 1702, 'roi': -0.11, 'roi_ci95': [-0.1797, -0.0437], 'profit_units': -187.18, 'mean_odds': 3.249, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

v0.1, all leagues: {'n_bets': 1935, 'roi': -0.1352, 'roi_ci95': [-0.1942, -0.0762], 'profit_units': -261.65, 'mean_odds': 3.202, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Model + market variant, all leagues: {'n_bets': 107, 'roi': 0.0997, 'roi_ci95': [-0.0692, 0.2621], 'profit_units': 10.67, 'mean_odds': 1.878, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Validated leagues only (['E0', 'I1']): {'n_bets': 618, 'roi': -0.0819, 'roi_ci95': [-0.1994, 0.0389], 'profit_units': -50.61, 'mean_odds': 3.508, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

By league:

- BRA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- D1: {'n_bets': 190, 'roi': -0.2592, 'roi_ci95': [-0.4386, -0.0788], 'profit_units': -49.24, 'mean_odds': 3.093, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E0: {'n_bets': 289, 'roi': 0.0036, 'roi_ci95': [-0.1839, 0.1844], 'profit_units': 1.03, 'mean_odds': 3.508, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E1: {'n_bets': 411, 'roi': -0.1403, 'roi_ci95': [-0.2682, 0.0027], 'profit_units': -57.65, 'mean_odds': 3.213, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- F1: {'n_bets': 245, 'roi': 0.0657, 'roi_ci95': [-0.1195, 0.2608], 'profit_units': 16.09, 'mean_odds': 3.107, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- I1: {'n_bets': 329, 'roi': -0.157, 'roi_ci95': [-0.3265, 0.0041], 'profit_units': -51.64, 'mean_odds': 3.507, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- SP1: {'n_bets': 238, 'roi': -0.1923, 'roi_ci95': [-0.3583, -0.0293], 'profit_units': -45.77, 'mean_odds': 2.908, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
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

- ens: log loss 1.0141 [0.9881, 1.0407], RPS 0.2029 [0.1940, 0.2112], Brier 0.6089 [0.5903, 0.6269], accuracy 0.4797 [0.4435, 0.5159]
- ens_v2: log loss 1.0125 [0.9871, 1.0407], RPS 0.2025 [0.1942, 0.2108], Brier 0.6081 [0.5887, 0.6270], accuracy 0.4638 [0.4275, 0.5000]
- poisson: log loss 1.0136 [0.9860, 1.0424], RPS 0.2029 [0.1944, 0.2112], Brier 0.6086 [0.5903, 0.6283], accuracy 0.4754 [0.4391, 0.5116]
- dc: log loss 1.0148 [0.9879, 1.0421], RPS 0.2030 [0.1942, 0.2118], Brier 0.6094 [0.5894, 0.6273], accuracy 0.4696 [0.4304, 0.5058]
- dcj: log loss 1.0133 [0.9859, 1.0418], RPS 0.2026 [0.1938, 0.2110], Brier 0.6089 [0.5904, 0.6262], accuracy 0.4594 [0.4217, 0.4986]
- base: log loss 1.0823 [1.0689, 1.0967], RPS 0.2248 [0.2185, 0.2307], Brier 0.6553 [0.6457, 0.6651], accuracy 0.4232 [0.3884, 0.4594]
- always home: accuracy 0.4232 [0.387, 0.4609]
- ensemble minus base log loss: {'mean': -0.0682, 'ci': [-0.0902, -0.0452]}; ECE 0.0096
- v2 (Poisson/DCJ) minus v1: {'mean': -0.0016, 'ci': [-0.0042, 0.0014]}; gate: {'season': '2023-24', 'ens_v2_log_loss': 1.0272, 'ens_log_loss': 1.0273, 'adopted': True}
- missing: No odds (no bookmaker benchmark, no value backtest), no shots, no dates (no Elo/form/logit models).

Past performance does not guarantee future results. No betting outcome is guaranteed.