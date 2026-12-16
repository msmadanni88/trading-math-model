# ETH-USD 60s candle generator - report

- generated: 2026-12-16 22:35 UTC
- last closed candle: 2026-12-16 22:35 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.487 (671) [0.466, 0.511] | 0.505 (2877) [0.491, 0.519] | 0.511 (10070) [0.502, 0.521] | 0.511 (7098) [0.501, 0.522] | 0.533 (90) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.534 (755) | 0.546 (5467) [0.539, 0.555] | 0.546 (23478) [0.540, 0.552] | 0.530 (82451) [0.526, 0.535] | 0.544 (58213) [0.541, 0.548] | 0.560 (779) | 0.500 | flat +0.015 (noise 0.010) |
| colour_confident | 0.626 (83) | 0.592 (969) [0.562, 0.629] | 0.573 (4641) [0.562, 0.585] | 0.581 (10792) [0.574, 0.590] | 0.581 (10792) [0.574, 0.590] | 0.607 (112) | 0.500 | flat +0.038 (noise 0.027) |
| colour_next | 0.536 (1436) | 0.529 (10041) [0.523, 0.535] | 0.532 (43041) [0.528, 0.536] | 0.522 (150218) [0.519, 0.525] | 0.531 (105869) [0.528, 0.533] | 0.534 (1349) | 0.500 | flat +0.002 (noise 0.007) |
| colour_path | 0.510 (20104) | 0.503 (140574) [0.500, 0.506] | 0.503 (602574) [0.501, 0.504] | 0.501 (2103052) [0.501, 0.502] | 0.502 (1482166) [0.501, 0.503] | 0.500 (18886) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.630 (27) | 0.628 (285) [0.592, 0.671] | 0.597 (1288) [0.572, 0.621] | 0.614 (2886) [0.599, 0.628] | 0.614 (2886) [0.599, 0.628] | 0.543 (35) | 0.500 | flat +0.023 (noise 0.048) |
| reversal_k13_next | 0.375 (48) | 0.317 (366) [0.287, 0.349] | 0.314 (1810) [0.296, 0.333] | 0.316 (6732) [0.307, 0.324] | 0.323 (4627) [0.313, 0.334] | 0.308 (39) | 0.078 | flat +0.034 (noise 0.032) |
| reversal_k13_now | 0.718 (39) | 0.623 (347) [0.585, 0.658] | 0.578 (1556) [0.555, 0.602] | 0.576 (5411) [0.565, 0.588] | 0.575 (3939) [0.561, 0.588] | 0.565 (46) | 0.078 | up +0.105 (noise 0.037) |
| reversal_k3_next | 0.655 (113) | 0.605 (741) [0.583, 0.627] | 0.609 (3254) [0.596, 0.623] | 0.596 (9518) [0.589, 0.604] | 0.600 (7078) [0.591, 0.608] | 0.635 (96) | 0.295 | flat -0.007 (noise 0.025) |
| reversal_k3_now | 0.918 (61) | 0.946 (502) [0.926, 0.964] | 0.937 (1908) [0.927, 0.946] | 0.935 (6212) [0.930, 0.940] | 0.933 (4449) [0.927, 0.939] | 0.939 (65) | 0.295 | flat +0.026 (noise 0.016) |
| reversal_k5_next | 0.557 (113) | 0.475 (613) [0.441, 0.507] | 0.482 (2052) [0.463, 0.501] | 0.485 (7768) [0.476, 0.495] | 0.482 (5778) [0.471, 0.494] | 0.531 (81) | 0.188 | flat +0.002 (noise 0.031) |
| reversal_k5_now | 0.920 (50) | 0.850 (432) [0.812, 0.883] | 0.822 (1728) [0.805, 0.838] | 0.819 (5787) [0.810, 0.828] | 0.812 (4176) [0.802, 0.823] | 0.896 (48) | 0.188 | flat +0.045 (noise 0.033) |
| reversal_k8_next | 0.447 (103) | 0.388 (578) [0.356, 0.418] | 0.399 (2281) [0.381, 0.417] | 0.398 (8098) [0.389, 0.406] | 0.399 (5992) [0.389, 0.409] | 0.420 (50) | 0.122 | flat +0.011 (noise 0.030) |
| reversal_k8_now | 0.774 (53) | 0.714 (378) [0.684, 0.743] | 0.697 (1691) [0.680, 0.715] | 0.697 (5597) [0.687, 0.708] | 0.691 (4010) [0.679, 0.703] | 0.795 (44) | 0.122 | flat +0.005 (noise 0.033) |
| overall | 0.515 (22216) | 0.508 (155243) [0.505, 0.511] | 0.507 (664772) [0.506, 0.508] | 0.505 (2318463) [0.504, 0.506] | 0.506 (1635182) [0.505, 0.507] | 0.506 (20794) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07631, 0.1127] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.07631, 'calls_per_day': 141.6, 'win_rate': 0.604}, {'threshold': 0.1127, 'calls_per_day': 35.0, 'win_rate': 0.6301}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43041, 'rate': 0.5323}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15332 | 0.378 | 0.532 (15249) | 0.568 (2120) | 0.771 (2624) |
| volatility: normal | 15331 | 0.385 | 0.532 (15281) | 0.582 (1615) | 0.774 (2392) |
| volatility: wild | 15332 | 0.391 | 0.533 (15296) | 0.561 (1225) | 0.759 (2285) |
| session: Asia 00-08 | 15360 | 0.383 | 0.527 (15306) | 0.560 (1740) | 0.777 (2340) |
| session: Europe 08-13 | 9600 | 0.383 | 0.537 (9561) | 0.593 (1065) | 0.772 (1537) |
| session: US 13-21 | 15360 | 0.390 | 0.536 (15309) | 0.587 (1483) | 0.750 (2532) |
| session: late 21-24 | 5675 | 0.377 | 0.529 (5650) | 0.528 (672) | 0.789 (892) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.385 | 0.390 | 0.373 | 0.373 | 0.576 | 0.256 | 0.514 | 1.337 |
| 6h | 360 | 0.391 | 0.398 | 0.324 | 0.360 | 0.511 | 0.263 | 0.520 | 1.130 |
| 24h | 1440 | 0.392 | 0.390 | 0.306 | 0.341 | 0.531 | 0.274 | 0.509 | 1.099 |
| 7d | 10080 | 0.386 | 0.380 | 0.298 | 0.338 | 0.531 | 0.265 | 0.506 | 1.252 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.334 | 0.532 | 0.266 | 0.503 | 1.214 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.385 / 0.576 / 0.917; 2: 0.415 / 0.610 / 1.000; 3: 0.347 / 0.390 / 0.717; 4: 0.387 / 0.492 / 1.000; 5: 0.372 / 0.492 / 1.000; 6: 0.372 / 0.407 / 1.000; 7: 0.373 / 0.475 / 0.817; 8: 0.373 / 0.475 / 0.833; 9: 0.374 / 0.492 / 1.000; 10: 0.359 / 0.475 / 1.000; 11: 0.390 / 0.559 / 0.950; 12: 0.343 / 0.390 / 1.000; 13: 0.367 / 0.441 / 0.950; 14: 0.390 / 0.542 / 1.000; 15: 0.374 / 0.525 / 1.000
- 6h: 1: 0.391 / 0.511 / 0.911; 2: 0.401 / 0.520 / 1.000; 3: 0.384 / 0.503 / 0.822; 4: 0.384 / 0.489 / 1.000; 5: 0.384 / 0.478 / 1.000; 6: 0.381 / 0.455 / 1.000; 7: 0.382 / 0.489 / 0.775; 8: 0.396 / 0.531 / 0.764; 9: 0.382 / 0.489 / 1.000; 10: 0.382 / 0.472 / 1.000; 11: 0.389 / 0.517 / 0.881; 12: 0.391 / 0.489 / 1.000; 13: 0.388 / 0.503 / 0.906; 14: 0.380 / 0.464 / 1.000; 15: 0.393 / 0.494 / 1.000
- 24h: 1: 0.392 / 0.531 / 0.908; 2: 0.390 / 0.527 / 1.000; 3: 0.379 / 0.503 / 0.901; 4: 0.376 / 0.487 / 0.908; 5: 0.376 / 0.485 / 0.910; 6: 0.375 / 0.485 / 0.847; 7: 0.371 / 0.484 / 0.917; 8: 0.374 / 0.494 / 0.907; 9: 0.375 / 0.502 / 0.846; 10: 0.383 / 0.527 / 0.867; 11: 0.376 / 0.511 / 0.943; 12: 0.380 / 0.510 / 0.782; 13: 0.375 / 0.494 / 0.909; 14: 0.373 / 0.486 / 0.887; 15: 0.380 / 0.501 / 0.886
- 7d: 1: 0.386 / 0.531 / 0.899; 2: 0.375 / 0.505 / 0.898; 3: 0.375 / 0.502 / 0.900; 4: 0.373 / 0.501 / 0.901; 5: 0.373 / 0.498 / 0.884; 6: 0.374 / 0.501 / 0.855; 7: 0.373 / 0.505 / 0.896; 8: 0.372 / 0.503 / 0.898; 9: 0.372 / 0.509 / 0.855; 10: 0.373 / 0.504 / 0.898; 11: 0.373 / 0.512 / 0.903; 12: 0.371 / 0.500 / 0.891; 13: 0.372 / 0.504 / 0.906; 14: 0.369 / 0.494 / 0.883; 15: 0.372 / 0.505 / 0.879
- 30d: 1: 0.384 / 0.532 / 0.898; 2: 0.371 / 0.496 / 0.898; 3: 0.372 / 0.507 / 0.899; 4: 0.370 / 0.500 / 0.900; 5: 0.371 / 0.503 / 0.896; 6: 0.368 / 0.498 / 0.889; 7: 0.369 / 0.504 / 0.899; 8: 0.369 / 0.506 / 0.899; 9: 0.368 / 0.504 / 0.889; 10: 0.368 / 0.506 / 0.899; 11: 0.368 / 0.507 / 0.900; 12: 0.367 / 0.503 / 0.896; 13: 0.367 / 0.502 / 0.900; 14: 0.366 / 0.502 / 0.895; 15: 0.366 / 0.501 / 0.894

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.172 (body 0.109, range 0.236); 'price stays where it was' would score 0.203; colour right 0.576; typical miss of the close 6.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.155 (body 0.094, range 0.216); 'price stays where it was' would score 0.188; colour right 0.531; typical miss of the close 14.2 bp; chain ended on the right side 0.250 of 24 chains; n=360
- 24h: match 0.126 (body 0.079, range 0.172); 'price stays where it was' would score 0.135; colour right 0.508; typical miss of the close 16.6 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.127 (body 0.082, range 0.172); 'price stays where it was' would score 0.138; colour right 0.506; typical miss of the close 12.6 bp; chain ended on the right side 0.499 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.169); 'price stays where it was' would score 0.136; colour right 0.504; typical miss of the close 14.5 bp; chain ended on the right side 0.503 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.199 / 8.8; 3: 0.163 / 11.1; 4: 0.132 / 11.9; 5: 0.118 / 12.7; 6: 0.121 / 14.3; 7: 0.113 / 14.6; 8: 0.099 / 16.6; 9: 0.089 / 17.1; 10: 0.081 / 18.1; 11: 0.084 / 18.2; 12: 0.080 / 18.7; 13: 0.075 / 19.0; 14: 0.071 / 19.8; 15: 0.064 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 195509, probability skill vs chance 0.243, widened contest next: False
  - now: threshold 0.8484, hit rate recent 0.9479 / long run 0.9397
    - 6h: 22 calls (89 a day), hit rate 0.955, chance 0.331, naive rule 0.569, lift 2.88x
    - 24h: 68 calls (68 a day), hit rate 0.941, chance 0.311, naive rule 0.528, lift 3.02x
    - 7d: 497 calls (71 a day), hit rate 0.954, chance 0.301, naive rule 0.512, lift 3.17x
    - 30d: 1922 calls (64 a day), hit rate 0.937, chance 0.299, naive rule 0.516, lift 3.13x
  - next: threshold 0.5734, hit rate recent 0.6558 / long run 0.6148
    - 6h: 26 calls (105 a day), hit rate 0.731, chance 0.331, lift 2.21x
    - 24h: 101 calls (101 a day), hit rate 0.644, chance 0.311, lift 2.07x
    - 7d: 735 calls (105 a day), hit rate 0.615, chance 0.301, lift 2.04x
    - 30d: 3276 calls (109 a day), hit rate 0.611, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 533, 0.535; 0.40: 504, 0.559; 0.45: 453, 0.606; 0.50: 396, 0.662; 0.55: 346, 0.713; 0.60: 297, 0.760; 0.65: 244, 0.796; 0.70: 193, 0.832; 0.75: 147, 0.872; 0.80: 100, 0.907; 0.85: 42, 0.953; 0.90: 1, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 594, 0.439; 0.35: 498, 0.481; 0.40: 401, 0.519; 0.45: 317, 0.551; 0.50: 225, 0.575; 0.55: 104, 0.604; 0.60: 22, 0.613; 0.65: 2, 0.689
- **K=5**: model 1797033600, labels learned 195507, probability skill vs chance 0.2339, widened contest next: False
  - now: threshold 0.7015, hit rate recent 0.901 / long run 0.8385
    - 6h: 15 calls (61 a day), hit rate 0.867, chance 0.188, naive rule 0.455, lift 4.60x
    - 24h: 50 calls (50 a day), hit rate 0.900, chance 0.188, naive rule 0.425, lift 4.79x
    - 7d: 415 calls (59 a day), hit rate 0.872, chance 0.192, naive rule 0.427, lift 4.55x
    - 30d: 1717 calls (57 a day), hit rate 0.826, chance 0.191, naive rule 0.428, lift 4.32x
  - next: threshold 0.4415, hit rate recent 0.5322 / long run 0.4931
    - 6h: 21 calls (86 a day), hit rate 0.571, chance 0.188, lift 3.03x
    - 24h: 87 calls (87 a day), hit rate 0.540, chance 0.188, lift 2.87x
    - 7d: 619 calls (88 a day), hit rate 0.491, chance 0.192, lift 2.56x
    - 30d: 2070 calls (69 a day), hit rate 0.483, chance 0.191, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.431; 0.35: 379, 0.471; 0.40: 310, 0.535; 0.45: 250, 0.598; 0.50: 192, 0.652; 0.55: 148, 0.698; 0.60: 116, 0.738; 0.65: 88, 0.777; 0.70: 56, 0.831; 0.75: 24, 0.863; 0.80: 2, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 339, 0.400; 0.35: 256, 0.432; 0.40: 163, 0.463; 0.45: 68, 0.488; 0.50: 16, 0.529; 0.55: 3, 0.489; 0.60: 0, 0.400
- **K=8**: model 1797379200, labels learned 195504, probability skill vs chance 0.2243, widened contest next: False
  - now: threshold 0.5928, hit rate recent 0.7739 / long run 0.7147
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.147, naive rule 0.460, lift 5.10x
    - 24h: 46 calls (46 a day), hit rate 0.783, chance 0.128, naive rule 0.376, lift 6.13x
    - 7d: 372 calls (53 a day), hit rate 0.734, chance 0.126, naive rule 0.366, lift 5.84x
    - 30d: 1684 calls (56 a day), hit rate 0.702, chance 0.124, naive rule 0.363, lift 5.64x
  - next: threshold 0.3758, hit rate recent 0.4195 / long run 0.3978
    - 6h: 8 calls (33 a day), hit rate 0.375, chance 0.147, lift 2.55x
    - 24h: 57 calls (57 a day), hit rate 0.456, chance 0.128, lift 3.57x
    - 7d: 546 calls (78 a day), hit rate 0.397, chance 0.126, lift 3.16x
    - 30d: 2265 calls (76 a day), hit rate 0.400, chance 0.124, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 227, 0.467; 0.40: 172, 0.529; 0.45: 125, 0.583; 0.50: 92, 0.629; 0.55: 72, 0.670; 0.60: 50, 0.720; 0.65: 29, 0.766; 0.70: 12, 0.782; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 171, 0.363; 0.35: 96, 0.394; 0.40: 39, 0.413; 0.45: 11, 0.485; 0.50: 2, 0.557; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 195499, probability skill vs chance 0.1943, widened contest next: False
  - now: threshold 0.4834, hit rate recent 0.6048 / long run 0.5867
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.087, naive rule 0.333, lift 6.90x
    - 24h: 47 calls (47 a day), hit rate 0.574, chance 0.076, naive rule 0.287, lift 7.58x
    - 7d: 343 calls (49 a day), hit rate 0.633, chance 0.081, naive rule 0.315, lift 7.77x
    - 30d: 1564 calls (52 a day), hit rate 0.578, chance 0.080, naive rule 0.310, lift 7.20x
  - next: threshold 0.3209, hit rate recent 0.3137 / long run 0.3098
    - 6h: 7 calls (29 a day), hit rate 0.143, chance 0.087, lift 1.64x
    - 24h: 43 calls (43 a day), hit rate 0.302, chance 0.076, lift 3.99x
    - 7d: 348 calls (50 a day), hit rate 0.322, chance 0.081, lift 3.95x
    - 30d: 1780 calls (59 a day), hit rate 0.315, chance 0.080, lift 3.92x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.400; 0.35: 116, 0.462; 0.40: 81, 0.520; 0.45: 59, 0.561; 0.50: 41, 0.597; 0.55: 26, 0.635; 0.60: 11, 0.635; 0.65: 2, 0.554
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.368; 0.40: 4, 0.373; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 19.127 | 3.08% | 0.917 | 0.633 | 0.248 | 0.542 | 0.040 |
| 6h | 25.776 | 1.20% | 0.908 | 0.497 | 0.253 | 0.492 | 0.451 |
| 24h | 25.691 | 2.66% | 0.910 | 0.496 | 0.249 | 0.524 | 0.557 |
| 7d | 20.362 | 2.41% | 0.900 | 0.499 | 0.250 | 0.516 | 0.555 |
| 30d | 25.030 | 3.97% | 0.900 | 0.500 | 0.250 | 0.512 | 0.706 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.736 | 19.227 | 19.500 | 19.334 | 19.740 | 19.446 | 19.169 | 18.957 | 19.130 | 19.127 |
| 6h | 26.089 | 25.857 | 25.782 | 25.749 | 26.164 | 25.938 | 25.698 | 25.517 | 25.630 | 25.776 |
| 24h | 26.394 | 25.922 | 25.978 | 25.742 | 26.287 | 26.256 | 25.678 | 25.629 | 25.664 | 25.691 |
| 7d | 20.864 | 20.533 | 20.547 | 20.371 | 20.838 | 20.781 | 20.354 | 20.310 | 20.322 | 20.362 |
| 30d | 26.064 | 25.298 | 25.245 | 25.061 | 25.623 | 25.539 | 25.012 | 24.973 | 24.987 | 25.030 |

## Next candle

- candle starting 2026-12-16 22:35 UTC, last close 1356.71
- P(up) 0.4709, return quantiles (bp): {'05': -14.07, '10': -11.059, '25': -6.535, '40': -3.327, '50': -0.665, '60': 1.655, '75': 5.265, '90': 11.61, '95': 15.559}
- changepoint probability 0.2427, regime age 142.2 min
- agent weights: empirical 0.007, ewma 0.087, garch 0.063, har 0.200, bocpd 0.015, hmm 0.015, online_qr 0.255, lgbm 0.358

## Learning log

- 2026-12-14 12:00 UTC: {"garch": {"alpha": 0.0603, "beta": 0.901}, "hmm": {"sd_bp": [3.95, 7.53, 19.62], "stay": [0.969, 0.95, 0.788]}}
- 2026-12-15 00:00 UTC: {"garch": {"alpha": 0.1078, "beta": 0.8262}, "hmm": {"sd_bp": [3.93, 7.71, 24.86], "stay": [0.968, 0.951, 0.696]}, "lgbm": {"challenger_loss": 0.24869, "champion_loss": 0.24874, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47622, "challengers": 1, "chance_loss": 0.60491, "widened": false, "champion_loss": 0.4732, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3765, "challengers": 1, "chance_loss": 0.49053, "widened": false, "champion_loss": 0.37405, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27939, "challengers": 1, "chance_loss": 0.37135, "widened": false, "champion_loss": 0.27842, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20679, "challengers": 1, "chance_loss": 0.27843, "widened": false, "champion_loss": 0.20634, "promoted": false}}
- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- HMM volatility states (sd, bp per minute): [3.89, 8.01, 26.66], current probabilities: [0.036, 0.87, 0.095]
- live generator: {'versions': 60, 'latest_effective': '2026-12-16 22:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.376, 'l_abs': 0.707, 'l_hi': 0.719, 'l_lo': 0.703, 'b05': 0.791, 'b25': 0.667, 'b75': 0.688, 'b95': 0.745}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5]], 'cone_width': [5.412, 2.594, 2.136, 66.203, 24001.695, 4.879, 6.012, 25200.328, 8.752, 3.187, 61.834, 2.736, 300.524, 534.871]}
- calibration offsets (in sigma): {'05': 0.077, '10': 0.054, '25': 0.035, '40': 0.006, '50': 0.06, '60': 0.064, '75': 0.055, '90': 0.056, '95': -0.007}
