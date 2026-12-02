# ETH-USD 60s candle generator - report

- generated: 2026-12-02 18:35 UTC
- last closed candle: 2026-12-02 18:35 UTC (staleness 0.4 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.501 (670) [0.475, 0.533] | 0.513 (2877) [0.498, 0.528] | 0.514 (8727) [0.504, 0.524] | 0.515 (5755) [0.503, 0.528] | 0.527 (74) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.560 (788) | 0.558 (5440) [0.546, 0.572] | 0.546 (23762) [0.539, 0.553] | 0.529 (71558) [0.524, 0.534] | 0.545 (47320) [0.541, 0.550] | 0.536 (621) | 0.500 | flat +0.004 (noise 0.011) |
| colour_confident | 0.586 (111) | 0.572 (1145) [0.558, 0.587] | 0.568 (4536) [0.558, 0.578] | 0.583 (9048) [0.574, 0.591] | 0.583 (9048) [0.574, 0.591] | 0.585 (123) | 0.500 | flat -0.007 (noise 0.020) |
| colour_next | 0.537 (1435) | 0.539 (10040) [0.532, 0.548] | 0.533 (42976) [0.529, 0.537] | 0.521 (130132) [0.518, 0.524] | 0.531 (85783) [0.529, 0.534] | 0.518 (1108) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.501 (20090) | 0.502 (140560) [0.499, 0.505] | 0.502 (601664) [0.501, 0.503] | 0.501 (1821848) [0.501, 0.502] | 0.501 (1200962) [0.501, 0.502] | 0.510 (15512) | 0.500 | flat -0.000 (noise 0.002) |
| colour_strong | 0.600 (30) | 0.576 (321) [0.524, 0.629] | 0.593 (1226) [0.567, 0.615] | 0.613 (2439) [0.596, 0.627] | 0.613 (2439) [0.596, 0.627] | 0.710 (31) | 0.500 | flat -0.021 (noise 0.042) |
| reversal_k13_next | 0.359 (78) | 0.318 (421) [0.278, 0.358] | 0.335 (1878) [0.317, 0.355] | 0.318 (5917) [0.308, 0.327] | 0.328 (3812) [0.317, 0.339] | 0.382 (55) | 0.078 | flat -0.042 (noise 0.037) |
| reversal_k13_now | 0.593 (54) | 0.607 (366) [0.564, 0.649] | 0.585 (1550) [0.563, 0.608] | 0.577 (4697) [0.565, 0.590] | 0.576 (3225) [0.561, 0.592] | 0.676 (37) | 0.078 | flat +0.018 (noise 0.039) |
| reversal_k3_next | 0.727 (77) | 0.645 (681) [0.618, 0.677] | 0.614 (2515) [0.598, 0.631] | 0.594 (8038) [0.586, 0.602] | 0.597 (5598) [0.587, 0.607] | 0.550 (60) | 0.295 | up +0.051 (noise 0.025) |
| reversal_k3_now | 0.980 (49) | 0.948 (406) [0.932, 0.966] | 0.931 (1713) [0.924, 0.939] | 0.936 (5221) [0.931, 0.941] | 0.933 (3458) [0.927, 0.939] | 0.974 (38) | 0.294 | flat +0.018 (noise 0.017) |
| reversal_k5_next | 0.621 (66) | 0.497 (485) [0.459, 0.542] | 0.503 (1800) [0.482, 0.527] | 0.487 (6690) [0.476, 0.498] | 0.484 (4700) [0.471, 0.499] | 0.451 (71) | 0.187 | flat -0.011 (noise 0.044) |
| reversal_k5_now | 0.784 (51) | 0.831 (373) [0.800, 0.866] | 0.796 (1726) [0.779, 0.813] | 0.818 (4977) [0.808, 0.827] | 0.808 (3366) [0.798, 0.819] | 0.816 (38) | 0.188 | flat +0.015 (noise 0.027) |
| reversal_k8_next | 0.517 (60) | 0.410 (481) [0.366, 0.455] | 0.419 (2070) [0.401, 0.439] | 0.400 (7021) [0.391, 0.410] | 0.402 (4915) [0.391, 0.414] | 0.339 (56) | 0.122 | flat -0.022 (noise 0.036) |
| reversal_k8_now | 0.733 (60) | 0.704 (395) [0.658, 0.745] | 0.681 (1667) [0.664, 0.701] | 0.695 (4848) [0.683, 0.707] | 0.686 (3261) [0.672, 0.700] | 0.806 (36) | 0.122 | flat +0.018 (noise 0.032) |
| overall | 0.507 (22116) | 0.507 (154878) [0.505, 0.509] | 0.506 (662436) [0.505, 0.507] | 0.505 (2008116) [0.504, 0.505] | 0.505 (1324835) [0.505, 0.506] | 0.512 (17085) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0903, 0.1308] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5383, 'levels': [{'threshold': 0.0903, 'calls_per_day': 144.4, 'win_rate': 0.5675}, {'threshold': 0.1308, 'calls_per_day': 36.0, 'win_rate': 0.6126}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42973, 'rate': 0.5328}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15252 | 0.361 | 0.536 (15078) | 0.561 (2054) | 0.739 (2562) |
| volatility: normal | 15251 | 0.380 | 0.524 (15198) | 0.561 (1584) | 0.766 (2393) |
| volatility: wild | 15252 | 0.391 | 0.538 (15216) | 0.586 (1250) | 0.760 (2116) |
| session: Asia 00-08 | 15360 | 0.376 | 0.533 (15263) | 0.556 (1766) | 0.757 (2284) |
| session: Europe 08-13 | 9600 | 0.372 | 0.533 (9524) | 0.588 (1162) | 0.781 (1510) |
| session: US 13-21 | 15215 | 0.385 | 0.534 (15152) | 0.593 (1343) | 0.742 (2367) |
| session: late 21-24 | 5580 | 0.374 | 0.528 (5553) | 0.506 (617) | 0.734 (910) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.404 | 0.407 | 0.307 | 0.307 | 0.483 | 0.287 | 0.521 | 1.624 |
| 6h | 360 | 0.390 | 0.389 | 0.302 | 0.358 | 0.517 | 0.266 | 0.514 | 1.256 |
| 24h | 1440 | 0.375 | 0.373 | 0.293 | 0.331 | 0.514 | 0.257 | 0.493 | 1.110 |
| 7d | 10080 | 0.380 | 0.372 | 0.291 | 0.325 | 0.538 | 0.270 | 0.490 | 1.202 |
| 30d | 43200 | 0.380 | 0.373 | 0.292 | 0.325 | 0.533 | 0.268 | 0.491 | 1.235 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.404 / 0.483 / 0.967; 2: 0.365 / 0.500 / 0.700; 3: 0.417 / 0.583 / 0.383; 4: 0.369 / 0.450 / 0.500; 5: 0.402 / 0.567 / 0.383; 6: 0.392 / 0.533 / 1.000; 7: 0.411 / 0.583 / 1.000; 8: 0.400 / 0.600 / 1.000; 9: 0.387 / 0.550 / 1.000; 10: 0.401 / 0.600 / 1.000; 11: 0.386 / 0.533 / 1.000; 12: 0.384 / 0.500 / 1.000; 13: 0.425 / 0.633 / 1.000; 14: 0.424 / 0.650 / 1.000; 15: 0.379 / 0.517 / 1.000
- 6h: 1: 0.390 / 0.517 / 0.903; 2: 0.363 / 0.469 / 0.656; 3: 0.377 / 0.533 / 0.353; 4: 0.378 / 0.519 / 0.367; 5: 0.372 / 0.492 / 0.347; 6: 0.388 / 0.561 / 1.000; 7: 0.396 / 0.581 / 1.000; 8: 0.393 / 0.594 / 1.000; 9: 0.388 / 0.558 / 0.992; 10: 0.388 / 0.561 / 1.000; 11: 0.388 / 0.558 / 1.000; 12: 0.384 / 0.550 / 1.000; 13: 0.383 / 0.553 / 1.000; 14: 0.389 / 0.575 / 1.000; 15: 0.364 / 0.483 / 1.000
- 24h: 1: 0.375 / 0.514 / 0.886; 2: 0.360 / 0.484 / 0.712; 3: 0.365 / 0.495 / 0.499; 4: 0.368 / 0.511 / 0.496; 5: 0.366 / 0.494 / 0.487; 6: 0.366 / 0.504 / 0.890; 7: 0.365 / 0.509 / 0.907; 8: 0.361 / 0.498 / 0.936; 9: 0.368 / 0.512 / 0.959; 10: 0.371 / 0.523 / 0.960; 11: 0.363 / 0.506 / 0.953; 12: 0.365 / 0.514 / 0.942; 13: 0.363 / 0.514 / 0.944; 14: 0.369 / 0.532 / 0.942; 15: 0.362 / 0.497 / 0.940
- 7d: 1: 0.380 / 0.538 / 0.898; 2: 0.360 / 0.487 / 0.873; 3: 0.366 / 0.513 / 0.847; 4: 0.362 / 0.503 / 0.848; 5: 0.363 / 0.505 / 0.846; 6: 0.359 / 0.495 / 0.875; 7: 0.362 / 0.511 / 0.884; 8: 0.360 / 0.511 / 0.897; 9: 0.360 / 0.503 / 0.904; 10: 0.359 / 0.500 / 0.908; 11: 0.359 / 0.502 / 0.900; 12: 0.357 / 0.503 / 0.896; 13: 0.358 / 0.503 / 0.897; 14: 0.358 / 0.507 / 0.902; 15: 0.356 / 0.498 / 0.900
- 30d: 1: 0.380 / 0.533 / 0.898; 2: 0.364 / 0.490 / 0.894; 3: 0.369 / 0.513 / 0.888; 4: 0.365 / 0.498 / 0.888; 5: 0.366 / 0.504 / 0.888; 6: 0.363 / 0.499 / 0.895; 7: 0.365 / 0.505 / 0.896; 8: 0.365 / 0.508 / 0.898; 9: 0.363 / 0.500 / 0.902; 10: 0.364 / 0.505 / 0.901; 11: 0.364 / 0.506 / 0.900; 12: 0.362 / 0.504 / 0.899; 13: 0.361 / 0.499 / 0.900; 14: 0.362 / 0.503 / 0.900; 15: 0.361 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.062 (body 0.025, range 0.098); 'price stays where it was' would score 0.110; colour right 0.583; typical miss of the close 13.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.085 (body 0.051, range 0.119); 'price stays where it was' would score 0.109; colour right 0.494; typical miss of the close 19.8 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.100 (body 0.064, range 0.137); 'price stays where it was' would score 0.121; colour right 0.523; typical miss of the close 13.6 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.124 (body 0.081, range 0.167); 'price stays where it was' would score 0.137; colour right 0.501; typical miss of the close 10.9 bp; chain ended on the right side 0.509 of 670 chains; n=10080
- 30d: match 0.127 (body 0.083, range 0.170); 'price stays where it was' would score 0.132; colour right 0.503; typical miss of the close 11.8 bp; chain ended on the right side 0.513 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 6.3; 2: 0.204 / 7.2; 3: 0.168 / 9.1; 4: 0.137 / 9.7; 5: 0.122 / 10.3; 6: 0.121 / 11.5; 7: 0.114 / 11.9; 8: 0.103 / 13.1; 9: 0.090 / 13.8; 10: 0.086 / 14.2; 11: 0.087 / 14.9; 12: 0.082 / 15.2; 13: 0.077 / 16.0; 14: 0.069 / 16.2; 15: 0.068 / 16.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 175109, probability skill vs chance 0.2366, widened contest next: True
  - now: threshold 0.828, hit rate recent 0.9659 / long run 0.9414
    - 6h: 10 calls (41 a day), hit rate 1.000, chance 0.285, naive rule 0.491, lift 3.51x
    - 24h: 47 calls (47 a day), hit rate 0.979, chance 0.297, naive rule 0.495, lift 3.29x
    - 7d: 395 calls (56 a day), hit rate 0.952, chance 0.301, naive rule 0.524, lift 3.16x
    - 30d: 1708 calls (57 a day), hit rate 0.933, chance 0.296, naive rule 0.509, lift 3.15x
  - next: threshold 0.5503, hit rate recent 0.5926 / long run 0.6279
    - 6h: 24 calls (97 a day), hit rate 0.500, chance 0.285, lift 1.76x
    - 24h: 76 calls (76 a day), hit rate 0.592, chance 0.297, lift 1.99x
    - 7d: 637 calls (91 a day), hit rate 0.651, chance 0.301, lift 2.16x
    - 30d: 2482 calls (83 a day), hit rate 0.610, chance 0.296, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.507; 0.35: 530, 0.531; 0.40: 488, 0.568; 0.45: 429, 0.627; 0.50: 376, 0.676; 0.55: 329, 0.721; 0.60: 279, 0.765; 0.65: 232, 0.796; 0.70: 182, 0.830; 0.75: 144, 0.865; 0.80: 95, 0.901; 0.85: 39, 0.944; 0.90: 2, 0.942
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 580, 0.439; 0.35: 485, 0.475; 0.40: 380, 0.517; 0.45: 290, 0.551; 0.50: 189, 0.577; 0.55: 77, 0.604; 0.60: 9, 0.643; 0.65: 0, 0.571
- **K=5**: model 1795824000, labels learned 175107, probability skill vs chance 0.2311, widened contest next: True
  - now: threshold 0.6952, hit rate recent 0.8101 / long run 0.8138
    - 6h: 6 calls (24 a day), hit rate 1.000, chance 0.170, naive rule 0.386, lift 5.88x
    - 24h: 49 calls (49 a day), hit rate 0.776, chance 0.192, naive rule 0.417, lift 4.05x
    - 7d: 352 calls (50 a day), hit rate 0.841, chance 0.194, naive rule 0.439, lift 4.33x
    - 30d: 1715 calls (57 a day), hit rate 0.797, chance 0.190, naive rule 0.420, lift 4.20x
  - next: threshold 0.4393, hit rate recent 0.462 / long run 0.4971
    - 6h: 20 calls (82 a day), hit rate 0.350, chance 0.170, lift 2.06x
    - 24h: 91 calls (91 a day), hit rate 0.462, chance 0.192, lift 2.41x
    - 7d: 511 calls (73 a day), hit rate 0.497, chance 0.194, lift 2.56x
    - 30d: 1823 calls (61 a day), hit rate 0.499, chance 0.190, lift 2.63x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 368, 0.474; 0.40: 299, 0.542; 0.45: 240, 0.602; 0.50: 187, 0.651; 0.55: 148, 0.685; 0.60: 116, 0.729; 0.65: 86, 0.763; 0.70: 55, 0.807; 0.75: 26, 0.845; 0.80: 4, 0.844
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.398; 0.35: 246, 0.434; 0.40: 158, 0.462; 0.45: 63, 0.498; 0.50: 10, 0.574; 0.55: 1, 0.545
- **K=8**: model 1796083200, labels learned 175104, probability skill vs chance 0.2241, widened contest next: False
  - now: threshold 0.5835, hit rate recent 0.754 / long run 0.6978
    - 6h: 8 calls (33 a day), hit rate 1.000, chance 0.103, naive rule 0.319, lift 9.72x
    - 24h: 50 calls (50 a day), hit rate 0.760, chance 0.121, naive rule 0.350, lift 6.30x
    - 7d: 383 calls (55 a day), hit rate 0.710, chance 0.124, naive rule 0.375, lift 5.71x
    - 30d: 1669 calls (56 a day), hit rate 0.684, chance 0.124, naive rule 0.355, lift 5.53x
  - next: threshold 0.3686, hit rate recent 0.3918 / long run 0.4156
    - 6h: 19 calls (78 a day), hit rate 0.368, chance 0.103, lift 3.58x
    - 24h: 69 calls (69 a day), hit rate 0.362, chance 0.121, lift 3.00x
    - 7d: 477 calls (68 a day), hit rate 0.413, chance 0.124, lift 3.32x
    - 30d: 2089 calls (70 a day), hit rate 0.416, chance 0.124, lift 3.36x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 266, 0.421; 0.35: 210, 0.478; 0.40: 163, 0.531; 0.45: 122, 0.576; 0.50: 90, 0.629; 0.55: 67, 0.668; 0.60: 45, 0.713; 0.65: 26, 0.765; 0.70: 9, 0.818; 0.75: 1, 0.809
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 156, 0.374; 0.35: 87, 0.406; 0.40: 35, 0.435; 0.45: 9, 0.485; 0.50: 2, 0.638; 0.55: 0, 0.333
- **K=13**: model 1796083200, labels learned 175099, probability skill vs chance 0.2158, widened contest next: False
  - now: threshold 0.4722, hit rate recent 0.6346 / long run 0.5981
    - 6h: 7 calls (29 a day), hit rate 1.000, chance 0.081, naive rule 0.352, lift 12.32x
    - 24h: 53 calls (54 a day), hit rate 0.623, chance 0.085, naive rule 0.331, lift 7.33x
    - 7d: 366 calls (52 a day), hit rate 0.604, chance 0.081, naive rule 0.327, lift 7.43x
    - 30d: 1552 calls (52 a day), hit rate 0.588, chance 0.081, naive rule 0.308, lift 7.26x
  - next: threshold 0.296, hit rate recent 0.3405 / long run 0.3365
    - 6h: 18 calls (75 a day), hit rate 0.333, chance 0.081, lift 4.11x
    - 24h: 72 calls (73 a day), hit rate 0.319, chance 0.085, lift 3.76x
    - 7d: 419 calls (60 a day), hit rate 0.325, chance 0.081, lift 3.99x
    - 30d: 1894 calls (63 a day), hit rate 0.335, chance 0.081, lift 4.13x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 148, 0.421; 0.35: 108, 0.471; 0.40: 75, 0.533; 0.45: 53, 0.586; 0.50: 37, 0.621; 0.55: 22, 0.659; 0.60: 10, 0.675; 0.65: 2, 0.562
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 58, 0.341; 0.35: 16, 0.383; 0.40: 2, 0.444

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 12.641 | 1.77% | 0.950 | 0.550 | 0.248 | 0.567 | 0.003 |
| 6h | 20.408 | 2.80% | 0.914 | 0.522 | 0.249 | 0.528 | 0.509 |
| 24h | 17.561 | 2.47% | 0.908 | 0.502 | 0.250 | 0.511 | 0.527 |
| 7d | 18.188 | 3.95% | 0.902 | 0.500 | 0.250 | 0.516 | 0.571 |
| 30d | 20.773 | 4.59% | 0.900 | 0.500 | 0.250 | 0.509 | 0.675 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 12.869 | 12.944 | 12.893 | 12.770 | 12.876 | 12.849 | 12.663 | 12.665 | 12.704 | 12.641 |
| 6h | 20.996 | 20.705 | 20.554 | 20.479 | 20.992 | 20.581 | 20.303 | 20.364 | 20.384 | 20.408 |
| 24h | 18.006 | 17.758 | 17.649 | 17.618 | 17.939 | 17.709 | 17.535 | 17.514 | 17.529 | 17.561 |
| 7d | 18.936 | 18.433 | 18.347 | 18.235 | 18.696 | 18.451 | 18.164 | 18.148 | 18.158 | 18.188 |
| 30d | 21.773 | 20.978 | 20.920 | 20.828 | 21.238 | 21.105 | 20.753 | 20.725 | 20.738 | 20.773 |

## Next candle

- candle starting 2026-12-02 18:35 UTC, last close 1662.29
- P(up) 0.4784, return quantiles (bp): {'05': -8.626, '10': -6.387, '25': -3.159, '40': -1.458, '50': -0.273, '60': 1.012, '75': 3.621, '90': 7.289, '95': 8.87}
- changepoint probability 0.0528, regime age 72.6 min
- agent weights: empirical 0.012, ewma 0.049, garch 0.107, har 0.150, bocpd 0.015, hmm 0.082, online_qr 0.297, lgbm 0.287

## Learning log

- 2026-11-30 12:00 UTC: {"garch": {"alpha": 0.1385, "beta": 0.7806}, "hmm": {"sd_bp": [3.91, 7.87, 26.45], "stay": [0.964, 0.926, 0.789]}}
- 2026-12-01 00:00 UTC: {"garch": {"alpha": 0.1423, "beta": 0.7835}, "hmm": {"sd_bp": [3.88, 7.7, 24.53], "stay": [0.965, 0.935, 0.789]}, "lgbm": {"challenger_loss": 0.24473, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47443, "challengers": 1, "chance_loss": 0.61279, "widened": false, "champion_loss": 0.4717, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37313, "challengers": 3, "chance_loss": 0.48511, "widened": true, "champion_loss": 0.37254, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27104, "challengers": 3, "chance_loss": 0.36929, "widened": true, "champion_loss": 0.27176, "promoted": true}, "reversal_k13": {"challenger_loss": 0.18874, "challengers": 3, "chance_loss": 0.26824, "widened": true, "champion_loss": 0.18874, "promoted": true}}
- 2026-12-01 12:00 UTC: {"garch": {"alpha": 0.1345, "beta": 0.7929}, "hmm": {"sd_bp": [3.91, 7.66, 23.56], "stay": [0.967, 0.937, 0.778]}}
- 2026-12-02 00:00 UTC: {"garch": {"alpha": 0.1341, "beta": 0.7747}, "hmm": {"sd_bp": [3.93, 7.52, 22.54], "stay": [0.967, 0.934, 0.726]}, "lgbm": {"challenger_loss": 0.25228, "champion_loss": 0.25223, "promoted": false}, "reversal_k3": {"challenger_loss": 0.46914, "challengers": 1, "chance_loss": 0.60385, "widened": false, "champion_loss": 0.46524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36045, "challengers": 1, "chance_loss": 0.47728, "widened": false, "champion_loss": 0.35778, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26946, "challengers": 1, "chance_loss": 0.37003, "widened": false, "champion_loss": 0.2678, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20053, "challengers": 3, "chance_loss": 0.28708, "widened": true, "champion_loss": 0.19965, "promoted": false}}
- 2026-12-02 12:00 UTC: {"garch": {"alpha": 0.136, "beta": 0.7481}, "hmm": {"sd_bp": [4.1, 7.53, 22.82], "stay": [0.962, 0.933, 0.715]}}
- HMM volatility states (sd, bp per minute): [4.1, 7.53, 22.82], current probabilities: [0.897, 0.1, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-02 18:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.531, 'l_abs': 0.735, 'l_hi': 0.72, 'l_lo': 0.742, 'b05': 0.729, 'b25': 0.756, 'b75': 0.713, 'b95': 0.739}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.5], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [320.081, 85246.824, 109004.798, 143303.345, 325.668, 119.696, 16.342, 1.144, 1.839, 3.892, 8.886, 6.337, 6.859, 8.689]}
- calibration offsets (in sigma): {'05': 0.067, '10': 0.054, '25': 0.015, '40': -0.074, '50': -0.08, '60': -0.076, '75': -0.035, '90': -0.004, '95': -0.077}
