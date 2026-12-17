# ETH-USD 60s candle generator - report

- generated: 2026-12-17 08:57 UTC
- last closed candle: 2026-12-17 08:57 UTC (staleness 0.2 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.500 (672) [0.478, 0.521] | 0.503 (2877) [0.491, 0.516] | 0.511 (10166) [0.503, 0.521] | 0.511 (7194) [0.501, 0.522] | 0.486 (35) | 0.500 | flat +0.005 (noise 0.027) |
| colour_clear | 0.548 (821) | 0.548 (5550) [0.541, 0.556] | 0.547 (23474) [0.541, 0.552] | 0.530 (83272) [0.526, 0.535] | 0.544 (59034) [0.541, 0.548] | 0.567 (282) | 0.500 | flat +0.015 (noise 0.009) |
| colour_confident | 0.585 (123) | 0.597 (966) [0.568, 0.633] | 0.574 (4526) [0.562, 0.585] | 0.582 (10915) [0.573, 0.589] | 0.582 (10915) [0.573, 0.589] | 0.583 (60) | 0.500 | flat +0.046 (noise 0.027) |
| colour_next | 0.525 (1434) | 0.530 (10042) [0.525, 0.536] | 0.532 (43043) [0.528, 0.536] | 0.522 (151652) [0.519, 0.525] | 0.531 (107303) [0.528, 0.533] | 0.557 (533) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.500 (20076) | 0.503 (140588) [0.500, 0.506] | 0.503 (602602) [0.501, 0.504] | 0.501 (2123128) [0.501, 0.502] | 0.502 (1502242) [0.501, 0.503] | 0.502 (7462) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.540 (37) | 0.623 (284) [0.581, 0.669] | 0.599 (1243) [0.574, 0.622] | 0.613 (2923) [0.598, 0.627] | 0.613 (2923) [0.598, 0.627] | 0.571 (14) | 0.500 | flat +0.028 (noise 0.048) |
| reversal_k13_next | 0.333 (42) | 0.328 (348) [0.300, 0.357] | 0.316 (1778) [0.297, 0.335] | 0.316 (6774) [0.307, 0.324] | 0.323 (4669) [0.313, 0.333] | 0.400 (15) | 0.078 | flat +0.058 (noise 0.033) |
| reversal_k13_now | 0.592 (49) | 0.635 (345) [0.612, 0.661] | 0.579 (1563) [0.556, 0.603] | 0.576 (5460) [0.565, 0.587] | 0.575 (3988) [0.561, 0.589] | 0.643 (14) | 0.078 | up +0.132 (noise 0.037) |
| reversal_k3_next | 0.636 (99) | 0.614 (734) [0.594, 0.634] | 0.611 (3271) [0.597, 0.625] | 0.597 (9617) [0.589, 0.604] | 0.600 (7177) [0.591, 0.609] | 0.571 (28) | 0.295 | flat +0.005 (noise 0.025) |
| reversal_k3_now | 0.942 (69) | 0.954 (499) [0.942, 0.966] | 0.937 (1925) [0.927, 0.946] | 0.935 (6281) [0.931, 0.941] | 0.933 (4518) [0.927, 0.939] | 0.842 (19) | 0.295 | up +0.042 (noise 0.016) |
| reversal_k5_next | 0.529 (87) | 0.491 (621) [0.460, 0.521] | 0.484 (2070) [0.465, 0.503] | 0.486 (7855) [0.476, 0.496] | 0.483 (5865) [0.472, 0.495] | 0.385 (39) | 0.188 | flat +0.029 (noise 0.031) |
| reversal_k5_now | 0.904 (52) | 0.875 (416) [0.857, 0.895] | 0.828 (1718) [0.812, 0.843] | 0.820 (5839) [0.811, 0.829] | 0.813 (4228) [0.803, 0.824] | 0.800 (20) | 0.188 | up +0.089 (noise 0.027) |
| reversal_k8_next | 0.411 (56) | 0.399 (546) [0.369, 0.427] | 0.401 (2266) [0.383, 0.418] | 0.398 (8154) [0.389, 0.407] | 0.399 (6048) [0.389, 0.409] | 0.421 (19) | 0.122 | flat +0.032 (noise 0.030) |
| reversal_k8_now | 0.808 (47) | 0.736 (375) [0.706, 0.764] | 0.703 (1682) [0.686, 0.721] | 0.698 (5644) [0.687, 0.709] | 0.692 (4057) [0.680, 0.705] | 0.769 (13) | 0.122 | flat +0.053 (noise 0.033) |
| overall | 0.505 (22107) | 0.508 (155186) [0.505, 0.511] | 0.507 (664795) [0.506, 0.508] | 0.505 (2340570) [0.504, 0.506] | 0.506 (1657289) [0.505, 0.507] | 0.507 (8197) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07644, 0.1133] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5319, 'levels': [{'threshold': 0.07644, 'calls_per_day': 145.5, 'win_rate': 0.5988}, {'threshold': 0.1133, 'calls_per_day': 36.3, 'win_rate': 0.6314}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43039, 'rate': 0.5327}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15059 | 0.378 | 0.531 (14975) | 0.568 (2078) | 0.770 (2540) |
| volatility: normal | 15059 | 0.385 | 0.531 (15011) | 0.584 (1589) | 0.777 (2342) |
| volatility: wild | 15059 | 0.391 | 0.534 (15022) | 0.568 (1157) | 0.760 (2284) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.568 (1707) | 0.780 (2342) |
| session: Europe 08-13 | 9357 | 0.384 | 0.538 (9319) | 0.592 (1050) | 0.776 (1507) |
| session: US 13-21 | 14880 | 0.390 | 0.534 (14831) | 0.586 (1422) | 0.748 (2453) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5556) | 0.529 (645) | 0.790 (864) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.400 | 0.369 | 0.296 | 0.296 | 0.567 | 0.306 | 0.494 | 1.254 |
| 6h | 360 | 0.393 | 0.383 | 0.290 | 0.329 | 0.539 | 0.284 | 0.502 | 1.180 |
| 24h | 1440 | 0.391 | 0.387 | 0.302 | 0.343 | 0.532 | 0.275 | 0.508 | 1.178 |
| 7d | 10080 | 0.386 | 0.380 | 0.299 | 0.339 | 0.532 | 0.266 | 0.506 | 1.255 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.334 | 0.533 | 0.267 | 0.503 | 1.215 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.400 / 0.567 / 0.867; 2: 0.369 / 0.467 / 1.000; 3: 0.376 / 0.400 / 0.867; 4: 0.374 / 0.467 / 0.900; 5: 0.397 / 0.583 / 1.000; 6: 0.401 / 0.583 / 1.000; 7: 0.387 / 0.567 / 0.900; 8: 0.354 / 0.417 / 0.933; 9: 0.376 / 0.533 / 1.000; 10: 0.396 / 0.583 / 1.000; 11: 0.349 / 0.400 / 0.983; 12: 0.412 / 0.583 / 1.000; 13: 0.398 / 0.533 / 1.000; 14: 0.388 / 0.533 / 1.000; 15: 0.402 / 0.583 / 1.000
- 6h: 1: 0.393 / 0.539 / 0.903; 2: 0.393 / 0.561 / 0.997; 3: 0.372 / 0.453 / 0.914; 4: 0.357 / 0.436 / 0.919; 5: 0.393 / 0.528 / 1.000; 6: 0.378 / 0.494 / 1.000; 7: 0.382 / 0.531 / 0.981; 8: 0.390 / 0.553 / 0.989; 9: 0.382 / 0.506 / 1.000; 10: 0.379 / 0.520 / 1.000; 11: 0.363 / 0.450 / 0.997; 12: 0.384 / 0.508 / 1.000; 13: 0.387 / 0.514 / 1.000; 14: 0.380 / 0.494 / 1.000; 15: 0.384 / 0.506 / 1.000
- 24h: 1: 0.391 / 0.532 / 0.906; 2: 0.391 / 0.531 / 0.999; 3: 0.374 / 0.482 / 0.909; 4: 0.375 / 0.491 / 0.909; 5: 0.379 / 0.492 / 1.000; 6: 0.374 / 0.486 / 1.000; 7: 0.372 / 0.486 / 0.905; 8: 0.381 / 0.525 / 0.901; 9: 0.374 / 0.492 / 1.000; 10: 0.376 / 0.504 / 0.922; 11: 0.368 / 0.483 / 0.909; 12: 0.379 / 0.504 / 0.885; 13: 0.379 / 0.512 / 0.906; 14: 0.372 / 0.486 / 1.000; 15: 0.377 / 0.499 / 1.000
- 7d: 1: 0.386 / 0.532 / 0.899; 2: 0.376 / 0.508 / 0.906; 3: 0.374 / 0.499 / 0.902; 4: 0.373 / 0.501 / 0.901; 5: 0.374 / 0.500 / 0.890; 6: 0.374 / 0.499 / 0.861; 7: 0.374 / 0.506 / 0.905; 8: 0.372 / 0.504 / 0.901; 9: 0.373 / 0.509 / 0.865; 10: 0.372 / 0.504 / 0.903; 11: 0.373 / 0.511 / 0.902; 12: 0.371 / 0.501 / 0.892; 13: 0.373 / 0.506 / 0.901; 14: 0.368 / 0.491 / 0.884; 15: 0.372 / 0.504 / 0.882
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.506 / 0.900; 4: 0.370 / 0.499 / 0.900; 5: 0.371 / 0.504 / 0.898; 6: 0.368 / 0.497 / 0.891; 7: 0.369 / 0.504 / 0.901; 8: 0.369 / 0.506 / 0.901; 9: 0.368 / 0.504 / 0.891; 10: 0.368 / 0.505 / 0.901; 11: 0.368 / 0.506 / 0.901; 12: 0.367 / 0.503 / 0.899; 13: 0.367 / 0.503 / 0.901; 14: 0.366 / 0.501 / 0.897; 15: 0.366 / 0.501 / 0.896

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.081 (body 0.047, range 0.115); 'price stays where it was' would score 0.116; colour right 0.483; typical miss of the close 16.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.109 (body 0.063, range 0.155); 'price stays where it was' would score 0.138; colour right 0.455; typical miss of the close 11.5 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.124 (body 0.076, range 0.172); 'price stays where it was' would score 0.134; colour right 0.498; typical miss of the close 15.6 bp; chain ended on the right side 0.490 of 96 chains; n=1440
- 7d: match 0.126 (body 0.081, range 0.171); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 12.6 bp; chain ended on the right side 0.496 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.503 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.198 / 8.9; 3: 0.163 / 11.1; 4: 0.132 / 11.8; 5: 0.118 / 12.7; 6: 0.120 / 14.3; 7: 0.112 / 14.7; 8: 0.100 / 16.6; 9: 0.089 / 17.1; 10: 0.081 / 18.1; 11: 0.084 / 18.3; 12: 0.079 / 18.9; 13: 0.075 / 19.0; 14: 0.071 / 19.9; 15: 0.065 / 20.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 196131, probability skill vs chance 0.2415, widened contest next: False
  - now: threshold 0.8496, hit rate recent 0.9229 / long run 0.9371
    - 6h: 14 calls (57 a day), hit rate 0.857, chance 0.328, naive rule 0.571, lift 2.61x
    - 24h: 65 calls (65 a day), hit rate 0.938, chance 0.314, naive rule 0.540, lift 2.99x
    - 7d: 485 calls (69 a day), hit rate 0.951, chance 0.302, naive rule 0.513, lift 3.15x
    - 30d: 1931 calls (64 a day), hit rate 0.935, chance 0.299, naive rule 0.516, lift 3.12x
  - next: threshold 0.5695, hit rate recent 0.6322 / long run 0.6132
    - 6h: 24 calls (97 a day), hit rate 0.625, chance 0.328, lift 1.90x
    - 24h: 86 calls (86 a day), hit rate 0.628, chance 0.314, lift 2.00x
    - 7d: 717 calls (102 a day), hit rate 0.611, chance 0.302, lift 2.03x
    - 30d: 3268 calls (109 a day), hit rate 0.611, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.512; 0.35: 533, 0.536; 0.40: 505, 0.559; 0.45: 454, 0.606; 0.50: 396, 0.661; 0.55: 347, 0.713; 0.60: 298, 0.760; 0.65: 245, 0.796; 0.70: 193, 0.833; 0.75: 147, 0.872; 0.80: 100, 0.906; 0.85: 42, 0.951; 0.90: 1, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 595, 0.439; 0.35: 498, 0.481; 0.40: 402, 0.518; 0.45: 318, 0.552; 0.50: 226, 0.576; 0.55: 105, 0.606; 0.60: 22, 0.612; 0.65: 2, 0.693
- **K=5**: model 1797033600, labels learned 196129, probability skill vs chance 0.2313, widened contest next: False
  - now: threshold 0.7017, hit rate recent 0.8824 / long run 0.8383
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.215, naive rule 0.485, lift 4.29x
    - 24h: 53 calls (53 a day), hit rate 0.887, chance 0.193, naive rule 0.439, lift 4.59x
    - 7d: 407 calls (58 a day), hit rate 0.882, chance 0.193, naive rule 0.430, lift 4.58x
    - 30d: 1719 calls (57 a day), hit rate 0.828, chance 0.191, naive rule 0.429, lift 4.33x
  - next: threshold 0.4411, hit rate recent 0.4641 / long run 0.4864
    - 6h: 27 calls (110 a day), hit rate 0.444, chance 0.215, lift 2.06x
    - 24h: 87 calls (87 a day), hit rate 0.460, chance 0.193, lift 2.38x
    - 7d: 623 calls (89 a day), hit rate 0.482, chance 0.193, lift 2.50x
    - 30d: 2090 calls (70 a day), hit rate 0.484, chance 0.191, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.431; 0.35: 379, 0.471; 0.40: 311, 0.535; 0.45: 250, 0.598; 0.50: 192, 0.653; 0.55: 148, 0.698; 0.60: 116, 0.739; 0.65: 88, 0.779; 0.70: 56, 0.833; 0.75: 24, 0.863; 0.80: 2, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 339, 0.401; 0.35: 256, 0.433; 0.40: 163, 0.465; 0.45: 68, 0.490; 0.50: 17, 0.531; 0.55: 3, 0.495; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 196126, probability skill vs chance 0.2237, widened contest next: False
  - now: threshold 0.5924, hit rate recent 0.7824 / long run 0.7173
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.117, naive rule 0.376, lift 6.83x
    - 24h: 44 calls (44 a day), hit rate 0.795, chance 0.132, naive rule 0.392, lift 6.02x
    - 7d: 367 calls (52 a day), hit rate 0.744, chance 0.125, naive rule 0.366, lift 5.95x
    - 30d: 1676 calls (56 a day), hit rate 0.705, chance 0.124, naive rule 0.363, lift 5.66x
  - next: threshold 0.3751, hit rate recent 0.4147 / long run 0.3979
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.117, lift 4.27x
    - 24h: 46 calls (46 a day), hit rate 0.391, chance 0.132, lift 2.96x
    - 7d: 530 calls (76 a day), hit rate 0.398, chance 0.125, lift 3.19x
    - 30d: 2258 calls (75 a day), hit rate 0.402, chance 0.124, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 227, 0.466; 0.40: 172, 0.529; 0.45: 125, 0.583; 0.50: 92, 0.630; 0.55: 72, 0.671; 0.60: 50, 0.722; 0.65: 29, 0.767; 0.70: 12, 0.783; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 96, 0.396; 0.40: 39, 0.418; 0.45: 11, 0.486; 0.50: 2, 0.557; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 196121, probability skill vs chance 0.2041, widened contest next: False
  - now: threshold 0.4837, hit rate recent 0.6307 / long run 0.5901
    - 6h: 8 calls (33 a day), hit rate 0.750, chance 0.083, naive rule 0.375, lift 9.08x
    - 24h: 43 calls (43 a day), hit rate 0.628, chance 0.080, naive rule 0.335, lift 7.81x
    - 7d: 343 calls (49 a day), hit rate 0.641, chance 0.082, naive rule 0.319, lift 7.79x
    - 30d: 1559 calls (52 a day), hit rate 0.581, chance 0.080, naive rule 0.311, lift 7.22x
  - next: threshold 0.3205, hit rate recent 0.3477 / long run 0.3138
    - 6h: 12 calls (50 a day), hit rate 0.500, chance 0.083, lift 6.05x
    - 24h: 37 calls (37 a day), hit rate 0.378, chance 0.080, lift 4.71x
    - 7d: 340 calls (49 a day), hit rate 0.324, chance 0.082, lift 3.93x
    - 30d: 1772 calls (59 a day), hit rate 0.319, chance 0.080, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.401; 0.35: 116, 0.463; 0.40: 81, 0.521; 0.45: 59, 0.562; 0.50: 41, 0.599; 0.55: 26, 0.634; 0.60: 11, 0.638; 0.65: 2, 0.569
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.369; 0.40: 5, 0.380; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 17.915 | 1.61% | 0.850 | 0.450 | 0.252 | 0.467 | 0.192 |
| 6h | 15.779 | 4.74% | 0.900 | 0.481 | 0.249 | 0.511 | 0.268 |
| 24h | 24.272 | 3.14% | 0.908 | 0.507 | 0.250 | 0.515 | 0.578 |
| 7d | 20.155 | 2.46% | 0.901 | 0.501 | 0.250 | 0.515 | 0.555 |
| 30d | 25.068 | 3.97% | 0.900 | 0.500 | 0.250 | 0.513 | 0.705 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 18.208 | 17.991 | 17.982 | 17.802 | 18.248 | 17.953 | 17.813 | 17.773 | 17.772 | 17.915 |
| 6h | 16.564 | 15.902 | 16.102 | 15.826 | 16.067 | 16.005 | 15.747 | 15.723 | 15.765 | 15.779 |
| 24h | 25.058 | 24.493 | 24.588 | 24.315 | 24.902 | 24.760 | 24.291 | 24.230 | 24.259 | 24.272 |
| 7d | 20.664 | 20.334 | 20.360 | 20.167 | 20.658 | 20.576 | 20.146 | 20.105 | 20.119 | 20.155 |
| 30d | 26.105 | 25.338 | 25.287 | 25.100 | 25.666 | 25.577 | 25.052 | 25.011 | 25.026 | 25.068 |

## Next candle

- candle starting 2026-12-17 08:57 UTC, last close 1403.56
- P(up) 0.5137, return quantiles (bp): {'05': -8.586, '10': -6.408, '25': -3.266, '40': -1.089, '50': 0.169, '60': 1.701, '75': 3.635, '90': 7.102, '95': 9.519}
- changepoint probability 0.065, regime age 256.4 min
- agent weights: empirical 0.010, ewma 0.110, garch 0.054, har 0.196, bocpd 0.021, hmm 0.050, online_qr 0.244, lgbm 0.314

## Learning log

- 2026-12-15 00:00 UTC: {"garch": {"alpha": 0.1078, "beta": 0.8262}, "hmm": {"sd_bp": [3.93, 7.71, 24.86], "stay": [0.968, 0.951, 0.696]}, "lgbm": {"challenger_loss": 0.24869, "champion_loss": 0.24874, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47622, "challengers": 1, "chance_loss": 0.60491, "widened": false, "champion_loss": 0.4732, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3765, "challengers": 1, "chance_loss": 0.49053, "widened": false, "champion_loss": 0.37405, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27939, "challengers": 1, "chance_loss": 0.37135, "widened": false, "champion_loss": 0.27842, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20679, "challengers": 1, "chance_loss": 0.27843, "widened": false, "champion_loss": 0.20634, "promoted": false}}
- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.1, 8.12, 24.02], current probabilities: [0.844, 0.153, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-17 09:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.412, 'l_abs': 0.704, 'l_hi': 0.757, 'l_lo': 0.713, 'b05': 0.737, 'b25': 0.641, 'b75': 0.691, 'b95': 0.768}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5]], 'cone_width': [1.623, 1.876, 1.964, 19.081, 6917.984, 2.056, 2.203, 7263.465, 2.679, 2.547, 17.822, 3.072, 86.62, 154.165]}
- calibration offsets (in sigma): {'05': 0.148, '10': 0.086, '25': 0.03, '40': -0.006, '50': -0.01, '60': 0.016, '75': -0.01, '90': 0.004, '95': 0.032}
