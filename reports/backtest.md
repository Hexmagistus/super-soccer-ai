# SUPER SOCCER AI - walk-forward backtest

Model ssa-0.2.0. v0.2 combination (all chosen on the validation season, n=3205): {'alpha': 0.6, 'w_core': 0.7659961188039859, 'w_logit': 0.23400388119601412, 'T': 0.9032678956981768, 'd': 0.10611251112664781, 'val_log_loss': 1.0035420970671318, 'n_val': 3205, 'market': {'w_model': -0.2625802117515806, 'w_market': 1.3821709644432099, 'val_log_loss': 0.9673824455491911, 'n_val': 2304, 'val_market_only_log_loss': 0.9696827142157589, 'odds': 'average pre-closing odds (football-data Avg/BbAv columns), NOT closing'}}

v0.1 ensemble weights (kept as the 'before' baseline): {'poisson': 0.0, 'dc': 0.7, 'elo': 0.0, 'logit': 0.3}

Test matches: 8121. 95% bootstrap CIs in brackets.

| Model | n | Accuracy | Log loss | Brier | RPS |
|---|---|---|---|---|---|
| Ensemble v0.2 | 8121 | 0.5041 [0.4933, 0.5151] | 1.0111 [1.0017, 1.0190] | 0.6050 [0.5985, 0.6115] | 0.2081 [0.2055, 0.2108] |
| Ensemble v0.1 (before) | 8121 | 0.5022 [0.4917, 0.5134] | 1.0124 [1.0039, 1.0212] | 0.6059 [0.5993, 0.6122] | 0.2085 [0.2061, 0.2113] |
| Poisson | 8121 | 0.5014 [0.4902, 0.5128] | 1.0146 [1.0055, 1.0235] | 0.6075 [0.6006, 0.6136] | 0.2093 [0.2067, 0.2119] |
| Dixon-Coles | 8121 | 0.5014 [0.4906, 0.5120] | 1.0148 [1.0059, 1.0251] | 0.6076 [0.6017, 0.6143] | 0.2093 [0.2068, 0.2119] |
| Elo | 8121 | 0.5004 [0.4891, 0.5114] | 1.0149 [1.0064, 1.0243] | 0.6076 [0.6017, 0.6140] | 0.2093 [0.2068, 0.2120] |
| Logistic | 8121 | 0.4958 [0.4843, 0.5065] | 1.0219 [1.0115, 1.0313] | 0.6116 [0.6056, 0.6185] | 0.2105 [0.2077, 0.2135] |
| Base rates | 8121 | 0.4446 [0.4341, 0.4555] | 1.0704 [1.0651, 1.0760] | 0.6472 [0.6433, 0.6509] | 0.2285 [0.2266, 0.2305] |
| Bookmaker closing (subset) | 6045 | 0.5209 [0.5085, 0.5327] | 0.9875 [0.9773, 0.9981] | 0.5894 [0.5819, 0.5972] | 0.2012 [0.1982, 0.2043] |
| Ensemble v0.2 (same subset) | 6045 | 0.5082 [0.4966, 0.5211] | 1.0067 [0.9964, 1.0179] | 0.6020 [0.5950, 0.6095] | 0.2070 [0.2039, 0.2100] |
| Ensemble v0.1 (same subset) | 6045 | 0.5052 [0.4925, 0.5178] | 1.0081 [0.9974, 1.0178] | 0.6030 [0.5950, 0.6102] | 0.2075 [0.2044, 0.2104] |
| Model + market (pre-closing avg odds) | 4282 | 0.5217 [0.5072, 0.5350] | 0.9800 [0.9659, 0.9945] | 0.5845 [0.5745, 0.5943] | 0.1988 [0.1949, 0.2030] |
| Bookmaker pre-closing avg (market subset) | 4282 | 0.5241 [0.5091, 0.5399] | 0.9806 [0.9683, 0.9931] | 0.5846 [0.5764, 0.5937] | 0.1990 [0.1955, 0.2027] |
| Bookmaker closing (market subset) | 4282 | 0.5285 [0.5131, 0.5439] | 0.9787 [0.9665, 0.9922] | 0.5833 [0.5746, 0.5925] | 0.1984 [0.1949, 0.2025] |
| Home always | 8121 | 0.4446 [0.4336, 0.4559] | - | - | - |

v0.2 minus v0.1 (paired bootstrap 95% CI): {'log_loss': -0.0013, 'log_loss_ci': [-0.0024, -0.0002], 'rps': -0.00047, 'rps_ci': [-0.00076, -0.00015]}
v0.1 minus bookmaker closing log loss: {'mean': 0.0207, 'ci': [0.0163, 0.0248]}
v0.2 minus bookmaker closing RPS: {'mean': 0.00572, 'ci': [0.00442, 0.00703]}
Model+market minus closing log loss: {'mean': 0.0013, 'ci': [-0.0014, 0.0044]}; minus pre-closing: {'mean': -0.0006, 'ci': [-0.0025, 0.0013]}
Ensemble minus bookmaker log loss: {'mean': 0.0192, 'ci': [0.0153, 0.0238]}
Ensemble minus base-rate log loss: {'mean': -0.0593, 'ci': [-0.0662, -0.0512]}
Exact-score hit rate (top score): {'rate': 0.123, 'ci': [0.1155, 0.1303], 'mean_top_score_prob': 0.1304}
Total goals MAE: {'model': 1.308, 'ci': [1.2878, 1.3308], 'baseline_train_mean': 1.3162}
ECE: 0.0073

## Calibration (all outcomes pooled)

| bin | n | mean predicted | observed |
|---|---|---|---|
| 0.0-0.1 | 441 | 0.0734 | 0.0771 |
| 0.1-0.2 | 2791 | 0.16 | 0.1709 |
| 0.2-0.3 | 9624 | 0.258 | 0.2565 |
| 0.3-0.4 | 4968 | 0.3404 | 0.3303 |
| 0.4-0.5 | 3080 | 0.4476 | 0.4594 |
| 0.5-0.6 | 1944 | 0.5461 | 0.5345 |
| 0.6-0.7 | 1065 | 0.6423 | 0.6601 |
| 0.7-0.8 | 361 | 0.744 | 0.7424 |
| 0.8-0.9 | 85 | 0.8411 | 0.8588 |
| 0.9-1.0 | 4 | 0.9108 | 0.5 |

## By league

| League | n | v0.2 log loss | v0.1 log loss | v0.2-v0.1 [95% CI] | v0.2 RPS | v0.1 RPS | Base LL | Book closing LL (subset) | v0.2-book [95% CI] | ECE |
|---|---|---|---|---|---|---|---|---|---|---|
| BRA | 1122 | 1.0082 [0.9839, 1.0309] | 1.0093 | -0.0011 [-0.0035, 0.0014] | 0.2047 | 0.2049 | 1.0491 | 0.9804 | 0.0274 [0.0123, 0.0413] | 0.0077 |
| D1 | 711 | 0.9931 [0.9583, 1.0293] | 0.9954 | -0.0023 [-0.0065, 0.0018] | 0.2026 | 0.2036 | 1.0785 | 0.9703 | 0.026 [0.0112, 0.0399] | 0.0175 |
| E0 | 880 | 1.0058 [0.9766, 1.0351] | 1.0087 | -0.0029 [-0.0069, 0.0014] | 0.2055 | 0.2061 | 1.0836 | 0.984 | 0.0109 [-0.001, 0.0231] | 0.0101 |
| E1 | 1320 | 1.0494 [1.0325, 1.0661] | 1.0531 | -0.0037 [-0.0066, -0.0008] | 0.2168 | 0.2179 | 1.0767 | 1.0352 | 0.0125 [0.0027, 0.0217] | 0.0177 |
| F1 | 720 | 0.9808 [0.9458, 1.0130] | 0.9828 | -0.002 [-0.0059, 0.002] | 0.2057 | 0.2066 | 1.0581 | 0.9557 | 0.02 [0.0056, 0.0337] | 0.0201 |
| I1 | 888 | 0.9665 [0.9394, 0.9960] | 0.9688 | -0.0024 [-0.0058, 0.0009] | 0.1932 | 0.194 | 1.085 | 0.9508 | 0.0113 [-0.0006, 0.0235] | 0.0242 |
| SP1 | 898 | 0.9710 [0.9408, 1.0014] | 0.9733 | -0.0024 [-0.0061, 0.0014] | 0.1968 | 0.1977 | 1.064 | 0.9431 | 0.0202 [0.0104, 0.0298] | 0.0117 |
| USA | 1582 | 1.0539 [1.0337, 1.0735] | 1.0505 | 0.0034 [0.0013, 0.0057] | 0.2228 | 0.2221 | 1.0705 | 1.0281 | 0.0268 [0.0148, 0.0387] | 0.0182 |
| PSL | 690 | 1.0141 [0.9875, 1.0430] | - | - | 0.2029 | - | 1.0823 | n/a | - | 0.0096 |

## By league and season

| League season | n | Ens LL | Base LL | Book LL | Ens RPS | Book RPS |
|---|---|---|---|---|---|---|
| BRA 2024 | 380 | 1.0301 | 1.0574 | 0.9854 | 0.2116 | 0.1969 |
| BRA 2025 | 380 | 0.9901 | 1.0403 | 0.9748 | 0.2 | 0.1965 |
| BRA 2026 | 362 | 1.0043 | 1.0497 | n/a | 0.2025 | n/a |
| D1 2024-25 | 306 | 1.0158 | 1.0929 | 0.9882 | 0.209 | 0.2019 |
| D1 2025-26 | 306 | 0.9672 | 1.0712 | 0.9205 | 0.1943 | 0.1857 |
| D1 2026-27 | 99 | 1.0033 | 1.0567 | 0.9898 | 0.2081 | 0.205 |
| E0 2024-25 | 380 | 0.9842 | 1.0826 | 0.9664 | 0.2021 | 0.1961 |
| E0 2025-26 | 380 | 1.0186 | 1.0841 | 0.9875 | 0.2067 | 0.1994 |
| E0 2026-27 | 120 | 1.0336 | 1.0852 | 1.0338 | 0.2125 | 0.211 |
| E1 2024-25 | 552 | 1.0248 | 1.0714 | 1.0274 | 0.2067 | 0.2076 |
| E1 2025-26 | 552 | 1.065 | 1.0831 | 1.0502 | 0.2234 | 0.2198 |
| E1 2026-27 | 216 | 1.0726 | 1.0738 | 1.0362 | 0.2258 | 0.214 |
| F1 2024-25 | 306 | 0.9757 | 1.0513 | 0.955 | 0.2075 | 0.2009 |
| F1 2025-26 | 306 | 0.9884 | 1.0655 | 0.9592 | 0.204 | 0.2018 |
| F1 2026-27 | 108 | 0.9738 | 1.0561 | 0.9524 | 0.2054 | 0.1987 |
| I1 2024-25 | 380 | 0.9631 | 1.0906 | 0.9513 | 0.1885 | 0.1841 |
| I1 2025-26 | 380 | 0.9964 | 1.0899 | 0.9907 | 0.2015 | 0.1933 |
| I1 2026-27 | 128 | 0.8876 | 1.0537 | 0.8875 | 0.1823 | 0.1841 |
| SP1 2024-25 | 380 | 0.9735 | 1.0713 | 0.9463 | 0.1953 | 0.1875 |
| SP1 2025-26 | 380 | 0.9738 | 1.0488 | 0.9484 | 0.1989 | 0.1867 |
| SP1 2026-27 | 138 | 0.9562 | 1.0861 | 0.9272 | 0.1952 | 0.1874 |
| USA 2024 | 522 | 1.064 | 1.0731 | 1.0296 | 0.2263 | 0.2165 |
| USA 2025 | 540 | 1.044 | 1.0742 | 1.0267 | 0.2194 | 0.2152 |
| USA 2026 | 520 | 1.0541 | 1.0641 | n/a | 0.2228 | n/a |

## Value rule ROI (test seasons, average pre-closing odds)

v0.2, all leagues: {'n_bets': 1693, 'roi': -0.117, 'roi_ci95': [-0.1816, -0.0492], 'profit_units': -198.09, 'mean_odds': 3.246, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

v0.1, all leagues: {'n_bets': 1927, 'roi': -0.1383, 'roi_ci95': [-0.2028, -0.0768], 'profit_units': -266.44, 'mean_odds': 3.199, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Model + market variant, all leagues: {'n_bets': 106, 'roi': 0.1101, 'roi_ci95': [-0.0519, 0.2881], 'profit_units': 11.67, 'mean_odds': 1.878, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Validated leagues only (['E0', 'I1']): {'n_bets': 610, 'roi': -0.0974, 'roi_ci95': [-0.2134, 0.0313], 'profit_units': -59.39, 'mean_odds': 3.505, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

By league:

- BRA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- D1: {'n_bets': 190, 'roi': -0.2592, 'roi_ci95': [-0.4451, -0.0782], 'profit_units': -49.24, 'mean_odds': 3.093, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E0: {'n_bets': 281, 'roi': -0.0276, 'roi_ci95': [-0.2179, 0.1558], 'profit_units': -7.75, 'mean_odds': 3.502, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E1: {'n_bets': 411, 'roi': -0.1403, 'roi_ci95': [-0.2768, -0.0063], 'profit_units': -57.65, 'mean_odds': 3.213, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- F1: {'n_bets': 245, 'roi': 0.0657, 'roi_ci95': [-0.1292, 0.2401], 'profit_units': 16.09, 'mean_odds': 3.107, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- I1: {'n_bets': 329, 'roi': -0.157, 'roi_ci95': [-0.3213, 0.0099], 'profit_units': -51.64, 'mean_odds': 3.507, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- SP1: {'n_bets': 237, 'roi': -0.2021, 'roi_ci95': [-0.3587, -0.0343], 'profit_units': -47.9, 'mean_odds': 2.908, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- USA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

## South Africa PSL (season-ahead, separate method)

Season-ahead backtest (the source has no dates, so no in-season refits are possible): for each test season,
    fit Poisson and Dixon-Coles on ALL usable earlier seasons (season-level decay: weight 0.5 per season back),
    predict every match of the test season, and compare with base rates of the training seasons and 'always home'.
    Ensemble = fixed 50/50 Poisson/DC (no weight tuning, so no validation season is consumed).
    v0.2: also fits the joint Dixon-Coles with the promoted-team prior ('dcj'); teams new to the PSL get the jointly
    estimated promoted-team strength instead of the league average. 'ens_v2' = 50/50 Poisson/DCJ. It is adopted for
    PSL predictions only if it beats 'ens' on the FIRST test season (used as validation, reported as 'v2_gate').

Test matches: 690 (seasons ['2023-24', '2024-25', '2025-26']); data seasons used: ['2022-23', '2023-24', '2024-25', '2025-26']

- ens: log loss 1.0141 [0.9875, 1.0430], RPS 0.2029 [0.1947, 0.2116], Brier 0.6089 [0.5912, 0.6280], accuracy 0.4797 [0.4406, 0.5159]
- ens_v2: log loss 1.0125 [0.9836, 1.0399], RPS 0.2025 [0.1940, 0.2112], Brier 0.6081 [0.5892, 0.6261], accuracy 0.4638 [0.4261, 0.5014]
- poisson: log loss 1.0136 [0.9862, 1.0390], RPS 0.2029 [0.1943, 0.2110], Brier 0.6086 [0.5902, 0.6267], accuracy 0.4754 [0.4420, 0.5145]
- dc: log loss 1.0148 [0.9881, 1.0412], RPS 0.2030 [0.1951, 0.2120], Brier 0.6094 [0.5920, 0.6271], accuracy 0.4696 [0.4347, 0.5072]
- dcj: log loss 1.0133 [0.9872, 1.0406], RPS 0.2026 [0.1935, 0.2111], Brier 0.6089 [0.5895, 0.6278], accuracy 0.4594 [0.4246, 0.4986]
- base: log loss 1.0823 [1.0694, 1.0955], RPS 0.2248 [0.2186, 0.2307], Brier 0.6553 [0.6457, 0.6638], accuracy 0.4232 [0.3870, 0.4595]
- always home: accuracy 0.4232 [0.3884, 0.4594]
- ensemble minus base log loss: {'mean': -0.0682, 'ci': [-0.0918, -0.0461]}; ECE 0.0096
- v2 (Poisson/DCJ) minus v1: {'mean': -0.0016, 'ci': [-0.0045, 0.0014]}; gate: {'season': '2023-24', 'ens_v2_log_loss': 1.0272, 'ens_log_loss': 1.0273, 'adopted': True}
- missing: No odds (no bookmaker benchmark, no value backtest), no shots, no dates (no Elo/form/logit models).

Past performance does not guarantee future results. No betting outcome is guaranteed.