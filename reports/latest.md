# ETH-USD 60s candle generator - report

- generated: 2026-12-17 02:47 UTC
- last closed candle: 2026-12-17 02:47 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.500 (672) [0.478, 0.521] | 0.503 (2877) [0.491, 0.516] | 0.511 (10166) [0.503, 0.521] | 0.511 (7194) [0.501, 0.522] | 0.545 (11) | 0.500 | flat +0.005 (noise 0.027) |
| colour_clear | 0.548 (821) | 0.548 (5550) [0.541, 0.556] | 0.547 (23474) [0.541, 0.552] | 0.530 (83272) [0.526, 0.535] | 0.544 (59034) [0.541, 0.548] | 0.640 (75) | 0.500 | flat +0.015 (noise 0.009) |
| colour_confident | 0.585 (123) | 0.597 (966) [0.568, 0.633] | 0.574 (4526) [0.562, 0.585] | 0.582 (10915) [0.573, 0.589] | 0.582 (10915) [0.573, 0.589] | 0.526 (19) | 0.500 | flat +0.046 (noise 0.027) |
| colour_next | 0.525 (1434) | 0.530 (10042) [0.525, 0.536] | 0.532 (43043) [0.528, 0.536] | 0.522 (151652) [0.519, 0.525] | 0.531 (107303) [0.528, 0.533] | 0.600 (165) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.500 (20076) | 0.503 (140588) [0.500, 0.506] | 0.503 (602602) [0.501, 0.504] | 0.501 (2123128) [0.501, 0.502] | 0.502 (1502242) [0.501, 0.503] | 0.498 (2310) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.540 (37) | 0.623 (284) [0.581, 0.669] | 0.599 (1243) [0.574, 0.622] | 0.613 (2923) [0.598, 0.627] | 0.613 (2923) [0.598, 0.627] | 0.750 (4) | 0.500 | flat +0.028 (noise 0.048) |
| reversal_k13_next | 0.333 (42) | 0.328 (348) [0.300, 0.357] | 0.316 (1778) [0.297, 0.335] | 0.316 (6774) [0.307, 0.324] | 0.323 (4669) [0.313, 0.333] | 0.000 (3) | 0.078 | flat +0.058 (noise 0.033) |
| reversal_k13_now | 0.592 (49) | 0.635 (345) [0.612, 0.661] | 0.579 (1563) [0.556, 0.603] | 0.576 (5460) [0.565, 0.587] | 0.575 (3988) [0.561, 0.589] | 0.500 (6) | 0.078 | up +0.132 (noise 0.037) |
| reversal_k3_next | 0.636 (99) | 0.614 (734) [0.594, 0.634] | 0.611 (3271) [0.597, 0.625] | 0.597 (9617) [0.589, 0.604] | 0.600 (7177) [0.591, 0.609] | 0.333 (3) | 0.295 | flat +0.005 (noise 0.025) |
| reversal_k3_now | 0.942 (69) | 0.954 (499) [0.942, 0.966] | 0.937 (1925) [0.927, 0.946] | 0.935 (6281) [0.931, 0.941] | 0.933 (4518) [0.927, 0.939] | 0.800 (5) | 0.295 | up +0.042 (noise 0.016) |
| reversal_k5_next | 0.529 (87) | 0.491 (621) [0.460, 0.521] | 0.484 (2070) [0.465, 0.503] | 0.486 (7855) [0.476, 0.496] | 0.483 (5865) [0.472, 0.495] | 0.200 (10) | 0.188 | flat +0.029 (noise 0.031) |
| reversal_k5_now | 0.904 (52) | 0.875 (416) [0.857, 0.895] | 0.828 (1718) [0.812, 0.843] | 0.820 (5839) [0.811, 0.829] | 0.813 (4228) [0.803, 0.824] | 0.500 (6) | 0.188 | up +0.089 (noise 0.027) |
| reversal_k8_next | 0.411 (56) | 0.399 (546) [0.369, 0.427] | 0.401 (2266) [0.383, 0.418] | 0.398 (8154) [0.389, 0.407] | 0.399 (6048) [0.389, 0.409] | 0.250 (4) | 0.122 | flat +0.032 (noise 0.030) |
| reversal_k8_now | 0.808 (47) | 0.736 (375) [0.706, 0.764] | 0.703 (1682) [0.686, 0.721] | 0.698 (5644) [0.687, 0.709] | 0.692 (4057) [0.680, 0.705] | 0.667 (3) | 0.122 | flat +0.053 (noise 0.033) |
| overall | 0.505 (22107) | 0.508 (155186) [0.505, 0.511] | 0.507 (664795) [0.506, 0.508] | 0.505 (2340570) [0.504, 0.506] | 0.506 (1657289) [0.505, 0.507] | 0.503 (2526) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07626, 0.1129] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.53, 'levels': [{'threshold': 0.07626, 'calls_per_day': 143.6, 'win_rate': 0.6006}, {'threshold': 0.1129, 'calls_per_day': 36.3, 'win_rate': 0.6235}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43041, 'rate': 0.5323}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14936 | 0.378 | 0.531 (14854) | 0.567 (2063) | 0.770 (2551) |
| volatility: normal | 14935 | 0.384 | 0.531 (14886) | 0.585 (1570) | 0.777 (2326) |
| volatility: wild | 14936 | 0.391 | 0.534 (14900) | 0.568 (1150) | 0.759 (2243) |
| session: Asia 00-08 | 15047 | 0.383 | 0.529 (14991) | 0.566 (1672) | 0.780 (2300) |
| session: Europe 08-13 | 9300 | 0.384 | 0.538 (9262) | 0.594 (1044) | 0.775 (1503) |
| session: US 13-21 | 14880 | 0.390 | 0.534 (14831) | 0.586 (1422) | 0.748 (2453) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5556) | 0.529 (645) | 0.790 (864) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.401 | 0.351 | 0.330 | 0.330 | 0.593 | 0.288 | 0.513 | 1.393 |
| 6h | 360 | 0.386 | 0.380 | 0.315 | 0.375 | 0.543 | 0.262 | 0.510 | 1.287 |
| 24h | 1440 | 0.390 | 0.386 | 0.305 | 0.345 | 0.531 | 0.271 | 0.509 | 1.139 |
| 7d | 10080 | 0.386 | 0.380 | 0.299 | 0.339 | 0.532 | 0.266 | 0.506 | 1.254 |
| 30d | 43200 | 0.384 | 0.379 | 0.298 | 0.334 | 0.532 | 0.266 | 0.503 | 1.216 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.401 / 0.593 / 0.900; 2: 0.428 / 0.627 / 1.000; 3: 0.372 / 0.424 / 1.000; 4: 0.400 / 0.475 / 0.967; 5: 0.398 / 0.492 / 1.000; 6: 0.386 / 0.492 / 1.000; 7: 0.408 / 0.542 / 1.000; 8: 0.389 / 0.542 / 1.000; 9: 0.386 / 0.492 / 1.000; 10: 0.359 / 0.458 / 1.000; 11: 0.409 / 0.610 / 1.000; 12: 0.403 / 0.525 / 1.000; 13: 0.387 / 0.492 / 1.000; 14: 0.367 / 0.441 / 1.000; 15: 0.355 / 0.373 / 1.000
- 6h: 1: 0.386 / 0.543 / 0.906; 2: 0.394 / 0.535 / 0.997; 3: 0.362 / 0.445 / 0.889; 4: 0.376 / 0.485 / 0.919; 5: 0.382 / 0.524 / 1.000; 6: 0.374 / 0.493 / 1.000; 7: 0.370 / 0.468 / 0.906; 8: 0.378 / 0.510 / 0.919; 9: 0.374 / 0.482 / 1.000; 10: 0.362 / 0.476 / 0.992; 11: 0.380 / 0.510 / 0.836; 12: 0.381 / 0.513 / 1.000; 13: 0.380 / 0.513 / 0.803; 14: 0.371 / 0.485 / 1.000; 15: 0.365 / 0.473 / 1.000
- 24h: 1: 0.390 / 0.531 / 0.910; 2: 0.389 / 0.522 / 0.999; 3: 0.377 / 0.494 / 0.922; 4: 0.377 / 0.492 / 0.887; 5: 0.377 / 0.490 / 0.982; 6: 0.375 / 0.493 / 0.969; 7: 0.371 / 0.485 / 0.908; 8: 0.373 / 0.493 / 0.901; 9: 0.374 / 0.496 / 0.965; 10: 0.375 / 0.504 / 0.865; 11: 0.374 / 0.504 / 0.908; 12: 0.377 / 0.506 / 0.791; 13: 0.377 / 0.508 / 0.896; 14: 0.372 / 0.488 / 0.978; 15: 0.376 / 0.498 / 0.977
- 7d: 1: 0.386 / 0.532 / 0.899; 2: 0.376 / 0.507 / 0.904; 3: 0.374 / 0.501 / 0.904; 4: 0.373 / 0.501 / 0.903; 5: 0.374 / 0.499 / 0.887; 6: 0.374 / 0.500 / 0.859; 7: 0.373 / 0.504 / 0.895; 8: 0.372 / 0.503 / 0.900; 9: 0.372 / 0.509 / 0.855; 10: 0.373 / 0.504 / 0.902; 11: 0.373 / 0.512 / 0.898; 12: 0.371 / 0.501 / 0.891; 13: 0.372 / 0.504 / 0.899; 14: 0.368 / 0.492 / 0.883; 15: 0.372 / 0.503 / 0.879
- 30d: 1: 0.384 / 0.532 / 0.898; 2: 0.371 / 0.496 / 0.899; 3: 0.372 / 0.507 / 0.900; 4: 0.370 / 0.500 / 0.900; 5: 0.371 / 0.504 / 0.897; 6: 0.368 / 0.498 / 0.890; 7: 0.369 / 0.504 / 0.900; 8: 0.369 / 0.506 / 0.900; 9: 0.368 / 0.504 / 0.890; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.507 / 0.900; 12: 0.367 / 0.503 / 0.897; 13: 0.367 / 0.502 / 0.900; 14: 0.366 / 0.501 / 0.896; 15: 0.366 / 0.500 / 0.895

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.148 (body 0.084, range 0.211); 'price stays where it was' would score 0.102; colour right 0.492; typical miss of the close 15.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.122 (body 0.075, range 0.169); 'price stays where it was' would score 0.111; colour right 0.513; typical miss of the close 15.2 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.127 (body 0.079, range 0.174); 'price stays where it was' would score 0.134; colour right 0.506; typical miss of the close 16.2 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.127 (body 0.082, range 0.172); 'price stays where it was' would score 0.138; colour right 0.505; typical miss of the close 12.6 bp; chain ended on the right side 0.503 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.136; colour right 0.504; typical miss of the close 14.5 bp; chain ended on the right side 0.503 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.198 / 8.9; 3: 0.163 / 11.1; 4: 0.132 / 11.8; 5: 0.119 / 12.7; 6: 0.121 / 14.3; 7: 0.113 / 14.7; 8: 0.099 / 16.7; 9: 0.089 / 17.2; 10: 0.081 / 18.2; 11: 0.084 / 18.3; 12: 0.080 / 18.9; 13: 0.075 / 19.0; 14: 0.071 / 19.9; 15: 0.064 / 20.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 195761, probability skill vs chance 0.2426, widened contest next: False
  - now: threshold 0.8493, hit rate recent 0.9391 / long run 0.939
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.330, naive rule 0.548, lift 2.80x
    - 24h: 70 calls (70 a day), hit rate 0.943, chance 0.309, naive rule 0.528, lift 3.05x
    - 7d: 493 calls (70 a day), hit rate 0.951, chance 0.301, naive rule 0.512, lift 3.16x
    - 30d: 1926 calls (64 a day), hit rate 0.936, chance 0.299, naive rule 0.516, lift 3.13x
  - next: threshold 0.5709, hit rate recent 0.6407 / long run 0.6137
    - 6h: 14 calls (57 a day), hit rate 0.714, chance 0.330, lift 2.17x
    - 24h: 92 calls (92 a day), hit rate 0.630, chance 0.309, lift 2.04x
    - 7d: 726 calls (104 a day), hit rate 0.612, chance 0.301, lift 2.03x
    - 30d: 3265 calls (109 a day), hit rate 0.611, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 533, 0.535; 0.40: 504, 0.559; 0.45: 453, 0.606; 0.50: 396, 0.661; 0.55: 346, 0.713; 0.60: 297, 0.760; 0.65: 245, 0.796; 0.70: 193, 0.833; 0.75: 147, 0.872; 0.80: 100, 0.907; 0.85: 42, 0.952; 0.90: 1, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 594, 0.439; 0.35: 498, 0.481; 0.40: 402, 0.519; 0.45: 318, 0.551; 0.50: 225, 0.576; 0.55: 104, 0.605; 0.60: 22, 0.612; 0.65: 2, 0.689
- **K=5**: model 1797033600, labels learned 195759, probability skill vs chance 0.2342, widened contest next: False
  - now: threshold 0.7015, hit rate recent 0.869 / long run 0.8362
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.200, naive rule 0.471, lift 3.76x
    - 24h: 56 calls (56 a day), hit rate 0.857, chance 0.191, naive rule 0.426, lift 4.50x
    - 7d: 413 calls (59 a day), hit rate 0.877, chance 0.192, naive rule 0.429, lift 4.56x
    - 30d: 1718 calls (57 a day), hit rate 0.827, chance 0.191, naive rule 0.429, lift 4.32x
  - next: threshold 0.4415, hit rate recent 0.4786 / long run 0.4883
    - 6h: 20 calls (82 a day), hit rate 0.450, chance 0.200, lift 2.25x
    - 24h: 84 calls (84 a day), hit rate 0.464, chance 0.191, lift 2.44x
    - 7d: 614 calls (88 a day), hit rate 0.485, chance 0.192, lift 2.53x
    - 30d: 2073 calls (69 a day), hit rate 0.483, chance 0.191, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.431; 0.35: 379, 0.471; 0.40: 310, 0.535; 0.45: 250, 0.598; 0.50: 192, 0.653; 0.55: 148, 0.699; 0.60: 116, 0.738; 0.65: 88, 0.777; 0.70: 56, 0.831; 0.75: 24, 0.863; 0.80: 2, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 339, 0.401; 0.35: 256, 0.433; 0.40: 163, 0.464; 0.45: 67, 0.489; 0.50: 16, 0.531; 0.55: 3, 0.484; 0.60: 0, 0.400
- **K=8**: model 1797379200, labels learned 195756, probability skill vs chance 0.2228, widened contest next: False
  - now: threshold 0.593, hit rate recent 0.7795 / long run 0.7159
    - 6h: 7 calls (29 a day), hit rate 0.857, chance 0.143, naive rule 0.429, lift 6.00x
    - 24h: 46 calls (46 a day), hit rate 0.804, chance 0.130, naive rule 0.378, lift 6.17x
    - 7d: 372 calls (53 a day), hit rate 0.742, chance 0.126, naive rule 0.368, lift 5.89x
    - 30d: 1680 calls (56 a day), hit rate 0.704, chance 0.124, naive rule 0.363, lift 5.65x
  - next: threshold 0.3755, hit rate recent 0.4001 / long run 0.3962
    - 6h: 10 calls (41 a day), hit rate 0.300, chance 0.143, lift 2.10x
    - 24h: 50 calls (50 a day), hit rate 0.400, chance 0.130, lift 3.07x
    - 7d: 530 calls (76 a day), hit rate 0.398, chance 0.126, lift 3.16x
    - 30d: 2261 calls (75 a day), hit rate 0.401, chance 0.124, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 227, 0.466; 0.40: 172, 0.529; 0.45: 125, 0.582; 0.50: 92, 0.629; 0.55: 72, 0.671; 0.60: 50, 0.721; 0.65: 29, 0.765; 0.70: 12, 0.782; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 96, 0.396; 0.40: 39, 0.415; 0.45: 11, 0.485; 0.50: 2, 0.557; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 195751, probability skill vs chance 0.197, widened contest next: False
  - now: threshold 0.4836, hit rate recent 0.6136 / long run 0.5879
    - 6h: 10 calls (42 a day), hit rate 0.700, chance 0.090, naive rule 0.368, lift 7.79x
    - 24h: 51 calls (52 a day), hit rate 0.569, chance 0.077, naive rule 0.294, lift 7.37x
    - 7d: 346 calls (50 a day), hit rate 0.639, chance 0.082, naive rule 0.319, lift 7.78x
    - 30d: 1564 calls (52 a day), hit rate 0.579, chance 0.080, naive rule 0.310, lift 7.21x
  - next: threshold 0.3209, hit rate recent 0.3148 / long run 0.31
    - 6h: 7 calls (29 a day), hit rate 0.286, chance 0.090, lift 3.18x
    - 24h: 37 calls (37 a day), hit rate 0.324, chance 0.077, lift 4.20x
    - 7d: 343 calls (49 a day), hit rate 0.324, chance 0.082, lift 3.94x
    - 30d: 1775 calls (59 a day), hit rate 0.317, chance 0.080, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.400; 0.35: 116, 0.462; 0.40: 81, 0.520; 0.45: 59, 0.561; 0.50: 41, 0.598; 0.55: 26, 0.633; 0.60: 11, 0.636; 0.65: 2, 0.554
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.316; 0.35: 22, 0.368; 0.40: 4, 0.373; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 20.788 | -0.78% | 0.917 | 0.533 | 0.254 | 0.373 | 0.161 |
| 6h | 23.083 | 1.30% | 0.908 | 0.544 | 0.249 | 0.504 | 0.326 |
| 24h | 25.180 | 2.75% | 0.912 | 0.511 | 0.250 | 0.516 | 0.547 |
| 7d | 20.355 | 2.39% | 0.901 | 0.501 | 0.250 | 0.515 | 0.551 |
| 30d | 25.068 | 3.96% | 0.900 | 0.500 | 0.250 | 0.513 | 0.705 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 20.627 | 20.858 | 20.823 | 20.657 | 21.648 | 20.876 | 20.739 | 20.618 | 20.659 | 20.788 |
| 6h | 23.387 | 23.307 | 23.457 | 23.157 | 23.979 | 23.325 | 23.158 | 23.081 | 23.114 | 23.083 |
| 24h | 25.891 | 25.416 | 25.456 | 25.214 | 25.859 | 25.689 | 25.211 | 25.143 | 25.170 | 25.180 |
| 7d | 20.853 | 20.530 | 20.547 | 20.367 | 20.854 | 20.775 | 20.348 | 20.303 | 20.317 | 20.355 |
| 30d | 26.101 | 25.336 | 25.284 | 25.098 | 25.666 | 25.577 | 25.051 | 25.011 | 25.025 | 25.068 |

## Next candle

- candle starting 2026-12-17 02:47 UTC, last close 1390.54
- P(up) 0.5166, return quantiles (bp): {'05': -10.749, '10': -8.041, '25': -3.567, '40': -1.483, '50': 0.288, '60': 1.803, '75': 4.451, '90': 9.634, '95': 12.598}
- changepoint probability 0.0619, regime age 56.1 min
- agent weights: empirical 0.020, ewma 0.100, garch 0.069, har 0.220, bocpd 0.009, hmm 0.037, online_qr 0.226, lgbm 0.319

## Learning log

- 2026-12-15 00:00 UTC: {"garch": {"alpha": 0.1078, "beta": 0.8262}, "hmm": {"sd_bp": [3.93, 7.71, 24.86], "stay": [0.968, 0.951, 0.696]}, "lgbm": {"challenger_loss": 0.24869, "champion_loss": 0.24874, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47622, "challengers": 1, "chance_loss": 0.60491, "widened": false, "champion_loss": 0.4732, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3765, "challengers": 1, "chance_loss": 0.49053, "widened": false, "champion_loss": 0.37405, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27939, "challengers": 1, "chance_loss": 0.37135, "widened": false, "champion_loss": 0.27842, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20679, "challengers": 1, "chance_loss": 0.27843, "widened": false, "champion_loss": 0.20634, "promoted": false}}
- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.1, 8.12, 24.02], current probabilities: [0.261, 0.727, 0.011]
- live generator: {'versions': 60, 'latest_effective': '2026-12-17 02:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.38, 'l_abs': 0.722, 'l_hi': 0.759, 'l_lo': 0.719, 'b05': 0.779, 'b25': 0.677, 'b75': 0.694, 'b95': 0.76}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5]], 'cone_width': [3.335, 2.116, 2.305, 39.994, 14499.649, 3.747, 4.262, 15223.755, 5.614, 5.233, 37.354, 6.44, 181.55, 323.12]}
- calibration offsets (in sigma): {'05': 0.123, '10': 0.076, '25': 0.105, '40': 0.034, '50': 0.05, '60': 0.026, '75': -0.005, '90': 0.044, '95': 0.017}
