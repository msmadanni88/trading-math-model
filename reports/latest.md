# ETH-USD 60s candle generator - report

- generated: 2026-12-04 10:12 UTC
- last closed candle: 2026-12-04 10:12 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.448 (96) | 0.496 (671) [0.473, 0.528] | 0.514 (2877) [0.500, 0.529] | 0.513 (8919) [0.504, 0.523] | 0.514 (5947) [0.501, 0.526] | 0.700 (40) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.519 (793) | 0.544 (5458) [0.533, 0.556] | 0.546 (23735) [0.539, 0.553] | 0.529 (73159) [0.524, 0.534] | 0.545 (48921) [0.541, 0.549] | 0.488 (328) | 0.500 | flat -0.016 (noise 0.011) |
| colour_confident | 0.516 (155) | 0.564 (1102) [0.546, 0.581] | 0.565 (4669) [0.555, 0.575] | 0.581 (9364) [0.573, 0.590] | 0.581 (9364) [0.573, 0.590] | 0.448 (29) | 0.500 | flat -0.007 (noise 0.020) |
| colour_next | 0.519 (1436) | 0.531 (10042) [0.524, 0.538] | 0.532 (42973) [0.528, 0.537] | 0.521 (132999) [0.518, 0.524] | 0.531 (88650) [0.528, 0.534] | 0.498 (610) | 0.500 | flat -0.008 (noise 0.007) |
| colour_path | 0.503 (20104) | 0.504 (140588) [0.503, 0.505] | 0.502 (601622) [0.501, 0.503] | 0.501 (1861986) [0.501, 0.502] | 0.502 (1241100) [0.501, 0.502] | 0.504 (8540) | 0.500 | flat +0.003 (noise 0.002) |
| colour_strong | 0.615 (39) | 0.617 (295) [0.576, 0.651] | 0.593 (1271) [0.570, 0.615] | 0.613 (2515) [0.596, 0.627] | 0.613 (2515) [0.596, 0.627] | 0.600 (5) | 0.500 | flat +0.064 (noise 0.037) |
| reversal_k13_next | 0.282 (78) | 0.323 (449) [0.282, 0.363] | 0.329 (1915) [0.311, 0.347] | 0.318 (6067) [0.309, 0.327] | 0.327 (3962) [0.317, 0.339] | 0.375 (16) | 0.078 | flat -0.046 (noise 0.036) |
| reversal_k13_now | 0.411 (56) | 0.572 (374) [0.511, 0.625] | 0.581 (1546) [0.557, 0.604] | 0.576 (4801) [0.564, 0.588] | 0.574 (3329) [0.559, 0.590] | 0.556 (18) | 0.078 | flat -0.052 (noise 0.044) |
| reversal_k3_next | 0.602 (83) | 0.649 (584) [0.617, 0.678] | 0.614 (2497) [0.597, 0.630] | 0.594 (8198) [0.586, 0.602] | 0.597 (5758) [0.587, 0.607] | 0.656 (32) | 0.295 | up +0.051 (noise 0.025) |
| reversal_k3_now | 0.833 (48) | 0.938 (388) [0.907, 0.965] | 0.931 (1701) [0.922, 0.940] | 0.935 (5320) [0.930, 0.940] | 0.932 (3557) [0.925, 0.939] | 0.929 (28) | 0.294 | flat +0.006 (noise 0.019) |
| reversal_k5_next | 0.416 (77) | 0.485 (522) [0.445, 0.529] | 0.497 (1844) [0.476, 0.520] | 0.486 (6852) [0.476, 0.497] | 0.483 (4862) [0.470, 0.497] | 0.410 (39) | 0.187 | flat -0.039 (noise 0.040) |
| reversal_k5_now | 0.762 (42) | 0.825 (325) [0.794, 0.856] | 0.797 (1700) [0.779, 0.814] | 0.818 (5068) [0.808, 0.826] | 0.808 (3457) [0.797, 0.819] | 0.760 (25) | 0.188 | flat -0.000 (noise 0.028) |
| reversal_k8_next | 0.342 (76) | 0.411 (474) [0.375, 0.451] | 0.415 (2112) [0.396, 0.435] | 0.400 (7169) [0.390, 0.409] | 0.401 (5063) [0.390, 0.413] | 0.393 (28) | 0.122 | flat -0.012 (noise 0.036) |
| reversal_k8_now | 0.654 (55) | 0.709 (381) [0.654, 0.763] | 0.686 (1667) [0.666, 0.706] | 0.696 (4949) [0.684, 0.707] | 0.688 (3362) [0.673, 0.702] | 0.680 (25) | 0.122 | flat +0.014 (noise 0.038) |
| overall | 0.504 (22151) | 0.508 (154798) [0.506, 0.510] | 0.506 (662454) [0.505, 0.507] | 0.505 (2052328) [0.504, 0.505] | 0.506 (1369047) [0.505, 0.506] | 0.506 (9401) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09089, 0.1318] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5276, 'levels': [{'threshold': 0.09089, 'calls_per_day': 141.6, 'win_rate': 0.5638}, {'threshold': 0.1318, 'calls_per_day': 35.7, 'win_rate': 0.6135}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42973, 'rate': 0.5323}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15084 | 0.367 | 0.534 (14933) | 0.567 (1941) | 0.746 (2480) |
| volatility: normal | 15084 | 0.382 | 0.527 (15038) | 0.556 (1640) | 0.760 (2394) |
| volatility: wild | 15084 | 0.391 | 0.534 (15048) | 0.575 (1212) | 0.754 (2045) |
| session: Asia 00-08 | 15360 | 0.378 | 0.528 (15273) | 0.552 (1744) | 0.755 (2302) |
| session: Europe 08-13 | 9432 | 0.375 | 0.533 (9369) | 0.586 (1083) | 0.778 (1482) |
| session: US 13-21 | 14880 | 0.387 | 0.536 (14820) | 0.591 (1348) | 0.739 (2261) |
| session: late 21-24 | 5580 | 0.376 | 0.530 (5557) | 0.510 (618) | 0.745 (874) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.376 | 0.394 | 0.264 | 0.264 | 0.567 | 0.261 | 0.491 | 1.376 |
| 6h | 360 | 0.381 | 0.384 | 0.292 | 0.339 | 0.524 | 0.246 | 0.517 | 1.352 |
| 24h | 1440 | 0.382 | 0.388 | 0.302 | 0.346 | 0.513 | 0.249 | 0.515 | 1.335 |
| 7d | 10080 | 0.379 | 0.376 | 0.296 | 0.330 | 0.528 | 0.263 | 0.494 | 1.159 |
| 30d | 43200 | 0.380 | 0.374 | 0.293 | 0.326 | 0.532 | 0.268 | 0.493 | 1.232 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.376 / 0.567 / 0.933; 2: 0.392 / 0.583 / 1.000; 3: 0.363 / 0.483 / 1.000; 4: 0.392 / 0.550 / 1.000; 5: 0.364 / 0.483 / 1.000; 6: 0.409 / 0.583 / 1.000; 7: 0.379 / 0.500 / 1.000; 8: 0.359 / 0.417 / 0.667; 9: 0.381 / 0.517 / 1.000; 10: 0.407 / 0.617 / 1.000; 11: 0.391 / 0.550 / 1.000; 12: 0.408 / 0.550 / 0.400; 13: 0.396 / 0.500 / 0.533; 14: 0.350 / 0.383 / 0.633; 15: 0.375 / 0.450 / 0.417
- 6h: 1: 0.381 / 0.524 / 0.869; 2: 0.384 / 0.540 / 1.000; 3: 0.381 / 0.535 / 1.000; 4: 0.382 / 0.526 / 1.000; 5: 0.374 / 0.515 / 1.000; 6: 0.379 / 0.510 / 1.000; 7: 0.373 / 0.496 / 0.978; 8: 0.374 / 0.513 / 0.394; 9: 0.365 / 0.476 / 1.000; 10: 0.373 / 0.510 / 1.000; 11: 0.375 / 0.521 / 0.725; 12: 0.381 / 0.526 / 0.186; 13: 0.377 / 0.524 / 0.258; 14: 0.372 / 0.515 / 0.281; 15: 0.372 / 0.493 / 0.211
- 24h: 1: 0.382 / 0.513 / 0.899; 2: 0.379 / 0.512 / 1.000; 3: 0.378 / 0.514 / 1.000; 4: 0.375 / 0.495 / 1.000; 5: 0.375 / 0.499 / 1.000; 6: 0.372 / 0.489 / 1.000; 7: 0.371 / 0.498 / 0.989; 8: 0.372 / 0.498 / 0.645; 9: 0.373 / 0.506 / 0.803; 10: 0.378 / 0.517 / 0.889; 11: 0.374 / 0.509 / 0.810; 12: 0.376 / 0.517 / 0.540; 13: 0.380 / 0.524 / 0.573; 14: 0.374 / 0.517 / 0.578; 15: 0.370 / 0.496 / 0.558
- 7d: 1: 0.379 / 0.528 / 0.896; 2: 0.364 / 0.492 / 0.895; 3: 0.369 / 0.512 / 0.867; 4: 0.365 / 0.502 / 0.868; 5: 0.367 / 0.505 / 0.866; 6: 0.361 / 0.494 / 0.898; 7: 0.363 / 0.504 / 0.902; 8: 0.363 / 0.508 / 0.862; 9: 0.364 / 0.510 / 0.851; 10: 0.363 / 0.507 / 0.880; 11: 0.363 / 0.507 / 0.886; 12: 0.359 / 0.501 / 0.851; 13: 0.362 / 0.507 / 0.855; 14: 0.362 / 0.511 / 0.855; 15: 0.359 / 0.493 / 0.853
- 30d: 1: 0.380 / 0.532 / 0.898; 2: 0.365 / 0.490 / 0.899; 3: 0.370 / 0.512 / 0.893; 4: 0.365 / 0.498 / 0.893; 5: 0.367 / 0.504 / 0.893; 6: 0.364 / 0.498 / 0.900; 7: 0.365 / 0.504 / 0.901; 8: 0.365 / 0.508 / 0.892; 9: 0.363 / 0.501 / 0.889; 10: 0.365 / 0.507 / 0.895; 11: 0.364 / 0.507 / 0.897; 12: 0.363 / 0.504 / 0.889; 13: 0.362 / 0.500 / 0.890; 14: 0.362 / 0.504 / 0.890; 15: 0.361 / 0.498 / 0.889

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.134 (body 0.098, range 0.170); 'price stays where it was' would score 0.195; colour right 0.533; typical miss of the close 24.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.103 (body 0.061, range 0.145); 'price stays where it was' would score 0.140; colour right 0.504; typical miss of the close 33.2 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.097 (body 0.055, range 0.140); 'price stays where it was' would score 0.144; colour right 0.513; typical miss of the close 38.5 bp; chain ended on the right side 0.594 of 96 chains; n=1440
- 7d: match 0.113 (body 0.072, range 0.154); 'price stays where it was' would score 0.134; colour right 0.504; typical miss of the close 13.6 bp; chain ended on the right side 0.511 of 671 chains; n=10080
- 30d: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 12.4 bp; chain ended on the right side 0.518 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 6.6; 2: 0.202 / 7.6; 3: 0.165 / 9.6; 4: 0.134 / 10.1; 5: 0.121 / 10.9; 6: 0.118 / 12.2; 7: 0.112 / 12.8; 8: 0.102 / 13.7; 9: 0.089 / 14.5; 10: 0.086 / 14.9; 11: 0.085 / 15.6; 12: 0.081 / 16.0; 13: 0.076 / 16.8; 14: 0.069 / 17.0; 15: 0.067 / 16.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 177486, probability skill vs chance 0.236, widened contest next: True
  - now: threshold 0.827, hit rate recent 0.9025 / long run 0.9326
    - 6h: 18 calls (73 a day), hit rate 0.889, chance 0.294, naive rule 0.489, lift 3.02x
    - 24h: 52 calls (52 a day), hit rate 0.885, chance 0.282, naive rule 0.499, lift 3.13x
    - 7d: 392 calls (56 a day), hit rate 0.936, chance 0.296, naive rule 0.517, lift 3.16x
    - 30d: 1706 calls (57 a day), hit rate 0.932, chance 0.296, naive rule 0.511, lift 3.15x
  - next: threshold 0.5486, hit rate recent 0.62 / long run 0.6265
    - 6h: 24 calls (97 a day), hit rate 0.625, chance 0.294, lift 2.12x
    - 24h: 78 calls (78 a day), hit rate 0.615, chance 0.282, lift 2.18x
    - 7d: 580 calls (83 a day), hit rate 0.647, chance 0.296, lift 2.18x
    - 30d: 2511 calls (84 a day), hit rate 0.614, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.507; 0.35: 530, 0.532; 0.40: 490, 0.568; 0.45: 431, 0.625; 0.50: 379, 0.674; 0.55: 333, 0.719; 0.60: 282, 0.763; 0.65: 234, 0.795; 0.70: 184, 0.828; 0.75: 145, 0.865; 0.80: 95, 0.903; 0.85: 38, 0.946; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 580, 0.440; 0.35: 485, 0.478; 0.40: 379, 0.521; 0.45: 289, 0.554; 0.50: 189, 0.579; 0.55: 77, 0.608; 0.60: 9, 0.650; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 177484, probability skill vs chance 0.2176, widened contest next: True
  - now: threshold 0.6853, hit rate recent 0.7875 / long run 0.8113
    - 6h: 16 calls (65 a day), hit rate 0.750, chance 0.211, naive rule 0.424, lift 3.55x
    - 24h: 44 calls (44 a day), hit rate 0.773, chance 0.186, naive rule 0.411, lift 4.16x
    - 7d: 326 calls (47 a day), hit rate 0.816, chance 0.191, naive rule 0.430, lift 4.27x
    - 30d: 1703 calls (57 a day), hit rate 0.796, chance 0.190, naive rule 0.422, lift 4.19x
  - next: threshold 0.434, hit rate recent 0.432 / long run 0.4841
    - 6h: 24 calls (98 a day), hit rate 0.375, chance 0.211, lift 1.78x
    - 24h: 83 calls (83 a day), hit rate 0.434, chance 0.186, lift 2.34x
    - 7d: 538 calls (77 a day), hit rate 0.483, chance 0.191, lift 2.53x
    - 30d: 1861 calls (62 a day), hit rate 0.496, chance 0.190, lift 2.61x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 370, 0.473; 0.40: 301, 0.540; 0.45: 241, 0.601; 0.50: 189, 0.648; 0.55: 149, 0.683; 0.60: 116, 0.729; 0.65: 86, 0.764; 0.70: 55, 0.806; 0.75: 26, 0.842; 0.80: 3, 0.859
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.400; 0.35: 246, 0.435; 0.40: 157, 0.462; 0.45: 63, 0.500; 0.50: 10, 0.571; 0.55: 1, 0.478
- **K=8**: model 1796342400, labels learned 177481, probability skill vs chance 0.2011, widened contest next: True
  - now: threshold 0.5906, hit rate recent 0.6984 / long run 0.6978
    - 6h: 19 calls (78 a day), hit rate 0.632, chance 0.117, naive rule 0.310, lift 5.39x
    - 24h: 52 calls (52 a day), hit rate 0.654, chance 0.128, naive rule 0.362, lift 5.10x
    - 7d: 384 calls (55 a day), hit rate 0.708, chance 0.125, naive rule 0.371, lift 5.66x
    - 30d: 1668 calls (56 a day), hit rate 0.685, chance 0.124, naive rule 0.358, lift 5.52x
  - next: threshold 0.3655, hit rate recent 0.3765 / long run 0.4096
    - 6h: 16 calls (66 a day), hit rate 0.375, chance 0.117, lift 3.20x
    - 24h: 72 calls (73 a day), hit rate 0.375, chance 0.128, lift 2.92x
    - 7d: 476 calls (68 a day), hit rate 0.414, chance 0.125, lift 3.31x
    - 30d: 2120 calls (71 a day), hit rate 0.414, chance 0.124, lift 3.33x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 268, 0.419; 0.35: 213, 0.476; 0.40: 165, 0.528; 0.45: 122, 0.574; 0.50: 90, 0.627; 0.55: 67, 0.666; 0.60: 45, 0.714; 0.65: 26, 0.766; 0.70: 9, 0.814; 0.75: 1, 0.765
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 157, 0.372; 0.35: 88, 0.403; 0.40: 36, 0.437; 0.45: 9, 0.481; 0.50: 2, 0.625; 0.55: 0, 0.333
- **K=13**: model 1796342400, labels learned 177476, probability skill vs chance 0.1764, widened contest next: True
  - now: threshold 0.4777, hit rate recent 0.5282 / long run 0.5787
    - 6h: 13 calls (54 a day), hit rate 0.385, chance 0.077, naive rule 0.298, lift 5.01x
    - 24h: 43 calls (43 a day), hit rate 0.581, chance 0.076, naive rule 0.296, lift 7.60x
    - 7d: 369 calls (53 a day), hit rate 0.575, chance 0.078, naive rule 0.313, lift 7.32x
    - 30d: 1539 calls (51 a day), hit rate 0.580, chance 0.080, naive rule 0.306, lift 7.23x
  - next: threshold 0.2996, hit rate recent 0.3229 / long run 0.3289
    - 6h: 12 calls (50 a day), hit rate 0.333, chance 0.077, lift 4.34x
    - 24h: 63 calls (64 a day), hit rate 0.365, chance 0.076, lift 4.77x
    - 7d: 443 calls (63 a day), hit rate 0.327, chance 0.078, lift 4.17x
    - 30d: 1916 calls (64 a day), hit rate 0.329, chance 0.080, lift 4.11x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 151, 0.412; 0.35: 109, 0.463; 0.40: 76, 0.522; 0.45: 53, 0.576; 0.50: 37, 0.609; 0.55: 22, 0.646; 0.60: 10, 0.655; 0.65: 2, 0.529
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.336; 0.35: 17, 0.381; 0.40: 2, 0.435

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 29.357 | 2.90% | 0.917 | 0.467 | 0.245 | 0.567 | 0.190 |
| 6h | 36.714 | 1.05% | 0.864 | 0.494 | 0.250 | 0.535 | 0.382 |
| 24h | 41.851 | 4.05% | 0.897 | 0.506 | 0.250 | 0.518 | 0.606 |
| 7d | 22.405 | 4.43% | 0.899 | 0.500 | 0.250 | 0.519 | 0.701 |
| 30d | 21.880 | 4.73% | 0.900 | 0.500 | 0.250 | 0.510 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 30.233 | 29.452 | 29.250 | 29.615 | 29.881 | 29.833 | 29.372 | 29.268 | 29.300 | 29.357 |
| 6h | 37.105 | 36.777 | 36.784 | 36.809 | 37.273 | 37.186 | 36.657 | 36.644 | 36.618 | 36.714 |
| 24h | 43.619 | 42.241 | 42.170 | 41.867 | 42.660 | 42.743 | 41.829 | 41.770 | 41.748 | 41.851 |
| 7d | 23.445 | 22.697 | 22.623 | 22.448 | 22.950 | 22.816 | 22.401 | 22.375 | 22.373 | 22.405 |
| 30d | 22.965 | 22.101 | 22.044 | 21.933 | 22.368 | 22.247 | 21.863 | 21.833 | 21.844 | 21.880 |

## Next candle

- candle starting 2026-12-04 10:12 UTC, last close 1545.25
- P(up) 0.4395, return quantiles (bp): {'05': -18.277, '10': -13.12, '25': -7.164, '40': -3.348, '50': -1.459, '60': 1.005, '75': 5.771, '90': 12.917, '95': 17.765}
- changepoint probability 0.0413, regime age 46.9 min
- agent weights: empirical 0.006, ewma 0.098, garch 0.111, har 0.223, bocpd 0.024, hmm 0.026, online_qr 0.230, lgbm 0.282

## Learning log

- 2026-12-02 00:00 UTC: {"garch": {"alpha": 0.1341, "beta": 0.7747}, "hmm": {"sd_bp": [3.93, 7.52, 22.54], "stay": [0.967, 0.934, 0.726]}, "lgbm": {"challenger_loss": 0.25228, "champion_loss": 0.25223, "promoted": false}, "reversal_k3": {"challenger_loss": 0.46914, "challengers": 1, "chance_loss": 0.60385, "widened": false, "champion_loss": 0.46524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36045, "challengers": 1, "chance_loss": 0.47728, "widened": false, "champion_loss": 0.35778, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26946, "challengers": 1, "chance_loss": 0.37003, "widened": false, "champion_loss": 0.2678, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20053, "challengers": 3, "chance_loss": 0.28708, "widened": true, "champion_loss": 0.19965, "promoted": false}}
- 2026-12-02 12:00 UTC: {"garch": {"alpha": 0.136, "beta": 0.7481}, "hmm": {"sd_bp": [4.1, 7.53, 22.82], "stay": [0.962, 0.933, 0.715]}}
- 2026-12-03 00:00 UTC: {"garch": {"alpha": 0.1222, "beta": 0.7671}, "hmm": {"sd_bp": [4.4, 7.81, 23.15], "stay": [0.966, 0.932, 0.712]}, "lgbm": {"challenger_loss": 0.25044, "champion_loss": 0.25051, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47566, "challengers": 1, "chance_loss": 0.60258, "widened": false, "champion_loss": 0.47273, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36658, "challengers": 1, "chance_loss": 0.48713, "widened": false, "champion_loss": 0.36544, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26924, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.26827, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20043, "challengers": 1, "chance_loss": 0.28814, "widened": false, "champion_loss": 0.19917, "promoted": false}}
- 2026-12-03 12:00 UTC: {"garch": {"alpha": 0.1159, "beta": 0.8071}, "hmm": {"sd_bp": [5.09, 9.02, 25.37], "stay": [0.97, 0.923, 0.786]}}
- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- HMM volatility states (sd, bp per minute): [5.38, 10.42, 28.03], current probabilities: [0.336, 0.649, 0.015]
- live generator: {'versions': 60, 'latest_effective': '2026-12-04 10:20 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.491, 'l_abs': 0.776, 'l_hi': 0.801, 'l_lo': 0.73, 'b05': 0.801, 'b25': 0.788, 'b75': 0.623, 'b95': 0.745}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.2, 1.6], [1.2, 1.6], [1.3, 1.6], [1.2, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [3.173, 879.458, 1124.56, 1449.13, 2.806, 1.42, 3865.015, 42642.739, 141.924, 39.843, 48555.042, 22753.51, 20161.471, 35172.686]}
- calibration offsets (in sigma): {'05': -0.0145, '10': 0.001, '25': -0.0125, '40': -0.036, '50': -0.075, '60': -0.084, '75': -0.0675, '90': -0.021, '95': -0.0055}
