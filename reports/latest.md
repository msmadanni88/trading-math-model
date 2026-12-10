# ETH-USD 60s candle generator - report

- generated: 2026-12-10 04:41 UTC
- last closed candle: 2026-12-10 04:41 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.532 in the last 7 days, -0.022 against the 7 before
- WIN RATE FALLING: reversal_k13_now 0.503 in the last 7 days, -0.093 against the 7 before
- WIN RATE FALLING: reversal_k3_now 0.912 in the last 7 days, -0.042 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.442 (95) | 0.495 (671) [0.466, 0.528] | 0.507 (2876) [0.493, 0.522] | 0.512 (9494) [0.503, 0.522] | 0.513 (6522) [0.502, 0.524] | 0.500 (18) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.539 (738) | 0.532 (5356) [0.525, 0.539] | 0.545 (23572) [0.539, 0.551] | 0.529 (77722) [0.525, 0.534] | 0.544 (53484) [0.540, 0.548] | 0.542 (155) | 0.500 | down -0.022 (noise 0.010) |
| colour_confident | 0.548 (126) | 0.551 (740) [0.522, 0.580] | 0.561 (4354) [0.550, 0.571] | 0.580 (9949) [0.572, 0.588] | 0.580 (9949) [0.572, 0.588] | 0.700 (20) | 0.500 | flat -0.017 (noise 0.023) |
| colour_next | 0.518 (1433) | 0.527 (10047) [0.517, 0.538] | 0.532 (43050) [0.527, 0.536] | 0.521 (141610) [0.518, 0.524] | 0.531 (97261) [0.528, 0.534] | 0.511 (280) | 0.500 | flat -0.010 (noise 0.009) |
| colour_path | 0.504 (20062) | 0.503 (140658) [0.500, 0.505] | 0.502 (602700) [0.501, 0.504] | 0.501 (1982540) [0.501, 0.502] | 0.502 (1361654) [0.501, 0.503] | 0.504 (3920) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.579 (38) | 0.595 (163) [0.550, 0.647] | 0.587 (1146) [0.563, 0.611] | 0.612 (2639) [0.596, 0.626] | 0.612 (2639) [0.596, 0.626] | 0.667 (3) | 0.500 | flat +0.005 (noise 0.048) |
| reversal_k13_next | 0.267 (60) | 0.270 (437) [0.255, 0.285] | 0.320 (1875) [0.301, 0.339] | 0.315 (6426) [0.306, 0.324] | 0.322 (4321) [0.312, 0.333] | 0.385 (13) | 0.078 | flat -0.057 (noise 0.031) |
| reversal_k13_now | 0.510 (51) | 0.503 (370) [0.469, 0.531] | 0.572 (1557) [0.548, 0.596] | 0.572 (5115) [0.561, 0.584] | 0.569 (3643) [0.555, 0.584] | 0.429 (7) | 0.078 | down -0.093 (noise 0.036) |
| reversal_k3_next | 0.566 (106) | 0.609 (768) [0.584, 0.639] | 0.611 (2878) [0.595, 0.627] | 0.595 (8883) [0.587, 0.603] | 0.598 (6443) [0.589, 0.608] | 0.737 (19) | 0.295 | flat -0.038 (noise 0.026) |
| reversal_k3_now | 0.889 (72) | 0.912 (510) [0.892, 0.928] | 0.930 (1819) [0.921, 0.939] | 0.934 (5782) [0.929, 0.939] | 0.931 (4019) [0.925, 0.936] | 1.000 (15) | 0.295 | down -0.042 (noise 0.016) |
| reversal_k5_next | 0.405 (79) | 0.462 (459) [0.429, 0.503] | 0.486 (1896) [0.465, 0.508] | 0.485 (7234) [0.476, 0.496] | 0.482 (5244) [0.470, 0.495] | 0.542 (24) | 0.187 | flat -0.036 (noise 0.032) |
| reversal_k5_now | 0.735 (68) | 0.786 (397) [0.747, 0.828] | 0.796 (1757) [0.779, 0.813] | 0.816 (5423) [0.807, 0.825] | 0.807 (3812) [0.796, 0.818] | 0.571 (14) | 0.188 | flat -0.059 (noise 0.030) |
| reversal_k8_next | 0.330 (88) | 0.367 (515) [0.342, 0.399] | 0.405 (2176) [0.387, 0.425] | 0.398 (7608) [0.389, 0.407] | 0.399 (5502) [0.388, 0.410] | 0.423 (26) | 0.122 | flat -0.059 (noise 0.031) |
| reversal_k8_now | 0.640 (50) | 0.683 (375) [0.658, 0.705] | 0.686 (1687) [0.668, 0.706] | 0.696 (5269) [0.685, 0.707] | 0.688 (3682) [0.675, 0.701] | 0.444 (9) | 0.122 | flat -0.037 (noise 0.033) |
| overall | 0.505 (22164) | 0.506 (155207) [0.504, 0.508] | 0.506 (664271) [0.505, 0.508] | 0.505 (2185384) [0.504, 0.505] | 0.506 (1502103) [0.505, 0.506] | 0.506 (4345) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07966, 0.1147] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5269, 'levels': [{'threshold': 0.07966, 'calls_per_day': 140.4, 'win_rate': 0.5507}, {'threshold': 0.1147, 'calls_per_day': 34.9, 'win_rate': 0.5551}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43051, 'rate': 0.5314}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14974 | 0.377 | 0.529 (14898) | 0.559 (1808) | 0.743 (2510) |
| volatility: normal | 14973 | 0.384 | 0.534 (14926) | 0.571 (1488) | 0.757 (2285) |
| volatility: wild | 14974 | 0.391 | 0.532 (14942) | 0.557 (1128) | 0.755 (2253) |
| session: Asia 00-08 | 15161 | 0.381 | 0.526 (15107) | 0.546 (1602) | 0.751 (2346) |
| session: Europe 08-13 | 9300 | 0.382 | 0.536 (9260) | 0.587 (964) | 0.774 (1481) |
| session: US 13-21 | 14880 | 0.391 | 0.534 (14838) | 0.585 (1278) | 0.738 (2334) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5561) | 0.515 (580) | 0.752 (887) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.377 | 0.368 | 0.258 | 0.258 | 0.567 | 0.281 | 0.474 | 1.220 |
| 6h | 360 | 0.373 | 0.367 | 0.274 | 0.313 | 0.515 | 0.251 | 0.496 | 1.168 |
| 24h | 1440 | 0.380 | 0.378 | 0.301 | 0.331 | 0.522 | 0.256 | 0.505 | 1.268 |
| 7d | 10080 | 0.385 | 0.383 | 0.304 | 0.339 | 0.526 | 0.261 | 0.510 | 1.233 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.332 | 0.531 | 0.267 | 0.500 | 1.208 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.377 / 0.567 / 0.883; 2: 0.381 / 0.517 / 0.800; 3: 0.380 / 0.583 / 0.917; 4: 0.318 / 0.350 / 0.933; 5: 0.379 / 0.550 / 0.917; 6: 0.361 / 0.483 / 0.950; 7: 0.373 / 0.567 / 1.000; 8: 0.368 / 0.600 / 0.950; 9: 0.369 / 0.567 / 1.000; 10: 0.381 / 0.483 / 0.867; 11: 0.366 / 0.533 / 1.000; 12: 0.362 / 0.517 / 1.000; 13: 0.354 / 0.450 / 1.000; 14: 0.351 / 0.517 / 1.000; 15: 0.375 / 0.500 / 1.000
- 6h: 1: 0.373 / 0.515 / 0.906; 2: 0.362 / 0.493 / 0.767; 3: 0.376 / 0.510 / 0.819; 4: 0.367 / 0.487 / 0.844; 5: 0.369 / 0.496 / 0.872; 6: 0.376 / 0.535 / 0.878; 7: 0.372 / 0.521 / 0.986; 8: 0.371 / 0.532 / 0.889; 9: 0.377 / 0.513 / 1.000; 10: 0.370 / 0.507 / 0.844; 11: 0.365 / 0.476 / 1.000; 12: 0.370 / 0.510 / 1.000; 13: 0.364 / 0.499 / 1.000; 14: 0.372 / 0.538 / 1.000; 15: 0.369 / 0.501 / 1.000
- 24h: 1: 0.380 / 0.522 / 0.906; 2: 0.374 / 0.513 / 0.858; 3: 0.372 / 0.510 / 0.891; 4: 0.368 / 0.506 / 0.887; 5: 0.363 / 0.492 / 0.917; 6: 0.372 / 0.526 / 0.916; 7: 0.363 / 0.495 / 0.940; 8: 0.364 / 0.505 / 0.894; 9: 0.364 / 0.511 / 0.997; 10: 0.367 / 0.524 / 0.881; 11: 0.359 / 0.492 / 0.919; 12: 0.358 / 0.481 / 1.000; 13: 0.354 / 0.480 / 0.912; 14: 0.360 / 0.514 / 0.908; 15: 0.362 / 0.506 / 1.000
- 7d: 1: 0.385 / 0.526 / 0.896; 2: 0.374 / 0.499 / 0.912; 3: 0.375 / 0.507 / 0.944; 4: 0.372 / 0.499 / 0.946; 5: 0.373 / 0.500 / 0.948; 6: 0.370 / 0.499 / 0.917; 7: 0.369 / 0.495 / 0.917; 8: 0.370 / 0.500 / 0.901; 9: 0.371 / 0.505 / 0.922; 10: 0.370 / 0.503 / 0.904; 11: 0.370 / 0.507 / 0.899; 12: 0.370 / 0.505 / 0.898; 13: 0.370 / 0.508 / 0.898; 14: 0.369 / 0.506 / 0.897; 15: 0.369 / 0.503 / 0.899
- 30d: 1: 0.384 / 0.531 / 0.898; 2: 0.369 / 0.492 / 0.898; 3: 0.373 / 0.510 / 0.900; 4: 0.369 / 0.498 / 0.900; 5: 0.370 / 0.503 / 0.900; 6: 0.367 / 0.499 / 0.900; 7: 0.368 / 0.504 / 0.902; 8: 0.369 / 0.508 / 0.900; 9: 0.366 / 0.500 / 0.901; 10: 0.367 / 0.506 / 0.900; 11: 0.367 / 0.507 / 0.901; 12: 0.366 / 0.503 / 0.900; 13: 0.366 / 0.503 / 0.900; 14: 0.365 / 0.503 / 0.900; 15: 0.365 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.135 (body 0.079, range 0.192); 'price stays where it was' would score 0.130; colour right 0.583; typical miss of the close 11.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.116 (body 0.073, range 0.159); 'price stays where it was' would score 0.129; colour right 0.529; typical miss of the close 16.0 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.105 (body 0.066, range 0.145); 'price stays where it was' would score 0.132; colour right 0.497; typical miss of the close 18.8 bp; chain ended on the right side 0.421 of 95 chains; n=1440
- 7d: match 0.113 (body 0.071, range 0.156); 'price stays where it was' would score 0.130; colour right 0.507; typical miss of the close 24.1 bp; chain ended on the right side 0.495 of 671 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 14.8 bp; chain ended on the right side 0.508 of 2876 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.9; 2: 0.200 / 9.1; 3: 0.164 / 11.4; 4: 0.133 / 12.2; 5: 0.119 / 12.8; 6: 0.119 / 14.5; 7: 0.112 / 14.9; 8: 0.100 / 16.7; 9: 0.087 / 17.6; 10: 0.083 / 18.3; 11: 0.084 / 18.7; 12: 0.080 / 19.1; 13: 0.075 / 19.7; 14: 0.070 / 20.5; 15: 0.065 / 20.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 185795, probability skill vs chance 0.2347, widened contest next: False
  - now: threshold 0.8203, hit rate recent 0.9195 / long run 0.9253
    - 6h: 17 calls (69 a day), hit rate 1.000, chance 0.313, naive rule 0.523, lift 3.20x
    - 24h: 67 calls (67 a day), hit rate 0.925, chance 0.308, naive rule 0.527, lift 3.00x
    - 7d: 515 calls (74 a day), hit rate 0.917, chance 0.299, naive rule 0.517, lift 3.07x
    - 30d: 1817 calls (61 a day), hit rate 0.931, chance 0.296, naive rule 0.513, lift 3.14x
  - next: threshold 0.5549, hit rate recent 0.6027 / long run 0.612
    - 6h: 22 calls (89 a day), hit rate 0.727, chance 0.313, lift 2.33x
    - 24h: 99 calls (99 a day), hit rate 0.596, chance 0.308, lift 1.93x
    - 7d: 767 calls (110 a day), hit rate 0.610, chance 0.299, lift 2.04x
    - 30d: 2885 calls (96 a day), hit rate 0.612, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.533; 0.40: 496, 0.563; 0.45: 440, 0.615; 0.50: 385, 0.668; 0.55: 336, 0.717; 0.60: 286, 0.764; 0.65: 237, 0.797; 0.70: 186, 0.829; 0.75: 144, 0.866; 0.80: 96, 0.906; 0.85: 38, 0.948; 0.90: 1, 0.902
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 585, 0.440; 0.35: 490, 0.480; 0.40: 387, 0.521; 0.45: 299, 0.554; 0.50: 201, 0.582; 0.55: 85, 0.613; 0.60: 13, 0.660; 0.65: 1, 0.710
- **K=5**: model 1796688000, labels learned 185793, probability skill vs chance 0.204, widened contest next: True
  - now: threshold 0.6864, hit rate recent 0.6987 / long run 0.7939
    - 6h: 17 calls (69 a day), hit rate 0.588, chance 0.200, naive rule 0.402, lift 2.95x
    - 24h: 64 calls (64 a day), hit rate 0.672, chance 0.182, naive rule 0.410, lift 3.69x
    - 7d: 403 calls (58 a day), hit rate 0.779, chance 0.185, naive rule 0.418, lift 4.21x
    - 30d: 1755 calls (59 a day), hit rate 0.794, chance 0.189, naive rule 0.423, lift 4.20x
  - next: threshold 0.4585, hit rate recent 0.4712 / long run 0.4814
    - 6h: 27 calls (110 a day), hit rate 0.519, chance 0.200, lift 2.60x
    - 24h: 85 calls (85 a day), hit rate 0.459, chance 0.182, lift 2.52x
    - 7d: 467 calls (67 a day), hit rate 0.473, chance 0.185, lift 2.56x
    - 30d: 1905 calls (64 a day), hit rate 0.486, chance 0.189, lift 2.57x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.428; 0.35: 373, 0.470; 0.40: 303, 0.537; 0.45: 243, 0.599; 0.50: 189, 0.646; 0.55: 147, 0.681; 0.60: 116, 0.723; 0.65: 88, 0.760; 0.70: 56, 0.805; 0.75: 24, 0.847; 0.80: 1, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 330, 0.403; 0.35: 249, 0.431; 0.40: 159, 0.459; 0.45: 64, 0.489; 0.50: 12, 0.558; 0.55: 1, 0.500
- **K=8**: model 1796601600, labels learned 185790, probability skill vs chance 0.1952, widened contest next: True
  - now: threshold 0.5908, hit rate recent 0.6271 / long run 0.6888
    - 6h: 9 calls (37 a day), hit rate 0.444, chance 0.129, naive rule 0.343, lift 3.46x
    - 24h: 44 calls (44 a day), hit rate 0.591, chance 0.116, naive rule 0.337, lift 5.11x
    - 7d: 375 calls (54 a day), hit rate 0.677, chance 0.122, naive rule 0.351, lift 5.56x
    - 30d: 1682 calls (56 a day), hit rate 0.685, chance 0.124, naive rule 0.359, lift 5.53x
  - next: threshold 0.3738, hit rate recent 0.3631 / long run 0.3892
    - 6h: 31 calls (128 a day), hit rate 0.355, chance 0.129, lift 2.76x
    - 24h: 95 calls (96 a day), hit rate 0.368, chance 0.116, lift 3.18x
    - 7d: 529 calls (76 a day), hit rate 0.374, chance 0.122, lift 3.07x
    - 30d: 2190 calls (73 a day), hit rate 0.405, chance 0.124, lift 3.27x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 275, 0.413; 0.35: 220, 0.470; 0.40: 168, 0.526; 0.45: 122, 0.576; 0.50: 90, 0.622; 0.55: 69, 0.661; 0.60: 47, 0.708; 0.65: 26, 0.752; 0.70: 9, 0.787; 0.75: 0, 0.700
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.367; 0.35: 93, 0.400; 0.40: 39, 0.429; 0.45: 10, 0.492; 0.50: 2, 0.607; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 185785, probability skill vs chance 0.1656, widened contest next: True
  - now: threshold 0.4845, hit rate recent 0.5145 / long run 0.5525
    - 6h: 8 calls (33 a day), hit rate 0.500, chance 0.070, naive rule 0.265, lift 7.19x
    - 24h: 44 calls (44 a day), hit rate 0.545, chance 0.069, naive rule 0.267, lift 7.85x
    - 7d: 370 calls (53 a day), hit rate 0.505, chance 0.076, naive rule 0.286, lift 6.67x
    - 30d: 1551 calls (52 a day), hit rate 0.573, chance 0.080, naive rule 0.308, lift 7.17x
  - next: threshold 0.3128, hit rate recent 0.2919 / long run 0.3017
    - 6h: 16 calls (67 a day), hit rate 0.312, chance 0.070, lift 4.49x
    - 24h: 60 calls (61 a day), hit rate 0.333, chance 0.069, lift 4.80x
    - 7d: 440 calls (63 a day), hit rate 0.273, chance 0.076, lift 3.60x
    - 30d: 1873 calls (62 a day), hit rate 0.320, chance 0.080, lift 4.01x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 156, 0.404; 0.35: 112, 0.462; 0.40: 77, 0.518; 0.45: 55, 0.567; 0.50: 39, 0.592; 0.55: 23, 0.629; 0.60: 9, 0.652; 0.65: 1, 0.525
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 62, 0.325; 0.35: 19, 0.375; 0.40: 3, 0.418; 0.45: 0, 0.500

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 19.460 | 2.65% | 0.917 | 0.500 | 0.249 | 0.550 | 0.079 |
| 6h | 23.414 | 1.41% | 0.903 | 0.486 | 0.251 | 0.504 | 0.371 |
| 24h | 29.078 | 3.98% | 0.904 | 0.501 | 0.251 | 0.512 | 0.573 |
| 7d | 37.538 | 4.58% | 0.899 | 0.500 | 0.250 | 0.516 | 0.704 |
| 30d | 25.777 | 4.33% | 0.900 | 0.500 | 0.250 | 0.511 | 0.707 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.989 | 19.531 | 19.419 | 19.629 | 19.721 | 19.564 | 19.581 | 19.352 | 19.431 | 19.460 |
| 6h | 23.748 | 23.429 | 23.398 | 23.368 | 23.599 | 23.516 | 23.424 | 23.388 | 23.344 | 23.414 |
| 24h | 30.284 | 29.532 | 29.272 | 29.113 | 29.761 | 29.315 | 29.119 | 29.088 | 29.038 | 29.078 |
| 7d | 39.340 | 37.962 | 37.905 | 37.585 | 38.409 | 38.594 | 37.519 | 37.464 | 37.473 | 37.538 |
| 30d | 26.944 | 26.051 | 25.987 | 25.815 | 26.382 | 26.261 | 25.759 | 25.721 | 25.734 | 25.777 |

## Next candle

- candle starting 2026-12-10 04:41 UTC, last close 1483.61
- P(up) 0.4798, return quantiles (bp): {'05': -11.557, '10': -8.605, '25': -4.567, '40': -1.828, '50': -0.301, '60': 1.221, '75': 4.47, '90': 9.539, '95': 12.605}
- changepoint probability 0.0437, regime age 95.7 min
- agent weights: empirical 0.005, ewma 0.061, garch 0.132, har 0.207, bocpd 0.028, hmm 0.133, online_qr 0.202, lgbm 0.232

## Learning log

- 2026-12-08 00:00 UTC: {"garch": {"alpha": 0.1133, "beta": 0.8646}, "hmm": {"sd_bp": [9.18, 18.83, 66.56], "stay": [0.956, 0.919, 0.825]}, "lgbm": {"challenger_loss": 0.24922, "champion_loss": 0.24924, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47875, "challengers": 3, "chance_loss": 0.61188, "widened": true, "champion_loss": 0.4793, "promoted": true}, "reversal_k5": {"challenger_loss": 0.37585, "challengers": 3, "chance_loss": 0.49115, "widened": true, "champion_loss": 0.37654, "promoted": true}, "reversal_k8": {"challenger_loss": 0.26959, "challengers": 1, "chance_loss": 0.36459, "widened": false, "champion_loss": 0.26747, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20473, "challengers": 1, "chance_loss": 0.28309, "widened": false, "champion_loss": 0.2043, "promoted": false}}
- 2026-12-08 12:00 UTC: {"garch": {"alpha": 0.101, "beta": 0.8845}, "hmm": {"sd_bp": [8.8, 19.48, 71.19], "stay": [0.962, 0.918, 0.809]}}
- 2026-12-09 00:00 UTC: {"garch": {"alpha": 0.0837, "beta": 0.9074}, "hmm": {"sd_bp": [8.22, 19.22, 73.16], "stay": [0.965, 0.923, 0.824]}, "lgbm": {"challenger_loss": 0.25138, "champion_loss": 0.25141, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47941, "challengers": 3, "chance_loss": 0.61157, "widened": true, "champion_loss": 0.47924, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36622, "challengers": 3, "chance_loss": 0.47934, "widened": true, "champion_loss": 0.36608, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26992, "challengers": 3, "chance_loss": 0.36797, "widened": true, "champion_loss": 0.26983, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20421, "challengers": 3, "chance_loss": 0.27716, "widened": true, "champion_loss": 0.20299, "promoted": false}}
- 2026-12-09 12:00 UTC: {"garch": {"alpha": 0.0895, "beta": 0.8892}, "hmm": {"sd_bp": [7.64, 17.04, 49.02], "stay": [0.962, 0.901, 0.818]}}
- 2026-12-10 00:00 UTC: {"garch": {"alpha": 0.0738, "beta": 0.8835}, "hmm": {"sd_bp": [7.22, 15.19, 47.11], "stay": [0.953, 0.903, 0.516]}, "lgbm": {"challenger_loss": 0.24647, "champion_loss": 0.24653, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48422, "challengers": 3, "chance_loss": 0.61232, "widened": true, "champion_loss": 0.48455, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36734, "challengers": 3, "chance_loss": 0.47205, "widened": true, "champion_loss": 0.36656, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27871, "challengers": 3, "chance_loss": 0.36796, "widened": true, "champion_loss": 0.27779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19589, "challengers": 3, "chance_loss": 0.25896, "widened": true, "champion_loss": 0.19527, "promoted": false}}
- HMM volatility states (sd, bp per minute): [7.22, 15.19, 47.11], current probabilities: [0.876, 0.12, 0.004]
- live generator: {'versions': 60, 'latest_effective': '2026-12-10 04:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.33, 'l_abs': 0.722, 'l_hi': 0.749, 'l_lo': 0.707, 'b05': 0.768, 'b25': 0.758, 'b75': 0.623, 'b95': 0.762}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4]], 'cone_width': [8.816, 4.578, 3.77, 2.947, 3.435, 1.12, 3.982, 1.409, 8.476, 2.965, 4.448, 4.114, 4.635, 3.49]}
- calibration offsets (in sigma): {'05': 0.04, '10': 0.04, '25': 0.01, '40': -0.01, '50': -0.03, '60': -0.05, '75': -0.02, '90': 0.03, '95': -0.01}
