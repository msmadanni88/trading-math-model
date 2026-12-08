# ETH-USD 60s candle generator - report

- generated: 2026-12-08 15:59 UTC
- last closed candle: 2026-12-08 15:59 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.536 in the last 7 days, -0.020 against the 7 before
- WIN RATE FALLING: reversal_k13_now 0.536 in the last 7 days, -0.091 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.503 (672) [0.478, 0.534] | 0.515 (2877) [0.499, 0.530] | 0.513 (9303) [0.504, 0.523] | 0.514 (6331) [0.503, 0.526] | 0.476 (63) | 0.500 | flat +0.004 (noise 0.027) |
| colour_clear | 0.544 (797) | 0.536 (5437) [0.528, 0.545] | 0.546 (23612) [0.540, 0.552] | 0.529 (76207) [0.524, 0.534] | 0.544 (51969) [0.540, 0.548] | 0.516 (529) | 0.500 | down -0.020 (noise 0.010) |
| colour_confident | 0.558 (86) | 0.549 (734) [0.522, 0.574] | 0.561 (4431) [0.550, 0.572] | 0.580 (9671) [0.572, 0.589] | 0.580 (9671) [0.572, 0.589] | 0.563 (103) | 0.500 | flat -0.016 (noise 0.023) |
| colour_next | 0.564 (1437) | 0.530 (10048) [0.520, 0.541] | 0.534 (43012) [0.529, 0.538] | 0.521 (138745) [0.518, 0.525] | 0.531 (94396) [0.528, 0.534] | 0.518 (954) | 0.500 | flat -0.008 (noise 0.008) |
| colour_path | 0.496 (20118) | 0.503 (140672) [0.501, 0.506] | 0.502 (602168) [0.501, 0.504] | 0.501 (1942430) [0.501, 0.502] | 0.502 (1321544) [0.501, 0.503] | 0.499 (13356) | 0.500 | flat +0.001 (noise 0.002) |
| colour_strong | 0.588 (17) | 0.610 (164) [0.563, 0.660] | 0.592 (1190) [0.567, 0.615] | 0.613 (2573) [0.597, 0.627] | 0.613 (2573) [0.597, 0.627] | 0.529 (17) | 0.500 | flat +0.057 (noise 0.046) |
| reversal_k13_next | 0.301 (73) | 0.303 (459) [0.277, 0.328] | 0.325 (1916) [0.307, 0.344] | 0.316 (6298) [0.307, 0.325] | 0.325 (4193) [0.314, 0.336] | 0.239 (46) | 0.078 | flat -0.022 (noise 0.034) |
| reversal_k13_now | 0.524 (42) | 0.536 (375) [0.494, 0.573] | 0.577 (1559) [0.554, 0.601] | 0.574 (5018) [0.562, 0.586] | 0.571 (3546) [0.558, 0.587] | 0.455 (33) | 0.078 | down -0.091 (noise 0.039) |
| reversal_k3_next | 0.641 (142) | 0.631 (699) [0.600, 0.666] | 0.614 (2761) [0.599, 0.630] | 0.596 (8660) [0.588, 0.604] | 0.599 (6220) [0.590, 0.609] | 0.600 (75) | 0.295 | flat +0.008 (noise 0.026) |
| reversal_k3_now | 0.913 (69) | 0.930 (457) [0.906, 0.949] | 0.933 (1780) [0.925, 0.942] | 0.935 (5629) [0.930, 0.940] | 0.932 (3866) [0.926, 0.938] | 0.904 (52) | 0.295 | flat -0.007 (noise 0.017) |
| reversal_k5_next | 0.567 (60) | 0.502 (458) [0.461, 0.551] | 0.496 (1862) [0.474, 0.520] | 0.487 (7082) [0.477, 0.497] | 0.484 (5092) [0.472, 0.498] | 0.396 (48) | 0.187 | flat +0.017 (noise 0.032) |
| reversal_k5_now | 0.733 (45) | 0.813 (364) [0.775, 0.848] | 0.796 (1720) [0.777, 0.814] | 0.818 (5290) [0.809, 0.827] | 0.809 (3679) [0.798, 0.820] | 0.762 (42) | 0.188 | flat -0.024 (noise 0.028) |
| reversal_k8_next | 0.463 (80) | 0.401 (486) [0.368, 0.440] | 0.410 (2169) [0.392, 0.430] | 0.400 (7447) [0.390, 0.408] | 0.401 (5341) [0.391, 0.412] | 0.333 (45) | 0.122 | flat -0.012 (noise 0.036) |
| reversal_k8_now | 0.712 (52) | 0.723 (383) [0.695, 0.757] | 0.687 (1690) [0.668, 0.706] | 0.697 (5171) [0.685, 0.708] | 0.689 (3584) [0.676, 0.703] | 0.667 (33) | 0.122 | flat +0.013 (noise 0.033) |
| overall | 0.503 (22214) | 0.507 (155073) [0.505, 0.509] | 0.507 (663514) [0.506, 0.508] | 0.505 (2141073) [0.504, 0.505] | 0.506 (1457792) [0.505, 0.507] | 0.501 (14747) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08083, 0.1174] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5274, 'levels': [{'threshold': 0.08083, 'calls_per_day': 142.4, 'win_rate': 0.544}, {'threshold': 0.1174, 'calls_per_day': 34.7, 'win_rate': 0.5615}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43050, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15200 | 0.368 | 0.532 (15049) | 0.558 (2084) | 0.743 (2547) |
| volatility: normal | 15200 | 0.384 | 0.533 (15154) | 0.568 (1564) | 0.765 (2303) |
| volatility: wild | 15199 | 0.391 | 0.534 (15165) | 0.562 (1139) | 0.753 (2263) |
| session: Asia 00-08 | 15360 | 0.378 | 0.527 (15271) | 0.546 (1744) | 0.757 (2317) |
| session: Europe 08-13 | 9600 | 0.376 | 0.535 (9541) | 0.583 (1092) | 0.771 (1558) |
| session: US 13-21 | 15059 | 0.388 | 0.538 (14999) | 0.590 (1341) | 0.742 (2344) |
| session: late 21-24 | 5580 | 0.378 | 0.533 (5557) | 0.508 (610) | 0.745 (894) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.418 | 0.415 | 0.361 | 0.361 | 0.576 | 0.287 | 0.550 | 1.271 |
| 6h | 360 | 0.393 | 0.394 | 0.301 | 0.326 | 0.545 | 0.267 | 0.520 | 1.155 |
| 24h | 1440 | 0.390 | 0.390 | 0.306 | 0.344 | 0.539 | 0.262 | 0.518 | 1.246 |
| 7d | 10080 | 0.385 | 0.383 | 0.303 | 0.338 | 0.528 | 0.262 | 0.508 | 1.284 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.332 | 0.533 | 0.268 | 0.499 | 1.204 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.418 / 0.576 / 0.933; 2: 0.399 / 0.458 / 0.700; 3: 0.412 / 0.475 / 0.733; 4: 0.442 / 0.559 / 0.967; 5: 0.431 / 0.559 / 1.000; 6: 0.370 / 0.390 / 0.833; 7: 0.401 / 0.475 / 0.933; 8: 0.378 / 0.373 / 0.933; 9: 0.415 / 0.441 / 0.800; 10: 0.432 / 0.525 / 1.000; 11: 0.415 / 0.492 / 1.000; 12: 0.399 / 0.475 / 0.800; 13: 0.431 / 0.542 / 1.000; 14: 0.427 / 0.525 / 1.000; 15: 0.408 / 0.525 / 0.850
- 6h: 1: 0.393 / 0.545 / 0.889; 2: 0.376 / 0.486 / 0.711; 3: 0.387 / 0.539 / 0.714; 4: 0.382 / 0.517 / 0.942; 5: 0.376 / 0.525 / 0.983; 6: 0.371 / 0.503 / 0.739; 7: 0.367 / 0.464 / 0.831; 8: 0.372 / 0.480 / 0.806; 9: 0.372 / 0.464 / 0.600; 10: 0.373 / 0.492 / 0.986; 11: 0.369 / 0.511 / 1.000; 12: 0.370 / 0.494 / 0.503; 13: 0.370 / 0.500 / 1.000; 14: 0.375 / 0.528 / 1.000; 15: 0.375 / 0.531 / 0.542
- 24h: 1: 0.390 / 0.539 / 0.883; 2: 0.375 / 0.483 / 0.833; 3: 0.380 / 0.509 / 0.829; 4: 0.374 / 0.491 / 0.903; 5: 0.379 / 0.507 / 0.910; 6: 0.376 / 0.506 / 0.833; 7: 0.373 / 0.490 / 0.868; 8: 0.374 / 0.484 / 0.862; 9: 0.375 / 0.491 / 0.791; 10: 0.372 / 0.484 / 0.908; 11: 0.371 / 0.497 / 0.866; 12: 0.382 / 0.517 / 0.769; 13: 0.377 / 0.513 / 0.886; 14: 0.378 / 0.511 / 0.866; 15: 0.380 / 0.510 / 0.767
- 7d: 1: 0.385 / 0.528 / 0.894; 2: 0.372 / 0.495 / 0.891; 3: 0.374 / 0.505 / 0.887; 4: 0.373 / 0.502 / 0.899; 5: 0.373 / 0.500 / 0.899; 6: 0.369 / 0.494 / 0.909; 7: 0.369 / 0.497 / 0.911; 8: 0.369 / 0.497 / 0.905; 9: 0.372 / 0.507 / 0.886; 10: 0.370 / 0.505 / 0.906; 11: 0.370 / 0.510 / 0.903; 12: 0.371 / 0.508 / 0.887; 13: 0.371 / 0.512 / 0.906; 14: 0.371 / 0.511 / 0.904; 15: 0.369 / 0.499 / 0.887
- 30d: 1: 0.384 / 0.533 / 0.898; 2: 0.369 / 0.491 / 0.898; 3: 0.373 / 0.511 / 0.897; 4: 0.368 / 0.497 / 0.900; 5: 0.370 / 0.503 / 0.900; 6: 0.367 / 0.497 / 0.897; 7: 0.368 / 0.503 / 0.898; 8: 0.369 / 0.508 / 0.898; 9: 0.366 / 0.500 / 0.896; 10: 0.367 / 0.505 / 0.900; 11: 0.368 / 0.508 / 0.899; 12: 0.366 / 0.504 / 0.895; 13: 0.366 / 0.503 / 0.900; 14: 0.366 / 0.504 / 0.899; 15: 0.365 / 0.499 / 0.895

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.149 (body 0.081, range 0.217); 'price stays where it was' would score 0.205; colour right 0.441; typical miss of the close 22.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.130 (body 0.088, range 0.172); 'price stays where it was' would score 0.113; colour right 0.522; typical miss of the close 15.5 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.132 (body 0.081, range 0.183); 'price stays where it was' would score 0.128; colour right 0.520; typical miss of the close 14.9 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.112 (body 0.070, range 0.154); 'price stays where it was' would score 0.128; colour right 0.512; typical miss of the close 22.6 bp; chain ended on the right side 0.504 of 672 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.133; colour right 0.504; typical miss of the close 14.5 bp; chain ended on the right side 0.512 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.375 / 7.8; 2: 0.203 / 8.8; 3: 0.166 / 11.0; 4: 0.135 / 12.0; 5: 0.119 / 12.7; 6: 0.118 / 14.2; 7: 0.111 / 14.7; 8: 0.100 / 16.4; 9: 0.087 / 17.2; 10: 0.083 / 17.9; 11: 0.084 / 18.4; 12: 0.080 / 18.5; 13: 0.075 / 19.3; 14: 0.069 / 19.9; 15: 0.065 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796688000, labels learned 183593, probability skill vs chance 0.2371, widened contest next: False
  - now: threshold 0.8213, hit rate recent 0.9006 / long run 0.9293
    - 6h: 22 calls (89 a day), hit rate 0.864, chance 0.314, naive rule 0.528, lift 2.75x
    - 24h: 75 calls (75 a day), hit rate 0.880, chance 0.299, naive rule 0.493, lift 2.94x
    - 7d: 473 calls (68 a day), hit rate 0.924, chance 0.297, naive rule 0.513, lift 3.11x
    - 30d: 1793 calls (60 a day), hit rate 0.932, chance 0.296, naive rule 0.512, lift 3.15x
  - next: threshold 0.5469, hit rate recent 0.6136 / long run 0.6232
    - 6h: 29 calls (118 a day), hit rate 0.621, chance 0.314, lift 1.98x
    - 24h: 110 calls (110 a day), hit rate 0.627, chance 0.299, lift 2.10x
    - 7d: 715 calls (102 a day), hit rate 0.620, chance 0.297, lift 2.08x
    - 30d: 2786 calls (93 a day), hit rate 0.614, chance 0.296, lift 2.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 529, 0.533; 0.40: 493, 0.564; 0.45: 438, 0.618; 0.50: 383, 0.670; 0.55: 335, 0.719; 0.60: 285, 0.765; 0.65: 237, 0.796; 0.70: 186, 0.829; 0.75: 144, 0.867; 0.80: 96, 0.905; 0.85: 38, 0.948; 0.90: 2, 0.917
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.440; 0.35: 488, 0.479; 0.40: 384, 0.521; 0.45: 294, 0.556; 0.50: 196, 0.584; 0.55: 82, 0.614; 0.60: 12, 0.667; 0.65: 1, 0.696
- **K=5**: model 1796688000, labels learned 183591, probability skill vs chance 0.2174, widened contest next: True
  - now: threshold 0.6821, hit rate recent 0.7696 / long run 0.8113
    - 6h: 19 calls (78 a day), hit rate 0.737, chance 0.187, naive rule 0.433, lift 3.94x
    - 24h: 60 calls (60 a day), hit rate 0.733, chance 0.172, naive rule 0.376, lift 4.25x
    - 7d: 371 calls (53 a day), hit rate 0.803, chance 0.187, naive rule 0.418, lift 4.30x
    - 30d: 1727 calls (58 a day), hit rate 0.797, chance 0.189, naive rule 0.423, lift 4.21x
  - next: threshold 0.4548, hit rate recent 0.464 / long run 0.4894
    - 6h: 20 calls (82 a day), hit rate 0.400, chance 0.187, lift 2.14x
    - 24h: 67 calls (67 a day), hit rate 0.433, chance 0.172, lift 2.51x
    - 7d: 466 calls (67 a day), hit rate 0.476, chance 0.187, lift 2.55x
    - 30d: 1853 calls (62 a day), hit rate 0.493, chance 0.189, lift 2.60x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 372, 0.471; 0.40: 303, 0.538; 0.45: 242, 0.600; 0.50: 189, 0.646; 0.55: 148, 0.682; 0.60: 116, 0.726; 0.65: 87, 0.764; 0.70: 55, 0.806; 0.75: 25, 0.842; 0.80: 2, 0.871
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.404; 0.35: 247, 0.431; 0.40: 158, 0.462; 0.45: 62, 0.496; 0.50: 11, 0.567; 0.55: 1, 0.560
- **K=8**: model 1796601600, labels learned 183588, probability skill vs chance 0.205, widened contest next: True
  - now: threshold 0.5926, hit rate recent 0.6937 / long run 0.7011
    - 6h: 14 calls (58 a day), hit rate 0.643, chance 0.137, naive rule 0.408, lift 4.69x
    - 24h: 50 calls (50 a day), hit rate 0.660, chance 0.119, naive rule 0.335, lift 5.57x
    - 7d: 375 calls (54 a day), hit rate 0.715, chance 0.122, naive rule 0.352, lift 5.87x
    - 30d: 1687 calls (56 a day), hit rate 0.688, chance 0.124, naive rule 0.360, lift 5.55x
  - next: threshold 0.3673, hit rate recent 0.3652 / long run 0.4005
    - 6h: 19 calls (78 a day), hit rate 0.316, chance 0.137, lift 2.30x
    - 24h: 68 calls (68 a day), hit rate 0.338, chance 0.119, lift 2.85x
    - 7d: 490 calls (70 a day), hit rate 0.382, chance 0.122, lift 3.13x
    - 30d: 2155 calls (72 a day), hit rate 0.411, chance 0.124, lift 3.31x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 273, 0.415; 0.35: 218, 0.473; 0.40: 167, 0.528; 0.45: 121, 0.578; 0.50: 91, 0.624; 0.55: 69, 0.664; 0.60: 47, 0.711; 0.65: 26, 0.761; 0.70: 9, 0.797; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.370; 0.35: 92, 0.402; 0.40: 39, 0.429; 0.45: 10, 0.488; 0.50: 2, 0.600; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 183583, probability skill vs chance 0.1668, widened contest next: True
  - now: threshold 0.4842, hit rate recent 0.493 / long run 0.5596
    - 6h: 12 calls (50 a day), hit rate 0.417, chance 0.065, naive rule 0.209, lift 6.39x
    - 24h: 48 calls (49 a day), hit rate 0.458, chance 0.076, naive rule 0.264, lift 6.05x
    - 7d: 373 calls (53 a day), hit rate 0.520, chance 0.077, naive rule 0.290, lift 6.79x
    - 30d: 1555 calls (52 a day), hit rate 0.575, chance 0.080, naive rule 0.310, lift 7.16x
  - next: threshold 0.3037, hit rate recent 0.2419 / long run 0.3059
    - 6h: 21 calls (88 a day), hit rate 0.143, chance 0.065, lift 2.19x
    - 24h: 71 calls (72 a day), hit rate 0.239, chance 0.076, lift 3.16x
    - 7d: 454 calls (65 a day), hit rate 0.278, chance 0.077, lift 3.63x
    - 30d: 1895 calls (63 a day), hit rate 0.325, chance 0.080, lift 4.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.407; 0.35: 111, 0.465; 0.40: 77, 0.520; 0.45: 55, 0.572; 0.50: 38, 0.596; 0.55: 23, 0.630; 0.60: 9, 0.642; 0.65: 1, 0.500
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 61, 0.329; 0.35: 19, 0.374; 0.40: 3, 0.423; 0.45: 0, 0.500

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 31.006 | 1.96% | 0.933 | 0.517 | 0.250 | 0.525 | 0.173 |
| 6h | 25.034 | 3.26% | 0.900 | 0.494 | 0.248 | 0.553 | 0.620 |
| 24h | 23.447 | 2.41% | 0.897 | 0.508 | 0.249 | 0.534 | 0.517 |
| 7d | 35.542 | 4.53% | 0.901 | 0.501 | 0.250 | 0.517 | 0.725 |
| 30d | 25.453 | 4.57% | 0.900 | 0.500 | 0.250 | 0.511 | 0.709 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 31.625 | 30.696 | 30.910 | 31.222 | 32.157 | 31.225 | 31.140 | 31.066 | 30.985 | 31.006 |
| 6h | 25.877 | 25.316 | 25.244 | 25.147 | 25.463 | 25.625 | 25.071 | 24.934 | 25.022 | 25.034 |
| 24h | 24.027 | 23.584 | 23.712 | 23.548 | 23.923 | 24.087 | 23.422 | 23.402 | 23.429 | 23.447 |
| 7d | 37.229 | 35.929 | 35.894 | 35.588 | 36.352 | 36.547 | 35.511 | 35.465 | 35.478 | 35.542 |
| 30d | 26.672 | 25.719 | 25.663 | 25.509 | 26.043 | 25.939 | 25.431 | 25.395 | 25.411 | 25.453 |

## Next candle

- candle starting 2026-12-08 15:59 UTC, last close 1411.26
- P(up) 0.4821, return quantiles (bp): {'05': -21.365, '10': -14.739, '25': -6.938, '40': -3.1, '50': -0.446, '60': 2.092, '75': 6.422, '90': 13.982, '95': 19.364}
- changepoint probability 0.035, regime age 53.9 min
- agent weights: empirical 0.010, ewma 0.088, garch 0.084, har 0.170, bocpd 0.031, hmm 0.016, online_qr 0.251, lgbm 0.350

## Learning log

- 2026-12-06 12:00 UTC: {"garch": {"alpha": 0.0952, "beta": 0.9005}, "hmm": {"sd_bp": [5.75, 14.31, 49.58], "stay": [0.97, 0.968, 0.886]}}
- 2026-12-07 00:00 UTC: {"garch": {"alpha": 0.1129, "beta": 0.8742}, "hmm": {"sd_bp": [7.17, 15.3, 51.57], "stay": [0.955, 0.957, 0.876]}, "lgbm": {"challenger_loss": 0.24183, "champion_loss": 0.24183, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4846, "challengers": 1, "chance_loss": 0.61188, "widened": false, "champion_loss": 0.48168, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3736, "challengers": 1, "chance_loss": 0.48437, "widened": false, "champion_loss": 0.3729, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27803, "challengers": 3, "chance_loss": 0.37001, "widened": true, "champion_loss": 0.2781, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19658, "challengers": 3, "chance_loss": 0.26914, "widened": true, "champion_loss": 0.19644, "promoted": false}}
- 2026-12-07 12:00 UTC: {"garch": {"alpha": 0.123, "beta": 0.8478}, "hmm": {"sd_bp": [8.9, 17.16, 57.21], "stay": [0.946, 0.934, 0.855]}}
- 2026-12-08 00:00 UTC: {"garch": {"alpha": 0.1133, "beta": 0.8646}, "hmm": {"sd_bp": [9.18, 18.83, 66.56], "stay": [0.956, 0.919, 0.825]}, "lgbm": {"challenger_loss": 0.24922, "champion_loss": 0.24924, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47875, "challengers": 3, "chance_loss": 0.61188, "widened": true, "champion_loss": 0.4793, "promoted": true}, "reversal_k5": {"challenger_loss": 0.37585, "challengers": 3, "chance_loss": 0.49115, "widened": true, "champion_loss": 0.37654, "promoted": true}, "reversal_k8": {"challenger_loss": 0.26959, "challengers": 1, "chance_loss": 0.36459, "widened": false, "champion_loss": 0.26747, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20473, "challengers": 1, "chance_loss": 0.28309, "widened": false, "champion_loss": 0.2043, "promoted": false}}
- 2026-12-08 12:00 UTC: {"garch": {"alpha": 0.101, "beta": 0.8845}, "hmm": {"sd_bp": [8.8, 19.48, 71.19], "stay": [0.962, 0.918, 0.809]}}
- HMM volatility states (sd, bp per minute): [8.8, 19.48, 71.19], current probabilities: [0.624, 0.372, 0.004]
- live generator: {'versions': 60, 'latest_effective': '2026-12-08 16:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.691, 'l_abs': 0.718, 'l_hi': 0.8, 'l_lo': 0.756, 'b05': 0.775, 'b25': 0.715, 'b75': 0.659, 'b95': 0.736}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.4, 'ahead': [[1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.5]], 'cone_width': [11.252, 14.663, 1.77, 1.529, 20.448, 7.515, 9.447, 87.061, 2.414, 6.494, 264.133, 4.214, 7.225, 211.458]}
- calibration offsets (in sigma): {'05': 0.039, '10': -0.012, '25': -0.015, '40': -0.058, '50': -0.07, '60': -0.082, '75': -0.085, '90': -0.058, '95': -0.029}
