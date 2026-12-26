# ETH-USD 60s candle generator - report

- generated: 2026-12-26 22:41 UTC
- last closed candle: 2026-12-26 22:41 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.479 (664) [0.453, 0.503] | 0.496 (2869) [0.484, 0.508] | 0.509 (11022) [0.501, 0.518] | 0.509 (8050) [0.499, 0.519] | 0.466 (88) | 0.500 | flat -0.023 (noise 0.027) |
| colour_clear | 0.549 (774) | 0.533 (5152) [0.523, 0.542] | 0.543 (23026) [0.537, 0.549] | 0.531 (89931) [0.527, 0.535] | 0.544 (65693) [0.540, 0.547] | 0.550 (711) | 0.500 | flat -0.015 (noise 0.010) |
| colour_confident | 0.586 (152) | 0.603 (928) [0.581, 0.628] | 0.582 (4099) [0.569, 0.595] | 0.583 (12170) [0.576, 0.591] | 0.583 (12170) [0.576, 0.591] | 0.620 (221) | 0.500 | flat +0.007 (noise 0.022) |
| colour_next | 0.534 (1432) | 0.529 (9911) [0.525, 0.533] | 0.531 (42902) [0.528, 0.535] | 0.523 (164428) [0.520, 0.525] | 0.531 (120079) [0.528, 0.533] | 0.541 (1352) | 0.500 | flat -0.007 (noise 0.007) |
| colour_path | 0.497 (20048) | 0.501 (138677) [0.498, 0.503] | 0.502 (600551) [0.500, 0.503] | 0.501 (2301915) [0.501, 0.502] | 0.502 (1681029) [0.501, 0.502] | 0.495 (18928) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.660 (50) | 0.642 (190) [0.593, 0.702] | 0.607 (1026) [0.582, 0.632] | 0.613 (3192) [0.599, 0.627] | 0.613 (3192) [0.599, 0.627] | 0.628 (78) | 0.500 | flat +0.027 (noise 0.044) |
| reversal_k13_next | 0.309 (42) | 0.348 (328) [0.302, 0.396] | 0.320 (1654) [0.300, 0.341] | 0.318 (7224) [0.310, 0.327] | 0.326 (5119) [0.316, 0.336] | 0.289 (45) | 0.079 | flat +0.007 (noise 0.037) |
| reversal_k13_now | 0.525 (59) | 0.582 (383) [0.535, 0.638] | 0.578 (1555) [0.556, 0.601] | 0.577 (5931) [0.566, 0.588] | 0.576 (4459) [0.563, 0.589] | 0.537 (54) | 0.079 | flat -0.034 (noise 0.036) |
| reversal_k3_next | 0.698 (53) | 0.651 (716) [0.627, 0.676] | 0.627 (3048) [0.614, 0.640] | 0.600 (10536) [0.593, 0.607] | 0.604 (8096) [0.596, 0.613] | 0.628 (43) | 0.297 | flat +0.044 (noise 0.026) |
| reversal_k3_now | 0.940 (83) | 0.941 (442) [0.925, 0.955] | 0.938 (1955) [0.928, 0.946] | 0.935 (6835) [0.931, 0.940] | 0.933 (5072) [0.928, 0.939] | 0.932 (74) | 0.296 | flat -0.000 (noise 0.016) |
| reversal_k5_next | 0.474 (57) | 0.485 (850) [0.456, 0.527] | 0.485 (2667) [0.469, 0.502] | 0.486 (8928) [0.477, 0.495] | 0.483 (6938) [0.473, 0.494] | 0.467 (45) | 0.190 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.850 (60) | 0.845 (413) [0.820, 0.869] | 0.834 (1683) [0.816, 0.851] | 0.821 (6361) [0.812, 0.829] | 0.815 (4750) [0.805, 0.824] | 0.824 (51) | 0.190 | flat -0.011 (noise 0.026) |
| reversal_k8_next | 0.372 (51) | 0.430 (356) [0.404, 0.457] | 0.407 (2001) [0.391, 0.424] | 0.400 (8624) [0.392, 0.409] | 0.402 (6518) [0.393, 0.412] | 0.420 (50) | 0.122 | flat +0.007 (noise 0.034) |
| reversal_k8_now | 0.710 (62) | 0.742 (368) [0.691, 0.797] | 0.720 (1584) [0.699, 0.740] | 0.701 (6093) [0.691, 0.712] | 0.697 (4506) [0.685, 0.709] | 0.667 (48) | 0.123 | flat -0.004 (noise 0.035) |
| overall | 0.503 (22043) | 0.505 (153108) [0.503, 0.508] | 0.506 (662469) [0.505, 0.508] | 0.505 (2537897) [0.504, 0.505] | 0.506 (1854616) [0.505, 0.506] | 0.501 (20778) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07329, 0.1036] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.53, 'levels': [{'threshold': 0.07329, 'calls_per_day': 143.5, 'win_rate': 0.6112}, {'threshold': 0.1036, 'calls_per_day': 35.3, 'win_rate': 0.6574}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5308}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15331 | 0.373 | 0.533 (15129) | 0.575 (1890) | 0.775 (2620) |
| volatility: normal | 15332 | 0.383 | 0.530 (15273) | 0.609 (1448) | 0.788 (2447) |
| volatility: wild | 15329 | 0.388 | 0.533 (15286) | 0.568 (1150) | 0.771 (2176) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15298) | 0.585 (1541) | 0.783 (2408) |
| session: Europe 08-13 | 9600 | 0.383 | 0.541 (9557) | 0.603 (956) | 0.773 (1563) |
| session: US 13-21 | 15351 | 0.384 | 0.535 (15169) | 0.592 (1442) | 0.775 (2436) |
| session: late 21-24 | 5681 | 0.375 | 0.520 (5664) | 0.530 (549) | 0.781 (836) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.376 | 0.344 | 0.240 | 0.240 | 0.450 | 0.299 | 0.453 | 1.227 |
| 6h | 360 | 0.378 | 0.367 | 0.286 | 0.316 | 0.535 | 0.266 | 0.489 | 1.134 |
| 24h | 1440 | 0.375 | 0.366 | 0.273 | 0.302 | 0.542 | 0.269 | 0.480 | 1.224 |
| 7d | 10080 | 0.376 | 0.371 | 0.281 | 0.315 | 0.529 | 0.263 | 0.490 | 1.227 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.376 / 0.450 / 0.867; 2: 0.358 / 0.617 / 0.817; 3: 0.376 / 0.400 / 0.817; 4: 0.348 / 0.533 / 0.783; 5: 0.373 / 0.517 / 0.833; 6: 0.366 / 0.483 / 0.750; 7: 0.369 / 0.517 / 0.717; 8: 0.349 / 0.467 / 0.750; 9: 0.350 / 0.467 / 0.733; 10: 0.350 / 0.417 / 0.700; 11: 0.376 / 0.550 / 0.733; 12: 0.370 / 0.450 / 0.700; 13: 0.347 / 0.467 / 0.650; 14: 0.352 / 0.350 / 0.683; 15: 0.357 / 0.367 / 0.633
- 6h: 1: 0.378 / 0.535 / 0.872; 2: 0.354 / 0.496 / 0.903; 3: 0.358 / 0.504 / 0.903; 4: 0.357 / 0.504 / 0.886; 5: 0.356 / 0.479 / 0.894; 6: 0.356 / 0.510 / 0.842; 7: 0.360 / 0.529 / 0.836; 8: 0.348 / 0.521 / 0.825; 9: 0.352 / 0.504 / 0.836; 10: 0.358 / 0.507 / 0.817; 11: 0.355 / 0.504 / 0.814; 12: 0.359 / 0.499 / 0.806; 13: 0.344 / 0.473 / 0.783; 14: 0.353 / 0.445 / 0.806; 15: 0.349 / 0.437 / 0.781
- 24h: 1: 0.375 / 0.542 / 0.906; 2: 0.346 / 0.471 / 0.904; 3: 0.358 / 0.507 / 0.907; 4: 0.352 / 0.481 / 0.905; 5: 0.353 / 0.492 / 0.906; 6: 0.358 / 0.522 / 0.897; 7: 0.351 / 0.493 / 0.897; 8: 0.351 / 0.513 / 0.894; 9: 0.353 / 0.507 / 0.892; 10: 0.348 / 0.485 / 0.888; 11: 0.347 / 0.496 / 0.891; 12: 0.353 / 0.502 / 0.887; 13: 0.347 / 0.499 / 0.887; 14: 0.346 / 0.477 / 0.891; 15: 0.349 / 0.489 / 0.887
- 7d: 1: 0.376 / 0.529 / 0.893; 2: 0.359 / 0.484 / 0.903; 3: 0.365 / 0.509 / 0.902; 4: 0.359 / 0.489 / 0.902; 5: 0.363 / 0.501 / 0.902; 6: 0.363 / 0.507 / 0.907; 7: 0.361 / 0.502 / 0.900; 8: 0.359 / 0.500 / 0.900; 9: 0.360 / 0.502 / 0.906; 10: 0.358 / 0.496 / 0.899; 11: 0.358 / 0.496 / 0.899; 12: 0.359 / 0.503 / 0.899; 13: 0.358 / 0.502 / 0.898; 14: 0.360 / 0.505 / 0.899; 15: 0.358 / 0.497 / 0.898
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.495 / 0.900; 3: 0.369 / 0.506 / 0.900; 4: 0.366 / 0.498 / 0.900; 5: 0.367 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.899; 7: 0.365 / 0.503 / 0.899; 8: 0.365 / 0.503 / 0.899; 9: 0.365 / 0.506 / 0.899; 10: 0.364 / 0.501 / 0.899; 11: 0.364 / 0.504 / 0.899; 12: 0.363 / 0.502 / 0.899; 13: 0.364 / 0.505 / 0.899; 14: 0.363 / 0.502 / 0.899; 15: 0.363 / 0.499 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.054 (body 0.048, range 0.061); 'price stays where it was' would score 0.068; colour right 0.617; typical miss of the close 16.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.093 (body 0.054, range 0.132); 'price stays where it was' would score 0.105; colour right 0.482; typical miss of the close 9.4 bp; chain ended on the right side 0.348 of 23 chains; n=360
- 24h: match 0.126 (body 0.081, range 0.172); 'price stays where it was' would score 0.129; colour right 0.486; typical miss of the close 8.0 bp; chain ended on the right side 0.457 of 94 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.163); 'price stays where it was' would score 0.130; colour right 0.497; typical miss of the close 12.1 bp; chain ended on the right side 0.477 of 669 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.502; typical miss of the close 14.1 bp; chain ended on the right side 0.494 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.192 / 8.4; 3: 0.162 / 10.5; 4: 0.129 / 11.3; 5: 0.118 / 12.0; 6: 0.122 / 13.6; 7: 0.102 / 14.2; 8: 0.098 / 16.0; 9: 0.089 / 16.3; 10: 0.077 / 17.7; 11: 0.078 / 17.9; 12: 0.074 / 18.5; 13: 0.069 / 18.9; 14: 0.064 / 19.3; 15: 0.061 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 209915, probability skill vs chance 0.2348, widened contest next: False
  - now: threshold 0.8265, hit rate recent 0.9204 / long run 0.9371
    - 6h: 14 calls (57 a day), hit rate 0.786, chance 0.289, naive rule 0.481, lift 2.72x
    - 24h: 75 calls (75 a day), hit rate 0.933, chance 0.298, naive rule 0.533, lift 3.13x
    - 7d: 474 calls (68 a day), hit rate 0.937, chance 0.304, naive rule 0.532, lift 3.08x
    - 30d: 1983 calls (66 a day), hit rate 0.937, chance 0.303, naive rule 0.526, lift 3.09x
  - next: threshold 0.5882, hit rate recent 0.6525 / long run 0.6394
    - 6h: 14 calls (57 a day), hit rate 0.500, chance 0.289, lift 1.73x
    - 24h: 43 calls (43 a day), hit rate 0.628, chance 0.298, lift 2.11x
    - 7d: 669 calls (96 a day), hit rate 0.644, chance 0.304, lift 2.12x
    - 30d: 2971 calls (99 a day), hit rate 0.628, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.516; 0.35: 536, 0.541; 0.40: 509, 0.563; 0.45: 457, 0.608; 0.50: 397, 0.663; 0.55: 345, 0.716; 0.60: 297, 0.762; 0.65: 246, 0.800; 0.70: 192, 0.840; 0.75: 144, 0.879; 0.80: 98, 0.917; 0.85: 49, 0.947; 0.90: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.439; 0.35: 514, 0.481; 0.40: 421, 0.519; 0.45: 339, 0.554; 0.50: 249, 0.576; 0.55: 127, 0.612; 0.60: 31, 0.635; 0.65: 4, 0.700
- **K=5**: model 1797552000, labels learned 209913, probability skill vs chance 0.2307, widened contest next: False
  - now: threshold 0.701, hit rate recent 0.832 / long run 0.8355
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.171, naive rule 0.391, lift 3.65x
    - 24h: 51 calls (51 a day), hit rate 0.824, chance 0.187, naive rule 0.447, lift 4.40x
    - 7d: 407 calls (58 a day), hit rate 0.838, chance 0.197, naive rule 0.455, lift 4.26x
    - 30d: 1674 calls (56 a day), hit rate 0.831, chance 0.194, naive rule 0.442, lift 4.27x
  - next: threshold 0.4735, hit rate recent 0.5011 / long run 0.4875
    - 6h: 14 calls (57 a day), hit rate 0.500, chance 0.171, lift 2.92x
    - 24h: 46 calls (46 a day), hit rate 0.457, chance 0.187, lift 2.44x
    - 7d: 804 calls (115 a day), hit rate 0.478, chance 0.197, lift 2.43x
    - 30d: 2648 calls (88 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.439; 0.35: 377, 0.478; 0.40: 312, 0.539; 0.45: 252, 0.598; 0.50: 195, 0.651; 0.55: 146, 0.704; 0.60: 113, 0.746; 0.65: 84, 0.784; 0.70: 54, 0.836; 0.75: 24, 0.866; 0.80: 1, 0.972
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 356, 0.400; 0.35: 268, 0.439; 0.40: 174, 0.474; 0.45: 79, 0.498; 0.50: 21, 0.547; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 209910, probability skill vs chance 0.2135, widened contest next: True
  - now: threshold 0.5735, hit rate recent 0.6841 / long run 0.7199
    - 6h: 9 calls (37 a day), hit rate 0.556, chance 0.107, naive rule 0.316, lift 5.19x
    - 24h: 49 calls (49 a day), hit rate 0.653, chance 0.121, naive rule 0.379, lift 5.40x
    - 7d: 378 calls (54 a day), hit rate 0.725, chance 0.124, naive rule 0.382, lift 5.85x
    - 30d: 1577 calls (53 a day), hit rate 0.718, chance 0.127, naive rule 0.379, lift 5.66x
  - next: threshold 0.3799, hit rate recent 0.4032 / long run 0.4184
    - 6h: 16 calls (66 a day), hit rate 0.312, chance 0.107, lift 2.92x
    - 24h: 51 calls (51 a day), hit rate 0.412, chance 0.121, lift 3.40x
    - 7d: 365 calls (52 a day), hit rate 0.425, chance 0.124, lift 3.43x
    - 30d: 1983 calls (66 a day), hit rate 0.406, chance 0.127, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.418; 0.35: 224, 0.472; 0.40: 167, 0.534; 0.45: 122, 0.589; 0.50: 91, 0.634; 0.55: 68, 0.680; 0.60: 47, 0.727; 0.65: 28, 0.760; 0.70: 11, 0.787; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.362; 0.35: 97, 0.391; 0.40: 34, 0.413; 0.45: 8, 0.470; 0.50: 1, 0.472
- **K=13**: model 1798156800, labels learned 209905, probability skill vs chance 0.178, widened contest next: True
  - now: threshold 0.4717, hit rate recent 0.5387 / long run 0.5766
    - 6h: 11 calls (46 a day), hit rate 0.455, chance 0.065, naive rule 0.269, lift 6.97x
    - 24h: 54 calls (55 a day), hit rate 0.537, chance 0.071, naive rule 0.297, lift 7.58x
    - 7d: 397 calls (57 a day), hit rate 0.574, chance 0.078, naive rule 0.331, lift 7.34x
    - 30d: 1560 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.328, lift 7.07x
  - next: threshold 0.3097, hit rate recent 0.3298 / long run 0.3316
    - 6h: 14 calls (58 a day), hit rate 0.357, chance 0.065, lift 5.48x
    - 24h: 46 calls (46 a day), hit rate 0.283, chance 0.071, lift 3.99x
    - 7d: 328 calls (47 a day), hit rate 0.338, chance 0.078, lift 4.32x
    - 30d: 1654 calls (55 a day), hit rate 0.320, chance 0.082, lift 3.92x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.398; 0.35: 113, 0.465; 0.40: 81, 0.513; 0.45: 60, 0.558; 0.50: 42, 0.594; 0.55: 27, 0.631; 0.60: 13, 0.656; 0.65: 3, 0.663; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.349; 0.40: 5, 0.354; 0.45: 1, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 14.594 | -0.13% | 0.833 | 0.467 | 0.256 | 0.317 | 0.194 |
| 6h | 11.255 | 1.78% | 0.875 | 0.494 | 0.251 | 0.482 | 0.362 |
| 24h | 13.108 | 2.75% | 0.901 | 0.504 | 0.250 | 0.505 | 0.431 |
| 7d | 19.949 | 2.90% | 0.899 | 0.494 | 0.250 | 0.512 | 0.502 |
| 30d | 24.085 | 3.63% | 0.900 | 0.500 | 0.250 | 0.515 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 14.575 | 14.515 | 14.522 | 14.549 | 14.835 | 14.930 | 14.677 | 14.496 | 14.534 | 14.594 |
| 6h | 11.459 | 11.370 | 11.350 | 11.265 | 11.641 | 11.894 | 11.247 | 11.205 | 11.222 | 11.255 |
| 24h | 13.478 | 13.278 | 13.217 | 13.135 | 13.581 | 13.633 | 13.094 | 13.081 | 13.092 | 13.108 |
| 7d | 20.545 | 20.148 | 20.165 | 19.999 | 20.548 | 20.259 | 19.939 | 19.895 | 19.912 | 19.949 |
| 30d | 24.991 | 24.354 | 24.334 | 24.122 | 24.723 | 24.596 | 24.072 | 24.024 | 24.043 | 24.085 |

## Next candle

- candle starting 2026-12-26 22:41 UTC, last close 1571.11
- P(up) 0.4659, return quantiles (bp): {'05': -7.495, '10': -5.957, '25': -3.504, '40': -1.529, '50': -0.301, '60': 0.605, '75': 2.535, '90': 5.634, '95': 7.88}
- changepoint probability 0.0492, regime age 60.8 min
- agent weights: empirical 0.026, ewma 0.088, garch 0.102, har 0.191, bocpd 0.010, hmm 0.005, online_qr 0.251, lgbm 0.327

## Learning log

- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- HMM volatility states (sd, bp per minute): [5.17, 11.27, 30.61], current probabilities: [0.911, 0.085, 0.004]
- live generator: {'versions': 60, 'latest_effective': '2026-12-26 22:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.46, 'l_abs': 0.681, 'l_hi': 0.758, 'l_lo': 0.71, 'b05': 0.752, 'b25': 0.729, 'b75': 0.641, 'b95': 0.732}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.5, 1.6], [1.4, 1.6], [1.5, 1.6]], 'cone_width': [1.64, 2.012, 2.423, 2.826, 4.104, 4.441, 5.154, 5.477, 6.267, 6.456, 7.467, 8.436, 7.78, 8.918]}
- calibration offsets (in sigma): {'05': 0.08, '10': 0.0, '25': -0.05, '40': -0.03, '50': -0.01, '60': -0.04, '75': -0.04, '90': -0.04, '95': -0.06}
