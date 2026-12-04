# ETH-USD 60s candle generator - report

- generated: 2026-12-04 19:08 UTC
- last closed candle: 2026-12-04 19:08 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.448 (96) | 0.496 (671) [0.473, 0.528] | 0.514 (2877) [0.500, 0.529] | 0.513 (8919) [0.504, 0.523] | 0.514 (5947) [0.501, 0.526] | 0.592 (76) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.519 (793) | 0.544 (5458) [0.533, 0.556] | 0.546 (23735) [0.539, 0.553] | 0.529 (73159) [0.524, 0.534] | 0.545 (48921) [0.541, 0.549] | 0.515 (598) | 0.500 | flat -0.016 (noise 0.011) |
| colour_confident | 0.516 (155) | 0.564 (1102) [0.546, 0.581] | 0.565 (4669) [0.555, 0.575] | 0.581 (9364) [0.573, 0.590] | 0.581 (9364) [0.573, 0.590] | 0.491 (57) | 0.500 | flat -0.007 (noise 0.020) |
| colour_next | 0.519 (1436) | 0.531 (10042) [0.524, 0.538] | 0.532 (42973) [0.528, 0.537] | 0.521 (132999) [0.518, 0.524] | 0.531 (88650) [0.528, 0.534] | 0.525 (1144) | 0.500 | flat -0.008 (noise 0.007) |
| colour_path | 0.503 (20104) | 0.504 (140588) [0.503, 0.505] | 0.502 (601622) [0.501, 0.503] | 0.501 (1861986) [0.501, 0.502] | 0.502 (1241100) [0.501, 0.502] | 0.511 (16016) | 0.500 | flat +0.003 (noise 0.002) |
| colour_strong | 0.615 (39) | 0.617 (295) [0.576, 0.651] | 0.593 (1271) [0.570, 0.615] | 0.613 (2515) [0.596, 0.627] | 0.613 (2515) [0.596, 0.627] | 0.600 (15) | 0.500 | flat +0.064 (noise 0.037) |
| reversal_k13_next | 0.282 (78) | 0.323 (449) [0.282, 0.363] | 0.329 (1915) [0.311, 0.347] | 0.318 (6067) [0.309, 0.327] | 0.327 (3962) [0.317, 0.339] | 0.344 (32) | 0.078 | flat -0.046 (noise 0.036) |
| reversal_k13_now | 0.411 (56) | 0.572 (374) [0.511, 0.625] | 0.581 (1546) [0.557, 0.604] | 0.576 (4801) [0.564, 0.588] | 0.574 (3329) [0.559, 0.590] | 0.526 (38) | 0.078 | flat -0.052 (noise 0.044) |
| reversal_k3_next | 0.602 (83) | 0.649 (584) [0.617, 0.678] | 0.614 (2497) [0.597, 0.630] | 0.594 (8198) [0.586, 0.602] | 0.597 (5758) [0.587, 0.607] | 0.694 (72) | 0.295 | up +0.051 (noise 0.025) |
| reversal_k3_now | 0.833 (48) | 0.938 (388) [0.907, 0.965] | 0.931 (1701) [0.922, 0.940] | 0.935 (5320) [0.930, 0.940] | 0.932 (3557) [0.925, 0.939] | 0.943 (53) | 0.294 | flat +0.006 (noise 0.019) |
| reversal_k5_next | 0.416 (77) | 0.485 (522) [0.445, 0.529] | 0.497 (1844) [0.476, 0.520] | 0.486 (6852) [0.476, 0.497] | 0.483 (4862) [0.470, 0.497] | 0.424 (66) | 0.187 | flat -0.039 (noise 0.040) |
| reversal_k5_now | 0.762 (42) | 0.825 (325) [0.794, 0.856] | 0.797 (1700) [0.779, 0.814] | 0.818 (5068) [0.808, 0.826] | 0.808 (3457) [0.797, 0.819] | 0.705 (44) | 0.188 | flat -0.000 (noise 0.028) |
| reversal_k8_next | 0.342 (76) | 0.411 (474) [0.375, 0.451] | 0.415 (2112) [0.396, 0.435] | 0.400 (7169) [0.390, 0.409] | 0.401 (5063) [0.390, 0.413] | 0.393 (56) | 0.122 | flat -0.012 (noise 0.036) |
| reversal_k8_now | 0.654 (55) | 0.709 (381) [0.654, 0.763] | 0.686 (1667) [0.666, 0.706] | 0.696 (4949) [0.684, 0.707] | 0.688 (3362) [0.673, 0.702] | 0.638 (47) | 0.122 | flat +0.014 (noise 0.038) |
| overall | 0.504 (22151) | 0.508 (154798) [0.506, 0.510] | 0.506 (662454) [0.505, 0.507] | 0.505 (2052328) [0.504, 0.505] | 0.506 (1369047) [0.505, 0.506] | 0.514 (17644) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09029, 0.1313] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5287, 'levels': [{'threshold': 0.09029, 'calls_per_day': 141.9, 'win_rate': 0.5647}, {'threshold': 0.1313, 'calls_per_day': 35.6, 'win_rate': 0.616}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42972, 'rate': 0.5331}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15263 | 0.367 | 0.534 (15110) | 0.569 (1962) | 0.746 (2506) |
| volatility: normal | 15262 | 0.382 | 0.528 (15217) | 0.556 (1656) | 0.761 (2424) |
| volatility: wild | 15263 | 0.391 | 0.535 (15226) | 0.571 (1203) | 0.749 (2075) |
| session: Asia 00-08 | 15360 | 0.378 | 0.528 (15273) | 0.552 (1744) | 0.755 (2302) |
| session: Europe 08-13 | 9600 | 0.375 | 0.533 (9536) | 0.583 (1097) | 0.774 (1512) |
| session: US 13-21 | 15248 | 0.387 | 0.536 (15187) | 0.593 (1362) | 0.739 (2317) |
| session: late 21-24 | 5580 | 0.376 | 0.530 (5557) | 0.510 (618) | 0.745 (874) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.387 | 0.384 | 0.299 | 0.299 | 0.467 | 0.255 | 0.518 | 1.469 |
| 6h | 360 | 0.397 | 0.393 | 0.304 | 0.331 | 0.554 | 0.262 | 0.531 | 1.441 |
| 24h | 1440 | 0.383 | 0.387 | 0.298 | 0.338 | 0.530 | 0.253 | 0.512 | 1.311 |
| 7d | 10080 | 0.379 | 0.376 | 0.296 | 0.330 | 0.528 | 0.262 | 0.495 | 1.173 |
| 30d | 43200 | 0.381 | 0.374 | 0.293 | 0.326 | 0.533 | 0.268 | 0.493 | 1.233 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.387 / 0.467 / 0.933; 2: 0.370 / 0.433 / 1.000; 3: 0.368 / 0.433 / 1.000; 4: 0.360 / 0.417 / 1.000; 5: 0.367 / 0.467 / 1.000; 6: 0.386 / 0.567 / 0.967; 7: 0.385 / 0.583 / 0.667; 8: 0.362 / 0.417 / 1.000; 9: 0.371 / 0.450 / 1.000; 10: 0.388 / 0.517 / 1.000; 11: 0.373 / 0.450 / 1.000; 12: 0.364 / 0.433 / 1.000; 13: 0.367 / 0.483 / 1.000; 14: 0.356 / 0.383 / 1.000; 15: 0.360 / 0.433 / 1.000
- 6h: 1: 0.397 / 0.554 / 0.903; 2: 0.384 / 0.543 / 0.997; 3: 0.386 / 0.538 / 1.000; 4: 0.391 / 0.560 / 1.000; 5: 0.384 / 0.535 / 1.000; 6: 0.362 / 0.451 / 0.931; 7: 0.371 / 0.501 / 0.686; 8: 0.384 / 0.524 / 1.000; 9: 0.380 / 0.515 / 1.000; 10: 0.383 / 0.538 / 1.000; 11: 0.381 / 0.515 / 1.000; 12: 0.378 / 0.513 / 1.000; 13: 0.383 / 0.543 / 1.000; 14: 0.373 / 0.507 / 1.000; 15: 0.378 / 0.532 / 1.000
- 24h: 1: 0.383 / 0.530 / 0.894; 2: 0.377 / 0.521 / 0.999; 3: 0.375 / 0.514 / 1.000; 4: 0.375 / 0.507 / 1.000; 5: 0.373 / 0.510 / 1.000; 6: 0.365 / 0.480 / 0.977; 7: 0.364 / 0.492 / 0.879; 8: 0.371 / 0.511 / 0.637; 9: 0.370 / 0.506 / 0.972; 10: 0.372 / 0.518 / 0.984; 11: 0.371 / 0.515 / 0.828; 12: 0.374 / 0.529 / 0.530; 13: 0.376 / 0.536 / 0.568; 14: 0.371 / 0.525 / 0.570; 15: 0.370 / 0.515 / 0.547
- 7d: 1: 0.379 / 0.528 / 0.895; 2: 0.364 / 0.494 / 0.902; 3: 0.369 / 0.514 / 0.877; 4: 0.365 / 0.503 / 0.875; 5: 0.367 / 0.506 / 0.876; 6: 0.361 / 0.493 / 0.904; 7: 0.362 / 0.503 / 0.897; 8: 0.363 / 0.507 / 0.873; 9: 0.365 / 0.511 / 0.863; 10: 0.364 / 0.509 / 0.891; 11: 0.364 / 0.510 / 0.896; 12: 0.360 / 0.503 / 0.861; 13: 0.362 / 0.508 / 0.864; 14: 0.362 / 0.512 / 0.866; 15: 0.359 / 0.494 / 0.863
- 30d: 1: 0.381 / 0.533 / 0.898; 2: 0.365 / 0.490 / 0.901; 3: 0.370 / 0.512 / 0.894; 4: 0.365 / 0.498 / 0.894; 5: 0.367 / 0.504 / 0.894; 6: 0.364 / 0.497 / 0.901; 7: 0.365 / 0.504 / 0.898; 8: 0.366 / 0.508 / 0.893; 9: 0.364 / 0.501 / 0.891; 10: 0.365 / 0.507 / 0.897; 11: 0.364 / 0.507 / 0.898; 12: 0.363 / 0.504 / 0.890; 13: 0.362 / 0.501 / 0.891; 14: 0.363 / 0.505 / 0.891; 15: 0.361 / 0.499 / 0.891

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.133 (body 0.064, range 0.203); 'price stays where it was' would score 0.179; colour right 0.450; typical miss of the close 33.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.115 (body 0.066, range 0.164); 'price stays where it was' would score 0.143; colour right 0.540; typical miss of the close 33.1 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.109 (body 0.064, range 0.154); 'price stays where it was' would score 0.133; colour right 0.522; typical miss of the close 32.0 bp; chain ended on the right side 0.604 of 96 chains; n=1440
- 7d: match 0.110 (body 0.069, range 0.151); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.508 of 671 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 12.6 bp; chain ended on the right side 0.517 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 6.6; 2: 0.203 / 7.7; 3: 0.166 / 9.6; 4: 0.134 / 10.3; 5: 0.120 / 11.1; 6: 0.118 / 12.3; 7: 0.111 / 13.0; 8: 0.101 / 13.8; 9: 0.088 / 14.6; 10: 0.086 / 15.1; 11: 0.086 / 15.8; 12: 0.081 / 16.3; 13: 0.075 / 16.9; 14: 0.068 / 17.2; 15: 0.067 / 17.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 178022, probability skill vs chance 0.2467, widened contest next: False
  - now: threshold 0.8269, hit rate recent 0.9234 / long run 0.9337
    - 6h: 16 calls (65 a day), hit rate 1.000, chance 0.327, naive rule 0.558, lift 3.06x
    - 24h: 62 calls (62 a day), hit rate 0.935, chance 0.299, naive rule 0.515, lift 3.13x
    - 7d: 395 calls (56 a day), hit rate 0.939, chance 0.296, naive rule 0.518, lift 3.17x
    - 30d: 1713 calls (57 a day), hit rate 0.932, chance 0.296, naive rule 0.511, lift 3.15x
  - next: threshold 0.5488, hit rate recent 0.678 / long run 0.633
    - 6h: 29 calls (118 a day), hit rate 0.793, chance 0.327, lift 2.43x
    - 24h: 85 calls (85 a day), hit rate 0.694, chance 0.299, lift 2.32x
    - 7d: 571 calls (82 a day), hit rate 0.651, chance 0.296, lift 2.20x
    - 30d: 2537 calls (85 a day), hit rate 0.616, chance 0.296, lift 2.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.532; 0.40: 490, 0.568; 0.45: 432, 0.625; 0.50: 379, 0.674; 0.55: 333, 0.719; 0.60: 283, 0.764; 0.65: 235, 0.797; 0.70: 184, 0.830; 0.75: 145, 0.866; 0.80: 96, 0.903; 0.85: 38, 0.947; 0.90: 2, 0.936
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 580, 0.440; 0.35: 485, 0.479; 0.40: 380, 0.522; 0.45: 289, 0.555; 0.50: 190, 0.581; 0.55: 77, 0.610; 0.60: 9, 0.664; 0.65: 0, 0.571
- **K=5**: model 1795824000, labels learned 178020, probability skill vs chance 0.2138, widened contest next: True
  - now: threshold 0.6839, hit rate recent 0.7493 / long run 0.8057
    - 6h: 11 calls (45 a day), hit rate 0.636, chance 0.200, naive rule 0.452, lift 3.19x
    - 24h: 51 calls (51 a day), hit rate 0.725, chance 0.192, naive rule 0.426, lift 3.79x
    - 7d: 328 calls (47 a day), hit rate 0.808, chance 0.190, naive rule 0.430, lift 4.25x
    - 30d: 1704 calls (57 a day), hit rate 0.793, chance 0.190, naive rule 0.421, lift 4.18x
  - next: threshold 0.4498, hit rate recent 0.4412 / long run 0.4824
    - 6h: 20 calls (82 a day), hit rate 0.500, chance 0.200, lift 2.50x
    - 24h: 81 calls (81 a day), hit rate 0.444, chance 0.192, lift 2.32x
    - 7d: 544 calls (78 a day), hit rate 0.485, chance 0.190, lift 2.55x
    - 30d: 1868 calls (62 a day), hit rate 0.494, chance 0.190, lift 2.61x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.428; 0.35: 371, 0.472; 0.40: 301, 0.539; 0.45: 242, 0.600; 0.50: 189, 0.647; 0.55: 149, 0.682; 0.60: 116, 0.728; 0.65: 86, 0.762; 0.70: 55, 0.805; 0.75: 26, 0.837; 0.80: 3, 0.863
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 247, 0.433; 0.40: 158, 0.461; 0.45: 62, 0.498; 0.50: 10, 0.578; 0.55: 1, 0.500
- **K=8**: model 1796342400, labels learned 178017, probability skill vs chance 0.2009, widened contest next: False
  - now: threshold 0.5909, hit rate recent 0.6728 / long run 0.6941
    - 6h: 13 calls (53 a day), hit rate 0.692, chance 0.139, naive rule 0.407, lift 5.00x
    - 24h: 56 calls (56 a day), hit rate 0.643, chance 0.128, naive rule 0.373, lift 5.01x
    - 7d: 382 calls (55 a day), hit rate 0.715, chance 0.125, naive rule 0.374, lift 5.70x
    - 30d: 1677 calls (56 a day), hit rate 0.684, chance 0.124, naive rule 0.358, lift 5.51x
  - next: threshold 0.3699, hit rate recent 0.391 / long run 0.4089
    - 6h: 18 calls (74 a day), hit rate 0.500, chance 0.139, lift 3.61x
    - 24h: 71 calls (71 a day), hit rate 0.394, chance 0.128, lift 3.07x
    - 7d: 476 calls (68 a day), hit rate 0.418, chance 0.125, lift 3.33x
    - 30d: 2128 calls (71 a day), hit rate 0.414, chance 0.124, lift 3.34x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 269, 0.419; 0.35: 213, 0.477; 0.40: 165, 0.528; 0.45: 122, 0.575; 0.50: 90, 0.626; 0.55: 68, 0.666; 0.60: 46, 0.712; 0.65: 26, 0.764; 0.70: 9, 0.801; 0.75: 1, 0.765
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 158, 0.372; 0.35: 89, 0.404; 0.40: 36, 0.437; 0.45: 9, 0.491; 0.50: 2, 0.646; 0.55: 0, 0.333
- **K=13**: model 1796342400, labels learned 178012, probability skill vs chance 0.1795, widened contest next: True
  - now: threshold 0.4575, hit rate recent 0.5267 / long run 0.5762
    - 6h: 12 calls (50 a day), hit rate 0.583, chance 0.093, naive rule 0.442, lift 6.29x
    - 24h: 46 calls (46 a day), hit rate 0.587, chance 0.081, naive rule 0.342, lift 7.24x
    - 7d: 368 calls (53 a day), hit rate 0.573, chance 0.079, naive rule 0.317, lift 7.22x
    - 30d: 1541 calls (51 a day), hit rate 0.579, chance 0.080, naive rule 0.308, lift 7.22x
  - next: threshold 0.2994, hit rate recent 0.3255 / long run 0.3286
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.093, lift 6.74x
    - 24h: 43 calls (43 a day), hit rate 0.372, chance 0.081, lift 4.59x
    - 7d: 437 calls (63 a day), hit rate 0.332, chance 0.079, lift 4.18x
    - 30d: 1911 calls (64 a day), hit rate 0.329, chance 0.080, lift 4.10x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 151, 0.413; 0.35: 110, 0.465; 0.40: 76, 0.521; 0.45: 53, 0.576; 0.50: 37, 0.607; 0.55: 22, 0.642; 0.60: 10, 0.655; 0.65: 2, 0.532
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.337; 0.35: 17, 0.383; 0.40: 2, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 44.264 | 1.00% | 0.917 | 0.483 | 0.254 | 0.433 | 0.150 |
| 6h | 42.684 | 2.34% | 0.908 | 0.508 | 0.248 | 0.538 | 0.439 |
| 24h | 38.352 | 2.18% | 0.897 | 0.506 | 0.249 | 0.534 | 0.542 |
| 7d | 23.103 | 3.98% | 0.900 | 0.500 | 0.250 | 0.520 | 0.695 |
| 30d | 22.073 | 4.67% | 0.900 | 0.500 | 0.250 | 0.510 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 44.710 | 44.776 | 45.630 | 44.278 | 46.688 | 44.697 | 43.911 | 44.228 | 44.084 | 44.264 |
| 6h | 43.705 | 43.346 | 43.181 | 42.568 | 43.888 | 43.049 | 42.516 | 42.658 | 42.593 | 42.684 |
| 24h | 39.208 | 38.824 | 38.681 | 38.347 | 39.285 | 38.839 | 38.338 | 38.308 | 38.292 | 38.352 |
| 7d | 24.060 | 23.406 | 23.339 | 23.140 | 23.693 | 23.521 | 23.094 | 23.069 | 23.069 | 23.103 |
| 30d | 23.153 | 22.299 | 22.243 | 22.126 | 22.571 | 22.436 | 22.052 | 22.024 | 22.036 | 22.073 |

## Next candle

- candle starting 2026-12-04 19:08 UTC, last close 1552.09
- P(up) 0.4654, return quantiles (bp): {'05': -30.523, '10': -22.287, '25': -11.367, '40': -5.48, '50': -1.649, '60': 3.185, '75': 10.125, '90': 21.878, '95': 30.984}
- changepoint probability 0.045, regime age 53.4 min
- agent weights: empirical 0.009, ewma 0.042, garch 0.057, har 0.240, bocpd 0.010, hmm 0.051, online_qr 0.318, lgbm 0.275

## Learning log

- 2026-12-02 12:00 UTC: {"garch": {"alpha": 0.136, "beta": 0.7481}, "hmm": {"sd_bp": [4.1, 7.53, 22.82], "stay": [0.962, 0.933, 0.715]}}
- 2026-12-03 00:00 UTC: {"garch": {"alpha": 0.1222, "beta": 0.7671}, "hmm": {"sd_bp": [4.4, 7.81, 23.15], "stay": [0.966, 0.932, 0.712]}, "lgbm": {"challenger_loss": 0.25044, "champion_loss": 0.25051, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47566, "challengers": 1, "chance_loss": 0.60258, "widened": false, "champion_loss": 0.47273, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36658, "challengers": 1, "chance_loss": 0.48713, "widened": false, "champion_loss": 0.36544, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26924, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.26827, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20043, "challengers": 1, "chance_loss": 0.28814, "widened": false, "champion_loss": 0.19917, "promoted": false}}
- 2026-12-03 12:00 UTC: {"garch": {"alpha": 0.1159, "beta": 0.8071}, "hmm": {"sd_bp": [5.09, 9.02, 25.37], "stay": [0.97, 0.923, 0.786]}}
- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- HMM volatility states (sd, bp per minute): [5.52, 11.23, 29.35], current probabilities: [0.0, 0.78, 0.22]
- live generator: {'versions': 60, 'latest_effective': '2026-12-04 19:20 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.541, 'l_abs': 0.778, 'l_hi': 0.832, 'l_lo': 0.754, 'b05': 0.811, 'b25': 0.772, 'b75': 0.717, 'b95': 0.746}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.2, 1.6], [1.2, 1.6], [1.2, 1.5], [1.3, 1.6], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.13, 301.059, 384.963, 496.071, 1.859, 11.461, 1681.97, 14597.598, 48.584, 17.339, 23352.36, 10943.212, 10296.184, 17962.205]}
- calibration offsets (in sigma): {'05': 0.0235, '10': 0.017, '25': 0.0475, '40': 0.018, '50': -0.005, '60': 0.012, '75': -0.0275, '90': -0.027, '95': 0.0065}
