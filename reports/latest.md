# ETH-USD 60s candle generator - report

- generated: 2026-12-08 04:43 UTC
- last closed candle: 2026-12-08 04:43 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.536 in the last 7 days, -0.020 against the 7 before
- WIN RATE FALLING: reversal_k13_now 0.536 in the last 7 days, -0.091 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.503 (672) [0.478, 0.534] | 0.515 (2877) [0.499, 0.530] | 0.513 (9303) [0.504, 0.523] | 0.514 (6331) [0.503, 0.526] | 0.389 (18) | 0.500 | flat +0.004 (noise 0.027) |
| colour_clear | 0.544 (797) | 0.536 (5437) [0.528, 0.545] | 0.546 (23612) [0.540, 0.552] | 0.529 (76207) [0.524, 0.534] | 0.544 (51969) [0.540, 0.548] | 0.516 (159) | 0.500 | down -0.020 (noise 0.010) |
| colour_confident | 0.558 (86) | 0.549 (734) [0.522, 0.574] | 0.561 (4431) [0.550, 0.572] | 0.580 (9671) [0.572, 0.589] | 0.580 (9671) [0.572, 0.589] | 0.565 (23) | 0.500 | flat -0.016 (noise 0.023) |
| colour_next | 0.564 (1437) | 0.530 (10048) [0.520, 0.541] | 0.534 (43012) [0.529, 0.538] | 0.521 (138745) [0.518, 0.525] | 0.531 (94396) [0.528, 0.534] | 0.523 (281) | 0.500 | flat -0.008 (noise 0.008) |
| colour_path | 0.496 (20118) | 0.503 (140672) [0.501, 0.506] | 0.502 (602168) [0.501, 0.504] | 0.501 (1942430) [0.501, 0.502] | 0.502 (1321544) [0.501, 0.503] | 0.492 (3934) | 0.500 | flat +0.001 (noise 0.002) |
| colour_strong | 0.588 (17) | 0.610 (164) [0.563, 0.660] | 0.592 (1190) [0.567, 0.615] | 0.613 (2573) [0.597, 0.627] | 0.613 (2573) [0.597, 0.627] | 1.000 (3) | 0.500 | flat +0.057 (noise 0.046) |
| reversal_k13_next | 0.301 (73) | 0.303 (459) [0.277, 0.328] | 0.325 (1916) [0.307, 0.344] | 0.316 (6298) [0.307, 0.325] | 0.325 (4193) [0.314, 0.336] | 0.545 (11) | 0.078 | flat -0.022 (noise 0.034) |
| reversal_k13_now | 0.524 (42) | 0.536 (375) [0.494, 0.573] | 0.577 (1559) [0.554, 0.601] | 0.574 (5018) [0.562, 0.586] | 0.571 (3546) [0.558, 0.587] | 0.375 (8) | 0.078 | down -0.091 (noise 0.039) |
| reversal_k3_next | 0.641 (142) | 0.631 (699) [0.600, 0.666] | 0.614 (2761) [0.599, 0.630] | 0.596 (8660) [0.588, 0.604] | 0.599 (6220) [0.590, 0.609] | 0.667 (21) | 0.295 | flat +0.008 (noise 0.026) |
| reversal_k3_now | 0.913 (69) | 0.930 (457) [0.906, 0.949] | 0.933 (1780) [0.925, 0.942] | 0.935 (5629) [0.930, 0.940] | 0.932 (3866) [0.926, 0.938] | 0.938 (16) | 0.295 | flat -0.007 (noise 0.017) |
| reversal_k5_next | 0.567 (60) | 0.502 (458) [0.461, 0.551] | 0.496 (1862) [0.474, 0.520] | 0.487 (7082) [0.477, 0.497] | 0.484 (5092) [0.472, 0.498] | 0.538 (13) | 0.187 | flat +0.017 (noise 0.032) |
| reversal_k5_now | 0.733 (45) | 0.813 (364) [0.775, 0.848] | 0.796 (1720) [0.777, 0.814] | 0.818 (5290) [0.809, 0.827] | 0.809 (3679) [0.798, 0.820] | 0.800 (10) | 0.188 | flat -0.024 (noise 0.028) |
| reversal_k8_next | 0.463 (80) | 0.401 (486) [0.368, 0.440] | 0.410 (2169) [0.392, 0.430] | 0.400 (7447) [0.390, 0.408] | 0.401 (5341) [0.391, 0.412] | 0.500 (12) | 0.122 | flat -0.012 (noise 0.036) |
| reversal_k8_now | 0.712 (52) | 0.723 (383) [0.695, 0.757] | 0.687 (1690) [0.668, 0.706] | 0.697 (5171) [0.685, 0.708] | 0.689 (3584) [0.676, 0.703] | 0.556 (9) | 0.122 | flat +0.013 (noise 0.033) |
| overall | 0.503 (22214) | 0.507 (155073) [0.505, 0.509] | 0.507 (663514) [0.506, 0.508] | 0.505 (2141073) [0.504, 0.505] | 0.506 (1457792) [0.505, 0.507] | 0.497 (4333) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08195, 0.1201] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5296, 'levels': [{'threshold': 0.08195, 'calls_per_day': 139.7, 'win_rate': 0.5443}, {'threshold': 0.1201, 'calls_per_day': 33.6, 'win_rate': 0.572}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43030, 'rate': 0.5333}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14975 | 0.368 | 0.532 (14825) | 0.557 (2066) | 0.744 (2508) |
| volatility: normal | 14974 | 0.384 | 0.534 (14929) | 0.568 (1520) | 0.765 (2242) |
| volatility: wild | 14974 | 0.391 | 0.534 (14941) | 0.563 (1121) | 0.753 (2246) |
| session: Asia 00-08 | 15163 | 0.378 | 0.527 (15075) | 0.545 (1722) | 0.756 (2283) |
| session: Europe 08-13 | 9300 | 0.376 | 0.536 (9242) | 0.583 (1057) | 0.776 (1515) |
| session: US 13-21 | 14880 | 0.388 | 0.538 (14821) | 0.593 (1318) | 0.740 (2304) |
| session: late 21-24 | 5580 | 0.378 | 0.533 (5557) | 0.508 (610) | 0.745 (894) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.386 | 0.368 | 0.310 | 0.310 | 0.552 | 0.265 | 0.508 | 1.285 |
| 6h | 360 | 0.388 | 0.391 | 0.303 | 0.348 | 0.543 | 0.261 | 0.514 | 1.268 |
| 24h | 1440 | 0.393 | 0.390 | 0.308 | 0.350 | 0.560 | 0.270 | 0.516 | 1.231 |
| 7d | 10080 | 0.384 | 0.381 | 0.302 | 0.337 | 0.530 | 0.264 | 0.505 | 1.291 |
| 30d | 43200 | 0.383 | 0.376 | 0.296 | 0.330 | 0.533 | 0.268 | 0.497 | 1.215 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.386 / 0.552 / 0.950; 2: 0.385 / 0.586 / 0.983; 3: 0.390 / 0.517 / 0.983; 4: 0.337 / 0.414 / 0.967; 5: 0.401 / 0.517 / 0.967; 6: 0.379 / 0.500 / 1.000; 7: 0.365 / 0.534 / 0.983; 8: 0.399 / 0.483 / 1.000; 9: 0.357 / 0.397 / 1.000; 10: 0.355 / 0.379 / 1.000; 11: 0.368 / 0.483 / 0.967; 12: 0.401 / 0.552 / 1.000; 13: 0.413 / 0.672 / 1.000; 14: 0.382 / 0.466 / 0.983; 15: 0.380 / 0.379 / 1.000
- 6h: 1: 0.388 / 0.543 / 0.892; 2: 0.387 / 0.535 / 0.939; 3: 0.379 / 0.501 / 0.925; 4: 0.367 / 0.468 / 0.886; 5: 0.383 / 0.510 / 0.861; 6: 0.377 / 0.515 / 0.933; 7: 0.373 / 0.499 / 0.911; 8: 0.379 / 0.510 / 0.917; 9: 0.371 / 0.479 / 0.956; 10: 0.361 / 0.462 / 0.850; 11: 0.363 / 0.462 / 0.750; 12: 0.388 / 0.552 / 0.994; 13: 0.377 / 0.518 / 0.775; 14: 0.376 / 0.496 / 0.722; 15: 0.378 / 0.479 / 0.967
- 24h: 1: 0.393 / 0.560 / 0.890; 2: 0.372 / 0.479 / 0.915; 3: 0.380 / 0.507 / 0.912; 4: 0.371 / 0.485 / 0.890; 5: 0.382 / 0.507 / 0.878; 6: 0.375 / 0.502 / 0.910; 7: 0.375 / 0.503 / 0.901; 8: 0.376 / 0.494 / 0.905; 9: 0.376 / 0.499 / 0.977; 10: 0.370 / 0.485 / 0.875; 11: 0.370 / 0.489 / 0.835; 12: 0.383 / 0.518 / 0.997; 13: 0.374 / 0.500 / 0.890; 14: 0.378 / 0.501 / 0.869; 15: 0.380 / 0.498 / 0.980
- 7d: 1: 0.384 / 0.530 / 0.894; 2: 0.371 / 0.497 / 0.910; 3: 0.373 / 0.501 / 0.904; 4: 0.372 / 0.503 / 0.902; 5: 0.373 / 0.501 / 0.900; 6: 0.367 / 0.491 / 0.898; 7: 0.367 / 0.496 / 0.897; 8: 0.368 / 0.498 / 0.899; 9: 0.372 / 0.510 / 0.903; 10: 0.369 / 0.503 / 0.896; 11: 0.369 / 0.510 / 0.889; 12: 0.369 / 0.507 / 0.903; 13: 0.370 / 0.512 / 0.891; 14: 0.370 / 0.511 / 0.889; 15: 0.368 / 0.498 / 0.902
- 30d: 1: 0.383 / 0.533 / 0.898; 2: 0.367 / 0.491 / 0.900; 3: 0.372 / 0.511 / 0.901; 4: 0.367 / 0.497 / 0.900; 5: 0.369 / 0.503 / 0.899; 6: 0.366 / 0.497 / 0.901; 7: 0.367 / 0.503 / 0.900; 8: 0.368 / 0.508 / 0.900; 9: 0.366 / 0.500 / 0.901; 10: 0.366 / 0.505 / 0.899; 11: 0.366 / 0.508 / 0.898; 12: 0.365 / 0.504 / 0.901; 13: 0.365 / 0.503 / 0.898; 14: 0.364 / 0.504 / 0.898; 15: 0.364 / 0.499 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.116 (body 0.062, range 0.170); 'price stays where it was' would score 0.172; colour right 0.397; typical miss of the close 10.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.128 (body 0.072, range 0.184); 'price stays where it was' would score 0.137; colour right 0.504; typical miss of the close 14.7 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.140 (body 0.087, range 0.192); 'price stays where it was' would score 0.138; colour right 0.493; typical miss of the close 16.2 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.114 (body 0.071, range 0.156); 'price stays where it was' would score 0.130; colour right 0.511; typical miss of the close 22.1 bp; chain ended on the right side 0.506 of 672 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.168); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 14.2 bp; chain ended on the right side 0.513 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.6; 2: 0.204 / 8.7; 3: 0.166 / 10.7; 4: 0.135 / 11.6; 5: 0.119 / 12.4; 6: 0.119 / 13.9; 7: 0.111 / 14.4; 8: 0.100 / 16.0; 9: 0.087 / 16.9; 10: 0.083 / 17.5; 11: 0.083 / 18.0; 12: 0.079 / 18.1; 13: 0.074 / 18.9; 14: 0.069 / 19.4; 15: 0.065 / 19.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796688000, labels learned 182917, probability skill vs chance 0.2401, widened contest next: False
  - now: threshold 0.8186, hit rate recent 0.9105 / long run 0.9318
    - 6h: 23 calls (93 a day), hit rate 0.826, chance 0.287, naive rule 0.462, lift 2.88x
    - 24h: 74 calls (74 a day), hit rate 0.905, chance 0.302, naive rule 0.525, lift 3.00x
    - 7d: 465 calls (66 a day), hit rate 0.929, chance 0.296, naive rule 0.512, lift 3.14x
    - 30d: 1782 calls (59 a day), hit rate 0.933, chance 0.295, naive rule 0.512, lift 3.16x
  - next: threshold 0.5463, hit rate recent 0.6432 / long run 0.6276
    - 6h: 24 calls (97 a day), hit rate 0.583, chance 0.287, lift 2.03x
    - 24h: 133 calls (133 a day), hit rate 0.639, chance 0.302, lift 2.12x
    - 7d: 703 calls (100 a day), hit rate 0.629, chance 0.296, lift 2.13x
    - 30d: 2769 calls (92 a day), hit rate 0.615, chance 0.295, lift 2.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.507; 0.35: 529, 0.532; 0.40: 493, 0.564; 0.45: 436, 0.619; 0.50: 382, 0.670; 0.55: 335, 0.718; 0.60: 285, 0.764; 0.65: 236, 0.796; 0.70: 185, 0.829; 0.75: 144, 0.867; 0.80: 96, 0.905; 0.85: 38, 0.948; 0.90: 2, 0.920
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.439; 0.35: 488, 0.479; 0.40: 384, 0.521; 0.45: 295, 0.556; 0.50: 196, 0.583; 0.55: 82, 0.615; 0.60: 11, 0.666; 0.65: 1, 0.667
- **K=5**: model 1796688000, labels learned 182915, probability skill vs chance 0.2182, widened contest next: True
  - now: threshold 0.6822, hit rate recent 0.7838 / long run 0.8147
    - 6h: 16 calls (65 a day), hit rate 0.688, chance 0.178, naive rule 0.377, lift 3.85x
    - 24h: 49 calls (49 a day), hit rate 0.735, chance 0.189, naive rule 0.430, lift 3.88x
    - 7d: 365 calls (52 a day), hit rate 0.814, chance 0.188, naive rule 0.421, lift 4.32x
    - 30d: 1719 calls (57 a day), hit rate 0.796, chance 0.189, naive rule 0.423, lift 4.20x
  - next: threshold 0.4537, hit rate recent 0.5508 / long run 0.4981
    - 6h: 13 calls (53 a day), hit rate 0.538, chance 0.178, lift 3.02x
    - 24h: 59 calls (59 a day), hit rate 0.559, chance 0.189, lift 2.95x
    - 7d: 457 calls (65 a day), hit rate 0.501, chance 0.188, lift 2.66x
    - 30d: 1861 calls (62 a day), hit rate 0.496, chance 0.189, lift 2.62x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 373, 0.471; 0.40: 302, 0.538; 0.45: 242, 0.600; 0.50: 189, 0.646; 0.55: 148, 0.683; 0.60: 116, 0.726; 0.65: 87, 0.765; 0.70: 55, 0.806; 0.75: 24, 0.842; 0.80: 2, 0.873
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.403; 0.35: 248, 0.432; 0.40: 158, 0.463; 0.45: 62, 0.500; 0.50: 11, 0.585; 0.55: 1, 0.600
- **K=8**: model 1796601600, labels learned 182912, probability skill vs chance 0.2101, widened contest next: False
  - now: threshold 0.5926, hit rate recent 0.6875 / long run 0.7008
    - 6h: 14 calls (58 a day), hit rate 0.571, chance 0.110, naive rule 0.308, lift 5.19x
    - 24h: 53 calls (53 a day), hit rate 0.679, chance 0.115, naive rule 0.348, lift 5.90x
    - 7d: 382 calls (55 a day), hit rate 0.720, chance 0.122, naive rule 0.350, lift 5.90x
    - 30d: 1688 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.358, lift 5.55x
  - next: threshold 0.3673, hit rate recent 0.4322 / long run 0.4078
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.110, lift 4.55x
    - 24h: 73 calls (74 a day), hit rate 0.452, chance 0.115, lift 3.93x
    - 7d: 489 calls (70 a day), hit rate 0.401, chance 0.122, lift 3.28x
    - 30d: 2170 calls (72 a day), hit rate 0.411, chance 0.124, lift 3.32x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 273, 0.414; 0.35: 217, 0.472; 0.40: 167, 0.527; 0.45: 121, 0.577; 0.50: 91, 0.623; 0.55: 69, 0.664; 0.60: 47, 0.710; 0.65: 26, 0.761; 0.70: 9, 0.797; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.369; 0.35: 92, 0.402; 0.40: 39, 0.434; 0.45: 10, 0.495; 0.50: 2, 0.611; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 182907, probability skill vs chance 0.1896, widened contest next: True
  - now: threshold 0.483, hit rate recent 0.505 / long run 0.563
    - 6h: 13 calls (54 a day), hit rate 0.462, chance 0.078, naive rule 0.315, lift 5.90x
    - 24h: 43 calls (43 a day), hit rate 0.488, chance 0.081, naive rule 0.323, lift 6.03x
    - 7d: 374 calls (54 a day), hit rate 0.527, chance 0.078, naive rule 0.299, lift 6.72x
    - 30d: 1560 calls (52 a day), hit rate 0.576, chance 0.080, naive rule 0.310, lift 7.17x
  - next: threshold 0.3033, hit rate recent 0.3263 / long run 0.3158
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.078, lift 6.39x
    - 24h: 70 calls (71 a day), hit rate 0.343, chance 0.081, lift 4.23x
    - 7d: 456 calls (65 a day), hit rate 0.303, chance 0.078, lift 3.86x
    - 30d: 1911 calls (64 a day), hit rate 0.328, chance 0.080, lift 4.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 154, 0.409; 0.35: 111, 0.466; 0.40: 77, 0.521; 0.45: 55, 0.574; 0.50: 38, 0.599; 0.55: 23, 0.633; 0.60: 9, 0.643; 0.65: 1, 0.486
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 61, 0.333; 0.35: 19, 0.381; 0.40: 3, 0.444; 0.45: 0, 0.600

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 13.290 | 13.17% | 0.983 | 0.500 | 0.250 | 0.517 | -0.005 |
| 6h | 23.515 | 2.24% | 0.911 | 0.475 | 0.248 | 0.535 | 0.416 |
| 24h | 27.891 | 1.96% | 0.899 | 0.506 | 0.249 | 0.523 | 0.451 |
| 7d | 35.461 | 4.55% | 0.901 | 0.501 | 0.250 | 0.516 | 0.727 |
| 30d | 25.186 | 4.58% | 0.900 | 0.500 | 0.250 | 0.511 | 0.714 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.305 | 13.316 | 13.912 | 13.403 | 13.406 | 15.267 | 12.959 | 13.263 | 13.278 | 13.290 |
| 6h | 24.053 | 23.757 | 23.806 | 23.622 | 23.930 | 24.150 | 23.391 | 23.489 | 23.480 | 23.515 |
| 24h | 28.450 | 28.083 | 28.254 | 27.935 | 28.599 | 28.480 | 27.823 | 27.870 | 27.858 | 27.891 |
| 7d | 37.151 | 35.854 | 35.810 | 35.501 | 36.275 | 36.435 | 35.423 | 35.382 | 35.394 | 35.461 |
| 30d | 26.394 | 25.448 | 25.392 | 25.241 | 25.770 | 25.665 | 25.163 | 25.128 | 25.144 | 25.186 |

## Next candle

- candle starting 2026-12-08 04:43 UTC, last close 1441.37
- P(up) 0.5015, return quantiles (bp): {'05': -8.282, '10': -6.611, '25': -3.507, '40': -1.264, '50': 0.033, '60': 1.048, '75': 3.158, '90': 7.147, '95': 9.951}
- changepoint probability 0.025, regime age 75.0 min
- agent weights: empirical 0.020, ewma 0.125, garch 0.068, har 0.161, bocpd 0.034, hmm 0.021, online_qr 0.321, lgbm 0.251

## Learning log

- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- 2026-12-06 12:00 UTC: {"garch": {"alpha": 0.0952, "beta": 0.9005}, "hmm": {"sd_bp": [5.75, 14.31, 49.58], "stay": [0.97, 0.968, 0.886]}}
- 2026-12-07 00:00 UTC: {"garch": {"alpha": 0.1129, "beta": 0.8742}, "hmm": {"sd_bp": [7.17, 15.3, 51.57], "stay": [0.955, 0.957, 0.876]}, "lgbm": {"challenger_loss": 0.24183, "champion_loss": 0.24183, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4846, "challengers": 1, "chance_loss": 0.61188, "widened": false, "champion_loss": 0.48168, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3736, "challengers": 1, "chance_loss": 0.48437, "widened": false, "champion_loss": 0.3729, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27803, "challengers": 3, "chance_loss": 0.37001, "widened": true, "champion_loss": 0.2781, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19658, "challengers": 3, "chance_loss": 0.26914, "widened": true, "champion_loss": 0.19644, "promoted": false}}
- 2026-12-07 12:00 UTC: {"garch": {"alpha": 0.123, "beta": 0.8478}, "hmm": {"sd_bp": [8.9, 17.16, 57.21], "stay": [0.946, 0.934, 0.855]}}
- 2026-12-08 00:00 UTC: {"garch": {"alpha": 0.1133, "beta": 0.8646}, "hmm": {"sd_bp": [9.18, 18.83, 66.56], "stay": [0.956, 0.919, 0.825]}, "lgbm": {"challenger_loss": 0.24922, "champion_loss": 0.24924, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47875, "challengers": 3, "chance_loss": 0.61188, "widened": true, "champion_loss": 0.4793, "promoted": true}, "reversal_k5": {"challenger_loss": 0.37585, "challengers": 3, "chance_loss": 0.49115, "widened": true, "champion_loss": 0.37654, "promoted": true}, "reversal_k8": {"challenger_loss": 0.26959, "challengers": 1, "chance_loss": 0.36459, "widened": false, "champion_loss": 0.26747, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20473, "challengers": 1, "chance_loss": 0.28309, "widened": false, "champion_loss": 0.2043, "promoted": false}}
- HMM volatility states (sd, bp per minute): [9.18, 18.83, 66.56], current probabilities: [0.953, 0.046, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-08 04:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.638, 'l_abs': 0.707, 'l_hi': 0.795, 'l_lo': 0.742, 'b05': 0.759, 'b25': 0.691, 'b75': 0.697, 'b95': 0.74}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [0.954, 1.243, 2.727, 4.379, 1.699, 2.384, 2.405, 1.582, 6.51, 22.263, 1.417, 14.447, 24.767, 1.797]}
- calibration offsets (in sigma): {'05': 0.121, '10': 0.042, '25': 0.005, '40': 0.018, '50': 0.01, '60': -0.038, '75': -0.055, '90': -0.042, '95': -0.001}
