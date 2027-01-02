# ETH-USD 60s candle generator - report

- generated: 2027-01-02 14:39 UTC
- last closed candle: 2027-01-02 14:39 UTC (staleness 0.4 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.504 (670) [0.490, 0.518] | 0.495 (2869) [0.484, 0.507] | 0.509 (11692) [0.502, 0.518] | 0.508 (8720) [0.499, 0.518] | 0.448 (58) | 0.500 | flat +0.026 (noise 0.027) |
| colour_clear | 0.535 (751) | 0.544 (5422) [0.535, 0.553] | 0.540 (22987) [0.536, 0.545] | 0.532 (95353) [0.528, 0.536] | 0.544 (71115) [0.541, 0.547] | 0.519 (468) | 0.500 | flat +0.011 (noise 0.010) |
| colour_confident | 0.537 (160) | 0.602 (1572) [0.583, 0.618] | 0.592 (4533) [0.579, 0.605] | 0.586 (13742) [0.579, 0.593] | 0.586 (13742) [0.579, 0.593] | 0.615 (52) | 0.500 | flat -0.002 (noise 0.020) |
| colour_next | 0.510 (1428) | 0.532 (10026) [0.523, 0.541] | 0.530 (42891) [0.527, 0.534] | 0.523 (174454) [0.520, 0.526] | 0.531 (130105) [0.529, 0.533] | 0.520 (876) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.499 (19992) | 0.503 (140364) [0.501, 0.506] | 0.502 (600397) [0.500, 0.503] | 0.501 (2442279) [0.501, 0.502] | 0.502 (1821393) [0.501, 0.502] | 0.501 (12264) | 0.500 | flat +0.003 (noise 0.002) |
| colour_strong | 0.545 (44) | 0.635 (524) [0.608, 0.655] | 0.623 (1240) [0.604, 0.641] | 0.616 (3716) [0.604, 0.628] | 0.616 (3716) [0.604, 0.628] | 0.667 (9) | 0.500 | flat -0.007 (noise 0.041) |
| reversal_k13_next | 0.319 (69) | 0.333 (471) [0.290, 0.372] | 0.322 (1706) [0.302, 0.343] | 0.319 (7695) [0.311, 0.328] | 0.326 (5590) [0.317, 0.336] | 0.326 (43) | 0.079 | flat -0.014 (noise 0.037) |
| reversal_k13_now | 0.537 (54) | 0.577 (369) [0.547, 0.613] | 0.574 (1555) [0.551, 0.597] | 0.577 (6300) [0.567, 0.587] | 0.576 (4828) [0.564, 0.588] | 0.600 (25) | 0.079 | flat -0.005 (noise 0.037) |
| reversal_k3_next | 0.649 (57) | 0.636 (434) [0.610, 0.662] | 0.624 (2855) [0.611, 0.637] | 0.602 (10970) [0.595, 0.609] | 0.606 (8530) [0.598, 0.614] | 0.622 (45) | 0.297 | flat -0.015 (noise 0.029) |
| reversal_k3_now | 0.958 (71) | 0.949 (469) [0.937, 0.960] | 0.937 (2032) [0.928, 0.946] | 0.936 (7304) [0.932, 0.941] | 0.935 (5541) [0.930, 0.940] | 0.919 (37) | 0.297 | flat +0.008 (noise 0.015) |
| reversal_k5_next | 0.667 (72) | 0.546 (502) [0.506, 0.584] | 0.494 (2655) [0.476, 0.514] | 0.489 (9430) [0.480, 0.498] | 0.488 (7440) [0.477, 0.498] | 0.417 (60) | 0.189 | flat +0.061 (noise 0.031) |
| reversal_k5_now | 0.794 (68) | 0.803 (397) [0.782, 0.822] | 0.825 (1732) [0.808, 0.841] | 0.820 (6758) [0.812, 0.827] | 0.814 (5147) [0.805, 0.823] | 0.730 (37) | 0.190 | flat -0.042 (noise 0.027) |
| reversal_k8_next | 0.434 (76) | 0.432 (467) [0.410, 0.456] | 0.408 (1998) [0.393, 0.425] | 0.402 (9091) [0.394, 0.410] | 0.404 (6985) [0.395, 0.413] | 0.385 (52) | 0.122 | flat +0.003 (noise 0.035) |
| reversal_k8_now | 0.597 (62) | 0.679 (396) [0.648, 0.709] | 0.710 (1595) [0.692, 0.729] | 0.700 (6489) [0.690, 0.710] | 0.695 (4902) [0.684, 0.706] | 0.680 (25) | 0.123 | flat -0.062 (noise 0.037) |
| overall | 0.503 (22045) | 0.508 (154565) [0.505, 0.510] | 0.506 (662285) [0.505, 0.508] | 0.505 (2692462) [0.504, 0.506] | 0.506 (2009181) [0.505, 0.507] | 0.503 (13522) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09831, 0.1427] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5309, 'levels': [{'threshold': 0.09831, 'calls_per_day': 144.8, 'win_rate': 0.6183}, {'threshold': 0.1427, 'calls_per_day': 36.1, 'win_rate': 0.6102}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42891, 'rate': 0.5306}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15170 | 0.372 | 0.529 (14967) | 0.591 (2144) | 0.764 (2642) |
| volatility: normal | 15170 | 0.383 | 0.530 (15103) | 0.604 (1505) | 0.790 (2416) |
| volatility: wild | 15170 | 0.388 | 0.530 (15128) | 0.576 (1097) | 0.774 (2173) |
| session: Asia 00-08 | 15360 | 0.380 | 0.526 (15291) | 0.600 (1626) | 0.768 (2404) |
| session: Europe 08-13 | 9600 | 0.381 | 0.535 (9557) | 0.591 (1063) | 0.770 (1510) |
| session: US 13-21 | 14970 | 0.385 | 0.538 (14786) | 0.603 (1453) | 0.789 (2480) |
| session: late 21-24 | 5580 | 0.373 | 0.511 (5564) | 0.541 (604) | 0.768 (837) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.378 | 0.385 | 0.342 | 0.342 | 0.525 | 0.286 | 0.469 | 1.262 |
| 6h | 360 | 0.371 | 0.368 | 0.294 | 0.314 | 0.510 | 0.263 | 0.479 | 1.152 |
| 24h | 1440 | 0.378 | 0.376 | 0.294 | 0.330 | 0.517 | 0.267 | 0.489 | 1.182 |
| 7d | 10080 | 0.379 | 0.374 | 0.291 | 0.322 | 0.531 | 0.268 | 0.490 | 1.187 |
| 30d | 43200 | 0.381 | 0.376 | 0.295 | 0.330 | 0.531 | 0.265 | 0.497 | 1.231 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.378 / 0.525 / 0.900; 2: 0.318 / 0.407 / 0.800; 3: 0.349 / 0.525 / 0.800; 4: 0.329 / 0.458 / 0.850; 5: 0.366 / 0.492 / 0.817; 6: 0.332 / 0.458 / 0.783; 7: 0.361 / 0.525 / 0.767; 8: 0.368 / 0.576 / 0.733; 9: 0.325 / 0.424 / 0.717; 10: 0.348 / 0.593 / 0.683; 11: 0.356 / 0.542 / 0.667; 12: 0.348 / 0.475 / 0.683; 13: 0.335 / 0.475 / 0.650; 14: 0.388 / 0.610 / 0.617; 15: 0.348 / 0.542 / 0.567
- 6h: 1: 0.371 / 0.510 / 0.903; 2: 0.359 / 0.490 / 0.781; 3: 0.362 / 0.510 / 0.853; 4: 0.353 / 0.482 / 0.892; 5: 0.366 / 0.526 / 0.897; 6: 0.353 / 0.465 / 0.875; 7: 0.357 / 0.504 / 0.825; 8: 0.366 / 0.524 / 0.836; 9: 0.362 / 0.510 / 0.844; 10: 0.363 / 0.529 / 0.853; 11: 0.371 / 0.518 / 0.850; 12: 0.363 / 0.529 / 0.886; 13: 0.354 / 0.490 / 0.858; 14: 0.362 / 0.507 / 0.856; 15: 0.346 / 0.451 / 0.817
- 24h: 1: 0.378 / 0.517 / 0.915; 2: 0.359 / 0.480 / 0.877; 3: 0.366 / 0.508 / 0.892; 4: 0.358 / 0.484 / 0.905; 5: 0.361 / 0.504 / 0.909; 6: 0.363 / 0.499 / 0.909; 7: 0.362 / 0.510 / 0.896; 8: 0.363 / 0.511 / 0.895; 9: 0.362 / 0.501 / 0.897; 10: 0.363 / 0.507 / 0.897; 11: 0.364 / 0.505 / 0.901; 12: 0.359 / 0.494 / 0.903; 13: 0.362 / 0.497 / 0.894; 14: 0.362 / 0.496 / 0.891; 15: 0.361 / 0.502 / 0.883
- 7d: 1: 0.379 / 0.531 / 0.897; 2: 0.362 / 0.489 / 0.898; 3: 0.368 / 0.513 / 0.900; 4: 0.360 / 0.490 / 0.900; 5: 0.364 / 0.506 / 0.901; 6: 0.364 / 0.503 / 0.900; 7: 0.364 / 0.507 / 0.898; 8: 0.365 / 0.518 / 0.899; 9: 0.362 / 0.503 / 0.899; 10: 0.361 / 0.503 / 0.900; 11: 0.363 / 0.508 / 0.900; 12: 0.361 / 0.503 / 0.901; 13: 0.362 / 0.505 / 0.900; 14: 0.363 / 0.508 / 0.899; 15: 0.358 / 0.498 / 0.899
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.495 / 0.903; 3: 0.369 / 0.506 / 0.910; 4: 0.365 / 0.495 / 0.910; 5: 0.367 / 0.502 / 0.910; 6: 0.367 / 0.502 / 0.903; 7: 0.366 / 0.502 / 0.901; 8: 0.366 / 0.505 / 0.899; 9: 0.365 / 0.504 / 0.910; 10: 0.364 / 0.501 / 0.905; 11: 0.365 / 0.504 / 0.899; 12: 0.364 / 0.503 / 0.898; 13: 0.365 / 0.505 / 0.899; 14: 0.364 / 0.502 / 0.898; 15: 0.364 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.124 (body 0.076, range 0.171); 'price stays where it was' would score 0.187; colour right 0.475; typical miss of the close 15.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.133 (body 0.091, range 0.174); 'price stays where it was' would score 0.130; colour right 0.496; typical miss of the close 10.1 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.125 (body 0.084, range 0.167); 'price stays where it was' would score 0.128; colour right 0.503; typical miss of the close 12.3 bp; chain ended on the right side 0.490 of 96 chains; n=1440
- 7d: match 0.125 (body 0.083, range 0.167); 'price stays where it was' would score 0.128; colour right 0.510; typical miss of the close 10.9 bp; chain ended on the right side 0.501 of 671 chains; n=10080
- 30d: match 0.122 (body 0.080, range 0.165); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 13.7 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.195 / 8.2; 3: 0.163 / 10.0; 4: 0.137 / 10.7; 5: 0.124 / 11.8; 6: 0.122 / 13.2; 7: 0.105 / 13.9; 8: 0.100 / 15.3; 9: 0.092 / 15.7; 10: 0.079 / 16.9; 11: 0.079 / 17.3; 12: 0.076 / 18.0; 13: 0.070 / 18.7; 14: 0.066 / 19.0; 15: 0.062 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 219513, probability skill vs chance 0.2394, widened contest next: False
  - now: threshold 0.8469, hit rate recent 0.9451 / long run 0.9431
    - 6h: 16 calls (65 a day), hit rate 0.938, chance 0.275, naive rule 0.477, lift 3.41x
    - 24h: 66 calls (66 a day), hit rate 0.939, chance 0.291, naive rule 0.517, lift 3.22x
    - 7d: 455 calls (65 a day), hit rate 0.943, chance 0.298, naive rule 0.516, lift 3.16x
    - 30d: 2036 calls (68 a day), hit rate 0.939, chance 0.303, naive rule 0.526, lift 3.10x
  - next: threshold 0.5971, hit rate recent 0.6318 / long run 0.6364
    - 6h: 18 calls (73 a day), hit rate 0.667, chance 0.275, lift 2.43x
    - 24h: 64 calls (64 a day), hit rate 0.625, chance 0.291, lift 2.15x
    - 7d: 451 calls (64 a day), hit rate 0.630, chance 0.298, lift 2.11x
    - 30d: 2847 calls (95 a day), hit rate 0.624, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 537, 0.540; 0.40: 510, 0.563; 0.45: 461, 0.604; 0.50: 399, 0.659; 0.55: 344, 0.715; 0.60: 297, 0.760; 0.65: 246, 0.802; 0.70: 191, 0.842; 0.75: 142, 0.882; 0.80: 99, 0.918; 0.85: 54, 0.946; 0.90: 2, 0.956
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 615, 0.437; 0.35: 523, 0.477; 0.40: 435, 0.512; 0.45: 354, 0.544; 0.50: 264, 0.569; 0.55: 144, 0.605; 0.60: 41, 0.635; 0.65: 6, 0.692
- **K=5**: model 1798416000, labels learned 219511, probability skill vs chance 0.2249, widened contest next: True
  - now: threshold 0.7008, hit rate recent 0.7574 / long run 0.814
    - 6h: 17 calls (69 a day), hit rate 0.824, chance 0.180, naive rule 0.386, lift 4.58x
    - 24h: 65 calls (65 a day), hit rate 0.738, chance 0.186, naive rule 0.428, lift 3.98x
    - 7d: 396 calls (57 a day), hit rate 0.790, chance 0.187, naive rule 0.426, lift 4.22x
    - 30d: 1739 calls (58 a day), hit rate 0.825, chance 0.194, naive rule 0.442, lift 4.26x
  - next: threshold 0.4753, hit rate recent 0.4737 / long run 0.5169
    - 6h: 22 calls (90 a day), hit rate 0.273, chance 0.180, lift 1.52x
    - 24h: 86 calls (86 a day), hit rate 0.500, chance 0.186, lift 2.69x
    - 7d: 535 calls (76 a day), hit rate 0.536, chance 0.187, lift 2.87x
    - 30d: 2669 calls (89 a day), hit rate 0.494, chance 0.194, lift 2.55x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 418, 0.441; 0.35: 376, 0.477; 0.40: 315, 0.532; 0.45: 253, 0.592; 0.50: 194, 0.651; 0.55: 146, 0.706; 0.60: 114, 0.746; 0.65: 84, 0.781; 0.70: 56, 0.829; 0.75: 25, 0.866; 0.80: 2, 0.969
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 361, 0.399; 0.35: 273, 0.434; 0.40: 183, 0.470; 0.45: 92, 0.500; 0.50: 28, 0.548; 0.55: 5, 0.485; 0.60: 0, 0.571
- **K=8**: model 1798848000, labels learned 219508, probability skill vs chance 0.2114, widened contest next: True
  - now: threshold 0.5895, hit rate recent 0.6355 / long run 0.6988
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.124, naive rule 0.338, lift 6.03x
    - 24h: 53 calls (53 a day), hit rate 0.604, chance 0.122, naive rule 0.357, lift 4.93x
    - 7d: 387 calls (55 a day), hit rate 0.677, chance 0.124, naive rule 0.362, lift 5.45x
    - 30d: 1581 calls (53 a day), hit rate 0.712, chance 0.127, naive rule 0.378, lift 5.61x
  - next: threshold 0.3868, hit rate recent 0.3918 / long run 0.4233
    - 6h: 28 calls (115 a day), hit rate 0.321, chance 0.124, lift 2.59x
    - 24h: 77 calls (78 a day), hit rate 0.390, chance 0.122, lift 3.18x
    - 7d: 488 calls (70 a day), hit rate 0.424, chance 0.124, lift 3.42x
    - 30d: 2005 calls (67 a day), hit rate 0.410, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 224, 0.470; 0.40: 165, 0.537; 0.45: 122, 0.591; 0.50: 91, 0.631; 0.55: 68, 0.675; 0.60: 47, 0.724; 0.65: 28, 0.758; 0.70: 11, 0.771; 0.75: 0, 0.750
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.361; 0.35: 104, 0.393; 0.40: 36, 0.420; 0.45: 9, 0.456; 0.50: 1, 0.387
- **K=13**: model 1798416000, labels learned 219503, probability skill vs chance 0.1819, widened contest next: True
  - now: threshold 0.4707, hit rate recent 0.5641 / long run 0.5793
    - 6h: 11 calls (46 a day), hit rate 0.636, chance 0.074, naive rule 0.276, lift 8.61x
    - 24h: 49 calls (50 a day), hit rate 0.571, chance 0.073, naive rule 0.290, lift 7.79x
    - 7d: 356 calls (51 a day), hit rate 0.584, chance 0.076, naive rule 0.301, lift 7.64x
    - 30d: 1540 calls (51 a day), hit rate 0.582, chance 0.081, naive rule 0.325, lift 7.17x
  - next: threshold 0.3015, hit rate recent 0.2959 / long run 0.3306
    - 6h: 21 calls (88 a day), hit rate 0.238, chance 0.074, lift 3.22x
    - 24h: 64 calls (65 a day), hit rate 0.297, chance 0.073, lift 4.05x
    - 7d: 489 calls (70 a day), hit rate 0.339, chance 0.076, lift 4.44x
    - 30d: 1701 calls (57 a day), hit rate 0.325, chance 0.081, lift 4.00x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.394; 0.35: 113, 0.466; 0.40: 81, 0.520; 0.45: 60, 0.565; 0.50: 42, 0.598; 0.55: 27, 0.628; 0.60: 12, 0.645; 0.65: 3, 0.678
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.318; 0.35: 22, 0.355; 0.40: 6, 0.373; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 36.087 | 2.35% | 0.850 | 0.450 | 0.252 | 0.492 | 0.136 |
| 6h | 17.919 | 1.96% | 0.886 | 0.508 | 0.251 | 0.493 | 0.275 |
| 24h | 19.825 | 4.00% | 0.901 | 0.492 | 0.250 | 0.516 | 0.445 |
| 7d | 17.153 | 2.82% | 0.898 | 0.499 | 0.250 | 0.512 | 0.510 |
| 30d | 23.495 | 3.30% | 0.900 | 0.500 | 0.250 | 0.514 | 0.684 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 36.957 | 38.031 | 37.837 | 36.060 | 39.526 | 36.133 | 36.191 | 35.595 | 35.900 | 36.087 |
| 6h | 18.278 | 18.299 | 18.247 | 17.955 | 18.832 | 18.082 | 17.909 | 17.789 | 17.852 | 17.919 |
| 24h | 20.652 | 20.109 | 20.035 | 19.920 | 20.595 | 20.038 | 19.830 | 19.728 | 19.784 | 19.825 |
| 7d | 17.651 | 17.307 | 17.280 | 17.192 | 17.565 | 17.407 | 17.150 | 17.119 | 17.124 | 17.153 |
| 30d | 24.297 | 23.737 | 23.729 | 23.532 | 24.108 | 23.982 | 23.485 | 23.435 | 23.454 | 23.495 |

## Next candle

- candle starting 2027-01-02 14:39 UTC, last close 1511.62
- P(up) 0.4988, return quantiles (bp): {'05': -20.055, '10': -13.352, '25': -7.264, '40': -3.018, '50': 0.012, '60': 2.401, '75': 6.351, '90': 11.496, '95': 17.471}
- changepoint probability 0.0452, regime age 27.1 min
- agent weights: empirical 0.007, ewma 0.023, garch 0.033, har 0.145, bocpd 0.003, hmm 0.066, online_qr 0.232, lgbm 0.490

## Learning log

- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- 2027-01-01 12:00 UTC: {"garch": {"alpha": 0.066, "beta": 0.9149}, "hmm": {"sd_bp": [4.66, 8.1, 19.81], "stay": [0.973, 0.894, 0.694]}}
- 2027-01-02 00:00 UTC: {"garch": {"alpha": 0.0696, "beta": 0.9135}, "hmm": {"sd_bp": [4.64, 8.26, 22.03], "stay": [0.973, 0.899, 0.658]}, "lgbm": {"challenger_loss": 0.25089, "champion_loss": 0.25089, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48828, "challengers": 1, "chance_loss": 0.61349, "widened": false, "champion_loss": 0.48524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37771, "challengers": 3, "chance_loss": 0.49062, "widened": true, "champion_loss": 0.37735, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27907, "challengers": 3, "chance_loss": 0.3736, "widened": true, "champion_loss": 0.27912, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19798, "challengers": 3, "chance_loss": 0.26626, "widened": true, "champion_loss": 0.19717, "promoted": false}}
- 2027-01-02 12:00 UTC: {"garch": {"alpha": 0.0651, "beta": 0.9198}, "hmm": {"sd_bp": [4.7, 8.42, 23.71], "stay": [0.977, 0.902, 0.615]}}
- HMM volatility states (sd, bp per minute): [4.7, 8.42, 23.71], current probabilities: [0.154, 0.807, 0.038]
- live generator: {'versions': 60, 'latest_effective': '2027-01-02 14:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.35, 'l_abs': 0.648, 'l_hi': 0.769, 'l_lo': 0.661, 'b05': 0.756, 'b25': 0.512, 'b75': 0.726, 'b95': 0.653}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [3.0, 2.468, 2.115, 2.37, 2.762, 4.116, 4.236, 4.24, 3.972, 4.092, 3.436, 4.291, 4.931, 5.766]}
- calibration offsets (in sigma): {'05': -0.041, '10': -0.002, '25': -0.035, '40': -0.048, '50': -0.01, '60': -0.012, '75': 0.025, '90': -0.068, '95': -0.059}
