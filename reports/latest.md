# ETH-USD 60s candle generator - report

- generated: 2026-12-16 03:52 UTC
- last closed candle: 2026-12-16 03:52 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.487 (671) [0.466, 0.511] | 0.505 (2877) [0.491, 0.519] | 0.511 (10070) [0.502, 0.521] | 0.511 (7098) [0.501, 0.522] | 0.533 (15) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.534 (755) | 0.546 (5467) [0.539, 0.555] | 0.546 (23478) [0.540, 0.552] | 0.530 (82451) [0.526, 0.535] | 0.544 (58213) [0.541, 0.548] | 0.535 (142) | 0.500 | flat +0.015 (noise 0.010) |
| colour_confident | 0.626 (83) | 0.592 (969) [0.562, 0.629] | 0.573 (4641) [0.562, 0.585] | 0.581 (10792) [0.574, 0.590] | 0.581 (10792) [0.574, 0.590] | 0.700 (10) | 0.500 | flat +0.038 (noise 0.027) |
| colour_next | 0.536 (1436) | 0.529 (10041) [0.523, 0.535] | 0.532 (43041) [0.528, 0.536] | 0.522 (150218) [0.519, 0.525] | 0.531 (105869) [0.528, 0.533] | 0.534 (232) | 0.500 | flat +0.002 (noise 0.007) |
| colour_path | 0.510 (20104) | 0.503 (140574) [0.500, 0.506] | 0.503 (602574) [0.501, 0.504] | 0.501 (2103052) [0.501, 0.502] | 0.502 (1482166) [0.501, 0.503] | 0.517 (3248) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.630 (27) | 0.628 (285) [0.592, 0.671] | 0.597 (1288) [0.572, 0.621] | 0.614 (2886) [0.599, 0.628] | 0.614 (2886) [0.599, 0.628] | 0.667 (3) | 0.500 | flat +0.023 (noise 0.048) |
| reversal_k13_next | 0.375 (48) | 0.317 (366) [0.287, 0.349] | 0.314 (1810) [0.296, 0.333] | 0.316 (6732) [0.307, 0.324] | 0.323 (4627) [0.313, 0.334] | 0.300 (10) | 0.078 | flat +0.034 (noise 0.032) |
| reversal_k13_now | 0.718 (39) | 0.623 (347) [0.585, 0.658] | 0.578 (1556) [0.555, 0.602] | 0.576 (5411) [0.565, 0.588] | 0.575 (3939) [0.561, 0.588] | 0.714 (7) | 0.078 | up +0.105 (noise 0.037) |
| reversal_k3_next | 0.655 (113) | 0.605 (741) [0.583, 0.627] | 0.609 (3254) [0.596, 0.623] | 0.596 (9518) [0.589, 0.604] | 0.600 (7078) [0.591, 0.608] | 0.600 (15) | 0.295 | flat -0.007 (noise 0.025) |
| reversal_k3_now | 0.918 (61) | 0.946 (502) [0.926, 0.964] | 0.937 (1908) [0.927, 0.946] | 0.935 (6212) [0.930, 0.940] | 0.933 (4449) [0.927, 0.939] | 0.750 (8) | 0.295 | flat +0.026 (noise 0.016) |
| reversal_k5_next | 0.557 (113) | 0.475 (613) [0.441, 0.507] | 0.482 (2052) [0.463, 0.501] | 0.485 (7768) [0.476, 0.495] | 0.482 (5778) [0.471, 0.494] | 0.632 (19) | 0.188 | flat +0.002 (noise 0.031) |
| reversal_k5_now | 0.920 (50) | 0.850 (432) [0.812, 0.883] | 0.822 (1728) [0.805, 0.838] | 0.819 (5787) [0.810, 0.828] | 0.812 (4176) [0.802, 0.823] | 1.000 (4) | 0.188 | flat +0.045 (noise 0.033) |
| reversal_k8_next | 0.447 (103) | 0.388 (578) [0.356, 0.418] | 0.399 (2281) [0.381, 0.417] | 0.398 (8098) [0.389, 0.406] | 0.399 (5992) [0.389, 0.409] | 0.467 (15) | 0.122 | flat +0.011 (noise 0.030) |
| reversal_k8_now | 0.774 (53) | 0.714 (378) [0.684, 0.743] | 0.697 (1691) [0.680, 0.715] | 0.697 (5597) [0.687, 0.708] | 0.691 (4010) [0.679, 0.703] | 0.833 (6) | 0.122 | flat +0.005 (noise 0.033) |
| overall | 0.515 (22216) | 0.508 (155243) [0.505, 0.511] | 0.507 (664772) [0.506, 0.508] | 0.505 (2318463) [0.504, 0.506] | 0.506 (1635182) [0.505, 0.507] | 0.520 (3579) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0776, 0.1139] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5288, 'levels': [{'threshold': 0.0776, 'calls_per_day': 141.3, 'win_rate': 0.5992}, {'threshold': 0.1139, 'calls_per_day': 35.4, 'win_rate': 0.6185}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43040, 'rate': 0.5318}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14958 | 0.378 | 0.531 (14876) | 0.567 (2079) | 0.771 (2554) |
| volatility: normal | 14957 | 0.385 | 0.532 (14911) | 0.582 (1576) | 0.770 (2349) |
| volatility: wild | 14957 | 0.391 | 0.534 (14922) | 0.562 (1203) | 0.759 (2220) |
| session: Asia 00-08 | 15112 | 0.382 | 0.527 (15061) | 0.559 (1710) | 0.776 (2304) |
| session: Europe 08-13 | 9300 | 0.383 | 0.537 (9261) | 0.591 (1039) | 0.771 (1495) |
| session: US 13-21 | 14880 | 0.390 | 0.536 (14831) | 0.588 (1450) | 0.748 (2440) |
| session: late 21-24 | 5580 | 0.377 | 0.528 (5556) | 0.528 (659) | 0.787 (884) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.405 | 0.409 | 0.313 | 0.313 | 0.483 | 0.259 | 0.552 | 1.289 |
| 6h | 360 | 0.386 | 0.386 | 0.299 | 0.334 | 0.517 | 0.262 | 0.510 | 1.171 |
| 24h | 1440 | 0.393 | 0.384 | 0.302 | 0.342 | 0.539 | 0.269 | 0.517 | 1.257 |
| 7d | 10080 | 0.385 | 0.380 | 0.299 | 0.337 | 0.531 | 0.264 | 0.506 | 1.255 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.334 | 0.532 | 0.266 | 0.503 | 1.214 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.405 / 0.483 / 0.933; 2: 0.429 / 0.583 / 1.000; 3: 0.420 / 0.500 / 0.850; 4: 0.420 / 0.533 / 1.000; 5: 0.424 / 0.550 / 0.683; 6: 0.410 / 0.567 / 0.450; 7: 0.414 / 0.567 / 1.000; 8: 0.388 / 0.433 / 1.000; 9: 0.440 / 0.633 / 0.450; 10: 0.401 / 0.483 / 1.000; 11: 0.398 / 0.483 / 1.000; 12: 0.394 / 0.450 / 1.000; 13: 0.419 / 0.533 / 1.000; 14: 0.417 / 0.517 / 0.783; 15: 0.388 / 0.433 / 0.800
- 6h: 1: 0.386 / 0.517 / 0.881; 2: 0.390 / 0.547 / 1.000; 3: 0.376 / 0.514 / 0.828; 4: 0.375 / 0.492 / 1.000; 5: 0.377 / 0.500 / 0.597; 6: 0.371 / 0.500 / 0.325; 7: 0.374 / 0.506 / 1.000; 8: 0.381 / 0.522 / 1.000; 9: 0.378 / 0.500 / 0.325; 10: 0.393 / 0.581 / 1.000; 11: 0.386 / 0.550 / 1.000; 12: 0.388 / 0.542 / 0.961; 13: 0.371 / 0.472 / 0.825; 14: 0.369 / 0.461 / 0.506; 15: 0.369 / 0.472 / 0.503
- 24h: 1: 0.393 / 0.539 / 0.890; 2: 0.385 / 0.532 / 0.924; 3: 0.376 / 0.494 / 0.865; 4: 0.378 / 0.515 / 1.000; 5: 0.377 / 0.502 / 0.704; 6: 0.382 / 0.517 / 0.469; 7: 0.378 / 0.516 / 1.000; 8: 0.385 / 0.528 / 1.000; 9: 0.378 / 0.504 / 0.482; 10: 0.380 / 0.527 / 1.000; 11: 0.372 / 0.509 / 1.000; 12: 0.378 / 0.508 / 0.938; 13: 0.378 / 0.501 / 0.902; 14: 0.374 / 0.492 / 0.654; 15: 0.374 / 0.488 / 0.634
- 7d: 1: 0.385 / 0.531 / 0.898; 2: 0.374 / 0.506 / 0.886; 3: 0.374 / 0.502 / 0.900; 4: 0.372 / 0.504 / 0.903; 5: 0.372 / 0.499 / 0.877; 6: 0.374 / 0.505 / 0.849; 7: 0.372 / 0.506 / 0.899; 8: 0.371 / 0.505 / 0.900; 9: 0.371 / 0.510 / 0.856; 10: 0.371 / 0.506 / 0.905; 11: 0.372 / 0.511 / 0.899; 12: 0.368 / 0.496 / 0.920; 13: 0.369 / 0.501 / 0.900; 14: 0.367 / 0.496 / 0.870; 15: 0.370 / 0.504 / 0.880
- 30d: 1: 0.384 / 0.532 / 0.897; 2: 0.370 / 0.495 / 0.896; 3: 0.372 / 0.507 / 0.899; 4: 0.370 / 0.500 / 0.900; 5: 0.371 / 0.503 / 0.894; 6: 0.368 / 0.499 / 0.887; 7: 0.369 / 0.504 / 0.900; 8: 0.369 / 0.506 / 0.900; 9: 0.368 / 0.503 / 0.887; 10: 0.368 / 0.505 / 0.901; 11: 0.368 / 0.507 / 0.899; 12: 0.367 / 0.503 / 0.901; 13: 0.367 / 0.502 / 0.900; 14: 0.366 / 0.502 / 0.893; 15: 0.366 / 0.500 / 0.892

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.104 (body 0.066, range 0.142); 'price stays where it was' would score 0.184; colour right 0.517; typical miss of the close 14.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.105 (body 0.069, range 0.142); 'price stays where it was' would score 0.112; colour right 0.503; typical miss of the close 17.6 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.125 (body 0.082, range 0.168); 'price stays where it was' would score 0.129; colour right 0.518; typical miss of the close 16.8 bp; chain ended on the right side 0.490 of 96 chains; n=1440
- 7d: match 0.123 (body 0.080, range 0.167); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 12.9 bp; chain ended on the right side 0.486 of 671 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.4 bp; chain ended on the right side 0.504 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.8; 2: 0.200 / 8.8; 3: 0.163 / 11.0; 4: 0.133 / 11.8; 5: 0.119 / 12.5; 6: 0.120 / 14.3; 7: 0.113 / 14.5; 8: 0.100 / 16.6; 9: 0.089 / 17.1; 10: 0.081 / 18.1; 11: 0.083 / 18.3; 12: 0.080 / 18.7; 13: 0.074 / 19.1; 14: 0.070 / 19.9; 15: 0.064 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 194386, probability skill vs chance 0.2335, widened contest next: False
  - now: threshold 0.8476, hit rate recent 0.9144 / long run 0.9372
    - 6h: 13 calls (53 a day), hit rate 0.846, chance 0.300, naive rule 0.496, lift 2.82x
    - 24h: 61 calls (61 a day), hit rate 0.885, chance 0.301, naive rule 0.497, lift 2.94x
    - 7d: 494 calls (71 a day), hit rate 0.945, chance 0.301, naive rule 0.512, lift 3.14x
    - 30d: 1907 calls (64 a day), hit rate 0.936, chance 0.299, naive rule 0.515, lift 3.13x
  - next: threshold 0.5676, hit rate recent 0.6249 / long run 0.6106
    - 6h: 22 calls (89 a day), hit rate 0.636, chance 0.300, lift 2.12x
    - 24h: 111 calls (111 a day), hit rate 0.631, chance 0.301, lift 2.09x
    - 7d: 737 calls (105 a day), hit rate 0.605, chance 0.301, lift 2.01x
    - 30d: 3256 calls (109 a day), hit rate 0.609, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 532, 0.535; 0.40: 503, 0.559; 0.45: 452, 0.607; 0.50: 394, 0.662; 0.55: 345, 0.713; 0.60: 296, 0.760; 0.65: 244, 0.796; 0.70: 192, 0.831; 0.75: 146, 0.871; 0.80: 99, 0.908; 0.85: 41, 0.953; 0.90: 1, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 592, 0.439; 0.35: 496, 0.480; 0.40: 399, 0.518; 0.45: 315, 0.550; 0.50: 222, 0.574; 0.55: 102, 0.603; 0.60: 21, 0.616; 0.65: 2, 0.691
- **K=5**: model 1797033600, labels learned 194384, probability skill vs chance 0.2349, widened contest next: False
  - now: threshold 0.7043, hit rate recent 0.9073 / long run 0.8348
    - 6h: 7 calls (29 a day), hit rate 1.000, chance 0.178, naive rule 0.401, lift 5.60x
    - 24h: 47 calls (47 a day), hit rate 0.915, chance 0.188, naive rule 0.421, lift 4.86x
    - 7d: 422 calls (60 a day), hit rate 0.851, chance 0.190, naive rule 0.426, lift 4.47x
    - 30d: 1721 calls (57 a day), hit rate 0.823, chance 0.191, naive rule 0.428, lift 4.31x
  - next: threshold 0.4415, hit rate recent 0.5592 / long run 0.4922
    - 6h: 27 calls (110 a day), hit rate 0.630, chance 0.178, lift 3.53x
    - 24h: 114 calls (115 a day), hit rate 0.553, chance 0.188, lift 2.93x
    - 7d: 617 calls (88 a day), hit rate 0.483, chance 0.190, lift 2.54x
    - 30d: 2059 calls (69 a day), hit rate 0.483, chance 0.191, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.431; 0.35: 378, 0.471; 0.40: 309, 0.536; 0.45: 249, 0.598; 0.50: 192, 0.652; 0.55: 148, 0.697; 0.60: 116, 0.737; 0.65: 88, 0.775; 0.70: 56, 0.827; 0.75: 24, 0.859; 0.80: 2, 0.906
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 337, 0.401; 0.35: 255, 0.432; 0.40: 162, 0.463; 0.45: 68, 0.489; 0.50: 16, 0.535; 0.55: 3, 0.494; 0.60: 0, 0.400
- **K=8**: model 1797379200, labels learned 194381, probability skill vs chance 0.2299, widened contest next: False
  - now: threshold 0.5936, hit rate recent 0.764 / long run 0.7099
    - 6h: 9 calls (37 a day), hit rate 0.778, chance 0.113, naive rule 0.338, lift 6.89x
    - 24h: 54 calls (54 a day), hit rate 0.759, chance 0.125, naive rule 0.367, lift 6.07x
    - 7d: 372 calls (53 a day), hit rate 0.720, chance 0.124, naive rule 0.362, lift 5.82x
    - 30d: 1689 calls (56 a day), hit rate 0.697, chance 0.124, naive rule 0.361, lift 5.62x
  - next: threshold 0.3732, hit rate recent 0.4425 / long run 0.3977
    - 6h: 25 calls (103 a day), hit rate 0.520, chance 0.113, lift 4.61x
    - 24h: 101 calls (102 a day), hit rate 0.446, chance 0.125, lift 3.56x
    - 7d: 580 calls (83 a day), hit rate 0.395, chance 0.124, lift 3.19x
    - 30d: 2285 calls (76 a day), hit rate 0.399, chance 0.124, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 227, 0.466; 0.40: 173, 0.528; 0.45: 125, 0.582; 0.50: 92, 0.628; 0.55: 72, 0.668; 0.60: 49, 0.716; 0.65: 29, 0.764; 0.70: 12, 0.779; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 170, 0.362; 0.35: 97, 0.395; 0.40: 40, 0.413; 0.45: 11, 0.485; 0.50: 2, 0.557; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 194376, probability skill vs chance 0.2052, widened contest next: False
  - now: threshold 0.4841, hit rate recent 0.6632 / long run 0.59
    - 6h: 9 calls (38 a day), hit rate 0.778, chance 0.087, naive rule 0.310, lift 8.94x
    - 24h: 42 calls (42 a day), hit rate 0.690, chance 0.088, naive rule 0.340, lift 7.81x
    - 7d: 342 calls (49 a day), hit rate 0.637, chance 0.081, naive rule 0.314, lift 7.85x
    - 30d: 1557 calls (52 a day), hit rate 0.578, chance 0.080, naive rule 0.309, lift 7.20x
  - next: threshold 0.321, hit rate recent 0.3226 / long run 0.3098
    - 6h: 16 calls (67 a day), hit rate 0.250, chance 0.087, lift 2.88x
    - 24h: 53 calls (54 a day), hit rate 0.340, chance 0.088, lift 3.84x
    - 7d: 365 calls (52 a day), hit rate 0.323, chance 0.081, lift 3.98x
    - 30d: 1808 calls (60 a day), hit rate 0.315, chance 0.080, lift 3.93x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.400; 0.35: 116, 0.462; 0.40: 80, 0.521; 0.45: 58, 0.563; 0.50: 41, 0.597; 0.55: 25, 0.634; 0.60: 11, 0.638; 0.65: 2, 0.547
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 65, 0.315; 0.35: 22, 0.367; 0.40: 4, 0.366; 0.45: 0, 0.375

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 19.910 | 1.51% | 0.933 | 0.550 | 0.248 | 0.533 | 0.288 |
| 6h | 24.917 | 0.98% | 0.900 | 0.494 | 0.249 | 0.533 | 0.348 |
| 24h | 25.768 | 1.94% | 0.895 | 0.492 | 0.249 | 0.517 | 0.406 |
| 7d | 20.895 | 2.65% | 0.900 | 0.500 | 0.250 | 0.515 | 0.571 |
| 30d | 24.962 | 3.96% | 0.900 | 0.500 | 0.250 | 0.512 | 0.707 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 20.215 | 20.077 | 20.055 | 19.857 | 20.370 | 20.027 | 19.826 | 19.828 | 19.859 | 19.910 |
| 6h | 25.163 | 25.143 | 25.238 | 25.034 | 25.512 | 25.312 | 24.818 | 24.843 | 24.871 | 24.917 |
| 24h | 26.278 | 26.038 | 26.026 | 25.823 | 26.470 | 26.201 | 25.687 | 25.660 | 25.698 | 25.768 |
| 7d | 21.464 | 21.103 | 21.078 | 20.907 | 21.396 | 21.279 | 20.891 | 20.851 | 20.853 | 20.895 |
| 30d | 25.990 | 25.225 | 25.170 | 24.990 | 25.551 | 25.461 | 24.943 | 24.905 | 24.918 | 24.962 |

## Next candle

- candle starting 2026-12-16 03:52 UTC, last close 1401.2
- P(up) 0.4881, return quantiles (bp): {'05': -11.966, '10': -9.049, '25': -4.541, '40': -1.934, '50': -0.258, '60': 1.936, '75': 4.629, '90': 8.971, '95': 11.995}
- changepoint probability 0.1075, regime age 110.7 min
- agent weights: empirical 0.026, ewma 0.067, garch 0.064, har 0.154, bocpd 0.014, hmm 0.031, online_qr 0.311, lgbm 0.333

## Learning log

- 2026-12-14 00:00 UTC: {"garch": {"alpha": 0.0723, "beta": 0.8909}, "hmm": {"sd_bp": [4.02, 8.03, 21.09], "stay": [0.971, 0.952, 0.814]}, "lgbm": {"challenger_loss": 0.24494, "champion_loss": 0.2449, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49094, "challengers": 1, "chance_loss": 0.62108, "widened": false, "champion_loss": 0.48727, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39432, "challengers": 1, "chance_loss": 0.50783, "widened": false, "champion_loss": 0.39083, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28947, "challengers": 1, "chance_loss": 0.38187, "widened": false, "champion_loss": 0.28779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.21293, "challengers": 1, "chance_loss": 0.28884, "widened": false, "champion_loss": 0.21107, "promoted": false}}
- 2026-12-14 12:00 UTC: {"garch": {"alpha": 0.0603, "beta": 0.901}, "hmm": {"sd_bp": [3.95, 7.53, 19.62], "stay": [0.969, 0.95, 0.788]}}
- 2026-12-15 00:00 UTC: {"garch": {"alpha": 0.1078, "beta": 0.8262}, "hmm": {"sd_bp": [3.93, 7.71, 24.86], "stay": [0.968, 0.951, 0.696]}, "lgbm": {"challenger_loss": 0.24869, "champion_loss": 0.24874, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47622, "challengers": 1, "chance_loss": 0.60491, "widened": false, "champion_loss": 0.4732, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3765, "challengers": 1, "chance_loss": 0.49053, "widened": false, "champion_loss": 0.37405, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27939, "challengers": 1, "chance_loss": 0.37135, "widened": false, "champion_loss": 0.27842, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20679, "challengers": 1, "chance_loss": 0.27843, "widened": false, "champion_loss": 0.20634, "promoted": false}}
- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.98, 7.92, 26.02], current probabilities: [0.697, 0.298, 0.005]
- live generator: {'versions': 60, 'latest_effective': '2026-12-16 04:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.399, 'l_abs': 0.691, 'l_hi': 0.683, 'l_lo': 0.668, 'b05': 0.787, 'b25': 0.71, 'b75': 0.72, 'b95': 0.75}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5]], 'cone_width': [51.14, 4.134, 1.412, 554.862, 193277.012, 4.183, 3.895, 183617.908, 1.814, 5.841, 1.42, 5.325, 2146.36, 3670.287]}
- calibration offsets (in sigma): {'05': -0.0345, '10': -0.029, '25': 0.0275, '40': 0.004, '50': 0.005, '60': 0.086, '75': 0.0525, '90': 0.039, '95': 0.0045}
