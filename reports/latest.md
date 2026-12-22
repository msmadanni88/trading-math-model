# ETH-USD 60s candle generator - report

- generated: 2026-12-22 12:00 UTC
- last closed candle: 2026-12-22 12:00 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.494 (664) [0.479, 0.509] | 0.496 (2869) [0.484, 0.508] | 0.510 (10638) [0.502, 0.519] | 0.510 (7666) [0.500, 0.520] | 0.458 (48) | 0.500 | flat +0.010 (noise 0.027) |
| colour_clear | 0.541 (772) | 0.545 (5173) [0.536, 0.552] | 0.546 (23115) [0.540, 0.551] | 0.531 (86869) [0.527, 0.535] | 0.544 (62631) [0.541, 0.548] | 0.518 (398) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.620 (113) | 0.606 (861) [0.594, 0.622] | 0.578 (4340) [0.567, 0.590] | 0.583 (11570) [0.576, 0.591] | 0.583 (11570) [0.576, 0.591] | 0.494 (83) | 0.500 | flat +0.015 (noise 0.023) |
| colour_next | 0.529 (1435) | 0.533 (9911) [0.528, 0.539] | 0.533 (42904) [0.529, 0.537] | 0.522 (158693) [0.519, 0.525] | 0.531 (114344) [0.528, 0.533] | 0.519 (715) | 0.500 | flat +0.007 (noise 0.007) |
| colour_path | 0.504 (20090) | 0.502 (138677) [0.498, 0.505] | 0.502 (600579) [0.501, 0.503] | 0.501 (2221625) [0.501, 0.502] | 0.502 (1600739) [0.501, 0.503] | 0.496 (10010) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.500 (10) | 0.588 (216) [0.554, 0.622] | 0.592 (1178) [0.567, 0.617] | 0.612 (3075) [0.597, 0.625] | 0.612 (3075) [0.597, 0.625] | 0.700 (10) | 0.500 | flat -0.034 (noise 0.044) |
| reversal_k13_next | 0.300 (50) | 0.364 (341) [0.330, 0.401] | 0.323 (1671) [0.304, 0.342] | 0.317 (7025) [0.309, 0.326] | 0.325 (4920) [0.316, 0.335] | 0.276 (29) | 0.079 | flat +0.068 (noise 0.035) |
| reversal_k13_now | 0.653 (49) | 0.639 (316) [0.603, 0.678] | 0.593 (1512) [0.570, 0.617] | 0.579 (5688) [0.568, 0.590] | 0.578 (4216) [0.565, 0.592] | 0.481 (27) | 0.079 | flat +0.049 (noise 0.038) |
| reversal_k3_next | 0.613 (137) | 0.633 (766) [0.612, 0.655] | 0.618 (3279) [0.606, 0.632] | 0.599 (10171) [0.591, 0.606] | 0.602 (7731) [0.593, 0.611] | 0.557 (61) | 0.297 | flat +0.041 (noise 0.025) |
| reversal_k3_now | 0.967 (60) | 0.936 (404) [0.918, 0.951] | 0.937 (1923) [0.927, 0.946] | 0.936 (6555) [0.931, 0.941] | 0.933 (4792) [0.928, 0.939] | 0.903 (31) | 0.296 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.436 (197) | 0.496 (905) [0.468, 0.525] | 0.485 (2525) [0.469, 0.502] | 0.486 (8560) [0.476, 0.495] | 0.483 (6570) [0.472, 0.494] | 0.380 (92) | 0.189 | flat +0.044 (noise 0.027) |
| reversal_k5_now | 0.812 (64) | 0.847 (391) [0.810, 0.882] | 0.831 (1710) [0.815, 0.848] | 0.820 (6128) [0.812, 0.829] | 0.814 (4517) [0.804, 0.824] | 0.724 (29) | 0.189 | flat +0.021 (noise 0.031) |
| reversal_k8_next | 0.395 (43) | 0.450 (402) [0.427, 0.475] | 0.406 (2086) [0.387, 0.424] | 0.400 (8397) [0.391, 0.408] | 0.401 (6291) [0.391, 0.411] | 0.342 (38) | 0.122 | up +0.082 (noise 0.032) |
| reversal_k8_now | 0.792 (48) | 0.792 (318) [0.755, 0.830] | 0.721 (1594) [0.700, 0.743] | 0.702 (5862) [0.691, 0.713] | 0.697 (4275) [0.685, 0.710] | 0.593 (27) | 0.123 | up +0.098 (noise 0.033) |
| overall | 0.508 (22269) | 0.507 (153095) [0.503, 0.510] | 0.507 (662652) [0.505, 0.508] | 0.505 (2449342) [0.504, 0.506] | 0.506 (1766061) [0.505, 0.507] | 0.497 (11107) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07331, 0.1109] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5326, 'levels': [{'threshold': 0.07331, 'calls_per_day': 145.3, 'win_rate': 0.588}, {'threshold': 0.1109, 'calls_per_day': 35.8, 'win_rate': 0.5686}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5326}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15117 | 0.375 | 0.533 (14916) | 0.572 (1992) | 0.776 (2570) |
| volatility: normal | 15117 | 0.383 | 0.530 (15063) | 0.590 (1492) | 0.783 (2357) |
| volatility: wild | 15117 | 0.389 | 0.533 (15077) | 0.572 (1163) | 0.779 (2119) |
| session: Asia 00-08 | 15360 | 0.381 | 0.528 (15294) | 0.574 (1604) | 0.784 (2349) |
| session: Europe 08-13 | 9540 | 0.384 | 0.539 (9505) | 0.593 (1038) | 0.772 (1530) |
| session: US 13-21 | 14871 | 0.385 | 0.536 (14696) | 0.592 (1410) | 0.770 (2317) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5561) | 0.526 (595) | 0.802 (850) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.383 | 0.350 | 0.265 | 0.265 | 0.567 | 0.280 | 0.486 | 1.223 |
| 6h | 360 | 0.377 | 0.376 | 0.287 | 0.333 | 0.525 | 0.257 | 0.498 | 1.306 |
| 24h | 1440 | 0.378 | 0.374 | 0.285 | 0.327 | 0.524 | 0.259 | 0.497 | 1.160 |
| 7d | 10080 | 0.377 | 0.373 | 0.296 | 0.331 | 0.531 | 0.264 | 0.490 | 1.225 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.533 | 0.265 | 0.499 | 1.219 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.383 / 0.567 / 0.950; 2: 0.344 / 0.350 / 0.950; 3: 0.349 / 0.400 / 0.950; 4: 0.345 / 0.333 / 0.967; 5: 0.387 / 0.517 / 0.967; 6: 0.371 / 0.450 / 0.967; 7: 0.378 / 0.517 / 0.967; 8: 0.412 / 0.633 / 0.983; 9: 0.381 / 0.483 / 0.983; 10: 0.379 / 0.483 / 1.000; 11: 0.386 / 0.533 / 1.000; 12: 0.356 / 0.417 / 1.000; 13: 0.408 / 0.617 / 1.000; 14: 0.378 / 0.500 / 1.000; 15: 0.375 / 0.550 / 1.000
- 6h: 1: 0.377 / 0.525 / 0.925; 2: 0.363 / 0.489 / 0.933; 3: 0.365 / 0.483 / 0.939; 4: 0.357 / 0.489 / 0.931; 5: 0.366 / 0.489 / 0.936; 6: 0.362 / 0.475 / 0.931; 7: 0.364 / 0.497 / 0.939; 8: 0.366 / 0.489 / 0.953; 9: 0.351 / 0.416 / 0.961; 10: 0.374 / 0.500 / 0.969; 11: 0.361 / 0.486 / 0.972; 12: 0.363 / 0.497 / 0.969; 13: 0.380 / 0.553 / 0.969; 14: 0.360 / 0.492 / 0.964; 15: 0.362 / 0.480 / 0.961
- 24h: 1: 0.378 / 0.524 / 0.879; 2: 0.363 / 0.485 / 0.914; 3: 0.370 / 0.513 / 0.908; 4: 0.358 / 0.479 / 0.906; 5: 0.366 / 0.495 / 0.908; 6: 0.363 / 0.498 / 0.904; 7: 0.367 / 0.502 / 0.903; 8: 0.365 / 0.501 / 0.904; 9: 0.362 / 0.487 / 0.900; 10: 0.368 / 0.515 / 0.899; 11: 0.360 / 0.493 / 0.899; 12: 0.363 / 0.510 / 0.899; 13: 0.360 / 0.511 / 0.895; 14: 0.364 / 0.506 / 0.894; 15: 0.364 / 0.510 / 0.893
- 7d: 1: 0.377 / 0.531 / 0.892; 2: 0.365 / 0.503 / 0.928; 3: 0.364 / 0.498 / 0.900; 4: 0.360 / 0.493 / 0.907; 5: 0.364 / 0.500 / 0.901; 6: 0.362 / 0.496 / 0.905; 7: 0.362 / 0.504 / 0.911; 8: 0.362 / 0.503 / 0.910; 9: 0.361 / 0.502 / 0.904; 10: 0.362 / 0.506 / 0.906; 11: 0.359 / 0.498 / 0.911; 12: 0.362 / 0.507 / 0.900; 13: 0.361 / 0.505 / 0.897; 14: 0.359 / 0.495 / 0.901; 15: 0.360 / 0.496 / 0.901
- 30d: 1: 0.382 / 0.533 / 0.895; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.368 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.504 / 0.900; 11: 0.365 / 0.504 / 0.900; 12: 0.365 / 0.504 / 0.900; 13: 0.365 / 0.503 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.155 (body 0.112, range 0.198); 'price stays where it was' would score 0.166; colour right 0.517; typical miss of the close 11.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.112 (body 0.072, range 0.151); 'price stays where it was' would score 0.156; colour right 0.461; typical miss of the close 16.7 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.121 (body 0.083, range 0.159); 'price stays where it was' would score 0.136; colour right 0.482; typical miss of the close 13.8 bp; chain ended on the right side 0.458 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.137; colour right 0.500; typical miss of the close 13.9 bp; chain ended on the right side 0.488 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.501; typical miss of the close 14.3 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.7; 2: 0.195 / 8.7; 3: 0.162 / 10.9; 4: 0.128 / 11.7; 5: 0.116 / 12.4; 6: 0.120 / 14.0; 7: 0.105 / 14.5; 8: 0.099 / 16.1; 9: 0.090 / 16.6; 10: 0.079 / 18.1; 11: 0.081 / 17.9; 12: 0.076 / 18.5; 13: 0.072 / 18.9; 14: 0.067 / 19.8; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 203514, probability skill vs chance 0.2463, widened contest next: True
  - now: threshold 0.846, hit rate recent 0.9362 / long run 0.9387
    - 6h: 8 calls (32 a day), hit rate 0.875, chance 0.283, naive rule 0.507, lift 3.09x
    - 24h: 62 calls (62 a day), hit rate 0.952, chance 0.294, naive rule 0.513, lift 3.23x
    - 7d: 409 calls (58 a day), hit rate 0.934, chance 0.315, naive rule 0.551, lift 2.96x
    - 30d: 1935 calls (65 a day), hit rate 0.936, chance 0.304, naive rule 0.526, lift 3.08x
  - next: threshold 0.5637, hit rate recent 0.5765 / long run 0.6175
    - 6h: 35 calls (142 a day), hit rate 0.600, chance 0.283, lift 2.12x
    - 24h: 136 calls (136 a day), hit rate 0.588, chance 0.294, lift 2.00x
    - 7d: 768 calls (110 a day), hit rate 0.624, chance 0.315, lift 1.98x
    - 30d: 3259 calls (109 a day), hit rate 0.617, chance 0.304, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 535, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.610; 0.50: 397, 0.664; 0.55: 346, 0.716; 0.60: 298, 0.761; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 146, 0.875; 0.80: 100, 0.913; 0.85: 46, 0.949; 0.90: 2, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 509, 0.484; 0.40: 413, 0.523; 0.45: 331, 0.556; 0.50: 239, 0.577; 0.55: 116, 0.611; 0.60: 27, 0.627; 0.65: 3, 0.688
- **K=5**: model 1797552000, labels learned 203512, probability skill vs chance 0.2295, widened contest next: True
  - now: threshold 0.6965, hit rate recent 0.7916 / long run 0.8295
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.212, naive rule 0.484, lift 3.53x
    - 24h: 57 calls (57 a day), hit rate 0.789, chance 0.198, naive rule 0.435, lift 3.99x
    - 7d: 396 calls (57 a day), hit rate 0.828, chance 0.206, naive rule 0.473, lift 4.02x
    - 30d: 1714 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.440, lift 4.26x
  - next: threshold 0.4319, hit rate recent 0.4082 / long run 0.4669
    - 6h: 43 calls (175 a day), hit rate 0.465, chance 0.212, lift 2.19x
    - 24h: 194 calls (195 a day), hit rate 0.397, chance 0.198, lift 2.01x
    - 7d: 939 calls (134 a day), hit rate 0.479, chance 0.206, lift 2.32x
    - 30d: 2600 calls (87 a day), hit rate 0.480, chance 0.194, lift 2.47x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.438; 0.35: 379, 0.476; 0.40: 313, 0.537; 0.45: 252, 0.597; 0.50: 194, 0.650; 0.55: 148, 0.702; 0.60: 116, 0.741; 0.65: 86, 0.781; 0.70: 56, 0.833; 0.75: 24, 0.862; 0.80: 2, 0.917
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 350, 0.402; 0.35: 265, 0.438; 0.40: 170, 0.471; 0.45: 74, 0.499; 0.50: 19, 0.541; 0.55: 4, 0.459; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 203509, probability skill vs chance 0.217, widened contest next: False
  - now: threshold 0.5678, hit rate recent 0.7386 / long run 0.7345
    - 6h: 12 calls (49 a day), hit rate 0.583, chance 0.124, naive rule 0.371, lift 4.69x
    - 24h: 46 calls (46 a day), hit rate 0.717, chance 0.118, naive rule 0.347, lift 6.07x
    - 7d: 318 calls (45 a day), hit rate 0.770, chance 0.136, naive rule 0.417, lift 5.66x
    - 30d: 1599 calls (53 a day), hit rate 0.721, chance 0.127, naive rule 0.377, lift 5.67x
  - next: threshold 0.3782, hit rate recent 0.3948 / long run 0.4134
    - 6h: 16 calls (66 a day), hit rate 0.250, chance 0.124, lift 2.01x
    - 24h: 59 calls (59 a day), hit rate 0.390, chance 0.118, lift 3.30x
    - 7d: 389 calls (56 a day), hit rate 0.432, chance 0.136, lift 3.17x
    - 30d: 2090 calls (70 a day), hit rate 0.403, chance 0.127, lift 3.17x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.416; 0.35: 226, 0.470; 0.40: 169, 0.533; 0.45: 123, 0.588; 0.50: 91, 0.633; 0.55: 69, 0.678; 0.60: 48, 0.731; 0.65: 28, 0.768; 0.70: 11, 0.789; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 174, 0.361; 0.35: 96, 0.396; 0.40: 35, 0.414; 0.45: 10, 0.475; 0.50: 2, 0.532
- **K=13**: model 1796515200, labels learned 203504, probability skill vs chance 0.2104, widened contest next: False
  - now: threshold 0.4462, hit rate recent 0.6069 / long run 0.5998
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.078, naive rule 0.337, lift 6.97x
    - 24h: 47 calls (47 a day), hit rate 0.617, chance 0.082, naive rule 0.329, lift 7.55x
    - 7d: 323 calls (46 a day), hit rate 0.616, chance 0.091, naive rule 0.379, lift 6.74x
    - 30d: 1514 calls (50 a day), hit rate 0.591, chance 0.083, naive rule 0.330, lift 7.13x
  - next: threshold 0.3147, hit rate recent 0.3337 / long run 0.3281
    - 6h: 12 calls (50 a day), hit rate 0.417, chance 0.078, lift 5.32x
    - 24h: 56 calls (57 a day), hit rate 0.321, chance 0.082, lift 3.93x
    - 7d: 346 calls (50 a day), hit rate 0.350, chance 0.091, lift 3.83x
    - 30d: 1680 calls (56 a day), hit rate 0.321, chance 0.083, lift 3.88x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.406; 0.35: 115, 0.470; 0.40: 80, 0.526; 0.45: 59, 0.568; 0.50: 42, 0.605; 0.55: 26, 0.643; 0.60: 12, 0.662; 0.65: 3, 0.679
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.355; 0.40: 5, 0.375; 0.45: 1, 0.407

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 18.410 | -0.44% | 0.933 | 0.400 | 0.259 | 0.433 | 0.135 |
| 6h | 22.195 | 1.22% | 0.925 | 0.472 | 0.250 | 0.528 | 0.311 |
| 24h | 21.991 | 2.24% | 0.903 | 0.498 | 0.250 | 0.508 | 0.484 |
| 7d | 22.965 | 3.06% | 0.901 | 0.498 | 0.250 | 0.513 | 0.510 |
| 30d | 24.591 | 3.77% | 0.900 | 0.500 | 0.250 | 0.515 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 18.329 | 18.440 | 18.274 | 18.451 | 18.349 | 18.473 | 18.295 | 18.382 | 18.315 | 18.410 |
| 6h | 22.468 | 22.491 | 22.392 | 22.307 | 22.818 | 22.478 | 22.202 | 22.156 | 22.178 | 22.195 |
| 24h | 22.495 | 22.277 | 22.229 | 22.087 | 22.609 | 22.250 | 21.978 | 21.929 | 21.959 | 21.991 |
| 7d | 23.691 | 23.269 | 23.255 | 23.011 | 23.710 | 23.343 | 22.958 | 22.867 | 22.924 | 22.965 |
| 30d | 25.554 | 24.871 | 24.826 | 24.626 | 25.235 | 25.107 | 24.575 | 24.524 | 24.547 | 24.591 |

## Next candle

- candle starting 2026-12-22 12:00 UTC, last close 1465.9
- P(up) 0.5333, return quantiles (bp): {'05': -18.776, '10': -13.598, '25': -6.783, '40': -1.783, '50': 0.875, '60': 3.016, '75': 6.606, '90': 11.791, '95': 15.28}
- changepoint probability 0.0745, regime age 64.9 min
- agent weights: empirical 0.028, ewma 0.051, garch 0.104, har 0.152, bocpd 0.011, hmm 0.059, online_qr 0.243, lgbm 0.353

## Learning log

- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.37, 12.05, 53.52], current probabilities: [0.374, 0.621, 0.005]
- live generator: {'versions': 60, 'latest_effective': '2026-12-22 12:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.506, 'l_abs': 0.753, 'l_hi': 0.809, 'l_lo': 0.747, 'b05': 0.8, 'b25': 0.714, 'b75': 0.776, 'b95': 0.78}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.4], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.169, 1.618, 2.154, 2.272, 2.756, 3.105, 3.195, 3.465, 3.809, 4.166, 4.538, 5.025, 5.549, 5.871]}
- calibration offsets (in sigma): {'05': 0.0295, '10': -0.061, '25': -0.0625, '40': 0.016, '50': 0.045, '60': 0.044, '75': 0.0225, '90': -0.029, '95': -0.0695}
