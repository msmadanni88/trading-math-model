# ETH-USD 60s candle generator - report

- generated: 2026-11-29 07:14 UTC
- last closed candle: 2026-11-29 07:14 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.600 (95) | 0.503 (670) [0.473, 0.537] | 0.512 (2877) [0.496, 0.527] | 0.515 (8439) [0.505, 0.525] | 0.517 (5467) [0.504, 0.530] | 0.536 (28) | 0.500 | flat -0.024 (noise 0.027) |
| colour_clear | 0.538 (767) | 0.559 (5484) [0.545, 0.573] | 0.546 (23683) [0.538, 0.553] | 0.528 (69238) [0.523, 0.534] | 0.545 (45000) [0.541, 0.550] | 0.551 (245) | 0.500 | flat +0.010 (noise 0.011) |
| colour_confident | 0.606 (188) | 0.570 (1375) [0.553, 0.585] | 0.567 (4584) [0.557, 0.577] | 0.583 (8605) [0.575, 0.592] | 0.583 (8605) [0.575, 0.592] | 0.580 (69) | 0.500 | flat +0.006 (noise 0.019) |
| colour_next | 0.525 (1435) | 0.542 (10038) [0.533, 0.551] | 0.534 (42911) [0.529, 0.538] | 0.520 (125827) [0.517, 0.524] | 0.531 (81478) [0.528, 0.534] | 0.524 (433) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.506 (20090) | 0.501 (140532) [0.498, 0.504] | 0.502 (600754) [0.501, 0.503] | 0.501 (1761578) [0.500, 0.502] | 0.501 (1140692) [0.500, 0.502] | 0.503 (6062) | 0.500 | flat -0.003 (noise 0.002) |
| colour_strong | 0.612 (49) | 0.546 (416) [0.494, 0.591] | 0.589 (1221) [0.566, 0.610] | 0.610 (2313) [0.593, 0.627] | 0.610 (2313) [0.593, 0.627] | 0.667 (18) | 0.500 | flat -0.060 (noise 0.036) |
| reversal_k13_next | 0.409 (44) | 0.344 (361) [0.301, 0.391] | 0.337 (1822) [0.319, 0.357] | 0.317 (5715) [0.308, 0.327] | 0.328 (3610) [0.317, 0.339] | 0.474 (19) | 0.078 | flat +0.032 (noise 0.035) |
| reversal_k13_now | 0.639 (61) | 0.601 (371) [0.548, 0.656] | 0.584 (1585) [0.562, 0.606] | 0.576 (4547) [0.564, 0.588] | 0.574 (3075) [0.559, 0.589] | 0.706 (17) | 0.078 | flat +0.039 (noise 0.040) |
| reversal_k3_next | 0.692 (94) | 0.613 (914) [0.585, 0.643] | 0.607 (2688) [0.593, 0.622] | 0.592 (7806) [0.584, 0.600] | 0.594 (5366) [0.583, 0.604] | 0.633 (30) | 0.295 | flat +0.029 (noise 0.025) |
| reversal_k3_now | 0.921 (63) | 0.931 (423) [0.920, 0.944] | 0.926 (1733) [0.920, 0.933] | 0.935 (5055) [0.929, 0.940] | 0.931 (3292) [0.925, 0.937] | 1.000 (17) | 0.294 | flat -0.004 (noise 0.018) |
| reversal_k5_next | 0.571 (63) | 0.496 (413) [0.454, 0.541] | 0.508 (1724) [0.486, 0.531] | 0.486 (6448) [0.476, 0.497] | 0.483 (4458) [0.469, 0.497] | 0.375 (32) | 0.187 | flat +0.028 (noise 0.042) |
| reversal_k5_now | 0.894 (47) | 0.833 (424) [0.805, 0.862] | 0.795 (1767) [0.778, 0.811] | 0.817 (4842) [0.808, 0.826] | 0.807 (3231) [0.796, 0.818] | 0.812 (16) | 0.188 | flat +0.039 (noise 0.027) |
| reversal_k8_next | 0.491 (59) | 0.413 (509) [0.364, 0.462] | 0.421 (2108) [0.403, 0.441] | 0.399 (6820) [0.389, 0.409] | 0.401 (4714) [0.389, 0.412] | 0.379 (29) | 0.122 | flat +0.016 (noise 0.035) |
| reversal_k8_now | 0.758 (62) | 0.691 (421) [0.647, 0.730] | 0.680 (1673) [0.662, 0.698] | 0.694 (4689) [0.682, 0.706] | 0.684 (3102) [0.671, 0.698] | 0.765 (17) | 0.122 | flat +0.036 (noise 0.032) |
| overall | 0.512 (22113) | 0.506 (155076) [0.504, 0.509] | 0.507 (661642) [0.505, 0.508] | 0.504 (1941766) [0.504, 0.505] | 0.505 (1258485) [0.504, 0.506] | 0.507 (6700) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08976, 0.129] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5414, 'levels': [{'threshold': 0.08976, 'calls_per_day': 146.1, 'win_rate': 0.5755}, {'threshold': 0.129, 'calls_per_day': 36.6, 'win_rate': 0.5603}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42909, 'rate': 0.5335}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15025 | 0.356 | 0.538 (14817) | 0.561 (2029) | 0.749 (2571) |
| volatility: normal | 15024 | 0.380 | 0.526 (14969) | 0.563 (1553) | 0.753 (2377) |
| volatility: wild | 15025 | 0.392 | 0.534 (14991) | 0.586 (1190) | 0.756 (2135) |
| session: Asia 00-08 | 15314 | 0.375 | 0.533 (15216) | 0.560 (1706) | 0.749 (2297) |
| session: Europe 08-13 | 9300 | 0.370 | 0.532 (9225) | 0.582 (1119) | 0.780 (1472) |
| session: US 13-21 | 14880 | 0.383 | 0.537 (14790) | 0.591 (1357) | 0.739 (2432) |
| session: late 21-24 | 5580 | 0.371 | 0.523 (5546) | 0.512 (590) | 0.753 (882) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.396 | 0.380 | 0.241 | 0.241 | 0.678 | 0.332 | 0.459 | 1.178 |
| 6h | 360 | 0.373 | 0.364 | 0.296 | 0.333 | 0.524 | 0.267 | 0.479 | 1.223 |
| 24h | 1440 | 0.370 | 0.367 | 0.287 | 0.322 | 0.531 | 0.259 | 0.481 | 1.333 |
| 7d | 10080 | 0.384 | 0.375 | 0.289 | 0.325 | 0.542 | 0.272 | 0.497 | 1.220 |
| 30d | 43200 | 0.376 | 0.369 | 0.288 | 0.320 | 0.533 | 0.268 | 0.485 | 1.266 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.396 / 0.678 / 0.900; 2: 0.344 / 0.475 / 0.883; 3: 0.342 / 0.492 / 0.917; 4: 0.357 / 0.525 / 0.917; 5: 0.357 / 0.508 / 0.967; 6: 0.357 / 0.542 / 0.967; 7: 0.368 / 0.542 / 0.983; 8: 0.361 / 0.542 / 1.000; 9: 0.342 / 0.492 / 1.000; 10: 0.344 / 0.508 / 1.000; 11: 0.362 / 0.542 / 0.983; 12: 0.326 / 0.407 / 1.000; 13: 0.363 / 0.559 / 1.000; 14: 0.352 / 0.525 / 1.000; 15: 0.335 / 0.407 / 1.000
- 6h: 1: 0.373 / 0.524 / 0.900; 2: 0.348 / 0.476 / 0.900; 3: 0.372 / 0.538 / 0.856; 4: 0.344 / 0.448 / 0.875; 5: 0.369 / 0.543 / 0.861; 6: 0.364 / 0.507 / 0.881; 7: 0.361 / 0.499 / 0.847; 8: 0.364 / 0.515 / 0.867; 9: 0.359 / 0.521 / 0.911; 10: 0.357 / 0.521 / 0.942; 11: 0.352 / 0.501 / 0.922; 12: 0.348 / 0.496 / 0.925; 13: 0.363 / 0.540 / 0.947; 14: 0.360 / 0.521 / 0.892; 15: 0.358 / 0.510 / 0.922
- 24h: 1: 0.370 / 0.531 / 0.896; 2: 0.348 / 0.462 / 0.906; 3: 0.369 / 0.545 / 0.898; 4: 0.350 / 0.482 / 0.896; 5: 0.364 / 0.519 / 0.894; 6: 0.358 / 0.510 / 0.899; 7: 0.362 / 0.519 / 0.892; 8: 0.360 / 0.519 / 0.895; 9: 0.363 / 0.536 / 0.903; 10: 0.356 / 0.512 / 0.905; 11: 0.357 / 0.521 / 0.903; 12: 0.346 / 0.485 / 0.905; 13: 0.351 / 0.492 / 0.905; 14: 0.354 / 0.504 / 0.906; 15: 0.350 / 0.479 / 0.907
- 7d: 1: 0.384 / 0.542 / 0.897; 2: 0.364 / 0.485 / 0.900; 3: 0.371 / 0.517 / 0.899; 4: 0.364 / 0.496 / 0.899; 5: 0.367 / 0.503 / 0.899; 6: 0.363 / 0.495 / 0.899; 7: 0.367 / 0.513 / 0.899; 8: 0.364 / 0.508 / 0.900; 9: 0.363 / 0.500 / 0.901; 10: 0.362 / 0.504 / 0.902; 11: 0.362 / 0.501 / 0.901; 12: 0.362 / 0.502 / 0.901; 13: 0.360 / 0.491 / 0.903; 14: 0.361 / 0.501 / 0.903; 15: 0.360 / 0.499 / 0.904
- 30d: 1: 0.376 / 0.533 / 0.898; 2: 0.361 / 0.489 / 0.900; 3: 0.366 / 0.513 / 0.900; 4: 0.361 / 0.497 / 0.900; 5: 0.363 / 0.506 / 0.900; 6: 0.360 / 0.501 / 0.900; 7: 0.361 / 0.504 / 0.900; 8: 0.361 / 0.507 / 0.900; 9: 0.360 / 0.502 / 0.900; 10: 0.360 / 0.504 / 0.900; 11: 0.360 / 0.505 / 0.900; 12: 0.359 / 0.503 / 0.900; 13: 0.358 / 0.500 / 0.900; 14: 0.358 / 0.501 / 0.900; 15: 0.358 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.101 (body 0.060, range 0.141); 'price stays where it was' would score 0.061; colour right 0.424; typical miss of the close 5.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.104 (body 0.069, range 0.138); 'price stays where it was' would score 0.094; colour right 0.465; typical miss of the close 6.1 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.117 (body 0.078, range 0.157); 'price stays where it was' would score 0.121; colour right 0.492; typical miss of the close 7.4 bp; chain ended on the right side 0.621 of 95 chains; n=1440
- 7d: match 0.131 (body 0.085, range 0.177); 'price stays where it was' would score 0.140; colour right 0.495; typical miss of the close 10.9 bp; chain ended on the right side 0.504 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.131; colour right 0.502; typical miss of the close 10.8 bp; chain ended on the right side 0.513 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.370 / 5.9; 2: 0.204 / 6.7; 3: 0.168 / 8.5; 4: 0.136 / 9.0; 5: 0.123 / 9.7; 6: 0.119 / 10.6; 7: 0.116 / 10.9; 8: 0.105 / 11.8; 9: 0.093 / 12.7; 10: 0.089 / 13.0; 11: 0.087 / 13.5; 12: 0.083 / 13.7; 13: 0.076 / 14.4; 14: 0.070 / 14.8; 15: 0.068 / 15.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 170108, probability skill vs chance 0.2388, widened contest next: False
  - now: threshold 0.8249, hit rate recent 0.9362 / long run 0.932
    - 6h: 14 calls (57 a day), hit rate 1.000, chance 0.300, naive rule 0.511, lift 3.33x
    - 24h: 61 calls (61 a day), hit rate 0.918, chance 0.300, naive rule 0.523, lift 3.06x
    - 7d: 426 calls (61 a day), hit rate 0.932, chance 0.306, naive rule 0.529, lift 3.04x
    - 30d: 1739 calls (58 a day), hit rate 0.928, chance 0.296, naive rule 0.509, lift 3.13x
  - next: threshold 0.5484, hit rate recent 0.6593 / long run 0.6185
    - 6h: 19 calls (77 a day), hit rate 0.684, chance 0.300, lift 2.28x
    - 24h: 99 calls (99 a day), hit rate 0.677, chance 0.300, lift 2.26x
    - 7d: 900 calls (129 a day), hit rate 0.610, chance 0.306, lift 1.99x
    - 30d: 2694 calls (90 a day), hit rate 0.608, chance 0.296, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.507; 0.35: 530, 0.531; 0.40: 485, 0.572; 0.45: 424, 0.632; 0.50: 372, 0.680; 0.55: 325, 0.725; 0.60: 275, 0.768; 0.65: 229, 0.799; 0.70: 181, 0.829; 0.75: 144, 0.867; 0.80: 96, 0.899; 0.85: 41, 0.942; 0.90: 3, 0.942
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 581, 0.437; 0.35: 486, 0.474; 0.40: 382, 0.516; 0.45: 290, 0.549; 0.50: 188, 0.577; 0.55: 78, 0.598; 0.60: 9, 0.645; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 170106, probability skill vs chance 0.221, widened contest next: True
  - now: threshold 0.7051, hit rate recent 0.8382 / long run 0.8104
    - 6h: 15 calls (61 a day), hit rate 0.867, chance 0.180, naive rule 0.380, lift 4.82x
    - 24h: 48 calls (48 a day), hit rate 0.854, chance 0.201, naive rule 0.446, lift 4.26x
    - 7d: 426 calls (61 a day), hit rate 0.829, chance 0.197, naive rule 0.444, lift 4.21x
    - 30d: 1770 calls (59 a day), hit rate 0.795, chance 0.190, naive rule 0.420, lift 4.19x
  - next: threshold 0.4283, hit rate recent 0.4609 / long run 0.492
    - 6h: 25 calls (102 a day), hit rate 0.400, chance 0.180, lift 2.22x
    - 24h: 74 calls (74 a day), hit rate 0.500, chance 0.201, lift 2.49x
    - 7d: 437 calls (62 a day), hit rate 0.483, chance 0.197, lift 2.45x
    - 30d: 1748 calls (58 a day), hit rate 0.505, chance 0.190, lift 2.66x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 365, 0.477; 0.40: 296, 0.545; 0.45: 239, 0.604; 0.50: 186, 0.654; 0.55: 149, 0.685; 0.60: 117, 0.730; 0.65: 87, 0.765; 0.70: 55, 0.806; 0.75: 27, 0.844; 0.80: 5, 0.853
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 245, 0.438; 0.40: 157, 0.465; 0.45: 63, 0.503; 0.50: 9, 0.566; 0.55: 0, 0.562
- **K=8**: model 1794960000, labels learned 170103, probability skill vs chance 0.2058, widened contest next: False
  - now: threshold 0.5954, hit rate recent 0.7166 / long run 0.6863
    - 6h: 15 calls (62 a day), hit rate 0.800, chance 0.143, naive rule 0.381, lift 5.60x
    - 24h: 61 calls (61 a day), hit rate 0.738, chance 0.135, naive rule 0.404, lift 5.47x
    - 7d: 424 calls (61 a day), hit rate 0.698, chance 0.129, naive rule 0.377, lift 5.43x
    - 30d: 1676 calls (56 a day), hit rate 0.682, chance 0.124, naive rule 0.355, lift 5.48x
  - next: threshold 0.3633, hit rate recent 0.4226 / long run 0.4129
    - 6h: 22 calls (91 a day), hit rate 0.409, chance 0.143, lift 2.86x
    - 24h: 73 calls (74 a day), hit rate 0.466, chance 0.135, lift 3.45x
    - 7d: 519 calls (74 a day), hit rate 0.410, chance 0.129, lift 3.19x
    - 30d: 2121 calls (71 a day), hit rate 0.422, chance 0.124, lift 3.39x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 262, 0.426; 0.35: 206, 0.487; 0.40: 161, 0.535; 0.45: 122, 0.576; 0.50: 88, 0.631; 0.55: 66, 0.670; 0.60: 45, 0.712; 0.65: 26, 0.769; 0.70: 9, 0.811; 0.75: 1, 0.786
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 156, 0.378; 0.35: 86, 0.409; 0.40: 32, 0.442; 0.45: 8, 0.476; 0.50: 1, 0.619; 0.55: 0, 0.200
- **K=13**: model 1795478400, labels learned 170098, probability skill vs chance 0.1911, widened contest next: False
  - now: threshold 0.4615, hit rate recent 0.6173 / long run 0.5898
    - 6h: 15 calls (63 a day), hit rate 0.733, chance 0.080, naive rule 0.299, lift 9.20x
    - 24h: 60 calls (61 a day), hit rate 0.633, chance 0.081, naive rule 0.342, lift 7.78x
    - 7d: 374 calls (54 a day), hit rate 0.607, chance 0.083, naive rule 0.334, lift 7.28x
    - 30d: 1583 calls (53 a day), hit rate 0.585, chance 0.081, naive rule 0.305, lift 7.25x
  - next: threshold 0.2932, hit rate recent 0.3706 / long run 0.3385
    - 6h: 15 calls (63 a day), hit rate 0.533, chance 0.080, lift 6.69x
    - 24h: 46 calls (46 a day), hit rate 0.457, chance 0.081, lift 5.61x
    - 7d: 367 calls (53 a day), hit rate 0.346, chance 0.083, lift 4.15x
    - 30d: 1833 calls (61 a day), hit rate 0.339, chance 0.081, lift 4.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 144, 0.425; 0.35: 107, 0.472; 0.40: 74, 0.535; 0.45: 52, 0.586; 0.50: 36, 0.618; 0.55: 22, 0.645; 0.60: 10, 0.670; 0.65: 2, 0.538
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 56, 0.344; 0.35: 16, 0.376; 0.40: 2, 0.426

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 8.937 | 2.71% | 0.933 | 0.433 | 0.246 | 0.593 | 0.050 |
| 6h | 8.800 | 2.55% | 0.906 | 0.506 | 0.249 | 0.499 | 0.206 |
| 24h | 11.390 | 1.69% | 0.897 | 0.508 | 0.249 | 0.536 | 0.267 |
| 7d | 20.447 | 4.33% | 0.899 | 0.500 | 0.250 | 0.515 | 0.656 |
| 30d | 19.862 | 4.80% | 0.900 | 0.500 | 0.250 | 0.508 | 0.700 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 9.186 | 9.049 | 9.089 | 9.038 | 9.203 | 9.393 | 8.845 | 8.850 | 8.929 | 8.937 |
| 6h | 9.031 | 8.841 | 8.863 | 8.821 | 8.979 | 9.178 | 8.783 | 8.785 | 8.788 | 8.800 |
| 24h | 11.586 | 11.477 | 11.462 | 11.534 | 11.736 | 11.724 | 11.337 | 11.344 | 11.369 | 11.390 |
| 7d | 21.372 | 20.655 | 20.572 | 20.483 | 20.965 | 20.792 | 20.404 | 20.381 | 20.407 | 20.447 |
| 30d | 20.864 | 20.043 | 20.002 | 19.918 | 20.290 | 20.202 | 19.840 | 19.815 | 19.828 | 19.862 |

## Next candle

- candle starting 2026-11-29 07:14 UTC, last close 1647.99
- P(up) 0.5305, return quantiles (bp): {'05': -5.134, '10': -3.468, '25': -1.7, '40': -0.492, '50': 0.21, '60': 0.926, '75': 1.868, '90': 3.98, '95': 5.092}
- changepoint probability 0.0389, regime age 268.0 min
- agent weights: empirical 0.026, ewma 0.119, garch 0.114, har 0.101, bocpd 0.020, hmm 0.010, online_qr 0.313, lgbm 0.296

## Learning log

- 2026-11-27 00:00 UTC: {"garch": {"alpha": 0.086, "beta": 0.8972}, "hmm": {"sd_bp": [4.98, 9.67, 29.65], "stay": [0.967, 0.957, 0.909]}, "lgbm": {"challenger_loss": 0.24936, "champion_loss": 0.2495, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48669, "challengers": 1, "chance_loss": 0.61724, "widened": false, "champion_loss": 0.48438, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37811, "challengers": 1, "chance_loss": 0.49376, "widened": false, "champion_loss": 0.37659, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27446, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.27383, "promoted": false}, "reversal_k13": {"challenger_loss": 0.21177, "challengers": 1, "chance_loss": 0.29738, "widened": false, "champion_loss": 0.21069, "promoted": false}}
- 2026-11-27 12:00 UTC: {"garch": {"alpha": 0.0974, "beta": 0.8821}, "hmm": {"sd_bp": [5.02, 9.65, 29.47], "stay": [0.968, 0.955, 0.908]}}
- 2026-11-28 00:00 UTC: {"garch": {"alpha": 0.0767, "beta": 0.9088}, "hmm": {"sd_bp": [4.93, 9.34, 24.25], "stay": [0.971, 0.955, 0.925]}, "lgbm": {"challenger_loss": 0.24844, "champion_loss": 0.24848, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49387, "challengers": 1, "chance_loss": 0.6223, "widened": false, "champion_loss": 0.49186, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38744, "challengers": 3, "chance_loss": 0.50214, "widened": true, "champion_loss": 0.38761, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28933, "challengers": 3, "chance_loss": 0.38088, "widened": true, "champion_loss": 0.2893, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20501, "challengers": 3, "chance_loss": 0.27801, "widened": true, "champion_loss": 0.20422, "promoted": false}}
- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.16, 8.75, 24.76], current probabilities: [0.964, 0.035, 0.0]
- live generator: {'versions': 60, 'latest_effective': '2026-11-29 07:25 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.512, 'l_abs': 0.654, 'l_hi': 0.746, 'l_lo': 0.668, 'b05': 0.698, 'b25': 0.543, 'b75': 0.654, 'b95': 0.659}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.6], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5]], 'cone_width': [1.449, 2.171, 2.414, 2.814, 2.74, 3.55, 3.654, 3.116, 2.861, 3.193, 3.211, 3.217, 4.005, 3.684]}
- calibration offsets (in sigma): {'05': 0.0565, '10': 0.113, '25': 0.0525, '40': 0.032, '50': 0.035, '60': 0.038, '75': -0.0225, '90': 0.017, '95': -0.0565}
