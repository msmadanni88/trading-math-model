# ETH-USD 60s candle generator - report

- generated: 2026-12-15 08:25 UTC
- last closed candle: 2026-12-15 08:25 UTC (staleness 1.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.469 (96) | 0.484 (671) [0.462, 0.508] | 0.503 (2877) [0.489, 0.518] | 0.511 (9974) [0.503, 0.521] | 0.512 (7002) [0.501, 0.522] | 0.636 (33) | 0.500 | flat -0.019 (noise 0.027) |
| colour_clear | 0.544 (818) | 0.545 (5489) [0.537, 0.554] | 0.547 (23503) [0.541, 0.553] | 0.530 (81696) [0.526, 0.535] | 0.544 (57458) [0.541, 0.548] | 0.539 (271) | 0.500 | flat +0.009 (noise 0.009) |
| colour_confident | 0.553 (150) | 0.592 (1038) [0.562, 0.625] | 0.569 (4765) [0.558, 0.581] | 0.581 (10709) [0.573, 0.590] | 0.581 (10709) [0.573, 0.590] | 0.586 (29) | 0.500 | flat +0.043 (noise 0.025) |
| colour_next | 0.526 (1434) | 0.526 (10037) [0.520, 0.533] | 0.532 (43041) [0.528, 0.536] | 0.522 (148782) [0.519, 0.525] | 0.531 (104433) [0.528, 0.533] | 0.537 (503) | 0.500 | flat -0.004 (noise 0.007) |
| colour_path | 0.498 (20076) | 0.502 (140518) [0.500, 0.505] | 0.503 (602574) [0.501, 0.504] | 0.501 (2082948) [0.501, 0.502] | 0.502 (1462062) [0.501, 0.503] | 0.509 (7042) | 0.500 | flat -0.001 (noise 0.002) |
| colour_strong | 0.632 (38) | 0.622 (286) [0.582, 0.669] | 0.596 (1317) [0.573, 0.619] | 0.614 (2859) [0.599, 0.628] | 0.614 (2859) [0.599, 0.628] | 0.500 (8) | 0.500 | flat +0.013 (noise 0.048) |
| reversal_k13_next | 0.259 (54) | 0.295 (386) [0.266, 0.331] | 0.312 (1825) [0.294, 0.330] | 0.315 (6684) [0.306, 0.324] | 0.322 (4579) [0.313, 0.333] | 0.429 (14) | 0.078 | flat -0.007 (noise 0.032) |
| reversal_k13_now | 0.577 (52) | 0.590 (354) [0.543, 0.632] | 0.576 (1566) [0.553, 0.599] | 0.575 (5372) [0.564, 0.587] | 0.573 (3900) [0.560, 0.588] | 0.750 (12) | 0.078 | flat +0.054 (noise 0.037) |
| reversal_k3_next | 0.566 (113) | 0.592 (745) [0.575, 0.611] | 0.607 (3176) [0.593, 0.622] | 0.596 (9405) [0.588, 0.603] | 0.599 (6965) [0.590, 0.608] | 0.744 (39) | 0.295 | flat -0.039 (noise 0.026) |
| reversal_k3_now | 1.000 (60) | 0.943 (522) [0.921, 0.963] | 0.937 (1892) [0.928, 0.946] | 0.936 (6151) [0.931, 0.941] | 0.933 (4388) [0.927, 0.939] | 1.000 (17) | 0.295 | flat +0.013 (noise 0.018) |
| reversal_k5_next | 0.459 (109) | 0.452 (573) [0.429, 0.476] | 0.477 (1996) [0.460, 0.496] | 0.484 (7655) [0.475, 0.494] | 0.481 (5665) [0.469, 0.493] | 0.600 (40) | 0.187 | flat -0.050 (noise 0.031) |
| reversal_k5_now | 0.909 (44) | 0.826 (447) [0.787, 0.863] | 0.819 (1741) [0.802, 0.834] | 0.818 (5737) [0.810, 0.827] | 0.811 (4126) [0.800, 0.821] | 1.000 (16) | 0.188 | flat +0.012 (noise 0.032) |
| reversal_k8_next | 0.388 (98) | 0.369 (548) [0.342, 0.398] | 0.395 (2246) [0.378, 0.413] | 0.397 (7995) [0.389, 0.406] | 0.398 (5889) [0.388, 0.408] | 0.500 (34) | 0.122 | flat -0.033 (noise 0.030) |
| reversal_k8_now | 0.771 (48) | 0.694 (373) [0.663, 0.724] | 0.691 (1696) [0.673, 0.709] | 0.697 (5544) [0.686, 0.707] | 0.690 (3957) [0.677, 0.702] | 0.875 (16) | 0.122 | flat -0.029 (noise 0.033) |
| overall | 0.502 (22184) | 0.506 (155174) [0.504, 0.509] | 0.507 (664630) [0.506, 0.508] | 0.505 (2296247) [0.504, 0.505] | 0.506 (1612966) [0.505, 0.507] | 0.516 (7766) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07902, 0.1138] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5268, 'levels': [{'threshold': 0.07902, 'calls_per_day': 143.7, 'win_rate': 0.597}, {'threshold': 0.1138, 'calls_per_day': 36.3, 'win_rate': 0.6157}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43038, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15049 | 0.378 | 0.532 (14967) | 0.566 (2054) | 0.773 (2565) |
| volatility: normal | 15049 | 0.385 | 0.533 (15003) | 0.582 (1592) | 0.769 (2385) |
| volatility: wild | 15047 | 0.391 | 0.533 (15013) | 0.557 (1195) | 0.759 (2222) |
| session: Asia 00-08 | 15360 | 0.382 | 0.527 (15309) | 0.559 (1711) | 0.777 (2351) |
| session: Europe 08-13 | 9325 | 0.383 | 0.537 (9286) | 0.588 (1024) | 0.775 (1493) |
| session: US 13-21 | 14880 | 0.391 | 0.537 (14832) | 0.588 (1445) | 0.749 (2441) |
| session: late 21-24 | 5580 | 0.378 | 0.530 (5556) | 0.523 (661) | 0.783 (887) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.401 | 0.417 | 0.333 | 0.333 | 0.533 | 0.283 | 0.518 | 1.322 |
| 6h | 360 | 0.395 | 0.393 | 0.309 | 0.340 | 0.533 | 0.279 | 0.512 | 1.160 |
| 24h | 1440 | 0.391 | 0.383 | 0.318 | 0.347 | 0.541 | 0.268 | 0.513 | 1.273 |
| 7d | 10080 | 0.384 | 0.380 | 0.299 | 0.336 | 0.527 | 0.262 | 0.506 | 1.257 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.334 | 0.532 | 0.266 | 0.502 | 1.214 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.401 / 0.533 / 0.933; 2: 0.392 / 0.517 / 0.750; 3: 0.390 / 0.467 / 0.933; 4: 0.363 / 0.450 / 1.000; 5: 0.389 / 0.533 / 1.000; 6: 0.394 / 0.583 / 0.950; 7: 0.372 / 0.467 / 1.000; 8: 0.381 / 0.517 / 1.000; 9: 0.391 / 0.483 / 0.983; 10: 0.380 / 0.533 / 1.000; 11: 0.346 / 0.400 / 1.000; 12: 0.363 / 0.467 / 0.917; 13: 0.352 / 0.417 / 1.000; 14: 0.390 / 0.517 / 0.967; 15: 0.373 / 0.517 / 0.967
- 6h: 1: 0.395 / 0.533 / 0.889; 2: 0.383 / 0.539 / 0.619; 3: 0.380 / 0.483 / 0.903; 4: 0.366 / 0.456 / 1.000; 5: 0.373 / 0.486 / 1.000; 6: 0.373 / 0.478 / 0.953; 7: 0.381 / 0.522 / 1.000; 8: 0.380 / 0.508 / 1.000; 9: 0.396 / 0.556 / 0.967; 10: 0.374 / 0.492 / 1.000; 11: 0.375 / 0.508 / 1.000; 12: 0.373 / 0.497 / 0.853; 13: 0.380 / 0.525 / 1.000; 14: 0.380 / 0.533 / 0.919; 15: 0.386 / 0.528 / 0.925
- 24h: 1: 0.391 / 0.541 / 0.899; 2: 0.374 / 0.483 / 0.687; 3: 0.380 / 0.505 / 0.920; 4: 0.373 / 0.485 / 0.942; 5: 0.375 / 0.497 / 0.997; 6: 0.376 / 0.485 / 0.974; 7: 0.376 / 0.494 / 0.933; 8: 0.373 / 0.497 / 0.931; 9: 0.384 / 0.534 / 0.981; 10: 0.374 / 0.495 / 0.941; 11: 0.373 / 0.501 / 0.931; 12: 0.378 / 0.520 / 0.889; 13: 0.376 / 0.511 / 0.960; 14: 0.374 / 0.503 / 0.935; 15: 0.378 / 0.506 / 0.941
- 7d: 1: 0.384 / 0.527 / 0.897; 2: 0.373 / 0.502 / 0.873; 3: 0.374 / 0.505 / 0.903; 4: 0.371 / 0.499 / 0.891; 5: 0.372 / 0.500 / 0.905; 6: 0.373 / 0.502 / 0.909; 7: 0.372 / 0.504 / 0.888; 8: 0.370 / 0.500 / 0.888; 9: 0.371 / 0.510 / 0.910; 10: 0.371 / 0.502 / 0.894; 11: 0.372 / 0.510 / 0.893; 12: 0.367 / 0.495 / 0.900; 13: 0.369 / 0.501 / 0.906; 14: 0.367 / 0.498 / 0.912; 15: 0.370 / 0.509 / 0.907
- 30d: 1: 0.384 / 0.532 / 0.898; 2: 0.370 / 0.494 / 0.893; 3: 0.373 / 0.508 / 0.900; 4: 0.369 / 0.499 / 0.898; 5: 0.371 / 0.503 / 0.901; 6: 0.368 / 0.498 / 0.902; 7: 0.369 / 0.504 / 0.897; 8: 0.368 / 0.506 / 0.897; 9: 0.368 / 0.503 / 0.902; 10: 0.368 / 0.505 / 0.898; 11: 0.368 / 0.507 / 0.897; 12: 0.367 / 0.503 / 0.900; 13: 0.366 / 0.502 / 0.900; 14: 0.366 / 0.502 / 0.901; 15: 0.366 / 0.501 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.190 (body 0.124, range 0.256); 'price stays where it was' would score 0.145; colour right 0.483; typical miss of the close 9.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.130 (body 0.081, range 0.179); 'price stays where it was' would score 0.105; colour right 0.483; typical miss of the close 15.1 bp; chain ended on the right side 0.750 of 24 chains; n=360
- 24h: match 0.115 (body 0.069, range 0.161); 'price stays where it was' would score 0.118; colour right 0.487; typical miss of the close 15.4 bp; chain ended on the right side 0.615 of 96 chains; n=1440
- 7d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.137; colour right 0.500; typical miss of the close 12.8 bp; chain ended on the right side 0.496 of 671 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.169); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.4 bp; chain ended on the right side 0.507 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.8; 2: 0.200 / 8.7; 3: 0.163 / 11.0; 4: 0.132 / 11.8; 5: 0.119 / 12.5; 6: 0.120 / 14.3; 7: 0.113 / 14.5; 8: 0.101 / 16.6; 9: 0.089 / 17.0; 10: 0.082 / 18.1; 11: 0.083 / 18.1; 12: 0.079 / 18.6; 13: 0.074 / 18.9; 14: 0.071 / 19.8; 15: 0.064 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 193219, probability skill vs chance 0.2368, widened contest next: False
  - now: threshold 0.8474, hit rate recent 0.9871 / long run 0.9437
    - 6h: 13 calls (53 a day), hit rate 1.000, chance 0.304, naive rule 0.507, lift 3.29x
    - 24h: 54 calls (54 a day), hit rate 1.000, chance 0.295, naive rule 0.502, lift 3.39x
    - 7d: 511 calls (73 a day), hit rate 0.945, chance 0.300, naive rule 0.513, lift 3.15x
    - 30d: 1896 calls (63 a day), hit rate 0.938, chance 0.299, naive rule 0.516, lift 3.14x
  - next: threshold 0.5682, hit rate recent 0.6567 / long run 0.6111
    - 6h: 28 calls (114 a day), hit rate 0.750, chance 0.304, lift 2.47x
    - 24h: 113 calls (113 a day), hit rate 0.628, chance 0.295, lift 2.13x
    - 7d: 747 calls (107 a day), hit rate 0.602, chance 0.300, lift 2.01x
    - 30d: 3204 calls (107 a day), hit rate 0.609, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 532, 0.535; 0.40: 502, 0.560; 0.45: 450, 0.608; 0.50: 394, 0.662; 0.55: 344, 0.714; 0.60: 295, 0.761; 0.65: 243, 0.795; 0.70: 192, 0.831; 0.75: 146, 0.871; 0.80: 99, 0.908; 0.85: 41, 0.957; 0.90: 1, 0.912
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 591, 0.440; 0.35: 495, 0.481; 0.40: 397, 0.519; 0.45: 312, 0.551; 0.50: 219, 0.576; 0.55: 100, 0.603; 0.60: 20, 0.614; 0.65: 2, 0.687
- **K=5**: model 1797033600, labels learned 193217, probability skill vs chance 0.2379, widened contest next: False
  - now: threshold 0.7049, hit rate recent 0.912 / long run 0.8308
    - 6h: 12 calls (49 a day), hit rate 1.000, chance 0.183, naive rule 0.418, lift 5.47x
    - 24h: 42 calls (42 a day), hit rate 0.952, chance 0.183, naive rule 0.414, lift 5.20x
    - 7d: 442 calls (63 a day), hit rate 0.833, chance 0.190, naive rule 0.424, lift 4.39x
    - 30d: 1738 calls (58 a day), hit rate 0.822, chance 0.191, naive rule 0.428, lift 4.30x
  - next: threshold 0.442, hit rate recent 0.5389 / long run 0.4817
    - 6h: 27 calls (110 a day), hit rate 0.556, chance 0.183, lift 3.04x
    - 24h: 103 calls (104 a day), hit rate 0.515, chance 0.183, lift 2.81x
    - 7d: 592 calls (85 a day), hit rate 0.463, chance 0.190, lift 2.44x
    - 30d: 2012 calls (67 a day), hit rate 0.482, chance 0.191, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.431; 0.35: 378, 0.471; 0.40: 309, 0.537; 0.45: 248, 0.600; 0.50: 192, 0.652; 0.55: 148, 0.696; 0.60: 116, 0.735; 0.65: 88, 0.774; 0.70: 56, 0.827; 0.75: 24, 0.858; 0.80: 2, 0.906
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 336, 0.402; 0.35: 254, 0.431; 0.40: 162, 0.462; 0.45: 67, 0.487; 0.50: 15, 0.542; 0.55: 3, 0.476; 0.60: 0, 0.400
- **K=8**: model 1796601600, labels learned 193214, probability skill vs chance 0.2203, widened contest next: False
  - now: threshold 0.5927, hit rate recent 0.7823 / long run 0.7073
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.139, naive rule 0.385, lift 6.01x
    - 24h: 45 calls (45 a day), hit rate 0.822, chance 0.133, naive rule 0.371, lift 6.20x
    - 7d: 371 calls (53 a day), hit rate 0.704, chance 0.124, naive rule 0.359, lift 5.66x
    - 30d: 1695 calls (57 a day), hit rate 0.696, chance 0.124, naive rule 0.362, lift 5.60x
  - next: threshold 0.3581, hit rate recent 0.4562 / long run 0.393
    - 6h: 23 calls (95 a day), hit rate 0.522, chance 0.139, lift 3.77x
    - 24h: 95 calls (96 a day), hit rate 0.442, chance 0.133, lift 3.34x
    - 7d: 561 calls (80 a day), hit rate 0.374, chance 0.124, lift 3.01x
    - 30d: 2256 calls (75 a day), hit rate 0.398, chance 0.124, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.410; 0.35: 226, 0.467; 0.40: 172, 0.528; 0.45: 124, 0.582; 0.50: 92, 0.626; 0.55: 72, 0.666; 0.60: 49, 0.717; 0.65: 28, 0.762; 0.70: 11, 0.776; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 168, 0.362; 0.35: 96, 0.394; 0.40: 39, 0.411; 0.45: 11, 0.489; 0.50: 2, 0.567; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 193209, probability skill vs chance 0.1955, widened contest next: False
  - now: threshold 0.4849, hit rate recent 0.6296 / long run 0.5832
    - 6h: 9 calls (38 a day), hit rate 0.667, chance 0.087, naive rule 0.347, lift 7.67x
    - 24h: 43 calls (43 a day), hit rate 0.628, chance 0.091, naive rule 0.335, lift 6.94x
    - 7d: 348 calls (50 a day), hit rate 0.601, chance 0.079, naive rule 0.303, lift 7.57x
    - 30d: 1563 calls (52 a day), hit rate 0.578, chance 0.080, naive rule 0.309, lift 7.22x
  - next: threshold 0.3213, hit rate recent 0.3135 / long run 0.3075
    - 6h: 10 calls (42 a day), hit rate 0.400, chance 0.087, lift 4.60x
    - 24h: 48 calls (49 a day), hit rate 0.271, chance 0.091, lift 2.99x
    - 7d: 380 calls (54 a day), hit rate 0.295, chance 0.079, lift 3.71x
    - 30d: 1814 calls (60 a day), hit rate 0.315, chance 0.080, lift 3.93x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.401; 0.35: 116, 0.461; 0.40: 80, 0.521; 0.45: 58, 0.564; 0.50: 40, 0.597; 0.55: 25, 0.631; 0.60: 10, 0.633; 0.65: 2, 0.529
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 65, 0.314; 0.35: 21, 0.369; 0.40: 4, 0.368; 0.45: 0, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 19.554 | 1.92% | 0.933 | 0.567 | 0.243 | 0.617 | 0.566 |
| 6h | 23.865 | 1.84% | 0.886 | 0.472 | 0.249 | 0.525 | 0.368 |
| 24h | 23.064 | 2.26% | 0.904 | 0.502 | 0.250 | 0.506 | 0.471 |
| 7d | 20.504 | 2.65% | 0.899 | 0.499 | 0.250 | 0.515 | 0.580 |
| 30d | 24.929 | 4.02% | 0.900 | 0.500 | 0.250 | 0.511 | 0.708 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.936 | 20.693 | 19.670 | 19.545 | 19.931 | 19.833 | 19.740 | 19.735 | 19.620 | 19.554 |
| 6h | 24.312 | 24.173 | 24.139 | 23.876 | 24.552 | 24.233 | 23.811 | 23.766 | 23.819 | 23.865 |
| 24h | 23.598 | 23.315 | 23.255 | 23.014 | 23.615 | 23.304 | 23.086 | 23.071 | 23.014 | 23.064 |
| 7d | 21.063 | 20.699 | 20.674 | 20.516 | 20.982 | 20.914 | 20.510 | 20.463 | 20.467 | 20.504 |
| 30d | 25.973 | 25.192 | 25.136 | 24.954 | 25.517 | 25.424 | 24.911 | 24.874 | 24.886 | 24.929 |

## Next candle

- candle starting 2026-12-15 08:25 UTC, last close 1352.61
- P(up) 0.4934, return quantiles (bp): {'05': -25.782, '10': -17.569, '25': -9.062, '40': -3.911, '50': -0.229, '60': 3.258, '75': 9.07, '90': 17.104, '95': 23.123}
- changepoint probability 0.8705, regime age 9.4 min
- agent weights: empirical 0.012, ewma 0.039, garch 0.079, har 0.307, bocpd 0.007, hmm 0.042, online_qr 0.238, lgbm 0.277

## Learning log

- 2026-12-13 00:00 UTC: {"garch": {"alpha": 0.0847, "beta": 0.8968}, "hmm": {"sd_bp": [4.93, 10.43, 32.08], "stay": [0.96, 0.92, 0.722]}, "lgbm": {"challenger_loss": 0.25014, "champion_loss": 0.25015, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48939, "challengers": 1, "chance_loss": 0.61268, "widened": false, "champion_loss": 0.48578, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38019, "challengers": 1, "chance_loss": 0.48776, "widened": false, "champion_loss": 0.37767, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28587, "challengers": 1, "chance_loss": 0.37372, "widened": false, "champion_loss": 0.28469, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20915, "challengers": 1, "chance_loss": 0.28395, "widened": false, "champion_loss": 0.20869, "promoted": false}}
- 2026-12-13 12:00 UTC: {"garch": {"alpha": 0.0741, "beta": 0.9}, "hmm": {"sd_bp": [4.26, 9.16, 26.79], "stay": [0.963, 0.941, 0.81]}}
- 2026-12-14 00:00 UTC: {"garch": {"alpha": 0.0723, "beta": 0.8909}, "hmm": {"sd_bp": [4.02, 8.03, 21.09], "stay": [0.971, 0.952, 0.814]}, "lgbm": {"challenger_loss": 0.24494, "champion_loss": 0.2449, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49094, "challengers": 1, "chance_loss": 0.62108, "widened": false, "champion_loss": 0.48727, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39432, "challengers": 1, "chance_loss": 0.50783, "widened": false, "champion_loss": 0.39083, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28947, "challengers": 1, "chance_loss": 0.38187, "widened": false, "champion_loss": 0.28779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.21293, "challengers": 1, "chance_loss": 0.28884, "widened": false, "champion_loss": 0.21107, "promoted": false}}
- 2026-12-14 12:00 UTC: {"garch": {"alpha": 0.0603, "beta": 0.901}, "hmm": {"sd_bp": [3.95, 7.53, 19.62], "stay": [0.969, 0.95, 0.788]}}
- 2026-12-15 00:00 UTC: {"garch": {"alpha": 0.1078, "beta": 0.8262}, "hmm": {"sd_bp": [3.93, 7.71, 24.86], "stay": [0.968, 0.951, 0.696]}, "lgbm": {"challenger_loss": 0.24869, "champion_loss": 0.24874, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47622, "challengers": 1, "chance_loss": 0.60491, "widened": false, "champion_loss": 0.4732, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3765, "challengers": 1, "chance_loss": 0.49053, "widened": false, "champion_loss": 0.37405, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27939, "challengers": 1, "chance_loss": 0.37135, "widened": false, "champion_loss": 0.27842, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20679, "challengers": 1, "chance_loss": 0.27843, "widened": false, "champion_loss": 0.20634, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.93, 7.71, 24.86], current probabilities: [0.002, 0.488, 0.511]
- live generator: {'versions': 60, 'latest_effective': '2026-12-15 08:35 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.502, 'l_abs': 0.676, 'l_hi': 0.678, 'l_lo': 0.655, 'b05': 0.782, 'b25': 0.714, 'b75': 0.699, 'b95': 0.73}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [477.505, 1.482, 14.573, 1.142, 0.635, 43.162, 40.194, 0.798, 18.714, 60.277, 5.723, 3.276, 1.726, 1.619]}
- calibration offsets (in sigma): {'05': -0.058, '10': -0.016, '25': -0.07, '40': -0.074, '50': -0.07, '60': -0.046, '75': -0.03, '90': -0.074, '95': -0.012}
