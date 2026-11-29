# ETH-USD 60s candle generator - report

- generated: 2026-11-29 00:04 UTC
- last closed candle: 2026-11-29 00:04 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.600 (95) | 0.503 (670) [0.473, 0.537] | 0.512 (2877) [0.496, 0.527] | 0.515 (8439) [0.505, 0.525] | 0.517 (5467) [0.504, 0.530] | - | 0.500 | flat -0.024 (noise 0.027) |
| colour_clear | 0.538 (767) | 0.559 (5484) [0.545, 0.573] | 0.546 (23683) [0.538, 0.553] | 0.528 (69238) [0.523, 0.534] | 0.545 (45000) [0.541, 0.550] | 0.500 (2) | 0.500 | flat +0.010 (noise 0.011) |
| colour_confident | 0.606 (188) | 0.570 (1375) [0.553, 0.585] | 0.567 (4584) [0.557, 0.577] | 0.583 (8605) [0.575, 0.592] | 0.583 (8605) [0.575, 0.592] | - | 0.500 | flat +0.006 (noise 0.019) |
| colour_next | 0.525 (1435) | 0.542 (10038) [0.533, 0.551] | 0.534 (42911) [0.529, 0.538] | 0.520 (125827) [0.517, 0.524] | 0.531 (81478) [0.528, 0.534] | 0.250 (4) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.506 (20090) | 0.501 (140532) [0.498, 0.504] | 0.502 (600754) [0.501, 0.503] | 0.501 (1761578) [0.500, 0.502] | 0.501 (1140692) [0.500, 0.502] | 0.321 (56) | 0.500 | flat -0.003 (noise 0.002) |
| colour_strong | 0.612 (49) | 0.546 (416) [0.494, 0.591] | 0.589 (1221) [0.566, 0.610] | 0.610 (2313) [0.593, 0.627] | 0.610 (2313) [0.593, 0.627] | - | 0.500 | flat -0.060 (noise 0.036) |
| reversal_k13_next | 0.409 (44) | 0.344 (361) [0.301, 0.391] | 0.337 (1822) [0.319, 0.357] | 0.317 (5715) [0.308, 0.327] | 0.328 (3610) [0.317, 0.339] | - | 0.078 | flat +0.032 (noise 0.035) |
| reversal_k13_now | 0.639 (61) | 0.601 (371) [0.548, 0.656] | 0.584 (1585) [0.562, 0.606] | 0.576 (4547) [0.564, 0.588] | 0.574 (3075) [0.559, 0.589] | - | 0.078 | flat +0.039 (noise 0.040) |
| reversal_k3_next | 0.692 (94) | 0.613 (914) [0.585, 0.643] | 0.607 (2688) [0.593, 0.622] | 0.592 (7806) [0.584, 0.600] | 0.594 (5366) [0.583, 0.604] | - | 0.295 | flat +0.029 (noise 0.025) |
| reversal_k3_now | 0.921 (63) | 0.931 (423) [0.920, 0.944] | 0.926 (1733) [0.920, 0.933] | 0.935 (5055) [0.929, 0.940] | 0.931 (3292) [0.925, 0.937] | - | 0.294 | flat -0.004 (noise 0.018) |
| reversal_k5_next | 0.571 (63) | 0.496 (413) [0.454, 0.541] | 0.508 (1724) [0.486, 0.531] | 0.486 (6448) [0.476, 0.497] | 0.483 (4458) [0.469, 0.497] | - | 0.187 | flat +0.028 (noise 0.042) |
| reversal_k5_now | 0.894 (47) | 0.833 (424) [0.805, 0.862] | 0.795 (1767) [0.778, 0.811] | 0.817 (4842) [0.808, 0.826] | 0.807 (3231) [0.796, 0.818] | - | 0.188 | flat +0.039 (noise 0.027) |
| reversal_k8_next | 0.491 (59) | 0.413 (509) [0.364, 0.462] | 0.421 (2108) [0.403, 0.441] | 0.399 (6820) [0.389, 0.409] | 0.401 (4714) [0.389, 0.412] | - | 0.122 | flat +0.016 (noise 0.035) |
| reversal_k8_now | 0.758 (62) | 0.691 (421) [0.647, 0.730] | 0.680 (1673) [0.662, 0.698] | 0.694 (4689) [0.682, 0.706] | 0.684 (3102) [0.671, 0.698] | - | 0.122 | flat +0.036 (noise 0.032) |
| overall | 0.512 (22113) | 0.506 (155076) [0.504, 0.509] | 0.507 (661642) [0.505, 0.508] | 0.504 (1941766) [0.504, 0.505] | 0.505 (1258485) [0.504, 0.506] | 0.317 (60) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08908, 0.1283] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5417, 'levels': [{'threshold': 0.08908, 'calls_per_day': 145.6, 'win_rate': 0.5718}, {'threshold': 0.1283, 'calls_per_day': 36.7, 'win_rate': 0.5543}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42910, 'rate': 0.5336}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14882 | 0.356 | 0.537 (14673) | 0.559 (1984) | 0.746 (2559) |
| volatility: normal | 14881 | 0.381 | 0.527 (14828) | 0.563 (1541) | 0.754 (2338) |
| volatility: wild | 14881 | 0.392 | 0.534 (14847) | 0.588 (1178) | 0.755 (2119) |
| session: Asia 00-08 | 14884 | 0.375 | 0.533 (14787) | 0.560 (1637) | 0.747 (2230) |
| session: Europe 08-13 | 9300 | 0.370 | 0.532 (9225) | 0.582 (1119) | 0.780 (1472) |
| session: US 13-21 | 14880 | 0.383 | 0.537 (14790) | 0.591 (1357) | 0.739 (2432) |
| session: late 21-24 | 5580 | 0.371 | 0.523 (5546) | 0.512 (590) | 0.753 (882) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.366 | 0.373 | 0.273 | 0.273 | 0.517 | 0.256 | 0.477 | 1.253 |
| 6h | 360 | 0.374 | 0.374 | 0.285 | 0.332 | 0.553 | 0.263 | 0.485 | 1.434 |
| 24h | 1440 | 0.369 | 0.363 | 0.283 | 0.320 | 0.525 | 0.256 | 0.482 | 1.313 |
| 7d | 10080 | 0.384 | 0.375 | 0.288 | 0.324 | 0.541 | 0.271 | 0.497 | 1.215 |
| 30d | 43200 | 0.376 | 0.369 | 0.288 | 0.320 | 0.534 | 0.267 | 0.485 | 1.266 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.366 / 0.517 / 0.917; 2: 0.359 / 0.533 / 0.917; 3: 0.354 / 0.467 / 0.950; 4: 0.363 / 0.583 / 0.967; 5: 0.357 / 0.433 / 0.967; 6: 0.358 / 0.533 / 0.967; 7: 0.387 / 0.583 / 1.000; 8: 0.367 / 0.517 / 1.000; 9: 0.368 / 0.533 / 1.000; 10: 0.380 / 0.600 / 1.000; 11: 0.357 / 0.517 / 1.000; 12: 0.356 / 0.600 / 1.000; 13: 0.329 / 0.433 / 1.000; 14: 0.371 / 0.533 / 1.000; 15: 0.351 / 0.517 / 1.000
- 6h: 1: 0.374 / 0.553 / 0.906; 2: 0.350 / 0.427 / 0.867; 3: 0.374 / 0.564 / 0.919; 4: 0.356 / 0.503 / 0.883; 5: 0.360 / 0.517 / 0.900; 6: 0.356 / 0.508 / 0.911; 7: 0.378 / 0.584 / 0.969; 8: 0.372 / 0.545 / 0.986; 9: 0.376 / 0.553 / 0.986; 10: 0.361 / 0.508 / 0.986; 11: 0.365 / 0.545 / 0.983; 12: 0.357 / 0.517 / 0.986; 13: 0.356 / 0.492 / 0.986; 14: 0.364 / 0.534 / 0.978; 15: 0.344 / 0.450 / 0.975
- 24h: 1: 0.369 / 0.525 / 0.894; 2: 0.350 / 0.465 / 0.895; 3: 0.367 / 0.541 / 0.912; 4: 0.356 / 0.509 / 0.896; 5: 0.361 / 0.512 / 0.911; 6: 0.354 / 0.507 / 0.911; 7: 0.361 / 0.531 / 0.925; 8: 0.356 / 0.518 / 0.924; 9: 0.361 / 0.534 / 0.926; 10: 0.353 / 0.504 / 0.918; 11: 0.355 / 0.516 / 0.917; 12: 0.347 / 0.488 / 0.921; 13: 0.350 / 0.484 / 0.908; 14: 0.351 / 0.495 / 0.936; 15: 0.350 / 0.479 / 0.923
- 7d: 1: 0.384 / 0.541 / 0.897; 2: 0.364 / 0.484 / 0.900; 3: 0.371 / 0.514 / 0.900; 4: 0.365 / 0.498 / 0.900; 5: 0.367 / 0.501 / 0.900; 6: 0.363 / 0.495 / 0.900; 7: 0.367 / 0.513 / 0.900; 8: 0.365 / 0.509 / 0.899; 9: 0.363 / 0.500 / 0.898; 10: 0.363 / 0.504 / 0.898; 11: 0.363 / 0.502 / 0.899; 12: 0.363 / 0.503 / 0.899; 13: 0.360 / 0.490 / 0.898; 14: 0.361 / 0.500 / 0.899; 15: 0.360 / 0.499 / 0.898
- 30d: 1: 0.376 / 0.534 / 0.898; 2: 0.362 / 0.490 / 0.900; 3: 0.366 / 0.512 / 0.900; 4: 0.361 / 0.497 / 0.900; 5: 0.363 / 0.505 / 0.900; 6: 0.360 / 0.501 / 0.900; 7: 0.362 / 0.504 / 0.900; 8: 0.361 / 0.508 / 0.900; 9: 0.360 / 0.501 / 0.900; 10: 0.360 / 0.504 / 0.900; 11: 0.360 / 0.506 / 0.900; 12: 0.360 / 0.503 / 0.900; 13: 0.359 / 0.499 / 0.900; 14: 0.358 / 0.501 / 0.901; 15: 0.358 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.059 (body 0.019, range 0.100); 'price stays where it was' would score 0.133; colour right 0.500; typical miss of the close 9.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.113 (body 0.072, range 0.154); 'price stays where it was' would score 0.108; colour right 0.539; typical miss of the close 6.4 bp; chain ended on the right side 0.609 of 23 chains; n=360
- 24h: match 0.116 (body 0.077, range 0.155); 'price stays where it was' would score 0.127; colour right 0.509; typical miss of the close 8.1 bp; chain ended on the right side 0.600 of 95 chains; n=1440
- 7d: match 0.131 (body 0.085, range 0.178); 'price stays where it was' would score 0.142; colour right 0.494; typical miss of the close 11.3 bp; chain ended on the right side 0.503 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.132; colour right 0.503; typical miss of the close 11.0 bp; chain ended on the right side 0.512 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 5.9; 2: 0.204 / 6.7; 3: 0.169 / 8.7; 4: 0.135 / 9.0; 5: 0.123 / 9.9; 6: 0.119 / 10.7; 7: 0.117 / 10.9; 8: 0.106 / 11.9; 9: 0.094 / 12.8; 10: 0.089 / 13.1; 11: 0.086 / 13.7; 12: 0.082 / 13.9; 13: 0.076 / 14.6; 14: 0.069 / 15.1; 15: 0.067 / 15.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 169678, probability skill vs chance 0.237, widened contest next: False
  - now: threshold 0.8308, hit rate recent 0.9152 / long run 0.93
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.299, naive rule 0.507, lift 2.79x
    - 24h: 63 calls (63 a day), hit rate 0.921, chance 0.298, naive rule 0.525, lift 3.09x
    - 7d: 422 calls (60 a day), hit rate 0.931, chance 0.306, naive rule 0.529, lift 3.05x
    - 30d: 1733 calls (58 a day), hit rate 0.926, chance 0.296, naive rule 0.508, lift 3.13x
  - next: threshold 0.5493, hit rate recent 0.6756 / long run 0.6177
    - 6h: 20 calls (81 a day), hit rate 0.800, chance 0.299, lift 2.68x
    - 24h: 94 calls (94 a day), hit rate 0.691, chance 0.298, lift 2.32x
    - 7d: 914 calls (131 a day), hit rate 0.613, chance 0.306, lift 2.00x
    - 30d: 2688 calls (90 a day), hit rate 0.607, chance 0.296, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.506; 0.35: 530, 0.531; 0.40: 485, 0.572; 0.45: 423, 0.632; 0.50: 371, 0.680; 0.55: 324, 0.725; 0.60: 274, 0.768; 0.65: 229, 0.798; 0.70: 180, 0.829; 0.75: 144, 0.867; 0.80: 95, 0.899; 0.85: 41, 0.941; 0.90: 3, 0.943
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.437; 0.35: 486, 0.473; 0.40: 382, 0.515; 0.45: 290, 0.548; 0.50: 187, 0.576; 0.55: 78, 0.597; 0.60: 9, 0.646; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 169676, probability skill vs chance 0.2289, widened contest next: False
  - now: threshold 0.7052, hit rate recent 0.8471 / long run 0.8104
    - 6h: 8 calls (33 a day), hit rate 0.875, chance 0.200, naive rule 0.419, lift 4.38x
    - 24h: 47 calls (47 a day), hit rate 0.894, chance 0.201, naive rule 0.461, lift 4.45x
    - 7d: 423 calls (60 a day), hit rate 0.832, chance 0.197, naive rule 0.446, lift 4.23x
    - 30d: 1767 calls (59 a day), hit rate 0.795, chance 0.190, naive rule 0.420, lift 4.19x
  - next: threshold 0.4417, hit rate recent 0.52 / long run 0.4984
    - 6h: 16 calls (65 a day), hit rate 0.500, chance 0.200, lift 2.50x
    - 24h: 63 calls (63 a day), hit rate 0.571, chance 0.201, lift 2.84x
    - 7d: 413 calls (59 a day), hit rate 0.496, chance 0.197, lift 2.52x
    - 30d: 1724 calls (57 a day), hit rate 0.508, chance 0.190, lift 2.68x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.429; 0.35: 365, 0.477; 0.40: 296, 0.545; 0.45: 239, 0.604; 0.50: 186, 0.653; 0.55: 149, 0.685; 0.60: 116, 0.730; 0.65: 86, 0.765; 0.70: 55, 0.804; 0.75: 27, 0.843; 0.80: 5, 0.847
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 244, 0.438; 0.40: 156, 0.464; 0.45: 63, 0.507; 0.50: 9, 0.565; 0.55: 0, 0.562
- **K=8**: model 1794960000, labels learned 169673, probability skill vs chance 0.2096, widened contest next: False
  - now: threshold 0.5943, hit rate recent 0.7032 / long run 0.684
    - 6h: 15 calls (62 a day), hit rate 0.667, chance 0.124, naive rule 0.333, lift 5.36x
    - 24h: 62 calls (62 a day), hit rate 0.758, chance 0.132, naive rule 0.408, lift 5.74x
    - 7d: 420 calls (60 a day), hit rate 0.690, chance 0.127, naive rule 0.373, lift 5.44x
    - 30d: 1673 calls (56 a day), hit rate 0.680, chance 0.124, naive rule 0.354, lift 5.48x
  - next: threshold 0.3631, hit rate recent 0.4477 / long run 0.4146
    - 6h: 17 calls (70 a day), hit rate 0.412, chance 0.124, lift 3.31x
    - 24h: 59 calls (59 a day), hit rate 0.492, chance 0.132, lift 3.72x
    - 7d: 509 calls (73 a day), hit rate 0.413, chance 0.127, lift 3.25x
    - 30d: 2108 calls (70 a day), hit rate 0.421, chance 0.124, lift 3.40x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 262, 0.425; 0.35: 206, 0.485; 0.40: 161, 0.534; 0.45: 122, 0.575; 0.50: 88, 0.631; 0.55: 65, 0.668; 0.60: 44, 0.710; 0.65: 26, 0.770; 0.70: 9, 0.817; 0.75: 1, 0.786
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 156, 0.378; 0.35: 85, 0.409; 0.40: 32, 0.441; 0.45: 8, 0.472; 0.50: 1, 0.605; 0.55: 0, 0.200
- **K=13**: model 1795478400, labels learned 169668, probability skill vs chance 0.1903, widened contest next: False
  - now: threshold 0.4612, hit rate recent 0.5904 / long run 0.5865
    - 6h: 15 calls (63 a day), hit rate 0.467, chance 0.084, naive rule 0.318, lift 5.55x
    - 24h: 61 calls (62 a day), hit rate 0.639, chance 0.086, naive rule 0.361, lift 7.41x
    - 7d: 371 calls (53 a day), hit rate 0.601, chance 0.083, naive rule 0.333, lift 7.21x
    - 30d: 1585 calls (53 a day), hit rate 0.584, chance 0.081, naive rule 0.304, lift 7.24x
  - next: threshold 0.2893, hit rate recent 0.3345 / long run 0.3341
    - 6h: 13 calls (54 a day), hit rate 0.308, chance 0.084, lift 3.66x
    - 24h: 43 calls (43 a day), hit rate 0.419, chance 0.086, lift 4.85x
    - 7d: 361 calls (52 a day), hit rate 0.343, chance 0.083, lift 4.12x
    - 30d: 1822 calls (61 a day), hit rate 0.337, chance 0.081, lift 4.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 144, 0.424; 0.35: 107, 0.472; 0.40: 73, 0.534; 0.45: 52, 0.584; 0.50: 36, 0.617; 0.55: 22, 0.644; 0.60: 10, 0.669; 0.65: 2, 0.549
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 55, 0.341; 0.35: 16, 0.376; 0.40: 2, 0.426

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 8.830 | 3.75% | 0.917 | 0.500 | 0.248 | 0.517 | 0.602 |
| 6h | 9.331 | 3.05% | 0.900 | 0.514 | 0.249 | 0.550 | 0.319 |
| 24h | 12.178 | 3.25% | 0.896 | 0.502 | 0.250 | 0.530 | 0.299 |
| 7d | 20.806 | 4.38% | 0.898 | 0.500 | 0.250 | 0.514 | 0.649 |
| 30d | 20.052 | 4.83% | 0.900 | 0.500 | 0.250 | 0.508 | 0.699 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 9.175 | 9.008 | 8.998 | 8.793 | 9.167 | 9.359 | 8.728 | 8.781 | 8.813 | 8.830 |
| 6h | 9.625 | 9.454 | 9.462 | 9.512 | 9.659 | 9.877 | 9.295 | 9.319 | 9.337 | 9.331 |
| 24h | 12.586 | 12.294 | 12.277 | 12.285 | 12.568 | 12.543 | 12.136 | 12.123 | 12.157 | 12.178 |
| 7d | 21.759 | 21.017 | 20.931 | 20.841 | 21.327 | 21.150 | 20.764 | 20.740 | 20.766 | 20.806 |
| 30d | 21.070 | 20.240 | 20.193 | 20.112 | 20.487 | 20.395 | 20.031 | 20.005 | 20.019 | 20.052 |

## Next candle

- candle starting 2026-11-29 00:04 UTC, last close 1644.96
- P(up) 0.4973, return quantiles (bp): {'05': -5.032, '10': -3.113, '25': -1.328, '40': -0.596, '50': -0.036, '60': 0.889, '75': 1.741, '90': 3.427, '95': 4.531}
- changepoint probability 0.0296, regime age 62.5 min
- agent weights: empirical 0.023, ewma 0.096, garch 0.105, har 0.065, bocpd 0.013, hmm 0.012, online_qr 0.350, lgbm 0.336

## Learning log

- 2026-11-27 00:00 UTC: {"garch": {"alpha": 0.086, "beta": 0.8972}, "hmm": {"sd_bp": [4.98, 9.67, 29.65], "stay": [0.967, 0.957, 0.909]}, "lgbm": {"challenger_loss": 0.24936, "champion_loss": 0.2495, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48669, "challengers": 1, "chance_loss": 0.61724, "widened": false, "champion_loss": 0.48438, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37811, "challengers": 1, "chance_loss": 0.49376, "widened": false, "champion_loss": 0.37659, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27446, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.27383, "promoted": false}, "reversal_k13": {"challenger_loss": 0.21177, "challengers": 1, "chance_loss": 0.29738, "widened": false, "champion_loss": 0.21069, "promoted": false}}
- 2026-11-27 12:00 UTC: {"garch": {"alpha": 0.0974, "beta": 0.8821}, "hmm": {"sd_bp": [5.02, 9.65, 29.47], "stay": [0.968, 0.955, 0.908]}}
- 2026-11-28 00:00 UTC: {"garch": {"alpha": 0.0767, "beta": 0.9088}, "hmm": {"sd_bp": [4.93, 9.34, 24.25], "stay": [0.971, 0.955, 0.925]}, "lgbm": {"challenger_loss": 0.24844, "champion_loss": 0.24848, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49387, "challengers": 1, "chance_loss": 0.6223, "widened": false, "champion_loss": 0.49186, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38744, "challengers": 3, "chance_loss": 0.50214, "widened": true, "champion_loss": 0.38761, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28933, "challengers": 3, "chance_loss": 0.38088, "widened": true, "champion_loss": 0.2893, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20501, "challengers": 3, "chance_loss": 0.27801, "widened": true, "champion_loss": 0.20422, "promoted": false}}
- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.16, 8.75, 24.76], current probabilities: [0.968, 0.032, 0.0]
- live generator: {'versions': 60, 'latest_effective': '2026-11-29 00:15 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.544, 'l_abs': 0.669, 'l_hi': 0.744, 'l_lo': 0.703, 'b05': 0.7, 'b25': 0.573, 'b75': 0.654, 'b95': 0.686}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.569, 1.674, 2.057, 2.214, 2.382, 2.428, 2.817, 3.243, 3.862, 3.673, 3.693, 4.704, 3.552, 4.323]}
- calibration offsets (in sigma): {'05': 0.0015, '10': 0.123, '25': 0.1175, '40': -0.028, '50': -0.045, '60': 0.018, '75': -0.0175, '90': -0.023, '95': -0.0815}
