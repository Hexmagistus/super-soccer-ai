# SUPER SOCCER AI - walk-forward backtest

Model ssa-0.2.0. v0.2 combination (all chosen on the validation season, n=3205): {'alpha': 0.6, 'w_core': 0.7659961188039859, 'w_logit': 0.23400388119601412, 'T': 0.9032678956981768, 'd': 0.10611251112664781, 'val_log_loss': 1.0035420968935516, 'n_val': 3205, 'market': {'w_model': -0.2625802117515806, 'w_market': 1.3821709644432099, 'val_log_loss': 0.9673824456130709, 'n_val': 2304, 'val_market_only_log_loss': 0.9696827142157589, 'odds': 'average pre-closing odds (football-data Avg/BbAv columns), NOT closing'}}

v0.1 ensemble weights (kept as the 'before' baseline): {'poisson': 0.0, 'dc': 0.7, 'elo': 0.0, 'logit': 0.3}

Test matches: 8356. 95% bootstrap CIs in brackets.

| Model | n | Accuracy | Log loss | Brier | RPS |
|---|---|---|---|---|---|
| Ensemble v0.2 | 8356 | 0.5037 [0.4923, 0.5148] | 1.0111 [1.0026, 1.0199] | 0.6050 [0.5989, 0.6111] | 0.2081 [0.2052, 0.2109] |
| Ensemble v0.1 (before) | 8356 | 0.5022 [0.4916, 0.5131] | 1.0125 [1.0037, 1.0213] | 0.6059 [0.5998, 0.6125] | 0.2086 [0.2058, 0.2112] |
| Poisson | 8356 | 0.5012 [0.4897, 0.5118] | 1.0146 [1.0051, 1.0233] | 0.6075 [0.6010, 0.6140] | 0.2093 [0.2068, 0.2120] |
| Dixon-Coles | 8356 | 0.5012 [0.4907, 0.5122] | 1.0148 [1.0063, 1.0237] | 0.6076 [0.6014, 0.6141] | 0.2093 [0.2066, 0.2119] |
| Elo | 8356 | 0.5006 [0.4896, 0.5107] | 1.0151 [1.0063, 1.0240] | 0.6078 [0.6018, 0.6143] | 0.2094 [0.2070, 0.2120] |
| Logistic | 8356 | 0.4965 [0.4862, 0.5066] | 1.0224 [1.0133, 1.0325] | 0.6118 [0.6053, 0.6183] | 0.2106 [0.2081, 0.2134] |
| Base rates | 8356 | 0.4457 [0.4351, 0.4567] | 1.0700 [1.0647, 1.0749] | 0.6469 [0.6429, 0.6506] | 0.2284 [0.2266, 0.2302] |
| Bookmaker closing (subset) | 6244 | 0.5200 [0.5074, 0.5320] | 0.9880 [0.9772, 0.9984] | 0.5898 [0.5827, 0.5969] | 0.2013 [0.1984, 0.2045] |
| Ensemble v0.2 (same subset) | 6244 | 0.5069 [0.4952, 0.5194] | 1.0071 [0.9970, 1.0172] | 0.6023 [0.5948, 0.6092] | 0.2070 [0.2040, 0.2102] |
| Ensemble v0.1 (same subset) | 6244 | 0.5045 [0.4922, 0.5170] | 1.0086 [0.9986, 1.0187] | 0.6033 [0.5965, 0.6103] | 0.2075 [0.2044, 0.2105] |
| Model + market (pre-closing avg odds) | 4481 | 0.5206 [0.5059, 0.5356] | 0.9817 [0.9675, 0.9951] | 0.5857 [0.5763, 0.5956] | 0.1991 [0.1952, 0.2029] |
| Bookmaker pre-closing avg (market subset) | 4481 | 0.5227 [0.5079, 0.5358] | 0.9820 [0.9693, 0.9941] | 0.5856 [0.5769, 0.5942] | 0.1992 [0.1958, 0.2028] |
| Bookmaker closing (market subset) | 4481 | 0.5269 [0.5128, 0.5421] | 0.9799 [0.9685, 0.9929] | 0.5842 [0.5750, 0.5936] | 0.1986 [0.1947, 0.2022] |
| Home always | 8356 | 0.4457 [0.4362, 0.4570] | - | - | - |

v0.2 minus v0.1 (paired bootstrap 95% CI): {'log_loss': -0.0013, 'log_loss_ci': [-0.0024, -0.0002], 'rps': -0.00048, 'rps_ci': [-0.0008, -0.00016]}
v0.1 minus bookmaker closing log loss: {'mean': 0.0205, 'ci': [0.0163, 0.025]}
v0.2 minus bookmaker closing RPS: {'mean': 0.0057, 'ci': [0.00435, 0.00697]}
Model+market minus closing log loss: {'mean': 0.0018, 'ci': [-0.001, 0.0046]}; minus pre-closing: {'mean': -0.0003, 'ci': [-0.0021, 0.0016]}
Ensemble minus bookmaker log loss: {'mean': 0.019, 'ci': [0.0148, 0.0233]}
Ensemble minus base-rate log loss: {'mean': -0.0588, 'ci': [-0.0662, -0.0517]}
Exact-score hit rate (top score): {'rate': 0.1227, 'ci': [0.1156, 0.1294], 'mean_top_score_prob': 0.1302}
Total goals MAE: {'model': 1.3074, 'ci': [1.2862, 1.3298], 'baseline_train_mean': 1.3166}
ECE: 0.0073

## Calibration (all outcomes pooled)

| bin | n | mean predicted | observed |
|---|---|---|---|
| 0.0-0.1 | 457 | 0.0734 | 0.081 |
| 0.1-0.2 | 2871 | 0.1599 | 0.171 |
| 0.2-0.3 | 9901 | 0.2579 | 0.2556 |
| 0.3-0.4 | 5115 | 0.3405 | 0.3318 |
| 0.4-0.5 | 3157 | 0.4476 | 0.459 |
| 0.5-0.6 | 2003 | 0.5461 | 0.5367 |
| 0.6-0.7 | 1097 | 0.6424 | 0.6591 |
| 0.7-0.8 | 372 | 0.7436 | 0.7339 |
| 0.8-0.9 | 90 | 0.8404 | 0.8667 |
| 0.9-1.0 | 5 | 0.9092 | 0.4 |

## By league

| League | n | v0.2 log loss | v0.1 log loss | v0.2-v0.1 [95% CI] | v0.2 RPS | v0.1 RPS | Base LL | Book closing LL (subset) | v0.2-book [95% CI] | ECE |
|---|---|---|---|---|---|---|---|---|---|---|
| BRA | 1140 | 1.0099 [0.9871, 1.0346] | 1.0107 | -0.0008 [-0.0035, 0.0018] | 0.2052 | 0.2054 | 1.049 | 0.9804 | 0.0274 [0.0132, 0.042] | 0.0085 |
| D1 | 738 | 0.9920 [0.9589, 1.0291] | 0.9947 | -0.0027 [-0.0066, 0.0015] | 0.2031 | 0.2042 | 1.0762 | 0.9662 | 0.0285 [0.014, 0.0423] | 0.0182 |
| E0 | 920 | 1.0041 [0.9764, 1.0318] | 1.0065 | -0.0024 [-0.0062, 0.0014] | 0.2043 | 0.2047 | 1.0836 | 0.986 | 0.0074 [-0.0046, 0.0194] | 0.0066 |
| E1 | 1368 | 1.0511 [1.0338, 1.0698] | 1.055 | -0.0039 [-0.0068, -0.0012] | 0.2169 | 0.218 | 1.0772 | 1.0366 | 0.0133 [0.0039, 0.0224] | 0.0192 |
| F1 | 738 | 0.9831 [0.9524, 1.0150] | 0.9849 | -0.0018 [-0.0059, 0.0021] | 0.2068 | 0.2077 | 1.0576 | 0.9601 | 0.0186 [0.005, 0.033] | 0.0197 |
| I1 | 920 | 0.9723 [0.9465, 1.0009] | 0.9748 | -0.0025 [-0.0059, 0.0012] | 0.195 | 0.1958 | 1.0851 | 0.9583 | 0.0113 [-0.0001, 0.0226] | 0.0213 |
| SP1 | 932 | 0.9674 [0.9390, 0.9981] | 0.9699 | -0.0025 [-0.0059, 0.0013] | 0.1956 | 0.1964 | 1.0644 | 0.9384 | 0.0208 [0.0108, 0.0304] | 0.0123 |
| USA | 1600 | 1.0515 [1.0327, 1.0719] | 1.0481 | 0.0034 [0.0012, 0.0057] | 0.2225 | 0.2218 | 1.0683 | 1.0281 | 0.0268 [0.0152, 0.0384] | 0.0183 |
| PSL | 690 | 1.0141 [0.9878, 1.0393] | - | - | 0.2029 | - | 1.0823 | n/a | - | 0.0096 |

## By league and season

| League season | n | Ens LL | Base LL | Book LL | Ens RPS | Book RPS |
|---|---|---|---|---|---|---|
| BRA 2024 | 380 | 1.0301 | 1.0574 | 0.9854 | 0.2116 | 0.1969 |
| BRA 2025 | 380 | 0.9901 | 1.0403 | 0.9748 | 0.2 | 0.1965 |
| BRA 2026 | 380 | 1.0095 | 1.0493 | n/a | 0.2042 | n/a |
| D1 2024-25 | 306 | 1.0158 | 1.0929 | 0.9882 | 0.209 | 0.2019 |
| D1 2025-26 | 306 | 0.9672 | 1.0712 | 0.9205 | 0.1943 | 0.1857 |
| D1 2026-27 | 126 | 0.9945 | 1.048 | 0.9667 | 0.2098 | 0.2023 |
| E0 2024-25 | 380 | 0.9842 | 1.0826 | 0.9664 | 0.2021 | 0.1961 |
| E0 2025-26 | 380 | 1.0186 | 1.0841 | 0.9875 | 0.2067 | 0.1994 |
| E0 2026-27 | 160 | 1.0168 | 1.0849 | 1.0306 | 0.2039 | 0.206 |
| E1 2024-25 | 552 | 1.0248 | 1.0714 | 1.0274 | 0.2067 | 0.2076 |
| E1 2025-26 | 552 | 1.065 | 1.0831 | 1.0502 | 0.2234 | 0.2198 |
| E1 2026-27 | 264 | 1.0771 | 1.0767 | 1.0418 | 0.2247 | 0.2128 |
| F1 2024-25 | 306 | 0.9757 | 1.0513 | 0.955 | 0.2075 | 0.2009 |
| F1 2025-26 | 306 | 0.9884 | 1.0655 | 0.9592 | 0.204 | 0.2018 |
| F1 2026-27 | 126 | 0.9881 | 1.0537 | 0.9733 | 0.212 | 0.2072 |
| I1 2024-25 | 380 | 0.9631 | 1.0906 | 0.9513 | 0.1885 | 0.1841 |
| I1 2025-26 | 380 | 0.9964 | 1.0899 | 0.9907 | 0.2015 | 0.1933 |
| I1 2026-27 | 160 | 0.9369 | 1.0605 | 0.9346 | 0.1949 | 0.196 |
| SP1 2024-25 | 380 | 0.9735 | 1.0713 | 0.9463 | 0.1953 | 0.1875 |
| SP1 2025-26 | 380 | 0.9738 | 1.0488 | 0.9484 | 0.1989 | 0.1867 |
| SP1 2026-27 | 172 | 0.94 | 1.0838 | 0.9102 | 0.1888 | 0.1804 |
| USA 2024 | 522 | 1.064 | 1.0731 | 1.0296 | 0.2263 | 0.2165 |
| USA 2025 | 540 | 1.044 | 1.0742 | 1.0267 | 0.2194 | 0.2152 |
| USA 2026 | 538 | 1.0468 | 1.0577 | n/a | 0.2219 | n/a |

## Value rule ROI (test seasons, average pre-closing odds)

v0.2, all leagues: {'n_bets': 1756, 'roi': -0.1059, 'roi_ci95': [-0.1722, -0.0423], 'profit_units': -186.0, 'mean_odds': 3.253, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

v0.1, all leagues: {'n_bets': 1999, 'roi': -0.1288, 'roi_ci95': [-0.1903, -0.0674], 'profit_units': -257.52, 'mean_odds': 3.205, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Model + market variant, all leagues: {'n_bets': 109, 'roi': 0.0795, 'roi_ci95': [-0.0936, 0.2434], 'profit_units': 8.67, 'mean_odds': 1.877, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

Validated leagues only (['E0', 'I1']): {'n_bets': 638, 'roi': -0.0563, 'roi_ci95': [-0.17, 0.0658], 'profit_units': -35.93, 'mean_odds': 3.518, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}

By league:

- BRA: {'n_bets': 0, 'roi': None, 'roi_ci95': [None, None], 'profit_units': 0.0, 'mean_odds': None, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- D1: {'n_bets': 199, 'roi': -0.2684, 'roi_ci95': [-0.4436, -0.0913], 'profit_units': -53.42, 'mean_odds': 3.095, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E0: {'n_bets': 298, 'roi': 0.0234, 'roi_ci95': [-0.1582, 0.2095], 'profit_units': 6.98, 'mean_odds': 3.519, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- E1: {'n_bets': 422, 'roi': -0.1489, 'roi_ci95': [-0.277, -0.0044], 'profit_units': -62.82, 'mean_odds': 3.209, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- F1: {'n_bets': 251, 'roi': 0.0858, 'roi_ci95': [-0.0875, 0.2761], 'profit_units': 21.54, 'mean_odds': 3.102, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- I1: {'n_bets': 340, 'roi': -0.1262, 'roi_ci95': [-0.2823, 0.0281], 'profit_units': -42.91, 'mean_odds': 3.518, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
- SP1: {'n_bets': 246, 'roi': -0.2251, 'roi_ci95': [-0.3762, -0.0616], 'profit_units': -55.37, 'mean_odds': 2.919, 'rule': 'edge>=0.05, EV>=0.05, odds<=6.0, average pre-closing odds, 1 unit flat'}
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

- ens: log loss 1.0141 [0.9878, 1.0393], RPS 0.2029 [0.1941, 0.2115], Brier 0.6089 [0.5904, 0.6269], accuracy 0.4797 [0.4449, 0.5160]
- ens_v2: log loss 1.0125 [0.9860, 1.0407], RPS 0.2025 [0.1938, 0.2113], Brier 0.6081 [0.5901, 0.6278], accuracy 0.4638 [0.4261, 0.5014]
- poisson: log loss 1.0136 [0.9871, 1.0398], RPS 0.2029 [0.1951, 0.2115], Brier 0.6086 [0.5910, 0.6276], accuracy 0.4754 [0.4406, 0.5102]
- dc: log loss 1.0148 [0.9882, 1.0428], RPS 0.2030 [0.1948, 0.2112], Brier 0.6094 [0.5916, 0.6267], accuracy 0.4696 [0.4348, 0.5058]
- dcj: log loss 1.0133 [0.9877, 1.0421], RPS 0.2026 [0.1945, 0.2111], Brier 0.6089 [0.5893, 0.6285], accuracy 0.4594 [0.4246, 0.4957]
- base: log loss 1.0823 [1.0696, 1.0948], RPS 0.2248 [0.2188, 0.2310], Brier 0.6553 [0.6460, 0.6639], accuracy 0.4232 [0.3870, 0.4609]
- always home: accuracy 0.4232 [0.3884, 0.4609]
- ensemble minus base log loss: {'mean': -0.0682, 'ci': [-0.0909, -0.0441]}; ECE 0.0096
- v2 (Poisson/DCJ) minus v1: {'mean': -0.0016, 'ci': [-0.0046, 0.0016]}; gate: {'season': '2023-24', 'ens_v2_log_loss': 1.0272, 'ens_log_loss': 1.0273, 'adopted': True}
- missing: No odds (no bookmaker benchmark, no value backtest), no shots, no dates (no Elo/form/logit models).

Past performance does not guarantee future results. No betting outcome is guaranteed.