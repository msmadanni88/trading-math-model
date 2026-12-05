# ETH-USD 60s candle generator - report

- generated: 2026-12-05 01:47 UTC
- last closed candle: 2026-12-05 01:47 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.535 in the last 7 days, -0.024 against the 7 before
- WIN RATE FALLING: colour_next 0.525 in the last 7 days, -0.015 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.604 (96) | 0.514 (671) [0.479, 0.553] | 0.518 (2877) [0.503, 0.533] | 0.514 (9015) [0.504, 0.524] | 0.515 (6043) [0.503, 0.527] | 0.571 (7) | 0.500 | flat +0.027 (noise 0.027) |
| colour_clear | 0.518 (759) | 0.535 (5447) [0.527, 0.544] | 0.547 (23711) [0.541, 0.554] | 0.529 (73918) [0.524, 0.534] | 0.544 (49680) [0.540, 0.548] | 0.447 (38) | 0.500 | down -0.024 (noise 0.009) |
| colour_confident | 0.458 (72) | 0.560 (1019) [0.534, 0.581] | 0.563 (4633) [0.553, 0.573] | 0.580 (9436) [0.572, 0.589] | 0.580 (9436) [0.572, 0.589] | 0.500 (4) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.516 (1436) | 0.525 (10043) [0.521, 0.530] | 0.533 (42974) [0.529, 0.537] | 0.521 (134435) [0.518, 0.524] | 0.531 (90086) [0.528, 0.534] | 0.533 (107) | 0.500 | down -0.015 (noise 0.007) |
| colour_path | 0.510 (20104) | 0.505 (140602) [0.503, 0.507] | 0.502 (601636) [0.501, 0.504] | 0.501 (1882090) [0.501, 0.502] | 0.502 (1261204) [0.501, 0.503] | 0.497 (1498) | 0.500 | up +0.004 (noise 0.002) |
| colour_strong | 0.450 (20) | 0.624 (271) [0.583, 0.651] | 0.592 (1264) [0.567, 0.614] | 0.611 (2535) [0.595, 0.626] | 0.611 (2535) [0.595, 0.626] | - | 0.500 | up +0.079 (noise 0.038) |
| reversal_k13_next | 0.302 (43) | 0.330 (439) [0.291, 0.369] | 0.329 (1914) [0.311, 0.347] | 0.318 (6110) [0.308, 0.327] | 0.327 (4005) [0.317, 0.338] | 0.000 (1) | 0.078 | flat -0.022 (noise 0.039) |
| reversal_k13_now | 0.518 (54) | 0.577 (369) [0.520, 0.627] | 0.580 (1547) [0.555, 0.604] | 0.575 (4855) [0.563, 0.587] | 0.573 (3383) [0.558, 0.588] | 1.000 (1) | 0.078 | flat -0.022 (noise 0.048) |
| reversal_k3_next | 0.705 (95) | 0.657 (581) [0.621, 0.690] | 0.617 (2553) [0.600, 0.634] | 0.595 (8293) [0.587, 0.604] | 0.599 (5853) [0.589, 0.609] | 0.500 (6) | 0.295 | flat +0.049 (noise 0.025) |
| reversal_k3_now | 0.944 (71) | 0.940 (399) [0.909, 0.966] | 0.932 (1721) [0.923, 0.941] | 0.935 (5391) [0.930, 0.940] | 0.932 (3628) [0.926, 0.939] | 1.000 (5) | 0.294 | flat +0.006 (noise 0.018) |
| reversal_k5_next | 0.447 (76) | 0.488 (543) [0.453, 0.532] | 0.495 (1869) [0.473, 0.516] | 0.486 (6928) [0.476, 0.497] | 0.483 (4938) [0.469, 0.495] | 0.500 (2) | 0.187 | flat -0.015 (noise 0.040) |
| reversal_k5_now | 0.768 (56) | 0.824 (329) [0.793, 0.856] | 0.796 (1708) [0.777, 0.814] | 0.817 (5124) [0.808, 0.826] | 0.808 (3513) [0.797, 0.818] | 1.000 (4) | 0.188 | flat +0.006 (noise 0.028) |
| reversal_k8_next | 0.377 (69) | 0.415 (477) [0.381, 0.455] | 0.413 (2132) [0.394, 0.432] | 0.399 (7238) [0.390, 0.409] | 0.401 (5132) [0.390, 0.412] | 1.000 (2) | 0.122 | flat -0.004 (noise 0.038) |
| reversal_k8_now | 0.717 (60) | 0.730 (382) [0.690, 0.771] | 0.688 (1681) [0.668, 0.707] | 0.696 (5009) [0.685, 0.708] | 0.688 (3422) [0.675, 0.702] | 0.333 (3) | 0.122 | flat +0.056 (noise 0.035) |
| overall | 0.513 (22160) | 0.508 (154835) [0.506, 0.511] | 0.507 (662612) [0.506, 0.508] | 0.505 (2074488) [0.504, 0.505] | 0.506 (1391207) [0.505, 0.507] | 0.503 (1636) | - | flat +0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08996, 0.1311] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5258, 'levels': [{'threshold': 0.08996, 'calls_per_day': 142.5, 'win_rate': 0.5634}, {'threshold': 0.1311, 'calls_per_day': 35.9, 'win_rate': 0.6071}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42973, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14916 | 0.367 | 0.533 (14765) | 0.569 (1989) | 0.746 (2481) |
| volatility: normal | 14915 | 0.383 | 0.531 (14870) | 0.553 (1597) | 0.761 (2320) |
| volatility: wild | 14916 | 0.390 | 0.531 (14881) | 0.567 (1159) | 0.753 (2067) |
| session: Asia 00-08 | 14987 | 0.377 | 0.528 (14900) | 0.548 (1713) | 0.755 (2249) |
| session: Europe 08-13 | 9300 | 0.375 | 0.533 (9238) | 0.582 (1074) | 0.780 (1452) |
| session: US 13-21 | 14880 | 0.388 | 0.536 (14821) | 0.592 (1344) | 0.736 (2286) |
| session: late 21-24 | 5580 | 0.377 | 0.530 (5557) | 0.508 (614) | 0.747 (881) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.379 | 0.401 | 0.306 | 0.306 | 0.533 | 0.237 | 0.520 | 1.419 |
| 6h | 360 | 0.380 | 0.399 | 0.314 | 0.334 | 0.497 | 0.245 | 0.515 | 1.287 |
| 24h | 1440 | 0.385 | 0.389 | 0.301 | 0.334 | 0.525 | 0.254 | 0.516 | 1.226 |
| 7d | 10080 | 0.378 | 0.378 | 0.298 | 0.331 | 0.525 | 0.260 | 0.496 | 1.171 |
| 30d | 43200 | 0.381 | 0.374 | 0.293 | 0.326 | 0.533 | 0.268 | 0.493 | 1.231 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.379 / 0.533 / 0.950; 2: 0.416 / 0.567 / 0.967; 3: 0.372 / 0.450 / 1.000; 4: 0.387 / 0.500 / 1.000; 5: 0.368 / 0.483 / 1.000; 6: 0.361 / 0.400 / 0.933; 7: 0.369 / 0.500 / 1.000; 8: 0.348 / 0.433 / 1.000; 9: 0.370 / 0.517 / 1.000; 10: 0.349 / 0.433 / 1.000; 11: 0.399 / 0.567 / 1.000; 12: 0.358 / 0.517 / 1.000; 13: 0.363 / 0.517 / 1.000; 14: 0.386 / 0.533 / 1.000; 15: 0.388 / 0.533 / 1.000
- 6h: 1: 0.380 / 0.497 / 0.903; 2: 0.378 / 0.481 / 0.861; 3: 0.382 / 0.533 / 1.000; 4: 0.385 / 0.531 / 1.000; 5: 0.376 / 0.511 / 1.000; 6: 0.358 / 0.483 / 0.833; 7: 0.369 / 0.483 / 0.989; 8: 0.367 / 0.500 / 1.000; 9: 0.371 / 0.519 / 1.000; 10: 0.362 / 0.478 / 1.000; 11: 0.369 / 0.528 / 0.986; 12: 0.370 / 0.536 / 1.000; 13: 0.368 / 0.533 / 1.000; 14: 0.365 / 0.497 / 1.000; 15: 0.358 / 0.489 / 1.000
- 24h: 1: 0.385 / 0.525 / 0.897; 2: 0.378 / 0.515 / 0.963; 3: 0.379 / 0.520 / 1.000; 4: 0.380 / 0.522 / 1.000; 5: 0.373 / 0.504 / 1.000; 6: 0.365 / 0.481 / 0.935; 7: 0.367 / 0.492 / 0.876; 8: 0.372 / 0.510 / 0.775; 9: 0.371 / 0.501 / 1.000; 10: 0.370 / 0.504 / 1.000; 11: 0.374 / 0.524 / 0.891; 12: 0.375 / 0.532 / 0.711; 13: 0.374 / 0.532 / 0.737; 14: 0.369 / 0.510 / 0.734; 15: 0.367 / 0.505 / 0.715
- 7d: 1: 0.378 / 0.525 / 0.895; 2: 0.364 / 0.492 / 0.899; 3: 0.370 / 0.514 / 0.879; 4: 0.366 / 0.504 / 0.877; 5: 0.367 / 0.505 / 0.878; 6: 0.361 / 0.492 / 0.900; 7: 0.362 / 0.501 / 0.898; 8: 0.363 / 0.508 / 0.875; 9: 0.365 / 0.511 / 0.865; 10: 0.364 / 0.509 / 0.893; 11: 0.364 / 0.512 / 0.897; 12: 0.361 / 0.506 / 0.863; 13: 0.362 / 0.509 / 0.866; 14: 0.362 / 0.513 / 0.869; 15: 0.359 / 0.494 / 0.865
- 30d: 1: 0.381 / 0.533 / 0.898; 2: 0.365 / 0.490 / 0.900; 3: 0.370 / 0.512 / 0.895; 4: 0.366 / 0.498 / 0.895; 5: 0.367 / 0.504 / 0.895; 6: 0.364 / 0.497 / 0.900; 7: 0.365 / 0.504 / 0.899; 8: 0.366 / 0.508 / 0.894; 9: 0.364 / 0.501 / 0.891; 10: 0.365 / 0.507 / 0.898; 11: 0.365 / 0.507 / 0.899; 12: 0.363 / 0.504 / 0.891; 13: 0.362 / 0.501 / 0.892; 14: 0.363 / 0.505 / 0.892; 15: 0.361 / 0.499 / 0.891

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.141 (body 0.102, range 0.180); 'price stays where it was' would score 0.233; colour right 0.550; typical miss of the close 43.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.134 (body 0.085, range 0.182); 'price stays where it was' would score 0.123; colour right 0.486; typical miss of the close 44.4 bp; chain ended on the right side 0.667 of 24 chains; n=360
- 24h: match 0.117 (body 0.072, range 0.163); 'price stays where it was' would score 0.134; colour right 0.505; typical miss of the close 32.7 bp; chain ended on the right side 0.583 of 96 chains; n=1440
- 7d: match 0.111 (body 0.070, range 0.152); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 15.1 bp; chain ended on the right side 0.514 of 671 chains; n=10080
- 30d: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 12.7 bp; chain ended on the right side 0.518 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 6.7; 2: 0.203 / 7.7; 3: 0.167 / 9.6; 4: 0.134 / 10.4; 5: 0.119 / 11.2; 6: 0.118 / 12.4; 7: 0.112 / 13.1; 8: 0.102 / 13.9; 9: 0.089 / 14.8; 10: 0.086 / 15.2; 11: 0.086 / 15.9; 12: 0.081 / 16.5; 13: 0.075 / 17.0; 14: 0.068 / 17.3; 15: 0.066 / 17.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 178421, probability skill vs chance 0.2493, widened contest next: False
  - now: threshold 0.821, hit rate recent 0.9334 / long run 0.9346
    - 6h: 21 calls (85 a day), hit rate 0.952, chance 0.259, naive rule 0.493, lift 3.67x
    - 24h: 74 calls (74 a day), hit rate 0.946, chance 0.301, naive rule 0.529, lift 3.14x
    - 7d: 401 calls (57 a day), hit rate 0.940, chance 0.294, naive rule 0.516, lift 3.20x
    - 30d: 1722 calls (57 a day), hit rate 0.932, chance 0.296, naive rule 0.512, lift 3.14x
  - next: threshold 0.5493, hit rate recent 0.6821 / long run 0.6357
    - 6h: 27 calls (110 a day), hit rate 0.704, chance 0.259, lift 2.72x
    - 24h: 97 calls (97 a day), hit rate 0.691, chance 0.301, lift 2.29x
    - 7d: 582 calls (83 a day), hit rate 0.655, chance 0.294, lift 2.23x
    - 30d: 2555 calls (85 a day), hit rate 0.616, chance 0.296, lift 2.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.532; 0.40: 490, 0.568; 0.45: 432, 0.625; 0.50: 379, 0.674; 0.55: 333, 0.719; 0.60: 283, 0.763; 0.65: 235, 0.796; 0.70: 184, 0.829; 0.75: 145, 0.865; 0.80: 96, 0.902; 0.85: 38, 0.947; 0.90: 2, 0.935
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 581, 0.440; 0.35: 486, 0.479; 0.40: 380, 0.521; 0.45: 290, 0.555; 0.50: 190, 0.581; 0.55: 78, 0.611; 0.60: 9, 0.665; 0.65: 0, 0.600
- **K=5**: model 1795824000, labels learned 178419, probability skill vs chance 0.2155, widened contest next: False
  - now: threshold 0.6836, hit rate recent 0.8084 / long run 0.8108
    - 6h: 16 calls (65 a day), hit rate 1.000, chance 0.178, naive rule 0.385, lift 5.60x
    - 24h: 58 calls (58 a day), hit rate 0.776, chance 0.189, naive rule 0.416, lift 4.10x
    - 7d: 328 calls (47 a day), hit rate 0.826, chance 0.189, naive rule 0.425, lift 4.37x
    - 30d: 1708 calls (57 a day), hit rate 0.796, chance 0.190, naive rule 0.422, lift 4.19x
  - next: threshold 0.4524, hit rate recent 0.4665 / long run 0.4844
    - 6h: 11 calls (45 a day), hit rate 0.545, chance 0.178, lift 3.06x
    - 24h: 68 calls (68 a day), hit rate 0.456, chance 0.189, lift 2.41x
    - 7d: 538 calls (77 a day), hit rate 0.487, chance 0.189, lift 2.58x
    - 30d: 1867 calls (62 a day), hit rate 0.495, chance 0.190, lift 2.61x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 371, 0.472; 0.40: 301, 0.540; 0.45: 241, 0.601; 0.50: 188, 0.647; 0.55: 148, 0.683; 0.60: 116, 0.728; 0.65: 86, 0.764; 0.70: 55, 0.807; 0.75: 26, 0.839; 0.80: 3, 0.862
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.399; 0.35: 247, 0.433; 0.40: 158, 0.461; 0.45: 62, 0.500; 0.50: 10, 0.581; 0.55: 1, 0.522
- **K=8**: model 1796342400, labels learned 178416, probability skill vs chance 0.2013, widened contest next: False
  - now: threshold 0.5922, hit rate recent 0.7171 / long run 0.6988
    - 6h: 14 calls (58 a day), hit rate 0.857, chance 0.111, naive rule 0.294, lift 7.69x
    - 24h: 61 calls (61 a day), hit rate 0.689, chance 0.123, naive rule 0.350, lift 5.61x
    - 7d: 381 calls (54 a day), hit rate 0.727, chance 0.125, naive rule 0.369, lift 5.84x
    - 30d: 1680 calls (56 a day), hit rate 0.686, chance 0.124, naive rule 0.358, lift 5.52x
  - next: threshold 0.3718, hit rate recent 0.3946 / long run 0.4087
    - 6h: 13 calls (53 a day), hit rate 0.385, chance 0.111, lift 3.45x
    - 24h: 65 calls (65 a day), hit rate 0.369, chance 0.123, lift 3.01x
    - 7d: 476 calls (68 a day), hit rate 0.418, chance 0.125, lift 3.36x
    - 30d: 2130 calls (71 a day), hit rate 0.414, chance 0.124, lift 3.33x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 269, 0.419; 0.35: 213, 0.477; 0.40: 165, 0.528; 0.45: 121, 0.575; 0.50: 90, 0.626; 0.55: 68, 0.666; 0.60: 46, 0.714; 0.65: 26, 0.766; 0.70: 9, 0.804; 0.75: 1, 0.765
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 158, 0.372; 0.35: 89, 0.403; 0.40: 36, 0.436; 0.45: 9, 0.493; 0.50: 2, 0.646; 0.55: 0, 0.333
- **K=13**: model 1796342400, labels learned 178411, probability skill vs chance 0.1774, widened contest next: True
  - now: threshold 0.4559, hit rate recent 0.531 / long run 0.575
    - 6h: 15 calls (63 a day), hit rate 0.467, chance 0.074, naive rule 0.220, lift 6.31x
    - 24h: 53 calls (54 a day), hit rate 0.509, chance 0.078, naive rule 0.304, lift 6.57x
    - 7d: 366 calls (52 a day), hit rate 0.577, chance 0.079, naive rule 0.314, lift 7.30x
    - 30d: 1542 calls (51 a day), hit rate 0.580, chance 0.080, naive rule 0.308, lift 7.22x
  - next: threshold 0.2994, hit rate recent 0.296 / long run 0.3253
    - 6h: 10 calls (42 a day), hit rate 0.100, chance 0.074, lift 1.35x
    - 24h: 40 calls (40 a day), hit rate 0.275, chance 0.078, lift 3.55x
    - 7d: 435 calls (62 a day), hit rate 0.331, chance 0.079, lift 4.19x
    - 30d: 1908 calls (64 a day), hit rate 0.329, chance 0.080, lift 4.10x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 151, 0.413; 0.35: 110, 0.465; 0.40: 76, 0.521; 0.45: 53, 0.576; 0.50: 37, 0.606; 0.55: 23, 0.642; 0.60: 10, 0.654; 0.65: 2, 0.532
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.337; 0.35: 17, 0.383; 0.40: 2, 0.437

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 67.168 | 4.67% | 0.967 | 0.500 | 0.248 | 0.533 | 0.205 |
| 6h | 94.815 | 11.43% | 0.911 | 0.506 | 0.249 | 0.536 | 0.650 |
| 24h | 51.454 | 6.60% | 0.903 | 0.503 | 0.249 | 0.533 | 0.709 |
| 7d | 26.144 | 4.96% | 0.900 | 0.501 | 0.250 | 0.523 | 0.742 |
| 30d | 22.753 | 4.93% | 0.900 | 0.500 | 0.250 | 0.511 | 0.714 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 70.458 | 67.662 | 67.722 | 67.709 | 67.780 | 71.733 | 69.163 | 68.131 | 67.833 | 67.168 |
| 6h | 107.055 | 97.251 | 95.274 | 94.698 | 96.701 | 102.075 | 95.033 | 94.424 | 94.547 | 94.815 |
| 24h | 55.088 | 52.335 | 51.806 | 51.421 | 52.551 | 53.568 | 51.456 | 51.327 | 51.338 | 51.454 |
| 7d | 27.507 | 26.534 | 26.395 | 26.175 | 26.795 | 26.810 | 26.144 | 26.098 | 26.101 | 26.144 |
| 30d | 23.934 | 23.001 | 22.927 | 22.805 | 23.267 | 23.177 | 22.734 | 22.702 | 22.715 | 22.753 |

## Next candle

- candle starting 2026-12-05 01:47 UTC, last close 1369.63
- P(up) 0.4866, return quantiles (bp): {'05': -48.314, '10': -36.514, '25': -18.383, '40': -7.081, '50': -0.774, '60': 5.142, '75': 15.543, '90': 34.031, '95': 48.704}
- changepoint probability 0.0431, regime age 74.2 min
- agent weights: empirical 0.003, ewma 0.006, garch 0.071, har 0.297, bocpd 0.007, hmm 0.003, online_qr 0.195, lgbm 0.419

## Learning log

- 2026-12-03 00:00 UTC: {"garch": {"alpha": 0.1222, "beta": 0.7671}, "hmm": {"sd_bp": [4.4, 7.81, 23.15], "stay": [0.966, 0.932, 0.712]}, "lgbm": {"challenger_loss": 0.25044, "champion_loss": 0.25051, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47566, "challengers": 1, "chance_loss": 0.60258, "widened": false, "champion_loss": 0.47273, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36658, "challengers": 1, "chance_loss": 0.48713, "widened": false, "champion_loss": 0.36544, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26924, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.26827, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20043, "challengers": 1, "chance_loss": 0.28814, "widened": false, "champion_loss": 0.19917, "promoted": false}}
- 2026-12-03 12:00 UTC: {"garch": {"alpha": 0.1159, "beta": 0.8071}, "hmm": {"sd_bp": [5.09, 9.02, 25.37], "stay": [0.97, 0.923, 0.786]}}
- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.6, 12.95, 54.4], current probabilities: [0.074, 0.857, 0.069]
- live generator: {'versions': 60, 'latest_effective': '2026-12-05 01:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.539, 'l_abs': 0.782, 'l_hi': 0.811, 'l_lo': 0.768, 'b05': 0.82, 'b25': 0.777, 'b75': 0.687, 'b95': 0.762}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.6], [1.2, 1.5], [1.3, 1.6], [1.2, 1.6], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.44, 135.545, 173.321, 223.345, 2.835, 6.56, 757.271, 6572.255, 21.874, 8.627, 10513.898, 4926.946, 4635.636, 8087.097]}
- calibration offsets (in sigma): {'05': 0.033, '10': -0.034, '25': -0.005, '40': -0.016, '50': -0.03, '60': -0.074, '75': -0.125, '90': -0.106, '95': -0.053}
