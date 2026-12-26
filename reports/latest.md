# ETH-USD 60s candle generator - report

- generated: 2026-12-26 18:58 UTC
- last closed candle: 2026-12-26 18:58 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.479 (664) [0.453, 0.503] | 0.496 (2869) [0.484, 0.508] | 0.509 (11022) [0.501, 0.518] | 0.509 (8050) [0.499, 0.519] | 0.493 (73) | 0.500 | flat -0.023 (noise 0.027) |
| colour_clear | 0.549 (774) | 0.533 (5152) [0.523, 0.542] | 0.543 (23026) [0.537, 0.549] | 0.531 (89931) [0.527, 0.535] | 0.544 (65693) [0.540, 0.547] | 0.551 (595) | 0.500 | flat -0.015 (noise 0.010) |
| colour_confident | 0.586 (152) | 0.603 (928) [0.581, 0.628] | 0.582 (4099) [0.569, 0.595] | 0.583 (12170) [0.576, 0.591] | 0.583 (12170) [0.576, 0.591] | 0.707 (140) | 0.500 | flat +0.007 (noise 0.022) |
| colour_next | 0.534 (1432) | 0.529 (9911) [0.525, 0.533] | 0.531 (42902) [0.528, 0.535] | 0.523 (164428) [0.520, 0.525] | 0.531 (120079) [0.528, 0.533] | 0.545 (1130) | 0.500 | flat -0.007 (noise 0.007) |
| colour_path | 0.497 (20048) | 0.501 (138677) [0.498, 0.503] | 0.502 (600551) [0.500, 0.503] | 0.501 (2301915) [0.501, 0.502] | 0.502 (1681029) [0.501, 0.502] | 0.497 (15820) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.660 (50) | 0.642 (190) [0.593, 0.702] | 0.607 (1026) [0.582, 0.632] | 0.613 (3192) [0.599, 0.627] | 0.613 (3192) [0.599, 0.627] | 0.750 (36) | 0.500 | flat +0.027 (noise 0.044) |
| reversal_k13_next | 0.309 (42) | 0.348 (328) [0.302, 0.396] | 0.320 (1654) [0.300, 0.341] | 0.318 (7224) [0.310, 0.327] | 0.326 (5119) [0.316, 0.336] | 0.294 (34) | 0.079 | flat +0.007 (noise 0.037) |
| reversal_k13_now | 0.525 (59) | 0.582 (383) [0.535, 0.638] | 0.578 (1555) [0.556, 0.601] | 0.577 (5931) [0.566, 0.588] | 0.576 (4459) [0.563, 0.589] | 0.565 (46) | 0.079 | flat -0.034 (noise 0.036) |
| reversal_k3_next | 0.698 (53) | 0.651 (716) [0.627, 0.676] | 0.627 (3048) [0.614, 0.640] | 0.600 (10536) [0.593, 0.607] | 0.604 (8096) [0.596, 0.613] | 0.667 (33) | 0.297 | flat +0.044 (noise 0.026) |
| reversal_k3_now | 0.940 (83) | 0.941 (442) [0.925, 0.955] | 0.938 (1955) [0.928, 0.946] | 0.935 (6835) [0.931, 0.940] | 0.933 (5072) [0.928, 0.939] | 0.939 (65) | 0.296 | flat -0.000 (noise 0.016) |
| reversal_k5_next | 0.474 (57) | 0.485 (850) [0.456, 0.527] | 0.485 (2667) [0.469, 0.502] | 0.486 (8928) [0.477, 0.495] | 0.483 (6938) [0.473, 0.494] | 0.486 (37) | 0.190 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.850 (60) | 0.845 (413) [0.820, 0.869] | 0.834 (1683) [0.816, 0.851] | 0.821 (6361) [0.812, 0.829] | 0.815 (4750) [0.805, 0.824] | 0.867 (45) | 0.190 | flat -0.011 (noise 0.026) |
| reversal_k8_next | 0.372 (51) | 0.430 (356) [0.404, 0.457] | 0.407 (2001) [0.391, 0.424] | 0.400 (8624) [0.392, 0.409] | 0.402 (6518) [0.393, 0.412] | 0.474 (38) | 0.122 | flat +0.007 (noise 0.034) |
| reversal_k8_now | 0.710 (62) | 0.742 (368) [0.691, 0.797] | 0.720 (1584) [0.699, 0.740] | 0.701 (6093) [0.691, 0.712] | 0.697 (4506) [0.685, 0.709] | 0.707 (41) | 0.123 | flat -0.004 (noise 0.035) |
| overall | 0.503 (22043) | 0.505 (153108) [0.503, 0.508] | 0.506 (662469) [0.505, 0.508] | 0.505 (2537897) [0.504, 0.505] | 0.506 (1854616) [0.505, 0.506] | 0.504 (17362) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07329, 0.1036] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.53, 'levels': [{'threshold': 0.07329, 'calls_per_day': 143.5, 'win_rate': 0.6112}, {'threshold': 0.1036, 'calls_per_day': 35.3, 'win_rate': 0.6574}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42899, 'rate': 0.5309}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15257 | 0.374 | 0.534 (15056) | 0.579 (1826) | 0.780 (2623) |
| volatility: normal | 15256 | 0.382 | 0.529 (15196) | 0.610 (1437) | 0.786 (2418) |
| volatility: wild | 15256 | 0.388 | 0.533 (15214) | 0.567 (1144) | 0.771 (2172) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15298) | 0.585 (1541) | 0.783 (2408) |
| session: Europe 08-13 | 9600 | 0.383 | 0.541 (9557) | 0.603 (956) | 0.773 (1563) |
| session: US 13-21 | 15229 | 0.384 | 0.535 (15048) | 0.594 (1400) | 0.775 (2430) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5563) | 0.537 (510) | 0.791 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.408 | 0.405 | 0.296 | 0.296 | 0.492 | 0.290 | 0.526 | 1.009 |
| 6h | 360 | 0.390 | 0.378 | 0.266 | 0.289 | 0.566 | 0.285 | 0.496 | 1.126 |
| 24h | 1440 | 0.377 | 0.369 | 0.275 | 0.297 | 0.546 | 0.272 | 0.482 | 1.190 |
| 7d | 10080 | 0.376 | 0.371 | 0.281 | 0.315 | 0.529 | 0.262 | 0.490 | 1.237 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.408 / 0.492 / 0.883; 2: 0.379 / 0.492 / 0.950; 3: 0.377 / 0.542 / 0.917; 4: 0.376 / 0.542 / 0.867; 5: 0.371 / 0.492 / 0.900; 6: 0.375 / 0.542 / 0.867; 7: 0.390 / 0.576 / 0.867; 8: 0.366 / 0.559 / 0.850; 9: 0.372 / 0.576 / 0.867; 10: 0.384 / 0.508 / 0.850; 11: 0.359 / 0.525 / 0.833; 12: 0.378 / 0.525 / 0.833; 13: 0.345 / 0.458 / 0.800; 14: 0.375 / 0.508 / 0.817; 15: 0.343 / 0.475 / 0.800
- 6h: 1: 0.390 / 0.566 / 0.894; 2: 0.359 / 0.487 / 0.942; 3: 0.361 / 0.529 / 0.928; 4: 0.352 / 0.487 / 0.922; 5: 0.356 / 0.507 / 0.917; 6: 0.364 / 0.563 / 0.922; 7: 0.369 / 0.532 / 0.917; 8: 0.345 / 0.504 / 0.933; 9: 0.354 / 0.513 / 0.939; 10: 0.359 / 0.501 / 0.936; 11: 0.345 / 0.499 / 0.931; 12: 0.358 / 0.501 / 0.922; 13: 0.344 / 0.482 / 0.922; 14: 0.358 / 0.499 / 0.928; 15: 0.356 / 0.515 / 0.939
- 24h: 1: 0.377 / 0.546 / 0.908; 2: 0.346 / 0.459 / 0.899; 3: 0.360 / 0.519 / 0.896; 4: 0.351 / 0.474 / 0.897; 5: 0.354 / 0.492 / 0.898; 6: 0.359 / 0.523 / 0.899; 7: 0.350 / 0.487 / 0.899; 8: 0.354 / 0.517 / 0.900; 9: 0.350 / 0.489 / 0.898; 10: 0.349 / 0.492 / 0.899; 11: 0.347 / 0.496 / 0.901; 12: 0.351 / 0.502 / 0.901; 13: 0.350 / 0.505 / 0.899; 14: 0.348 / 0.493 / 0.900; 15: 0.351 / 0.501 / 0.900
- 7d: 1: 0.376 / 0.529 / 0.894; 2: 0.359 / 0.485 / 0.906; 3: 0.365 / 0.509 / 0.905; 4: 0.359 / 0.489 / 0.905; 5: 0.363 / 0.502 / 0.905; 6: 0.364 / 0.507 / 0.912; 7: 0.361 / 0.503 / 0.905; 8: 0.360 / 0.501 / 0.905; 9: 0.360 / 0.504 / 0.911; 10: 0.358 / 0.495 / 0.905; 11: 0.359 / 0.496 / 0.905; 12: 0.359 / 0.504 / 0.905; 13: 0.359 / 0.503 / 0.905; 14: 0.361 / 0.507 / 0.905; 15: 0.359 / 0.498 / 0.905
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.900; 3: 0.369 / 0.506 / 0.900; 4: 0.366 / 0.498 / 0.900; 5: 0.367 / 0.501 / 0.900; 6: 0.366 / 0.500 / 0.900; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.364 / 0.504 / 0.900; 12: 0.364 / 0.502 / 0.900; 13: 0.364 / 0.505 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.094 (body 0.053, range 0.136); 'price stays where it was' would score 0.120; colour right 0.441; typical miss of the close 10.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.146 (body 0.094, range 0.198); 'price stays where it was' would score 0.141; colour right 0.468; typical miss of the close 6.7 bp; chain ended on the right side 0.478 of 23 chains; n=360
- 24h: match 0.136 (body 0.089, range 0.182); 'price stays where it was' would score 0.134; colour right 0.481; typical miss of the close 7.4 bp; chain ended on the right side 0.500 of 94 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.131; colour right 0.497; typical miss of the close 12.1 bp; chain ended on the right side 0.484 of 669 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.502; typical miss of the close 14.1 bp; chain ended on the right side 0.495 of 2867 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.192 / 8.4; 3: 0.162 / 10.5; 4: 0.129 / 11.3; 5: 0.118 / 12.1; 6: 0.122 / 13.5; 7: 0.103 / 14.2; 8: 0.099 / 16.0; 9: 0.089 / 16.3; 10: 0.077 / 17.6; 11: 0.079 / 17.9; 12: 0.074 / 18.5; 13: 0.070 / 18.9; 14: 0.064 / 19.3; 15: 0.062 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 209692, probability skill vs chance 0.2402, widened contest next: False
  - now: threshold 0.8265, hit rate recent 0.9252 / long run 0.9378
    - 6h: 24 calls (97 a day), hit rate 0.875, chance 0.273, naive rule 0.487, lift 3.20x
    - 24h: 74 calls (74 a day), hit rate 0.946, chance 0.300, naive rule 0.541, lift 3.15x
    - 7d: 471 calls (67 a day), hit rate 0.938, chance 0.304, naive rule 0.533, lift 3.08x
    - 30d: 1984 calls (66 a day), hit rate 0.938, chance 0.303, naive rule 0.526, lift 3.09x
  - next: threshold 0.5882, hit rate recent 0.6802 / long run 0.6417
    - 6h: 9 calls (37 a day), hit rate 0.556, chance 0.273, lift 2.03x
    - 24h: 38 calls (38 a day), hit rate 0.711, chance 0.300, lift 2.37x
    - 7d: 675 calls (96 a day), hit rate 0.646, chance 0.304, lift 2.12x
    - 30d: 2974 calls (99 a day), hit rate 0.627, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.516; 0.35: 536, 0.541; 0.40: 509, 0.564; 0.45: 457, 0.609; 0.50: 397, 0.664; 0.55: 345, 0.717; 0.60: 297, 0.762; 0.65: 246, 0.801; 0.70: 192, 0.840; 0.75: 144, 0.878; 0.80: 98, 0.917; 0.85: 49, 0.947; 0.90: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.440; 0.35: 514, 0.481; 0.40: 421, 0.520; 0.45: 338, 0.554; 0.50: 248, 0.577; 0.55: 126, 0.612; 0.60: 31, 0.635; 0.65: 4, 0.700
- **K=5**: model 1797552000, labels learned 209690, probability skill vs chance 0.2372, widened contest next: False
  - now: threshold 0.701, hit rate recent 0.868 / long run 0.8389
    - 6h: 14 calls (57 a day), hit rate 0.857, chance 0.180, naive rule 0.404, lift 4.76x
    - 24h: 53 calls (53 a day), hit rate 0.868, chance 0.193, naive rule 0.471, lift 4.50x
    - 7d: 410 calls (59 a day), hit rate 0.841, chance 0.198, naive rule 0.456, lift 4.26x
    - 30d: 1680 calls (56 a day), hit rate 0.833, chance 0.195, naive rule 0.443, lift 4.28x
  - next: threshold 0.4735, hit rate recent 0.5203 / long run 0.489
    - 6h: 13 calls (53 a day), hit rate 0.538, chance 0.180, lift 2.99x
    - 24h: 47 calls (47 a day), hit rate 0.511, chance 0.193, lift 2.65x
    - 7d: 816 calls (117 a day), hit rate 0.478, chance 0.198, lift 2.42x
    - 30d: 2649 calls (88 a day), hit rate 0.484, chance 0.195, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.440; 0.35: 377, 0.479; 0.40: 312, 0.540; 0.45: 251, 0.599; 0.50: 195, 0.652; 0.55: 146, 0.705; 0.60: 113, 0.747; 0.65: 84, 0.785; 0.70: 55, 0.838; 0.75: 24, 0.871; 0.80: 1, 0.972
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 355, 0.401; 0.35: 268, 0.440; 0.40: 173, 0.475; 0.45: 79, 0.500; 0.50: 21, 0.546; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 209687, probability skill vs chance 0.2247, widened contest next: False
  - now: threshold 0.5735, hit rate recent 0.7166 / long run 0.7233
    - 6h: 15 calls (62 a day), hit rate 0.600, chance 0.143, naive rule 0.397, lift 4.20x
    - 24h: 51 calls (51 a day), hit rate 0.725, chance 0.128, naive rule 0.416, lift 5.65x
    - 7d: 376 calls (54 a day), hit rate 0.731, chance 0.125, naive rule 0.386, lift 5.84x
    - 30d: 1582 calls (53 a day), hit rate 0.721, chance 0.127, naive rule 0.380, lift 5.67x
  - next: threshold 0.3799, hit rate recent 0.4401 / long run 0.4219
    - 6h: 12 calls (49 a day), hit rate 0.417, chance 0.143, lift 2.92x
    - 24h: 48 calls (48 a day), hit rate 0.479, chance 0.128, lift 3.73x
    - 7d: 361 calls (52 a day), hit rate 0.429, chance 0.125, lift 3.43x
    - 30d: 1976 calls (66 a day), hit rate 0.406, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.419; 0.35: 224, 0.472; 0.40: 167, 0.534; 0.45: 122, 0.590; 0.50: 91, 0.635; 0.55: 68, 0.682; 0.60: 48, 0.729; 0.65: 28, 0.763; 0.70: 11, 0.788; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.362; 0.35: 97, 0.392; 0.40: 34, 0.414; 0.45: 8, 0.465; 0.50: 1, 0.472
- **K=13**: model 1798156800, labels learned 209682, probability skill vs chance 0.1822, widened contest next: False
  - now: threshold 0.4717, hit rate recent 0.563 / long run 0.5793
    - 6h: 16 calls (67 a day), hit rate 0.562, chance 0.078, naive rule 0.347, lift 7.19x
    - 24h: 54 calls (55 a day), hit rate 0.574, chance 0.078, naive rule 0.342, lift 7.40x
    - 7d: 395 calls (57 a day), hit rate 0.577, chance 0.078, naive rule 0.333, lift 7.38x
    - 30d: 1563 calls (52 a day), hit rate 0.578, chance 0.082, naive rule 0.328, lift 7.08x
  - next: threshold 0.3097, hit rate recent 0.3423 / long run 0.3327
    - 6h: 11 calls (46 a day), hit rate 0.455, chance 0.078, lift 5.81x
    - 24h: 45 calls (45 a day), hit rate 0.333, chance 0.078, lift 4.30x
    - 7d: 321 calls (46 a day), hit rate 0.340, chance 0.078, lift 4.34x
    - 30d: 1650 calls (55 a day), hit rate 0.320, chance 0.082, lift 3.91x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.399; 0.35: 114, 0.465; 0.40: 81, 0.515; 0.45: 60, 0.560; 0.50: 42, 0.596; 0.55: 27, 0.632; 0.60: 13, 0.653; 0.65: 3, 0.663; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.347; 0.40: 5, 0.354; 0.45: 1, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 13.942 | -0.60% | 0.883 | 0.400 | 0.248 | 0.525 | 0.238 |
| 6h | 11.377 | 1.34% | 0.889 | 0.467 | 0.249 | 0.521 | 0.240 |
| 24h | 13.991 | 3.23% | 0.906 | 0.492 | 0.249 | 0.518 | 0.458 |
| 7d | 20.042 | 2.87% | 0.898 | 0.493 | 0.250 | 0.513 | 0.497 |
| 30d | 24.082 | 3.63% | 0.900 | 0.500 | 0.250 | 0.515 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 13.859 | 14.280 | 14.123 | 14.029 | 14.839 | 14.231 | 13.888 | 13.880 | 13.920 | 13.942 |
| 6h | 11.532 | 11.492 | 11.494 | 11.435 | 11.875 | 11.949 | 11.303 | 11.332 | 11.347 | 11.377 |
| 24h | 14.457 | 14.184 | 14.114 | 14.022 | 14.556 | 14.497 | 13.972 | 13.979 | 13.978 | 13.991 |
| 7d | 20.634 | 20.246 | 20.255 | 20.087 | 20.645 | 20.342 | 20.045 | 19.995 | 20.000 | 20.042 |
| 30d | 24.990 | 24.351 | 24.332 | 24.120 | 24.720 | 24.593 | 24.069 | 24.021 | 24.041 | 24.082 |

## Next candle

- candle starting 2026-12-26 18:58 UTC, last close 1581.34
- P(up) 0.5133, return quantiles (bp): {'05': -4.87, '10': -3.692, '25': -2.112, '40': -0.547, '50': 0.082, '60': 0.626, '75': 2.198, '90': 4.095, '95': 5.449}
- changepoint probability 0.0444, regime age 46.7 min
- agent weights: empirical 0.022, ewma 0.078, garch 0.089, har 0.163, bocpd 0.008, hmm 0.006, online_qr 0.332, lgbm 0.301

## Learning log

- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- HMM volatility states (sd, bp per minute): [5.17, 11.27, 30.61], current probabilities: [0.965, 0.033, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-26 19:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.444, 'l_abs': 0.685, 'l_hi': 0.765, 'l_lo': 0.734, 'b05': 0.751, 'b25': 0.738, 'b75': 0.645, 'b95': 0.744}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.351, 1.725, 1.956, 2.327, 2.406, 2.502, 2.734, 3.085, 3.131, 3.225, 3.513, 3.52, 3.734, 3.647]}
- calibration offsets (in sigma): {'05': 0.1285, '10': 0.057, '25': -0.0075, '40': 0.038, '50': 0.025, '60': -0.018, '75': 0.0275, '90': -0.037, '95': -0.0785}
