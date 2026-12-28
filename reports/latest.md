# ETH-USD 60s candle generator - report

- generated: 2026-12-28 22:19 UTC
- last closed candle: 2026-12-28 22:19 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: reversal_k13_now 0.548 in the last 7 days, -0.079 against the 7 before
- WIN RATE FALLING: reversal_k8_now 0.698 in the last 7 days, -0.092 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.485 (670) [0.458, 0.509] | 0.495 (2868) [0.483, 0.508] | 0.509 (11212) [0.501, 0.518] | 0.508 (8240) [0.499, 0.518] | 0.517 (89) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.565 (749) | 0.538 (5325) [0.527, 0.549] | 0.541 (22951) [0.537, 0.545] | 0.531 (91422) [0.527, 0.535] | 0.544 (67184) [0.541, 0.547] | 0.552 (732) | 0.500 | flat -0.006 (noise 0.010) |
| colour_confident | 0.620 (292) | 0.605 (1249) [0.586, 0.621] | 0.589 (4289) [0.577, 0.601] | 0.585 (12706) [0.578, 0.592] | 0.585 (12706) [0.578, 0.592] | 0.577 (260) | 0.500 | flat +0.009 (noise 0.021) |
| colour_next | 0.539 (1434) | 0.531 (10035) [0.527, 0.534] | 0.530 (42901) [0.527, 0.533] | 0.523 (167293) [0.520, 0.526] | 0.531 (122944) [0.529, 0.533] | 0.553 (1331) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.511 (20076) | 0.501 (140490) [0.498, 0.504] | 0.502 (600537) [0.501, 0.503] | 0.501 (2342025) [0.501, 0.502] | 0.502 (1721139) [0.501, 0.502] | 0.504 (18634) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.671 (140) | 0.649 (353) [0.609, 0.678] | 0.627 (1154) [0.607, 0.646] | 0.616 (3418) [0.602, 0.629] | 0.616 (3418) [0.602, 0.629] | 0.619 (84) | 0.500 | flat +0.050 (noise 0.040) |
| reversal_k13_next | 0.364 (66) | 0.331 (363) [0.290, 0.373] | 0.323 (1667) [0.303, 0.344] | 0.318 (7338) [0.310, 0.327] | 0.326 (5233) [0.316, 0.336] | 0.390 (59) | 0.079 | flat -0.026 (noise 0.036) |
| reversal_k13_now | 0.549 (51) | 0.548 (398) [0.517, 0.584] | 0.579 (1551) [0.557, 0.601] | 0.576 (6037) [0.566, 0.587] | 0.575 (4565) [0.563, 0.588] | 0.614 (44) | 0.079 | down -0.079 (noise 0.037) |
| reversal_k3_next | 0.625 (56) | 0.639 (602) [0.617, 0.667] | 0.627 (2924) [0.614, 0.641] | 0.601 (10636) [0.593, 0.608] | 0.605 (8196) [0.596, 0.613] | 0.629 (70) | 0.297 | flat +0.013 (noise 0.026) |
| reversal_k3_now | 0.947 (75) | 0.939 (492) [0.925, 0.950] | 0.937 (1995) [0.928, 0.946] | 0.936 (6987) [0.931, 0.940] | 0.934 (5224) [0.928, 0.939] | 0.960 (50) | 0.297 | flat -0.002 (noise 0.016) |
| reversal_k5_next | 0.448 (58) | 0.468 (671) [0.442, 0.516] | 0.485 (2649) [0.468, 0.502] | 0.485 (9034) [0.476, 0.494] | 0.483 (7044) [0.472, 0.494] | 0.566 (76) | 0.190 | flat -0.037 (noise 0.026) |
| reversal_k5_now | 0.823 (62) | 0.828 (412) [0.807, 0.849] | 0.832 (1681) [0.815, 0.849] | 0.821 (6476) [0.812, 0.829] | 0.815 (4865) [0.806, 0.824] | 0.818 (44) | 0.190 | flat -0.032 (noise 0.026) |
| reversal_k8_next | 0.375 (64) | 0.406 (387) [0.386, 0.431] | 0.407 (1980) [0.390, 0.423] | 0.400 (8741) [0.392, 0.409] | 0.402 (6635) [0.393, 0.411] | 0.485 (66) | 0.122 | flat -0.036 (noise 0.034) |
| reversal_k8_now | 0.710 (69) | 0.698 (397) [0.667, 0.728] | 0.722 (1584) [0.704, 0.741] | 0.701 (6211) [0.691, 0.711] | 0.696 (4624) [0.686, 0.708] | 0.717 (46) | 0.123 | down -0.092 (noise 0.033) |
| overall | 0.515 (22107) | 0.505 (154917) [0.502, 0.508] | 0.506 (662337) [0.505, 0.508] | 0.505 (2581990) [0.504, 0.506] | 0.506 (1898709) [0.505, 0.506] | 0.510 (20509) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0828, 0.1223] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5324, 'levels': [{'threshold': 0.0828, 'calls_per_day': 150.9, 'win_rate': 0.606}, {'threshold': 0.1223, 'calls_per_day': 39.0, 'win_rate': 0.6387}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42897, 'rate': 0.5309}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15324 | 0.372 | 0.530 (15127) | 0.582 (2070) | 0.773 (2607) |
| volatility: normal | 15323 | 0.382 | 0.531 (15259) | 0.604 (1497) | 0.787 (2438) |
| volatility: wild | 15323 | 0.388 | 0.533 (15281) | 0.573 (1137) | 0.770 (2179) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15300) | 0.589 (1658) | 0.781 (2438) |
| session: Europe 08-13 | 9600 | 0.382 | 0.538 (9556) | 0.599 (988) | 0.772 (1533) |
| session: US 13-21 | 15351 | 0.383 | 0.536 (15165) | 0.593 (1470) | 0.780 (2436) |
| session: late 21-24 | 5659 | 0.374 | 0.518 (5646) | 0.542 (588) | 0.766 (817) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.370 | 0.365 | 0.288 | 0.288 | 0.583 | 0.246 | 0.494 | 1.141 |
| 6h | 360 | 0.380 | 0.367 | 0.296 | 0.334 | 0.555 | 0.265 | 0.494 | 1.026 |
| 24h | 1440 | 0.382 | 0.369 | 0.285 | 0.320 | 0.550 | 0.275 | 0.489 | 1.135 |
| 7d | 10080 | 0.377 | 0.371 | 0.284 | 0.316 | 0.534 | 0.264 | 0.490 | 1.252 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.497 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.370 / 0.583 / 0.850; 2: 0.339 / 0.417 / 0.733; 3: 0.366 / 0.567 / 0.850; 4: 0.348 / 0.450 / 0.833; 5: 0.386 / 0.583 / 0.817; 6: 0.353 / 0.467 / 0.867; 7: 0.383 / 0.583 / 0.817; 8: 0.372 / 0.600 / 0.850; 9: 0.332 / 0.400 / 0.817; 10: 0.367 / 0.517 / 0.883; 11: 0.361 / 0.517 / 0.867; 12: 0.372 / 0.533 / 0.833; 13: 0.385 / 0.617 / 0.833; 14: 0.347 / 0.483 / 0.850; 15: 0.328 / 0.383 / 0.767
- 6h: 1: 0.380 / 0.555 / 0.869; 2: 0.353 / 0.431 / 0.753; 3: 0.363 / 0.513 / 0.811; 4: 0.357 / 0.462 / 0.808; 5: 0.369 / 0.521 / 0.811; 6: 0.356 / 0.451 / 0.808; 7: 0.377 / 0.546 / 0.803; 8: 0.371 / 0.535 / 0.861; 9: 0.364 / 0.496 / 0.844; 10: 0.372 / 0.535 / 0.889; 11: 0.367 / 0.487 / 0.906; 12: 0.367 / 0.507 / 0.894; 13: 0.369 / 0.521 / 0.914; 14: 0.367 / 0.507 / 0.908; 15: 0.355 / 0.473 / 0.886
- 24h: 1: 0.382 / 0.550 / 0.881; 2: 0.361 / 0.492 / 0.858; 3: 0.363 / 0.503 / 0.883; 4: 0.358 / 0.483 / 0.879; 5: 0.363 / 0.506 / 0.879; 6: 0.366 / 0.510 / 0.885; 7: 0.366 / 0.519 / 0.881; 8: 0.362 / 0.512 / 0.901; 9: 0.362 / 0.510 / 0.893; 10: 0.358 / 0.494 / 0.905; 11: 0.366 / 0.523 / 0.910; 12: 0.362 / 0.520 / 0.908; 13: 0.362 / 0.518 / 0.915; 14: 0.362 / 0.513 / 0.910; 15: 0.355 / 0.489 / 0.908
- 7d: 1: 0.377 / 0.534 / 0.894; 2: 0.360 / 0.487 / 0.893; 3: 0.365 / 0.510 / 0.896; 4: 0.359 / 0.489 / 0.896; 5: 0.362 / 0.504 / 0.896; 6: 0.364 / 0.512 / 0.896; 7: 0.361 / 0.501 / 0.896; 8: 0.360 / 0.504 / 0.898; 9: 0.359 / 0.498 / 0.898; 10: 0.357 / 0.493 / 0.899; 11: 0.359 / 0.501 / 0.901; 12: 0.359 / 0.504 / 0.901; 13: 0.358 / 0.502 / 0.901; 14: 0.360 / 0.505 / 0.901; 15: 0.357 / 0.499 / 0.900
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.496 / 0.898; 3: 0.369 / 0.505 / 0.899; 4: 0.365 / 0.497 / 0.899; 5: 0.367 / 0.502 / 0.899; 6: 0.366 / 0.501 / 0.899; 7: 0.365 / 0.502 / 0.899; 8: 0.365 / 0.504 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.502 / 0.900; 11: 0.364 / 0.505 / 0.900; 12: 0.364 / 0.504 / 0.900; 13: 0.364 / 0.505 / 0.901; 14: 0.363 / 0.503 / 0.900; 15: 0.363 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.069 (body 0.043, range 0.095); 'price stays where it was' would score 0.076; colour right 0.533; typical miss of the close 17.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.108 (body 0.067, range 0.150); 'price stays where it was' would score 0.097; colour right 0.549; typical miss of the close 13.1 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.118 (body 0.078, range 0.157); 'price stays where it was' would score 0.112; colour right 0.517; typical miss of the close 12.1 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.127; colour right 0.504; typical miss of the close 11.3 bp; chain ended on the right side 0.491 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 14.2 bp; chain ended on the right side 0.493 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.192 / 8.4; 3: 0.160 / 10.5; 4: 0.131 / 11.3; 5: 0.120 / 12.0; 6: 0.122 / 13.7; 7: 0.101 / 14.4; 8: 0.096 / 16.1; 9: 0.089 / 16.4; 10: 0.077 / 17.6; 11: 0.077 / 17.9; 12: 0.074 / 18.5; 13: 0.068 / 19.1; 14: 0.063 / 19.6; 15: 0.060 / 20.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 212773, probability skill vs chance 0.2348, widened contest next: False
  - now: threshold 0.844, hit rate recent 0.9455 / long run 0.9401
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.303, naive rule 0.523, lift 3.07x
    - 24h: 56 calls (56 a day), hit rate 0.946, chance 0.281, naive rule 0.496, lift 3.37x
    - 7d: 484 calls (69 a day), hit rate 0.938, chance 0.300, naive rule 0.527, lift 3.13x
    - 30d: 1985 calls (66 a day), hit rate 0.939, chance 0.303, naive rule 0.526, lift 3.10x
  - next: threshold 0.5893, hit rate recent 0.6475 / long run 0.6377
    - 6h: 21 calls (85 a day), hit rate 0.810, chance 0.303, lift 2.67x
    - 24h: 70 calls (70 a day), hit rate 0.629, chance 0.281, lift 2.24x
    - 7d: 543 calls (78 a day), hit rate 0.645, chance 0.300, lift 2.15x
    - 30d: 2904 calls (97 a day), hit rate 0.625, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.516; 0.35: 535, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.607; 0.50: 397, 0.663; 0.55: 344, 0.717; 0.60: 295, 0.763; 0.65: 245, 0.802; 0.70: 191, 0.842; 0.75: 142, 0.879; 0.80: 98, 0.916; 0.85: 50, 0.948; 0.90: 2, 0.943
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 610, 0.438; 0.35: 517, 0.479; 0.40: 426, 0.516; 0.45: 342, 0.549; 0.50: 254, 0.571; 0.55: 132, 0.606; 0.60: 33, 0.633; 0.65: 4, 0.723
- **K=5**: model 1798416000, labels learned 212771, probability skill vs chance 0.2297, widened contest next: False
  - now: threshold 0.7004, hit rate recent 0.8313 / long run 0.8324
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.197, naive rule 0.479, lift 4.23x
    - 24h: 49 calls (49 a day), hit rate 0.796, chance 0.183, naive rule 0.416, lift 4.34x
    - 7d: 395 calls (56 a day), hit rate 0.830, chance 0.193, naive rule 0.448, lift 4.30x
    - 30d: 1680 calls (56 a day), hit rate 0.830, chance 0.194, naive rule 0.441, lift 4.29x
  - next: threshold 0.461, hit rate recent 0.5501 / long run 0.4931
    - 6h: 26 calls (106 a day), hit rate 0.615, chance 0.197, lift 3.13x
    - 24h: 79 calls (79 a day), hit rate 0.557, chance 0.183, lift 3.04x
    - 7d: 564 calls (81 a day), hit rate 0.489, chance 0.193, lift 2.53x
    - 30d: 2667 calls (89 a day), hit rate 0.485, chance 0.194, lift 2.50x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.439; 0.35: 377, 0.476; 0.40: 312, 0.535; 0.45: 251, 0.596; 0.50: 194, 0.650; 0.55: 146, 0.703; 0.60: 112, 0.745; 0.65: 83, 0.783; 0.70: 54, 0.834; 0.75: 24, 0.864; 0.80: 1, 0.972
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.397; 0.35: 270, 0.434; 0.40: 177, 0.468; 0.45: 82, 0.497; 0.50: 22, 0.554; 0.55: 4, 0.483; 0.60: 0, 0.500
- **K=8**: model 1798416000, labels learned 212768, probability skill vs chance 0.2049, widened contest next: False
  - now: threshold 0.5822, hit rate recent 0.6904 / long run 0.7173
    - 6h: 13 calls (53 a day), hit rate 0.615, chance 0.113, naive rule 0.353, lift 5.45x
    - 24h: 52 calls (52 a day), hit rate 0.654, chance 0.120, naive rule 0.347, lift 5.45x
    - 7d: 397 calls (57 a day), hit rate 0.690, chance 0.123, naive rule 0.372, lift 5.63x
    - 30d: 1571 calls (52 a day), hit rate 0.721, chance 0.126, naive rule 0.377, lift 5.71x
  - next: threshold 0.3837, hit rate recent 0.4687 / long run 0.42
    - 6h: 18 calls (74 a day), hit rate 0.611, chance 0.113, lift 5.41x
    - 24h: 69 calls (69 a day), hit rate 0.464, chance 0.120, lift 3.87x
    - 7d: 414 calls (59 a day), hit rate 0.420, chance 0.123, lift 3.43x
    - 30d: 1991 calls (66 a day), hit rate 0.407, chance 0.126, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.416; 0.35: 224, 0.470; 0.40: 166, 0.535; 0.45: 121, 0.591; 0.50: 90, 0.634; 0.55: 68, 0.682; 0.60: 47, 0.731; 0.65: 28, 0.764; 0.70: 11, 0.779; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 180, 0.358; 0.35: 99, 0.391; 0.40: 34, 0.418; 0.45: 8, 0.481; 0.50: 1, 0.484
- **K=13**: model 1798416000, labels learned 212763, probability skill vs chance 0.1877, widened contest next: False
  - now: threshold 0.4721, hit rate recent 0.5702 / long run 0.5761
    - 6h: 13 calls (54 a day), hit rate 0.615, chance 0.078, naive rule 0.318, lift 7.86x
    - 24h: 50 calls (51 a day), hit rate 0.560, chance 0.084, naive rule 0.321, lift 6.65x
    - 7d: 395 calls (57 a day), hit rate 0.544, chance 0.078, naive rule 0.321, lift 7.01x
    - 30d: 1537 calls (51 a day), hit rate 0.578, chance 0.082, naive rule 0.327, lift 7.09x
  - next: threshold 0.3046, hit rate recent 0.3883 / long run 0.339
    - 6h: 15 calls (63 a day), hit rate 0.533, chance 0.078, lift 6.81x
    - 24h: 64 calls (65 a day), hit rate 0.375, chance 0.084, lift 4.45x
    - 7d: 376 calls (54 a day), hit rate 0.343, chance 0.078, lift 4.42x
    - 30d: 1686 calls (56 a day), hit rate 0.324, chance 0.082, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.399; 0.35: 112, 0.468; 0.40: 81, 0.518; 0.45: 59, 0.561; 0.50: 42, 0.594; 0.55: 27, 0.633; 0.60: 13, 0.642; 0.65: 3, 0.674; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 65, 0.320; 0.35: 22, 0.355; 0.40: 5, 0.358; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 17.309 | 0.53% | 0.867 | 0.550 | 0.250 | 0.517 | 0.521 |
| 6h | 15.754 | 0.55% | 0.892 | 0.503 | 0.250 | 0.507 | 0.339 |
| 24h | 17.676 | 2.67% | 0.891 | 0.490 | 0.250 | 0.499 | 0.454 |
| 7d | 18.586 | 2.85% | 0.899 | 0.499 | 0.250 | 0.512 | 0.537 |
| 30d | 24.021 | 3.51% | 0.900 | 0.500 | 0.250 | 0.515 | 0.687 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 17.402 | 17.460 | 17.229 | 17.451 | 17.534 | 17.301 | 17.252 | 17.191 | 17.224 | 17.309 |
| 6h | 15.841 | 15.865 | 15.828 | 15.751 | 15.963 | 15.864 | 15.758 | 15.744 | 15.729 | 15.754 |
| 24h | 18.162 | 17.786 | 17.866 | 17.702 | 17.998 | 17.828 | 17.655 | 17.636 | 17.640 | 17.676 |
| 7d | 19.131 | 18.743 | 18.783 | 18.623 | 19.064 | 18.895 | 18.574 | 18.547 | 18.557 | 18.586 |
| 30d | 24.895 | 24.288 | 24.273 | 24.055 | 24.655 | 24.529 | 24.010 | 23.960 | 23.979 | 24.021 |

## Next candle

- candle starting 2026-12-28 22:19 UTC, last close 1557.41
- P(up) 0.4789, return quantiles (bp): {'05': -9.255, '10': -6.851, '25': -3.449, '40': -1.199, '50': -0.277, '60': 1.063, '75': 3.633, '90': 7.828, '95': 10.235}
- changepoint probability 0.0519, regime age 39.1 min
- agent weights: empirical 0.024, ewma 0.082, garch 0.089, har 0.181, bocpd 0.022, hmm 0.078, online_qr 0.237, lgbm 0.286

## Learning log

- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- HMM volatility states (sd, bp per minute): [3.97, 7.52, 22.46], current probabilities: [0.153, 0.793, 0.055]
- live generator: {'versions': 60, 'latest_effective': '2026-12-28 22:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.313, 'l_abs': 0.734, 'l_hi': 0.738, 'l_lo': 0.669, 'b05': 0.779, 'b25': 0.703, 'b75': 0.694, 'b95': 0.754}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.5], [1.4, 1.5], [1.4, 1.6], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [5.921, 3.988, 5.1, 5.946, 6.271, 7.964, 4.682, 5.724, 4.052, 3.702, 4.114, 3.656, 4.037, 4.816]}
- calibration offsets (in sigma): {'05': -0.011, '10': -0.022, '25': 0.005, '40': 0.032, '50': 0.0, '60': 0.008, '75': 0.055, '90': 0.122, '95': 0.081}
