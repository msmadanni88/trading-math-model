# ETH-USD 60s candle generator - report

- generated: 2026-12-05 09:52 UTC
- last closed candle: 2026-12-05 09:52 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.535 in the last 7 days, -0.024 against the 7 before
- WIN RATE FALLING: colour_next 0.525 in the last 7 days, -0.015 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.604 (96) | 0.514 (671) [0.479, 0.553] | 0.518 (2877) [0.503, 0.533] | 0.514 (9015) [0.504, 0.524] | 0.515 (6043) [0.503, 0.527] | 0.564 (39) | 0.500 | flat +0.027 (noise 0.027) |
| colour_clear | 0.518 (759) | 0.535 (5447) [0.527, 0.544] | 0.547 (23711) [0.541, 0.554] | 0.529 (73918) [0.524, 0.534] | 0.544 (49680) [0.540, 0.548] | 0.534 (294) | 0.500 | down -0.024 (noise 0.009) |
| colour_confident | 0.458 (72) | 0.560 (1019) [0.534, 0.581] | 0.563 (4633) [0.553, 0.573] | 0.580 (9436) [0.572, 0.589] | 0.580 (9436) [0.572, 0.589] | 0.500 (24) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.516 (1436) | 0.525 (10043) [0.521, 0.530] | 0.533 (42974) [0.529, 0.537] | 0.521 (134435) [0.518, 0.524] | 0.531 (90086) [0.528, 0.534] | 0.530 (592) | 0.500 | down -0.015 (noise 0.007) |
| colour_path | 0.510 (20104) | 0.505 (140602) [0.503, 0.507] | 0.502 (601636) [0.501, 0.504] | 0.501 (1882090) [0.501, 0.502] | 0.502 (1261204) [0.501, 0.503] | 0.502 (8288) | 0.500 | up +0.004 (noise 0.002) |
| colour_strong | 0.450 (20) | 0.624 (271) [0.583, 0.651] | 0.592 (1264) [0.567, 0.614] | 0.611 (2535) [0.595, 0.626] | 0.611 (2535) [0.595, 0.626] | 1.000 (1) | 0.500 | up +0.079 (noise 0.038) |
| reversal_k13_next | 0.302 (43) | 0.330 (439) [0.291, 0.369] | 0.329 (1914) [0.311, 0.347] | 0.318 (6110) [0.308, 0.327] | 0.327 (4005) [0.317, 0.338] | 0.250 (20) | 0.078 | flat -0.022 (noise 0.039) |
| reversal_k13_now | 0.518 (54) | 0.577 (369) [0.520, 0.627] | 0.580 (1547) [0.555, 0.604] | 0.575 (4855) [0.563, 0.587] | 0.573 (3383) [0.558, 0.588] | 0.643 (28) | 0.078 | flat -0.022 (noise 0.048) |
| reversal_k3_next | 0.705 (95) | 0.657 (581) [0.621, 0.690] | 0.617 (2553) [0.600, 0.634] | 0.595 (8293) [0.587, 0.604] | 0.599 (5853) [0.589, 0.609] | 0.625 (40) | 0.295 | flat +0.049 (noise 0.025) |
| reversal_k3_now | 0.944 (71) | 0.940 (399) [0.909, 0.966] | 0.932 (1721) [0.923, 0.941] | 0.935 (5391) [0.930, 0.940] | 0.932 (3628) [0.926, 0.939] | 0.941 (34) | 0.294 | flat +0.006 (noise 0.018) |
| reversal_k5_next | 0.447 (76) | 0.488 (543) [0.453, 0.532] | 0.495 (1869) [0.473, 0.516] | 0.486 (6928) [0.476, 0.497] | 0.483 (4938) [0.469, 0.495] | 0.529 (17) | 0.187 | flat -0.015 (noise 0.040) |
| reversal_k5_now | 0.768 (56) | 0.824 (329) [0.793, 0.856] | 0.796 (1708) [0.777, 0.814] | 0.817 (5124) [0.808, 0.826] | 0.808 (3513) [0.797, 0.818] | 0.920 (25) | 0.188 | flat +0.006 (noise 0.028) |
| reversal_k8_next | 0.377 (69) | 0.415 (477) [0.381, 0.455] | 0.413 (2132) [0.394, 0.432] | 0.399 (7238) [0.390, 0.409] | 0.401 (5132) [0.390, 0.412] | 0.414 (29) | 0.122 | flat -0.004 (noise 0.038) |
| reversal_k8_now | 0.717 (60) | 0.730 (382) [0.690, 0.771] | 0.688 (1681) [0.668, 0.707] | 0.696 (5009) [0.685, 0.708] | 0.688 (3422) [0.675, 0.702] | 0.667 (24) | 0.122 | flat +0.056 (noise 0.035) |
| overall | 0.513 (22160) | 0.508 (154835) [0.506, 0.511] | 0.507 (662612) [0.506, 0.508] | 0.505 (2074488) [0.504, 0.505] | 0.506 (1391207) [0.505, 0.507] | 0.508 (9136) | - | flat +0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08925, 0.1304] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5253, 'levels': [{'threshold': 0.08925, 'calls_per_day': 140.1, 'win_rate': 0.5579}, {'threshold': 0.1304, 'calls_per_day': 34.5, 'win_rate': 0.6116}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42975, 'rate': 0.5333}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15078 | 0.367 | 0.533 (14927) | 0.569 (2006) | 0.745 (2505) |
| volatility: normal | 15077 | 0.383 | 0.530 (15030) | 0.557 (1610) | 0.764 (2348) |
| volatility: wild | 15077 | 0.390 | 0.532 (15044) | 0.560 (1149) | 0.752 (2113) |
| session: Asia 00-08 | 15360 | 0.378 | 0.528 (15273) | 0.548 (1731) | 0.758 (2322) |
| session: Europe 08-13 | 9412 | 0.375 | 0.534 (9350) | 0.582 (1076) | 0.778 (1477) |
| session: US 13-21 | 14880 | 0.388 | 0.536 (14821) | 0.592 (1344) | 0.736 (2286) |
| session: late 21-24 | 5580 | 0.377 | 0.530 (5557) | 0.508 (614) | 0.747 (881) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.395 | 0.383 | 0.291 | 0.291 | 0.583 | 0.293 | 0.497 | 1.211 |
| 6h | 360 | 0.382 | 0.363 | 0.299 | 0.349 | 0.531 | 0.265 | 0.500 | 1.281 |
| 24h | 1440 | 0.386 | 0.384 | 0.302 | 0.332 | 0.530 | 0.260 | 0.512 | 1.240 |
| 7d | 10080 | 0.379 | 0.378 | 0.299 | 0.332 | 0.526 | 0.260 | 0.497 | 1.190 |
| 30d | 43200 | 0.381 | 0.374 | 0.293 | 0.326 | 0.533 | 0.268 | 0.493 | 1.233 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.395 / 0.583 / 0.917; 2: 0.324 / 0.400 / 0.900; 3: 0.392 / 0.617 / 1.000; 4: 0.376 / 0.617 / 1.000; 5: 0.369 / 0.583 / 1.000; 6: 0.361 / 0.417 / 0.867; 7: 0.377 / 0.567 / 0.950; 8: 0.364 / 0.533 / 1.000; 9: 0.378 / 0.600 / 1.000; 10: 0.376 / 0.583 / 1.000; 11: 0.356 / 0.483 / 0.967; 12: 0.358 / 0.583 / 1.000; 13: 0.342 / 0.500 / 1.000; 14: 0.348 / 0.567 / 1.000; 15: 0.365 / 0.600 / 1.000
- 6h: 1: 0.382 / 0.531 / 0.911; 2: 0.366 / 0.481 / 0.911; 3: 0.372 / 0.525 / 1.000; 4: 0.372 / 0.528 / 1.000; 5: 0.371 / 0.506 / 1.000; 6: 0.370 / 0.483 / 0.944; 7: 0.364 / 0.475 / 0.992; 8: 0.359 / 0.464 / 1.000; 9: 0.371 / 0.503 / 1.000; 10: 0.367 / 0.500 / 1.000; 11: 0.381 / 0.503 / 0.994; 12: 0.377 / 0.539 / 1.000; 13: 0.366 / 0.489 / 1.000; 14: 0.367 / 0.508 / 1.000; 15: 0.369 / 0.514 / 1.000
- 24h: 1: 0.386 / 0.530 / 0.906; 2: 0.376 / 0.504 / 0.930; 3: 0.378 / 0.525 / 1.000; 4: 0.381 / 0.535 / 1.000; 5: 0.375 / 0.508 / 1.000; 6: 0.367 / 0.485 / 0.912; 7: 0.367 / 0.483 / 0.880; 8: 0.371 / 0.499 / 0.988; 9: 0.373 / 0.504 / 1.000; 10: 0.367 / 0.499 / 1.000; 11: 0.376 / 0.517 / 0.987; 12: 0.374 / 0.529 / 0.982; 13: 0.372 / 0.519 / 0.982; 14: 0.369 / 0.507 / 0.980; 15: 0.369 / 0.508 / 0.978
- 7d: 1: 0.379 / 0.526 / 0.896; 2: 0.366 / 0.493 / 0.901; 3: 0.370 / 0.513 / 0.883; 4: 0.367 / 0.504 / 0.883; 5: 0.368 / 0.503 / 0.882; 6: 0.362 / 0.492 / 0.900; 7: 0.363 / 0.499 / 0.899; 8: 0.364 / 0.508 / 0.876; 9: 0.366 / 0.508 / 0.866; 10: 0.365 / 0.509 / 0.894; 11: 0.365 / 0.511 / 0.899; 12: 0.362 / 0.507 / 0.864; 13: 0.363 / 0.509 / 0.868; 14: 0.364 / 0.515 / 0.869; 15: 0.361 / 0.495 / 0.866
- 30d: 1: 0.381 / 0.533 / 0.898; 2: 0.365 / 0.489 / 0.900; 3: 0.370 / 0.512 / 0.896; 4: 0.366 / 0.499 / 0.896; 5: 0.367 / 0.504 / 0.896; 6: 0.364 / 0.497 / 0.900; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.507 / 0.895; 9: 0.364 / 0.501 / 0.892; 10: 0.365 / 0.507 / 0.899; 11: 0.365 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.892; 13: 0.362 / 0.501 / 0.893; 14: 0.363 / 0.505 / 0.893; 15: 0.361 / 0.499 / 0.893

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.172 (body 0.115, range 0.229); 'price stays where it was' would score 0.129; colour right 0.467; typical miss of the close 11.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.116 (body 0.081, range 0.151); 'price stays where it was' would score 0.107; colour right 0.483; typical miss of the close 28.8 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.123 (body 0.078, range 0.169); 'price stays where it was' would score 0.123; colour right 0.507; typical miss of the close 32.3 bp; chain ended on the right side 0.552 of 96 chains; n=1440
- 7d: match 0.111 (body 0.070, range 0.152); 'price stays where it was' would score 0.130; colour right 0.503; typical miss of the close 16.2 bp; chain ended on the right side 0.517 of 671 chains; n=10080
- 30d: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 12.8 bp; chain ended on the right side 0.518 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 6.8; 2: 0.204 / 7.8; 3: 0.167 / 9.8; 4: 0.134 / 10.5; 5: 0.119 / 11.4; 6: 0.118 / 12.5; 7: 0.112 / 13.2; 8: 0.102 / 14.2; 9: 0.089 / 14.9; 10: 0.087 / 15.4; 11: 0.086 / 16.2; 12: 0.081 / 16.9; 13: 0.074 / 17.4; 14: 0.067 / 17.6; 15: 0.066 / 17.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 178906, probability skill vs chance 0.2543, widened contest next: False
  - now: threshold 0.8179, hit rate recent 0.9316 / long run 0.9344
    - 6h: 23 calls (93 a day), hit rate 0.913, chance 0.299, naive rule 0.493, lift 3.06x
    - 24h: 78 calls (78 a day), hit rate 0.949, chance 0.302, naive rule 0.530, lift 3.14x
    - 7d: 407 calls (58 a day), hit rate 0.939, chance 0.295, naive rule 0.516, lift 3.19x
    - 30d: 1733 calls (58 a day), hit rate 0.932, chance 0.297, naive rule 0.513, lift 3.14x
  - next: threshold 0.5498, hit rate recent 0.6688 / long run 0.6363
    - 6h: 27 calls (110 a day), hit rate 0.667, chance 0.299, lift 2.23x
    - 24h: 103 calls (103 a day), hit rate 0.689, chance 0.302, lift 2.28x
    - 7d: 582 calls (83 a day), hit rate 0.651, chance 0.295, lift 2.21x
    - 30d: 2563 calls (85 a day), hit rate 0.616, chance 0.297, lift 2.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.509; 0.35: 531, 0.533; 0.40: 491, 0.568; 0.45: 433, 0.625; 0.50: 380, 0.674; 0.55: 333, 0.720; 0.60: 283, 0.765; 0.65: 235, 0.798; 0.70: 184, 0.830; 0.75: 145, 0.866; 0.80: 96, 0.904; 0.85: 39, 0.947; 0.90: 2, 0.933
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.440; 0.35: 487, 0.479; 0.40: 381, 0.522; 0.45: 290, 0.556; 0.50: 191, 0.582; 0.55: 78, 0.612; 0.60: 9, 0.670; 0.65: 0, 0.600
- **K=5**: model 1795824000, labels learned 178904, probability skill vs chance 0.2265, widened contest next: False
  - now: threshold 0.6827, hit rate recent 0.8334 / long run 0.814
    - 6h: 16 calls (65 a day), hit rate 0.875, chance 0.208, naive rule 0.462, lift 4.20x
    - 24h: 56 calls (56 a day), hit rate 0.839, chance 0.190, naive rule 0.435, lift 4.42x
    - 7d: 335 calls (48 a day), hit rate 0.827, chance 0.189, naive rule 0.427, lift 4.37x
    - 30d: 1715 calls (57 a day), hit rate 0.797, chance 0.190, naive rule 0.423, lift 4.20x
  - next: threshold 0.4534, hit rate recent 0.4824 / long run 0.4856
    - 6h: 11 calls (45 a day), hit rate 0.545, chance 0.208, lift 2.62x
    - 24h: 54 calls (54 a day), hit rate 0.500, chance 0.190, lift 2.63x
    - 7d: 533 calls (76 a day), hit rate 0.488, chance 0.189, lift 2.58x
    - 30d: 1857 calls (62 a day), hit rate 0.494, chance 0.190, lift 2.60x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 371, 0.473; 0.40: 302, 0.540; 0.45: 241, 0.602; 0.50: 189, 0.648; 0.55: 148, 0.683; 0.60: 116, 0.728; 0.65: 86, 0.765; 0.70: 55, 0.808; 0.75: 26, 0.839; 0.80: 3, 0.857
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.400; 0.35: 246, 0.434; 0.40: 157, 0.462; 0.45: 62, 0.498; 0.50: 10, 0.581; 0.55: 1, 0.522
- **K=8**: model 1796342400, labels learned 178901, probability skill vs chance 0.2056, widened contest next: False
  - now: threshold 0.5916, hit rate recent 0.7153 / long run 0.6993
    - 6h: 17 calls (70 a day), hit rate 0.706, chance 0.123, naive rule 0.356, lift 5.75x
    - 24h: 59 calls (59 a day), hit rate 0.712, chance 0.125, naive rule 0.367, lift 5.70x
    - 7d: 383 calls (55 a day), hit rate 0.718, chance 0.124, naive rule 0.368, lift 5.79x
    - 30d: 1690 calls (56 a day), hit rate 0.686, chance 0.124, naive rule 0.358, lift 5.52x
  - next: threshold 0.3733, hit rate recent 0.3878 / long run 0.407
    - 6h: 20 calls (82 a day), hit rate 0.400, chance 0.123, lift 3.26x
    - 24h: 70 calls (70 a day), hit rate 0.386, chance 0.125, lift 3.09x
    - 7d: 488 calls (70 a day), hit rate 0.416, chance 0.124, lift 3.36x
    - 30d: 2138 calls (71 a day), hit rate 0.413, chance 0.124, lift 3.32x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 269, 0.418; 0.35: 214, 0.476; 0.40: 165, 0.527; 0.45: 121, 0.574; 0.50: 90, 0.625; 0.55: 68, 0.665; 0.60: 46, 0.714; 0.65: 26, 0.766; 0.70: 9, 0.799; 0.75: 0, 0.733
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 158, 0.371; 0.35: 89, 0.402; 0.40: 37, 0.436; 0.45: 9, 0.494; 0.50: 2, 0.646; 0.55: 0, 0.333
- **K=13**: model 1796342400, labels learned 178896, probability skill vs chance 0.186, widened contest next: True
  - now: threshold 0.4537, hit rate recent 0.5633 / long run 0.5773
    - 6h: 20 calls (83 a day), hit rate 0.600, chance 0.083, naive rule 0.299, lift 7.26x
    - 24h: 64 calls (65 a day), hit rate 0.562, chance 0.081, naive rule 0.313, lift 6.97x
    - 7d: 372 calls (53 a day), hit rate 0.575, chance 0.079, naive rule 0.312, lift 7.32x
    - 30d: 1555 calls (52 a day), hit rate 0.581, chance 0.080, naive rule 0.309, lift 7.24x
  - next: threshold 0.2993, hit rate recent 0.2884 / long run 0.3234
    - 6h: 15 calls (63 a day), hit rate 0.200, chance 0.083, lift 2.42x
    - 24h: 47 calls (47 a day), hit rate 0.255, chance 0.081, lift 3.16x
    - 7d: 440 calls (63 a day), hit rate 0.323, chance 0.079, lift 4.11x
    - 30d: 1906 calls (64 a day), hit rate 0.327, chance 0.080, lift 4.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 151, 0.413; 0.35: 110, 0.465; 0.40: 76, 0.522; 0.45: 54, 0.577; 0.50: 38, 0.608; 0.55: 23, 0.645; 0.60: 10, 0.659; 0.65: 2, 0.523
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.337; 0.35: 17, 0.385; 0.40: 2, 0.437

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 34.094 | 7.64% | 0.917 | 0.483 | 0.249 | 0.517 | 0.568 |
| 6h | 34.730 | 4.49% | 0.925 | 0.506 | 0.250 | 0.481 | 0.423 |
| 24h | 54.212 | 6.86% | 0.914 | 0.501 | 0.250 | 0.514 | 0.701 |
| 7d | 27.637 | 4.85% | 0.900 | 0.500 | 0.250 | 0.521 | 0.738 |
| 30d | 23.105 | 4.92% | 0.900 | 0.500 | 0.250 | 0.511 | 0.714 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 36.916 | 35.594 | 35.831 | 34.114 | 37.787 | 35.134 | 33.819 | 33.812 | 34.069 | 34.094 |
| 6h | 36.363 | 35.015 | 35.382 | 35.020 | 35.708 | 35.361 | 34.620 | 34.587 | 34.719 | 34.730 |
| 24h | 58.206 | 55.098 | 54.648 | 54.257 | 55.429 | 56.517 | 54.136 | 54.006 | 54.072 | 54.212 |
| 7d | 29.047 | 28.026 | 27.903 | 27.683 | 28.312 | 28.337 | 27.627 | 27.581 | 27.588 | 27.637 |
| 30d | 24.300 | 23.354 | 23.284 | 23.161 | 23.628 | 23.541 | 23.085 | 23.052 | 23.066 | 23.105 |

## Next candle

- candle starting 2026-12-05 09:52 UTC, last close 1392.87
- P(up) 0.5092, return quantiles (bp): {'05': -16.551, '10': -12.429, '25': -5.747, '40': -1.767, '50': 0.151, '60': 3.024, '75': 5.808, '90': 12.048, '95': 16.854}
- changepoint probability 0.0286, regime age 25.6 min
- agent weights: empirical 0.003, ewma 0.036, garch 0.066, har 0.186, bocpd 0.013, hmm 0.004, online_qr 0.287, lgbm 0.407

## Learning log

- 2026-12-03 00:00 UTC: {"garch": {"alpha": 0.1222, "beta": 0.7671}, "hmm": {"sd_bp": [4.4, 7.81, 23.15], "stay": [0.966, 0.932, 0.712]}, "lgbm": {"challenger_loss": 0.25044, "champion_loss": 0.25051, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47566, "challengers": 1, "chance_loss": 0.60258, "widened": false, "champion_loss": 0.47273, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36658, "challengers": 1, "chance_loss": 0.48713, "widened": false, "champion_loss": 0.36544, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26924, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.26827, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20043, "challengers": 1, "chance_loss": 0.28814, "widened": false, "champion_loss": 0.19917, "promoted": false}}
- 2026-12-03 12:00 UTC: {"garch": {"alpha": 0.1159, "beta": 0.8071}, "hmm": {"sd_bp": [5.09, 9.02, 25.37], "stay": [0.97, 0.923, 0.786]}}
- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.6, 12.95, 54.4], current probabilities: [0.538, 0.458, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-05 10:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.37, 'l_abs': 0.768, 'l_hi': 0.789, 'l_lo': 0.754, 'b05': 0.81, 'b25': 0.753, 'b75': 0.722, 'b95': 0.761}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.397, 51.383, 65.703, 84.666, 2.079, 2.64, 287.068, 2491.43, 8.292, 3.404, 3985.641, 1867.722, 1757.291, 3065.681]}
- calibration offsets (in sigma): {'05': 0.0855, '10': 0.031, '25': 0.0475, '40': 0.034, '50': 0.015, '60': 0.056, '75': -0.0475, '90': -0.101, '95': -0.0855}
