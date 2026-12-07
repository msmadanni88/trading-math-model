# ETH-USD 60s candle generator - report

- generated: 2026-12-07 15:51 UTC
- last closed candle: 2026-12-07 15:51 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.534 in the last 7 days, -0.027 against the 7 before
- WIN RATE FALLING: colour_next 0.525 in the last 7 days, -0.017 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.498 (672) [0.475, 0.530] | 0.516 (2877) [0.501, 0.531] | 0.513 (9207) [0.504, 0.523] | 0.514 (6235) [0.503, 0.527] | 0.492 (63) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.537 (748) | 0.534 (5459) [0.526, 0.543] | 0.546 (23556) [0.540, 0.552] | 0.529 (75410) [0.524, 0.534] | 0.544 (51172) [0.540, 0.548] | 0.543 (541) | 0.500 | down -0.027 (noise 0.009) |
| colour_confident | 0.617 (81) | 0.550 (837) [0.526, 0.573] | 0.562 (4598) [0.551, 0.572] | 0.580 (9585) [0.572, 0.589] | 0.580 (9585) [0.572, 0.589] | 0.467 (60) | 0.500 | flat -0.017 (noise 0.022) |
| colour_next | 0.518 (1435) | 0.525 (10048) [0.520, 0.530] | 0.532 (42977) [0.529, 0.537] | 0.521 (137308) [0.518, 0.524] | 0.531 (92959) [0.528, 0.534] | 0.558 (950) | 0.500 | down -0.017 (noise 0.007) |
| colour_path | 0.500 (20090) | 0.504 (140672) [0.502, 0.506] | 0.502 (601678) [0.501, 0.504] | 0.501 (1922312) [0.501, 0.502] | 0.502 (1301426) [0.501, 0.503] | 0.494 (13300) | 0.500 | flat +0.002 (noise 0.002) |
| colour_strong | 0.800 (15) | 0.632 (201) [0.581, 0.676] | 0.595 (1253) [0.571, 0.619] | 0.613 (2556) [0.596, 0.628] | 0.613 (2556) [0.596, 0.628] | 0.462 (13) | 0.500 | up +0.096 (noise 0.043) |
| reversal_k13_next | 0.250 (64) | 0.292 (452) [0.260, 0.322] | 0.324 (1910) [0.306, 0.342] | 0.317 (6225) [0.307, 0.326] | 0.325 (4120) [0.315, 0.336] | 0.319 (47) | 0.078 | flat -0.049 (noise 0.033) |
| reversal_k13_now | 0.526 (57) | 0.544 (384) [0.500, 0.581] | 0.576 (1564) [0.554, 0.600] | 0.575 (4976) [0.563, 0.587] | 0.572 (3504) [0.557, 0.588] | 0.538 (26) | 0.078 | flat -0.071 (noise 0.042) |
| reversal_k3_next | 0.577 (130) | 0.634 (645) [0.600, 0.672] | 0.613 (2674) [0.598, 0.629] | 0.595 (8518) [0.587, 0.603] | 0.598 (6078) [0.589, 0.609] | 0.629 (105) | 0.295 | flat +0.031 (noise 0.027) |
| reversal_k3_now | 0.929 (85) | 0.933 (449) [0.908, 0.951] | 0.933 (1771) [0.924, 0.942] | 0.935 (5560) [0.930, 0.940] | 0.932 (3797) [0.926, 0.938] | 0.957 (46) | 0.295 | flat -0.005 (noise 0.017) |
| reversal_k5_next | 0.547 (53) | 0.485 (482) [0.451, 0.531] | 0.493 (1866) [0.472, 0.515] | 0.486 (7022) [0.476, 0.497] | 0.483 (5032) [0.471, 0.497] | 0.585 (41) | 0.187 | flat +0.004 (noise 0.032) |
| reversal_k5_now | 0.857 (56) | 0.826 (367) [0.794, 0.856] | 0.798 (1722) [0.780, 0.817] | 0.819 (5245) [0.810, 0.827] | 0.810 (3634) [0.799, 0.821] | 0.778 (27) | 0.188 | flat -0.007 (noise 0.027) |
| reversal_k8_next | 0.365 (63) | 0.388 (477) [0.363, 0.423] | 0.408 (2149) [0.391, 0.427] | 0.399 (7367) [0.390, 0.408] | 0.400 (5261) [0.390, 0.411] | 0.509 (57) | 0.122 | flat -0.021 (noise 0.034) |
| reversal_k8_now | 0.727 (55) | 0.712 (386) [0.679, 0.752] | 0.687 (1688) [0.669, 0.707] | 0.697 (5119) [0.685, 0.708] | 0.689 (3532) [0.676, 0.703] | 0.743 (35) | 0.122 | flat +0.004 (noise 0.035) |
| overall | 0.504 (22184) | 0.507 (155034) [0.505, 0.509] | 0.507 (662876) [0.505, 0.508] | 0.505 (2118859) [0.504, 0.505] | 0.506 (1435578) [0.505, 0.507] | 0.502 (14697) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08369, 0.1221] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5266, 'levels': [{'threshold': 0.08369, 'calls_per_day': 139.3, 'win_rate': 0.5389}, {'threshold': 0.1221, 'calls_per_day': 34.8, 'win_rate': 0.5902}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43002, 'rate': 0.5334}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15197 | 0.369 | 0.534 (15045) | 0.561 (2080) | 0.747 (2544) |
| volatility: normal | 15197 | 0.384 | 0.534 (15155) | 0.566 (1538) | 0.767 (2303) |
| volatility: wild | 15197 | 0.391 | 0.533 (15163) | 0.561 (1136) | 0.754 (2256) |
| session: Asia 00-08 | 15360 | 0.378 | 0.528 (15274) | 0.546 (1722) | 0.759 (2325) |
| session: Europe 08-13 | 9600 | 0.377 | 0.536 (9541) | 0.581 (1075) | 0.778 (1548) |
| session: US 13-21 | 15051 | 0.388 | 0.538 (14991) | 0.596 (1337) | 0.738 (2342) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5557) | 0.505 (620) | 0.757 (888) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.377 | 0.357 | 0.326 | 0.326 | 0.550 | 0.260 | 0.495 | 0.879 |
| 6h | 360 | 0.398 | 0.395 | 0.312 | 0.347 | 0.586 | 0.280 | 0.515 | 1.121 |
| 24h | 1440 | 0.391 | 0.385 | 0.306 | 0.344 | 0.541 | 0.273 | 0.510 | 1.193 |
| 7d | 10080 | 0.383 | 0.380 | 0.301 | 0.335 | 0.527 | 0.264 | 0.503 | 1.285 |
| 30d | 43200 | 0.382 | 0.375 | 0.295 | 0.329 | 0.533 | 0.268 | 0.495 | 1.222 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.377 / 0.550 / 0.850; 2: 0.376 / 0.567 / 0.817; 3: 0.386 / 0.533 / 0.783; 4: 0.354 / 0.500 / 0.800; 5: 0.367 / 0.467 / 0.767; 6: 0.375 / 0.567 / 0.783; 7: 0.357 / 0.450 / 0.800; 8: 0.358 / 0.467 / 0.817; 9: 0.368 / 0.483 / 1.000; 10: 0.359 / 0.500 / 0.867; 11: 0.357 / 0.467 / 0.850; 12: 0.359 / 0.450 / 1.000; 13: 0.350 / 0.417 / 1.000; 14: 0.366 / 0.467 / 1.000; 15: 0.351 / 0.417 / 1.000
- 6h: 1: 0.398 / 0.586 / 0.894; 2: 0.362 / 0.442 / 0.878; 3: 0.382 / 0.528 / 0.886; 4: 0.369 / 0.503 / 0.897; 5: 0.376 / 0.497 / 0.903; 6: 0.367 / 0.500 / 0.883; 7: 0.381 / 0.519 / 0.889; 8: 0.376 / 0.514 / 0.894; 9: 0.382 / 0.531 / 1.000; 10: 0.369 / 0.497 / 0.908; 11: 0.373 / 0.506 / 0.919; 12: 0.378 / 0.517 / 1.000; 13: 0.374 / 0.503 / 1.000; 14: 0.375 / 0.492 / 0.997; 15: 0.374 / 0.486 / 1.000
- 24h: 1: 0.391 / 0.541 / 0.898; 2: 0.370 / 0.479 / 0.887; 3: 0.375 / 0.501 / 0.894; 4: 0.370 / 0.492 / 0.903; 5: 0.377 / 0.503 / 0.907; 6: 0.370 / 0.488 / 0.892; 7: 0.375 / 0.509 / 0.896; 8: 0.372 / 0.505 / 0.931; 9: 0.373 / 0.497 / 1.000; 10: 0.370 / 0.497 / 0.901; 11: 0.374 / 0.505 / 0.910; 12: 0.371 / 0.499 / 1.000; 13: 0.373 / 0.509 / 1.000; 14: 0.369 / 0.484 / 0.999; 15: 0.369 / 0.488 / 1.000
- 7d: 1: 0.383 / 0.527 / 0.893; 2: 0.371 / 0.501 / 0.899; 3: 0.372 / 0.501 / 0.899; 4: 0.371 / 0.506 / 0.900; 5: 0.372 / 0.500 / 0.900; 6: 0.366 / 0.488 / 0.901; 7: 0.367 / 0.496 / 0.901; 8: 0.367 / 0.500 / 0.900; 9: 0.371 / 0.511 / 0.899; 10: 0.368 / 0.506 / 0.901; 11: 0.368 / 0.509 / 0.902; 12: 0.367 / 0.507 / 0.898; 13: 0.369 / 0.512 / 0.902; 14: 0.369 / 0.510 / 0.902; 15: 0.366 / 0.497 / 0.900
- 30d: 1: 0.382 / 0.533 / 0.898; 2: 0.366 / 0.491 / 0.900; 3: 0.371 / 0.511 / 0.900; 4: 0.366 / 0.498 / 0.900; 5: 0.368 / 0.503 / 0.900; 6: 0.364 / 0.496 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.508 / 0.900; 9: 0.364 / 0.500 / 0.900; 10: 0.365 / 0.506 / 0.901; 11: 0.365 / 0.508 / 0.901; 12: 0.364 / 0.504 / 0.900; 13: 0.364 / 0.502 / 0.901; 14: 0.363 / 0.504 / 0.901; 15: 0.362 / 0.498 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.143 (body 0.084, range 0.201); 'price stays where it was' would score 0.113; colour right 0.500; typical miss of the close 32.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.148 (body 0.091, range 0.205); 'price stays where it was' would score 0.137; colour right 0.486; typical miss of the close 16.9 bp; chain ended on the right side 0.708 of 24 chains; n=360
- 24h: match 0.120 (body 0.079, range 0.160); 'price stays where it was' would score 0.125; colour right 0.507; typical miss of the close 19.3 bp; chain ended on the right side 0.542 of 96 chains; n=1440
- 7d: match 0.110 (body 0.069, range 0.151); 'price stays where it was' would score 0.130; colour right 0.509; typical miss of the close 22.4 bp; chain ended on the right side 0.499 of 672 chains; n=10080
- 30d: match 0.124 (body 0.081, range 0.168); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.9 bp; chain ended on the right side 0.515 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.4; 2: 0.203 / 8.4; 3: 0.167 / 10.5; 4: 0.134 / 11.4; 5: 0.119 / 12.3; 6: 0.117 / 13.6; 7: 0.111 / 14.1; 8: 0.101 / 15.8; 9: 0.087 / 16.5; 10: 0.084 / 16.9; 11: 0.083 / 17.4; 12: 0.080 / 17.9; 13: 0.074 / 18.7; 14: 0.068 / 18.9; 15: 0.065 / 19.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 182145, probability skill vs chance 0.2524, widened contest next: True
  - now: threshold 0.8187, hit rate recent 0.9463 / long run 0.9358
    - 6h: 16 calls (65 a day), hit rate 0.938, chance 0.308, naive rule 0.573, lift 3.04x
    - 24h: 73 calls (73 a day), hit rate 0.959, chance 0.302, naive rule 0.539, lift 3.17x
    - 7d: 452 calls (65 a day), hit rate 0.931, chance 0.295, naive rule 0.515, lift 3.15x
    - 30d: 1777 calls (59 a day), hit rate 0.933, chance 0.296, naive rule 0.513, lift 3.15x
  - next: threshold 0.5458, hit rate recent 0.5908 / long run 0.6231
    - 6h: 45 calls (183 a day), hit rate 0.533, chance 0.308, lift 1.73x
    - 24h: 150 calls (151 a day), hit rate 0.620, chance 0.302, lift 2.05x
    - 7d: 695 calls (99 a day), hit rate 0.624, chance 0.295, lift 2.11x
    - 30d: 2735 calls (91 a day), hit rate 0.613, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 529, 0.533; 0.40: 492, 0.566; 0.45: 435, 0.621; 0.50: 381, 0.671; 0.55: 334, 0.719; 0.60: 284, 0.764; 0.65: 236, 0.795; 0.70: 185, 0.828; 0.75: 144, 0.866; 0.80: 96, 0.905; 0.85: 38, 0.949; 0.90: 2, 0.922
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.439; 0.35: 489, 0.479; 0.40: 384, 0.522; 0.45: 294, 0.556; 0.50: 196, 0.582; 0.55: 82, 0.611; 0.60: 11, 0.656; 0.65: 1, 0.636
- **K=5**: model 1795824000, labels learned 182143, probability skill vs chance 0.2265, widened contest next: False
  - now: threshold 0.6831, hit rate recent 0.8265 / long run 0.8195
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.227, naive rule 0.523, lift 3.21x
    - 24h: 48 calls (48 a day), hit rate 0.792, chance 0.207, naive rule 0.473, lift 3.82x
    - 7d: 361 calls (52 a day), hit rate 0.820, chance 0.188, naive rule 0.423, lift 4.36x
    - 30d: 1715 calls (57 a day), hit rate 0.798, chance 0.190, naive rule 0.425, lift 4.20x
  - next: threshold 0.4539, hit rate recent 0.5561 / long run 0.4962
    - 6h: 17 calls (69 a day), hit rate 0.588, chance 0.227, lift 2.60x
    - 24h: 65 calls (65 a day), hit rate 0.585, chance 0.207, lift 2.82x
    - 7d: 466 calls (67 a day), hit rate 0.489, chance 0.188, lift 2.60x
    - 30d: 1859 calls (62 a day), hit rate 0.495, chance 0.190, lift 2.61x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.430; 0.35: 372, 0.473; 0.40: 302, 0.539; 0.45: 241, 0.602; 0.50: 189, 0.647; 0.55: 148, 0.683; 0.60: 116, 0.727; 0.65: 86, 0.765; 0.70: 55, 0.808; 0.75: 25, 0.841; 0.80: 2, 0.886
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.403; 0.35: 248, 0.433; 0.40: 158, 0.462; 0.45: 62, 0.499; 0.50: 11, 0.584; 0.55: 1, 0.577
- **K=8**: model 1796601600, labels learned 182140, probability skill vs chance 0.2123, widened contest next: False
  - now: threshold 0.5924, hit rate recent 0.7345 / long run 0.7046
    - 6h: 13 calls (53 a day), hit rate 0.692, chance 0.120, naive rule 0.425, lift 5.77x
    - 24h: 53 calls (53 a day), hit rate 0.755, chance 0.123, naive rule 0.374, lift 6.15x
    - 7d: 387 calls (55 a day), hit rate 0.716, chance 0.123, naive rule 0.355, lift 5.83x
    - 30d: 1686 calls (56 a day), hit rate 0.688, chance 0.124, naive rule 0.359, lift 5.55x
  - next: threshold 0.3679, hit rate recent 0.4441 / long run 0.4081
    - 6h: 24 calls (99 a day), hit rate 0.417, chance 0.120, lift 3.47x
    - 24h: 79 calls (80 a day), hit rate 0.456, chance 0.123, lift 3.71x
    - 7d: 486 calls (69 a day), hit rate 0.397, chance 0.123, lift 3.24x
    - 30d: 2157 calls (72 a day), hit rate 0.411, chance 0.124, lift 3.31x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 272, 0.416; 0.35: 216, 0.473; 0.40: 166, 0.528; 0.45: 121, 0.577; 0.50: 90, 0.624; 0.55: 69, 0.665; 0.60: 47, 0.714; 0.65: 26, 0.764; 0.70: 9, 0.806; 0.75: 0, 0.818
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.369; 0.35: 91, 0.402; 0.40: 38, 0.434; 0.45: 10, 0.491; 0.50: 2, 0.623; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 182135, probability skill vs chance 0.1848, widened contest next: True
  - now: threshold 0.4826, hit rate recent 0.5342 / long run 0.5673
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.083, naive rule 0.373, lift 7.57x
    - 24h: 43 calls (43 a day), hit rate 0.512, chance 0.082, naive rule 0.327, lift 6.23x
    - 7d: 376 calls (54 a day), hit rate 0.540, chance 0.079, naive rule 0.301, lift 6.85x
    - 30d: 1552 calls (52 a day), hit rate 0.577, chance 0.080, naive rule 0.310, lift 7.19x
  - next: threshold 0.3028, hit rate recent 0.2903 / long run 0.3134
    - 6h: 18 calls (75 a day), hit rate 0.278, chance 0.083, lift 3.36x
    - 24h: 66 calls (67 a day), hit rate 0.288, chance 0.082, lift 3.51x
    - 7d: 460 calls (66 a day), hit rate 0.296, chance 0.079, lift 3.75x
    - 30d: 1905 calls (64 a day), hit rate 0.325, chance 0.080, lift 4.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 154, 0.409; 0.35: 111, 0.466; 0.40: 77, 0.521; 0.45: 54, 0.574; 0.50: 38, 0.603; 0.55: 23, 0.638; 0.60: 9, 0.645; 0.65: 1, 0.513
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 61, 0.332; 0.35: 18, 0.382; 0.40: 3, 0.427; 0.45: 0, 0.600

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 50.296 | 5.95% | 0.867 | 0.433 | 0.257 | 0.433 | 0.156 |
| 6h | 35.148 | 3.05% | 0.892 | 0.489 | 0.250 | 0.528 | 0.487 |
| 24h | 31.021 | 2.00% | 0.899 | 0.494 | 0.249 | 0.514 | 0.437 |
| 7d | 35.318 | 4.56% | 0.900 | 0.500 | 0.250 | 0.514 | 0.729 |
| 30d | 24.874 | 4.61% | 0.900 | 0.500 | 0.250 | 0.510 | 0.718 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 53.475 | 50.040 | 49.569 | 49.619 | 49.828 | 49.727 | 50.379 | 49.949 | 49.917 | 50.296 |
| 6h | 36.254 | 35.503 | 35.463 | 35.076 | 36.012 | 35.559 | 34.959 | 35.017 | 35.023 | 35.148 |
| 24h | 31.654 | 31.326 | 31.429 | 31.014 | 32.077 | 31.832 | 30.963 | 30.922 | 30.967 | 31.021 |
| 7d | 37.005 | 35.725 | 35.666 | 35.348 | 36.138 | 36.283 | 35.287 | 35.239 | 35.251 | 35.318 |
| 30d | 26.075 | 25.137 | 25.075 | 24.927 | 25.453 | 25.350 | 24.852 | 24.815 | 24.831 | 24.874 |

## Next candle

- candle starting 2026-12-07 15:51 UTC, last close 1471.66
- P(up) 0.4733, return quantiles (bp): {'05': -23.505, '10': -18.502, '25': -10.612, '40': -5.055, '50': -0.826, '60': 2.335, '75': 9.587, '90': 19.947, '95': 25.46}
- changepoint probability 0.0365, regime age 80.7 min
- agent weights: empirical 0.010, ewma 0.065, garch 0.064, har 0.236, bocpd 0.010, hmm 0.029, online_qr 0.290, lgbm 0.297

## Learning log

- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- 2026-12-06 12:00 UTC: {"garch": {"alpha": 0.0952, "beta": 0.9005}, "hmm": {"sd_bp": [5.75, 14.31, 49.58], "stay": [0.97, 0.968, 0.886]}}
- 2026-12-07 00:00 UTC: {"garch": {"alpha": 0.1129, "beta": 0.8742}, "hmm": {"sd_bp": [7.17, 15.3, 51.57], "stay": [0.955, 0.957, 0.876]}, "lgbm": {"challenger_loss": 0.24183, "champion_loss": 0.24183, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4846, "challengers": 1, "chance_loss": 0.61188, "widened": false, "champion_loss": 0.48168, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3736, "challengers": 1, "chance_loss": 0.48437, "widened": false, "champion_loss": 0.3729, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27803, "challengers": 3, "chance_loss": 0.37001, "widened": true, "champion_loss": 0.2781, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19658, "challengers": 3, "chance_loss": 0.26914, "widened": true, "champion_loss": 0.19644, "promoted": false}}
- 2026-12-07 12:00 UTC: {"garch": {"alpha": 0.123, "beta": 0.8478}, "hmm": {"sd_bp": [8.9, 17.16, 57.21], "stay": [0.946, 0.934, 0.855]}}
- HMM volatility states (sd, bp per minute): [8.9, 17.16, 57.21], current probabilities: [0.118, 0.869, 0.013]
- live generator: {'versions': 60, 'latest_effective': '2026-12-07 16:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.529, 'l_abs': 0.711, 'l_hi': 0.784, 'l_lo': 0.735, 'b05': 0.743, 'b25': 0.723, 'b75': 0.708, 'b95': 0.764}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.676, 1.937, 1.949, 2.097, 2.986, 3.043, 3.195, 3.829, 3.057, 2.477, 6.125, 2.87, 2.755, 4.712]}
- calibration offsets (in sigma): {'05': 0.075, '10': 0.02, '25': -0.015, '40': -0.04, '50': -0.01, '60': -0.02, '75': 0.025, '90': 0.04, '95': -0.025}
