# ETH-USD 60s candle generator - report

- generated: 2026-12-26 07:21 UTC
- last closed candle: 2026-12-26 07:20 UTC (staleness 1.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.479 (664) [0.453, 0.503] | 0.496 (2869) [0.484, 0.508] | 0.509 (11022) [0.501, 0.518] | 0.509 (8050) [0.499, 0.519] | 0.483 (29) | 0.500 | flat -0.023 (noise 0.027) |
| colour_clear | 0.549 (774) | 0.533 (5152) [0.523, 0.542] | 0.543 (23026) [0.537, 0.549] | 0.531 (89931) [0.527, 0.535] | 0.544 (65693) [0.540, 0.547] | 0.554 (211) | 0.500 | flat -0.015 (noise 0.010) |
| colour_confident | 0.586 (152) | 0.603 (928) [0.581, 0.628] | 0.582 (4099) [0.569, 0.595] | 0.583 (12170) [0.576, 0.591] | 0.583 (12170) [0.576, 0.591] | 0.656 (61) | 0.500 | flat +0.007 (noise 0.022) |
| colour_next | 0.534 (1432) | 0.529 (9911) [0.525, 0.533] | 0.531 (42902) [0.528, 0.535] | 0.523 (164428) [0.520, 0.525] | 0.531 (120079) [0.528, 0.533] | 0.557 (438) | 0.500 | flat -0.007 (noise 0.007) |
| colour_path | 0.497 (20048) | 0.501 (138677) [0.498, 0.503] | 0.502 (600551) [0.500, 0.503] | 0.501 (2301915) [0.501, 0.502] | 0.502 (1681029) [0.501, 0.502] | 0.497 (6132) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.660 (50) | 0.642 (190) [0.593, 0.702] | 0.607 (1026) [0.582, 0.632] | 0.613 (3192) [0.599, 0.627] | 0.613 (3192) [0.599, 0.627] | 0.667 (18) | 0.500 | flat +0.027 (noise 0.044) |
| reversal_k13_next | 0.309 (42) | 0.348 (328) [0.302, 0.396] | 0.320 (1654) [0.300, 0.341] | 0.318 (7224) [0.310, 0.327] | 0.326 (5119) [0.316, 0.336] | 0.167 (12) | 0.079 | flat +0.007 (noise 0.037) |
| reversal_k13_now | 0.525 (59) | 0.582 (383) [0.535, 0.638] | 0.578 (1555) [0.556, 0.601] | 0.577 (5931) [0.566, 0.588] | 0.576 (4459) [0.563, 0.589] | 0.467 (15) | 0.079 | flat -0.034 (noise 0.036) |
| reversal_k3_next | 0.698 (53) | 0.651 (716) [0.627, 0.676] | 0.627 (3048) [0.614, 0.640] | 0.600 (10536) [0.593, 0.607] | 0.604 (8096) [0.596, 0.613] | 0.667 (9) | 0.297 | flat +0.044 (noise 0.026) |
| reversal_k3_now | 0.940 (83) | 0.941 (442) [0.925, 0.955] | 0.938 (1955) [0.928, 0.946] | 0.935 (6835) [0.931, 0.940] | 0.933 (5072) [0.928, 0.939] | 0.947 (19) | 0.296 | flat -0.000 (noise 0.016) |
| reversal_k5_next | 0.474 (57) | 0.485 (850) [0.456, 0.527] | 0.485 (2667) [0.469, 0.502] | 0.486 (8928) [0.477, 0.495] | 0.483 (6938) [0.473, 0.494] | 0.375 (16) | 0.190 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.850 (60) | 0.845 (413) [0.820, 0.869] | 0.834 (1683) [0.816, 0.851] | 0.821 (6361) [0.812, 0.829] | 0.815 (4750) [0.805, 0.824] | 0.765 (17) | 0.190 | flat -0.011 (noise 0.026) |
| reversal_k8_next | 0.372 (51) | 0.430 (356) [0.404, 0.457] | 0.407 (2001) [0.391, 0.424] | 0.400 (8624) [0.392, 0.409] | 0.402 (6518) [0.393, 0.412] | 0.562 (16) | 0.122 | flat +0.007 (noise 0.034) |
| reversal_k8_now | 0.710 (62) | 0.742 (368) [0.691, 0.797] | 0.720 (1584) [0.699, 0.740] | 0.701 (6093) [0.691, 0.712] | 0.697 (4506) [0.685, 0.709] | 0.643 (14) | 0.123 | flat -0.004 (noise 0.035) |
| overall | 0.503 (22043) | 0.505 (153108) [0.503, 0.508] | 0.506 (662469) [0.505, 0.508] | 0.505 (2537897) [0.504, 0.505] | 0.506 (1854616) [0.505, 0.506] | 0.502 (6717) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07324, 0.104] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.07324, 'calls_per_day': 144.9, 'win_rate': 0.5965}, {'threshold': 0.104, 'calls_per_day': 36.0, 'win_rate': 0.6211}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42899, 'rate': 0.5316}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15024 | 0.373 | 0.533 (14826) | 0.571 (1798) | 0.777 (2562) |
| volatility: normal | 15023 | 0.383 | 0.529 (14966) | 0.610 (1407) | 0.787 (2383) |
| volatility: wild | 15024 | 0.388 | 0.533 (14982) | 0.570 (1123) | 0.771 (2136) |
| session: Asia 00-08 | 15320 | 0.381 | 0.528 (15258) | 0.585 (1534) | 0.782 (2397) |
| session: Europe 08-13 | 9300 | 0.383 | 0.541 (9260) | 0.599 (923) | 0.769 (1511) |
| session: US 13-21 | 14871 | 0.384 | 0.534 (14693) | 0.587 (1361) | 0.776 (2361) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5563) | 0.537 (510) | 0.791 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.362 | 0.363 | 0.234 | 0.234 | 0.533 | 0.253 | 0.472 | 1.593 |
| 6h | 360 | 0.369 | 0.364 | 0.262 | 0.293 | 0.546 | 0.258 | 0.479 | 1.373 |
| 24h | 1440 | 0.377 | 0.368 | 0.277 | 0.304 | 0.541 | 0.269 | 0.485 | 1.343 |
| 7d | 10080 | 0.372 | 0.367 | 0.290 | 0.323 | 0.530 | 0.259 | 0.485 | 1.237 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.532 | 0.264 | 0.498 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.362 / 0.533 / 0.933; 2: 0.329 / 0.450 / 0.950; 3: 0.330 / 0.450 / 0.967; 4: 0.339 / 0.483 / 0.967; 5: 0.339 / 0.533 / 1.000; 6: 0.353 / 0.400 / 1.000; 7: 0.340 / 0.517 / 1.000; 8: 0.345 / 0.517 / 1.000; 9: 0.340 / 0.467 / 1.000; 10: 0.332 / 0.450 / 1.000; 11: 0.321 / 0.400 / 1.000; 12: 0.347 / 0.483 / 1.000; 13: 0.357 / 0.567 / 1.000; 14: 0.316 / 0.400 / 1.000; 15: 0.345 / 0.450 / 1.000
- 6h: 1: 0.369 / 0.546 / 0.931; 2: 0.339 / 0.457 / 0.942; 3: 0.350 / 0.510 / 0.958; 4: 0.350 / 0.474 / 0.944; 5: 0.342 / 0.465 / 0.972; 6: 0.357 / 0.513 / 0.961; 7: 0.334 / 0.457 / 0.947; 8: 0.356 / 0.535 / 0.933; 9: 0.354 / 0.521 / 0.922; 10: 0.344 / 0.496 / 0.917; 11: 0.347 / 0.518 / 0.914; 12: 0.354 / 0.532 / 0.914; 13: 0.354 / 0.546 / 0.911; 14: 0.348 / 0.526 / 0.906; 15: 0.351 / 0.518 / 0.925
- 24h: 1: 0.377 / 0.541 / 0.904; 2: 0.353 / 0.468 / 0.905; 3: 0.359 / 0.511 / 0.904; 4: 0.355 / 0.479 / 0.898; 5: 0.357 / 0.491 / 0.900; 6: 0.359 / 0.505 / 0.899; 7: 0.352 / 0.491 / 0.896; 8: 0.360 / 0.525 / 0.892; 9: 0.348 / 0.475 / 0.892; 10: 0.353 / 0.507 / 0.886; 11: 0.352 / 0.493 / 0.882; 12: 0.353 / 0.495 / 0.877; 13: 0.357 / 0.518 / 0.877; 14: 0.351 / 0.493 / 0.876; 15: 0.355 / 0.500 / 0.874
- 7d: 1: 0.372 / 0.530 / 0.889; 2: 0.356 / 0.486 / 0.900; 3: 0.360 / 0.509 / 0.900; 4: 0.355 / 0.490 / 0.900; 5: 0.359 / 0.503 / 0.900; 6: 0.360 / 0.507 / 0.913; 7: 0.357 / 0.504 / 0.899; 8: 0.356 / 0.502 / 0.899; 9: 0.357 / 0.505 / 0.911; 10: 0.353 / 0.494 / 0.899; 11: 0.355 / 0.497 / 0.898; 12: 0.355 / 0.504 / 0.898; 13: 0.355 / 0.504 / 0.898; 14: 0.356 / 0.506 / 0.898; 15: 0.355 / 0.498 / 0.898
- 30d: 1: 0.381 / 0.532 / 0.895; 2: 0.367 / 0.495 / 0.900; 3: 0.369 / 0.506 / 0.900; 4: 0.366 / 0.498 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.499 / 0.900; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.364 / 0.504 / 0.900; 12: 0.364 / 0.502 / 0.900; 13: 0.364 / 0.506 / 0.899; 14: 0.363 / 0.502 / 0.899; 15: 0.364 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.180 (body 0.088, range 0.271); 'price stays where it was' would score 0.244; colour right 0.483; typical miss of the close 4.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.138 (body 0.086, range 0.189); 'price stays where it was' would score 0.145; colour right 0.482; typical miss of the close 6.7 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.130 (body 0.085, range 0.175); 'price stays where it was' would score 0.125; colour right 0.489; typical miss of the close 10.1 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.120 (body 0.079, range 0.161); 'price stays where it was' would score 0.130; colour right 0.498; typical miss of the close 12.4 bp; chain ended on the right side 0.483 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.134; colour right 0.502; typical miss of the close 14.1 bp; chain ended on the right side 0.495 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.8; 2: 0.192 / 8.5; 3: 0.163 / 10.6; 4: 0.129 / 11.4; 5: 0.118 / 12.1; 6: 0.122 / 13.6; 7: 0.104 / 14.2; 8: 0.099 / 16.0; 9: 0.090 / 16.4; 10: 0.077 / 17.7; 11: 0.078 / 17.9; 12: 0.074 / 18.5; 13: 0.070 / 18.9; 14: 0.064 / 19.4; 15: 0.062 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 208994, probability skill vs chance 0.2427, widened contest next: False
  - now: threshold 0.8242, hit rate recent 0.9367 / long run 0.9382
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.321, naive rule 0.579, lift 2.90x
    - 24h: 74 calls (74 a day), hit rate 0.919, chance 0.309, naive rule 0.553, lift 2.97x
    - 7d: 449 calls (64 a day), hit rate 0.940, chance 0.315, naive rule 0.555, lift 2.98x
    - 30d: 1963 calls (65 a day), hit rate 0.937, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5883, hit rate recent 0.6919 / long run 0.6407
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.321, lift 1.95x
    - 24h: 41 calls (41 a day), hit rate 0.634, chance 0.309, lift 2.05x
    - 7d: 703 calls (100 a day), hit rate 0.646, chance 0.315, lift 2.05x
    - 30d: 3010 calls (100 a day), hit rate 0.629, chance 0.304, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.542; 0.40: 508, 0.565; 0.45: 458, 0.609; 0.50: 397, 0.665; 0.55: 345, 0.719; 0.60: 297, 0.764; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 144, 0.879; 0.80: 98, 0.918; 0.85: 48, 0.948; 0.90: 2, 0.942
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.441; 0.35: 513, 0.483; 0.40: 420, 0.521; 0.45: 338, 0.556; 0.50: 247, 0.578; 0.55: 125, 0.614; 0.60: 30, 0.634; 0.65: 4, 0.703
- **K=5**: model 1797552000, labels learned 208992, probability skill vs chance 0.2362, widened contest next: False
  - now: threshold 0.7017, hit rate recent 0.8365 / long run 0.8346
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.205, naive rule 0.507, lift 3.67x
    - 24h: 58 calls (58 a day), hit rate 0.828, chance 0.199, naive rule 0.497, lift 4.16x
    - 7d: 413 calls (59 a day), hit rate 0.840, chance 0.209, naive rule 0.488, lift 4.03x
    - 30d: 1684 calls (56 a day), hit rate 0.832, chance 0.195, naive rule 0.444, lift 4.27x
  - next: threshold 0.4738, hit rate recent 0.4965 / long run 0.4861
    - 6h: 14 calls (57 a day), hit rate 0.357, chance 0.205, lift 1.75x
    - 24h: 51 calls (51 a day), hit rate 0.471, chance 0.199, lift 2.36x
    - 7d: 838 calls (120 a day), hit rate 0.481, chance 0.209, lift 2.31x
    - 30d: 2662 calls (89 a day), hit rate 0.484, chance 0.195, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.440; 0.35: 377, 0.480; 0.40: 312, 0.540; 0.45: 251, 0.600; 0.50: 195, 0.653; 0.55: 146, 0.706; 0.60: 114, 0.747; 0.65: 84, 0.784; 0.70: 55, 0.837; 0.75: 24, 0.867; 0.80: 1, 0.974
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 355, 0.402; 0.35: 268, 0.441; 0.40: 174, 0.475; 0.45: 78, 0.500; 0.50: 21, 0.547; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 208989, probability skill vs chance 0.2219, widened contest next: False
  - now: threshold 0.5731, hit rate recent 0.7065 / long run 0.7225
    - 6h: 10 calls (41 a day), hit rate 0.700, chance 0.139, naive rule 0.463, lift 5.04x
    - 24h: 54 calls (54 a day), hit rate 0.685, chance 0.128, naive rule 0.431, lift 5.37x
    - 7d: 370 calls (53 a day), hit rate 0.735, chance 0.136, naive rule 0.426, lift 5.42x
    - 30d: 1585 calls (53 a day), hit rate 0.718, chance 0.127, naive rule 0.380, lift 5.66x
  - next: threshold 0.3794, hit rate recent 0.4545 / long run 0.4223
    - 6h: 13 calls (54 a day), hit rate 0.538, chance 0.139, lift 3.87x
    - 24h: 46 calls (46 a day), hit rate 0.457, chance 0.128, lift 3.57x
    - 7d: 364 calls (52 a day), hit rate 0.429, chance 0.136, lift 3.16x
    - 30d: 1984 calls (66 a day), hit rate 0.408, chance 0.127, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.418; 0.35: 224, 0.471; 0.40: 167, 0.535; 0.45: 122, 0.588; 0.50: 91, 0.632; 0.55: 69, 0.679; 0.60: 48, 0.726; 0.65: 28, 0.763; 0.70: 11, 0.789; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.361; 0.35: 96, 0.393; 0.40: 34, 0.418; 0.45: 8, 0.473; 0.50: 1, 0.487
- **K=13**: model 1798156800, labels learned 208984, probability skill vs chance 0.1702, widened contest next: True
  - now: threshold 0.4512, hit rate recent 0.5243 / long run 0.5775
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.065, naive rule 0.278, lift 8.34x
    - 24h: 54 calls (55 a day), hit rate 0.519, chance 0.078, naive rule 0.358, lift 6.62x
    - 7d: 387 calls (55 a day), hit rate 0.574, chance 0.088, naive rule 0.388, lift 6.49x
    - 30d: 1558 calls (52 a day), hit rate 0.576, chance 0.082, naive rule 0.328, lift 7.05x
  - next: threshold 0.3109, hit rate recent 0.3251 / long run 0.3315
    - 6h: 11 calls (46 a day), hit rate 0.182, chance 0.065, lift 2.78x
    - 24h: 41 calls (41 a day), hit rate 0.268, chance 0.078, lift 3.43x
    - 7d: 325 calls (47 a day), hit rate 0.338, chance 0.088, lift 3.83x
    - 30d: 1645 calls (55 a day), hit rate 0.319, chance 0.082, lift 3.90x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.398; 0.35: 114, 0.465; 0.40: 81, 0.514; 0.45: 60, 0.558; 0.50: 42, 0.595; 0.55: 27, 0.632; 0.60: 13, 0.650; 0.65: 3, 0.659; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.314; 0.35: 22, 0.351; 0.40: 5, 0.365; 0.45: 1, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 8.985 | 12.47% | 0.933 | 0.583 | 0.247 | 0.567 | 0.022 |
| 6h | 15.076 | 3.80% | 0.917 | 0.531 | 0.248 | 0.546 | 0.538 |
| 24h | 18.319 | 2.83% | 0.908 | 0.510 | 0.250 | 0.513 | 0.474 |
| 7d | 20.280 | 3.33% | 0.900 | 0.500 | 0.250 | 0.514 | 0.496 |
| 30d | 24.162 | 3.65% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 10.266 | 8.989 | 9.275 | 9.023 | 9.348 | 10.119 | 9.089 | 8.998 | 9.082 | 8.985 |
| 6h | 15.671 | 15.266 | 15.177 | 15.105 | 15.602 | 15.499 | 15.097 | 15.095 | 15.093 | 15.076 |
| 24h | 18.852 | 18.538 | 18.444 | 18.333 | 18.889 | 18.611 | 18.289 | 18.315 | 18.299 | 18.319 |
| 7d | 20.979 | 20.512 | 20.566 | 20.320 | 20.920 | 20.622 | 20.251 | 20.199 | 20.245 | 20.280 |
| 30d | 25.078 | 24.433 | 24.412 | 24.199 | 24.799 | 24.665 | 24.149 | 24.101 | 24.120 | 24.162 |

## Next candle

- candle starting 2026-12-26 07:20 UTC, last close 1559.08
- P(up) 0.4605, return quantiles (bp): {'05': -5.461, '10': -4.228, '25': -2.2, '40': -0.802, '50': -0.304, '60': 0.483, '75': 1.899, '90': 4.066, '95': 5.837}
- changepoint probability 0.058, regime age 143.2 min
- agent weights: empirical 0.008, ewma 0.066, garch 0.119, har 0.230, bocpd 0.009, hmm 0.021, online_qr 0.270, lgbm 0.277

## Learning log

- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.44, 11.8, 31.35], current probabilities: [0.968, 0.03, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-26 07:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.44, 'l_abs': 0.706, 'l_hi': 0.787, 'l_lo': 0.752, 'b05': 0.737, 'b25': 0.71, 'b75': 0.69, 'b95': 0.766}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.242, 1.435, 1.91, 1.823, 2.125, 2.542, 2.834, 3.135, 3.587, 4.336, 4.723, 5.23, 5.439, 6.234]}
- calibration offsets (in sigma): {'05': 0.1095, '10': 0.059, '25': 0.0275, '40': 0.026, '50': -0.055, '60': -0.066, '75': -0.0775, '90': -0.129, '95': -0.1095}
