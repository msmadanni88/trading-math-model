# ETH-USD 60s candle generator - report

- generated: 2026-12-31 17:51 UTC
- last closed candle: 2026-12-31 17:51 UTC (staleness 0.4 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.498 (670) [0.469, 0.522] | 0.495 (2869) [0.484, 0.507] | 0.509 (11500) [0.501, 0.518] | 0.509 (8528) [0.500, 0.518] | 0.507 (71) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.534 (784) | 0.545 (5402) [0.535, 0.554] | 0.542 (23025) [0.537, 0.546] | 0.532 (93795) [0.528, 0.536] | 0.544 (69557) [0.541, 0.547] | 0.522 (600) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.641 (209) | 0.601 (1564) [0.584, 0.617] | 0.592 (4494) [0.580, 0.604] | 0.586 (13431) [0.579, 0.593] | 0.586 (13431) [0.579, 0.593] | 0.617 (115) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.526 (1436) | 0.536 (10033) [0.530, 0.543] | 0.531 (42896) [0.528, 0.535] | 0.523 (171593) [0.521, 0.526] | 0.531 (127244) [0.529, 0.534] | 0.508 (1067) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.505 (20104) | 0.502 (140462) [0.499, 0.505] | 0.502 (600467) [0.501, 0.503] | 0.501 (2402225) [0.501, 0.502] | 0.502 (1781339) [0.501, 0.502] | 0.505 (14938) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.657 (67) | 0.657 (519) [0.639, 0.679] | 0.627 (1230) [0.607, 0.644] | 0.618 (3639) [0.605, 0.630] | 0.618 (3639) [0.605, 0.630] | 0.577 (26) | 0.500 | flat +0.073 (noise 0.041) |
| reversal_k13_next | 0.333 (78) | 0.363 (421) [0.330, 0.395] | 0.329 (1718) [0.310, 0.347] | 0.320 (7557) [0.311, 0.329] | 0.328 (5452) [0.319, 0.338] | 0.245 (49) | 0.079 | flat +0.013 (noise 0.034) |
| reversal_k13_now | 0.593 (54) | 0.564 (388) [0.529, 0.606] | 0.578 (1550) [0.556, 0.600] | 0.577 (6193) [0.568, 0.588] | 0.576 (4721) [0.565, 0.589] | 0.550 (40) | 0.079 | flat -0.044 (noise 0.036) |
| reversal_k3_next | 0.714 (56) | 0.664 (443) [0.640, 0.686] | 0.626 (2877) [0.613, 0.639] | 0.602 (10838) [0.595, 0.609] | 0.606 (8398) [0.597, 0.614] | 0.552 (58) | 0.297 | flat +0.036 (noise 0.028) |
| reversal_k3_now | 0.909 (55) | 0.943 (489) [0.933, 0.952] | 0.937 (1994) [0.928, 0.945] | 0.936 (7166) [0.932, 0.940] | 0.934 (5403) [0.929, 0.939] | 0.959 (49) | 0.297 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.574 (61) | 0.539 (473) [0.497, 0.576] | 0.491 (2657) [0.473, 0.509] | 0.487 (9281) [0.479, 0.497] | 0.486 (7291) [0.475, 0.497] | 0.508 (61) | 0.189 | up +0.065 (noise 0.028) |
| reversal_k5_now | 0.824 (51) | 0.835 (387) [0.817, 0.854] | 0.828 (1706) [0.812, 0.844] | 0.821 (6632) [0.813, 0.829] | 0.815 (5021) [0.806, 0.825] | 0.733 (45) | 0.189 | flat +0.017 (noise 0.027) |
| reversal_k8_next | 0.426 (68) | 0.433 (430) [0.402, 0.463] | 0.409 (1989) [0.392, 0.426] | 0.402 (8950) [0.393, 0.410] | 0.403 (6844) [0.394, 0.413] | 0.400 (50) | 0.122 | flat -0.010 (noise 0.035) |
| reversal_k8_now | 0.679 (53) | 0.704 (399) [0.688, 0.719] | 0.721 (1581) [0.704, 0.739] | 0.701 (6369) [0.691, 0.712] | 0.697 (4782) [0.686, 0.709] | 0.634 (41) | 0.123 | flat -0.044 (noise 0.036) |
| overall | 0.508 (22112) | 0.507 (154595) [0.504, 0.510] | 0.506 (662304) [0.505, 0.508] | 0.505 (2648304) [0.504, 0.506] | 0.506 (1965023) [0.505, 0.507] | 0.506 (16469) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09333, 0.1372] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5336, 'levels': [{'threshold': 0.09333, 'calls_per_day': 148.2, 'win_rate': 0.6276}, {'threshold': 0.1372, 'calls_per_day': 37.1, 'win_rate': 0.6437}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42894, 'rate': 0.5302}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15234 | 0.373 | 0.531 (15039) | 0.592 (2140) | 0.770 (2624) |
| volatility: normal | 15234 | 0.382 | 0.529 (15169) | 0.602 (1536) | 0.786 (2404) |
| volatility: wild | 15234 | 0.388 | 0.532 (15192) | 0.575 (1122) | 0.774 (2192) |
| session: Asia 00-08 | 15360 | 0.380 | 0.526 (15299) | 0.593 (1648) | 0.774 (2387) |
| session: Europe 08-13 | 9600 | 0.382 | 0.538 (9556) | 0.606 (1060) | 0.769 (1546) |
| session: US 13-21 | 15162 | 0.385 | 0.537 (14980) | 0.601 (1466) | 0.789 (2446) |
| session: late 21-24 | 5580 | 0.373 | 0.514 (5565) | 0.538 (624) | 0.762 (841) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.426 | 0.411 | 0.300 | 0.300 | 0.583 | 0.311 | 0.541 | 1.227 |
| 6h | 360 | 0.388 | 0.397 | 0.300 | 0.336 | 0.524 | 0.266 | 0.510 | 1.296 |
| 24h | 1440 | 0.382 | 0.384 | 0.315 | 0.341 | 0.509 | 0.262 | 0.502 | 1.134 |
| 7d | 10080 | 0.379 | 0.373 | 0.288 | 0.319 | 0.534 | 0.268 | 0.491 | 1.197 |
| 30d | 43200 | 0.381 | 0.377 | 0.296 | 0.331 | 0.530 | 0.264 | 0.499 | 1.222 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.426 / 0.583 / 0.950; 2: 0.411 / 0.517 / 0.983; 3: 0.394 / 0.517 / 1.000; 4: 0.406 / 0.517 / 1.000; 5: 0.384 / 0.400 / 1.000; 6: 0.406 / 0.500 / 1.000; 7: 0.393 / 0.467 / 1.000; 8: 0.404 / 0.500 / 1.000; 9: 0.389 / 0.450 / 1.000; 10: 0.368 / 0.383 / 1.000; 11: 0.378 / 0.417 / 1.000; 12: 0.416 / 0.550 / 1.000; 13: 0.381 / 0.450 / 1.000; 14: 0.395 / 0.517 / 1.000; 15: 0.363 / 0.400 / 1.000
- 6h: 1: 0.388 / 0.524 / 0.878; 2: 0.379 / 0.507 / 0.850; 3: 0.373 / 0.496 / 0.961; 4: 0.374 / 0.493 / 0.947; 5: 0.390 / 0.513 / 0.933; 6: 0.371 / 0.474 / 0.897; 7: 0.390 / 0.526 / 0.917; 8: 0.378 / 0.493 / 0.922; 9: 0.380 / 0.518 / 0.842; 10: 0.363 / 0.451 / 0.869; 11: 0.377 / 0.524 / 0.881; 12: 0.374 / 0.499 / 0.883; 13: 0.382 / 0.529 / 0.853; 14: 0.366 / 0.485 / 0.875; 15: 0.371 / 0.504 / 0.897
- 24h: 1: 0.382 / 0.509 / 0.897; 2: 0.370 / 0.498 / 0.888; 3: 0.377 / 0.514 / 0.902; 4: 0.371 / 0.494 / 0.901; 5: 0.374 / 0.488 / 0.898; 6: 0.374 / 0.503 / 0.887; 7: 0.380 / 0.519 / 0.892; 8: 0.377 / 0.514 / 0.898; 9: 0.368 / 0.491 / 0.877; 10: 0.377 / 0.522 / 0.892; 11: 0.372 / 0.507 / 0.887; 12: 0.372 / 0.503 / 0.889; 13: 0.374 / 0.504 / 0.883; 14: 0.370 / 0.500 / 0.890; 15: 0.369 / 0.496 / 0.896
- 7d: 1: 0.379 / 0.534 / 0.896; 2: 0.362 / 0.491 / 0.898; 3: 0.367 / 0.511 / 0.901; 4: 0.360 / 0.487 / 0.900; 5: 0.363 / 0.500 / 0.900; 6: 0.364 / 0.507 / 0.899; 7: 0.362 / 0.500 / 0.900; 8: 0.363 / 0.515 / 0.900; 9: 0.360 / 0.500 / 0.898; 10: 0.359 / 0.499 / 0.898; 11: 0.362 / 0.505 / 0.899; 12: 0.362 / 0.507 / 0.898; 13: 0.361 / 0.509 / 0.898; 14: 0.361 / 0.508 / 0.898; 15: 0.358 / 0.499 / 0.899
- 30d: 1: 0.381 / 0.530 / 0.895; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.505 / 0.899; 4: 0.366 / 0.496 / 0.899; 5: 0.368 / 0.501 / 0.899; 6: 0.367 / 0.501 / 0.905; 7: 0.366 / 0.501 / 0.904; 8: 0.366 / 0.503 / 0.903; 9: 0.366 / 0.506 / 0.900; 10: 0.365 / 0.502 / 0.901; 11: 0.365 / 0.505 / 0.902; 12: 0.365 / 0.504 / 0.902; 13: 0.365 / 0.506 / 0.902; 14: 0.365 / 0.504 / 0.902; 15: 0.364 / 0.500 / 0.902

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.147 (body 0.090, range 0.204); 'price stays where it was' would score 0.173; colour right 0.400; typical miss of the close 15.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.101 (body 0.062, range 0.140); 'price stays where it was' would score 0.122; colour right 0.485; typical miss of the close 16.8 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.118 (body 0.077, range 0.159); 'price stays where it was' would score 0.118; colour right 0.507; typical miss of the close 15.0 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.125 (body 0.083, range 0.168); 'price stays where it was' would score 0.128; colour right 0.509; typical miss of the close 10.8 bp; chain ended on the right side 0.509 of 670 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.191 / 8.4; 3: 0.161 / 10.5; 4: 0.134 / 11.2; 5: 0.121 / 12.2; 6: 0.120 / 13.7; 7: 0.102 / 14.4; 8: 0.097 / 16.0; 9: 0.090 / 16.4; 10: 0.077 / 17.6; 11: 0.077 / 17.9; 12: 0.075 / 18.6; 13: 0.068 / 19.1; 14: 0.066 / 19.6; 15: 0.061 / 20.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 216825, probability skill vs chance 0.2242, widened contest next: True
  - now: threshold 0.8432, hit rate recent 0.9475 / long run 0.9411
    - 6h: 21 calls (85 a day), hit rate 0.952, chance 0.304, naive rule 0.488, lift 3.13x
    - 24h: 71 calls (71 a day), hit rate 0.944, chance 0.310, naive rule 0.522, lift 3.04x
    - 7d: 486 calls (69 a day), hit rate 0.942, chance 0.302, naive rule 0.525, lift 3.12x
    - 30d: 2004 calls (67 a day), hit rate 0.937, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5924, hit rate recent 0.5863 / long run 0.636
    - 6h: 24 calls (97 a day), hit rate 0.458, chance 0.304, lift 1.51x
    - 24h: 67 calls (67 a day), hit rate 0.567, chance 0.310, lift 1.83x
    - 7d: 429 calls (61 a day), hit rate 0.646, chance 0.302, lift 2.14x
    - 30d: 2874 calls (96 a day), hit rate 0.622, chance 0.303, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 537, 0.539; 0.40: 510, 0.562; 0.45: 461, 0.603; 0.50: 399, 0.659; 0.55: 345, 0.714; 0.60: 297, 0.761; 0.65: 247, 0.800; 0.70: 192, 0.839; 0.75: 142, 0.880; 0.80: 98, 0.918; 0.85: 52, 0.946; 0.90: 2, 0.948
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 612, 0.438; 0.35: 520, 0.478; 0.40: 430, 0.514; 0.45: 348, 0.545; 0.50: 260, 0.568; 0.55: 140, 0.602; 0.60: 38, 0.631; 0.65: 5, 0.717
- **K=5**: model 1798416000, labels learned 216823, probability skill vs chance 0.2203, widened contest next: True
  - now: threshold 0.6997, hit rate recent 0.7808 / long run 0.8238
    - 6h: 20 calls (82 a day), hit rate 0.700, chance 0.191, naive rule 0.401, lift 3.66x
    - 24h: 65 calls (65 a day), hit rate 0.800, chance 0.186, naive rule 0.414, lift 4.31x
    - 7d: 390 calls (56 a day), hit rate 0.813, chance 0.189, naive rule 0.438, lift 4.30x
    - 30d: 1712 calls (57 a day), hit rate 0.826, chance 0.193, naive rule 0.440, lift 4.27x
  - next: threshold 0.4763, hit rate recent 0.5186 / long run 0.5103
    - 6h: 23 calls (94 a day), hit rate 0.348, chance 0.191, lift 1.82x
    - 24h: 70 calls (70 a day), hit rate 0.486, chance 0.186, lift 2.62x
    - 7d: 488 calls (70 a day), hit rate 0.525, chance 0.189, lift 2.77x
    - 30d: 2673 calls (89 a day), hit rate 0.489, chance 0.193, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.475; 0.40: 315, 0.530; 0.45: 253, 0.592; 0.50: 195, 0.648; 0.55: 146, 0.702; 0.60: 113, 0.744; 0.65: 84, 0.784; 0.70: 55, 0.830; 0.75: 24, 0.861; 0.80: 2, 0.964
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 359, 0.399; 0.35: 272, 0.434; 0.40: 180, 0.466; 0.45: 88, 0.499; 0.50: 25, 0.547; 0.55: 4, 0.488; 0.60: 0, 0.571
- **K=8**: model 1798588800, labels learned 216820, probability skill vs chance 0.2034, widened contest next: True
  - now: threshold 0.5885, hit rate recent 0.6705 / long run 0.7112
    - 6h: 16 calls (66 a day), hit rate 0.625, chance 0.129, naive rule 0.323, lift 4.86x
    - 24h: 60 calls (60 a day), hit rate 0.633, chance 0.114, naive rule 0.325, lift 5.54x
    - 7d: 396 calls (57 a day), hit rate 0.699, chance 0.124, naive rule 0.371, lift 5.62x
    - 30d: 1577 calls (53 a day), hit rate 0.718, chance 0.127, naive rule 0.376, lift 5.67x
  - next: threshold 0.3805, hit rate recent 0.398 / long run 0.4235
    - 6h: 19 calls (78 a day), hit rate 0.158, chance 0.129, lift 1.23x
    - 24h: 64 calls (64 a day), hit rate 0.406, chance 0.114, lift 3.55x
    - 7d: 444 calls (63 a day), hit rate 0.421, chance 0.124, lift 3.39x
    - 30d: 1994 calls (66 a day), hit rate 0.406, chance 0.127, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.415; 0.35: 225, 0.469; 0.40: 167, 0.534; 0.45: 122, 0.589; 0.50: 91, 0.631; 0.55: 68, 0.679; 0.60: 47, 0.728; 0.65: 28, 0.756; 0.70: 11, 0.764; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.359; 0.35: 102, 0.393; 0.40: 35, 0.414; 0.45: 8, 0.452; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 216815, probability skill vs chance 0.1731, widened contest next: True
  - now: threshold 0.4709, hit rate recent 0.5732 / long run 0.5833
    - 6h: 15 calls (63 a day), hit rate 0.400, chance 0.070, naive rule 0.221, lift 5.75x
    - 24h: 58 calls (59 a day), hit rate 0.517, chance 0.069, naive rule 0.254, lift 7.52x
    - 7d: 382 calls (55 a day), hit rate 0.563, chance 0.077, naive rule 0.313, lift 7.28x
    - 30d: 1552 calls (52 a day), hit rate 0.576, chance 0.081, naive rule 0.324, lift 7.10x
  - next: threshold 0.3129, hit rate recent 0.2873 / long run 0.339
    - 6h: 18 calls (75 a day), hit rate 0.056, chance 0.070, lift 0.80x
    - 24h: 64 calls (65 a day), hit rate 0.266, chance 0.069, lift 3.86x
    - 7d: 431 calls (62 a day), hit rate 0.343, chance 0.077, lift 4.44x
    - 30d: 1709 calls (57 a day), hit rate 0.322, chance 0.081, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.392; 0.35: 113, 0.465; 0.40: 82, 0.515; 0.45: 60, 0.559; 0.50: 42, 0.594; 0.55: 27, 0.620; 0.60: 13, 0.631; 0.65: 3, 0.646
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.316; 0.35: 22, 0.350; 0.40: 5, 0.359; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 22.824 | 0.54% | 0.950 | 0.500 | 0.254 | 0.467 | 0.400 |
| 6h | 25.681 | 5.80% | 0.889 | 0.469 | 0.249 | 0.526 | 0.597 |
| 24h | 21.390 | 3.59% | 0.895 | 0.497 | 0.250 | 0.511 | 0.575 |
| 7d | 17.351 | 2.59% | 0.900 | 0.500 | 0.250 | 0.509 | 0.512 |
| 30d | 23.954 | 3.45% | 0.900 | 0.500 | 0.250 | 0.513 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 22.949 | 23.099 | 22.569 | 22.629 | 23.132 | 22.646 | 22.512 | 22.497 | 22.586 | 22.824 |
| 6h | 27.262 | 25.948 | 25.902 | 25.781 | 25.744 | 26.607 | 25.731 | 25.737 | 25.722 | 25.681 |
| 24h | 22.186 | 21.544 | 21.510 | 21.446 | 21.705 | 21.819 | 21.417 | 21.425 | 21.381 | 21.390 |
| 7d | 17.812 | 17.507 | 17.463 | 17.385 | 17.750 | 17.630 | 17.341 | 17.328 | 17.325 | 17.351 |
| 30d | 24.810 | 24.204 | 24.192 | 23.988 | 24.564 | 24.457 | 23.944 | 23.895 | 23.912 | 23.954 |

## Next candle

- candle starting 2026-12-31 17:51 UTC, last close 1579.68
- P(up) 0.4799, return quantiles (bp): {'05': -13.284, '10': -9.614, '25': -6.061, '40': -2.404, '50': -0.405, '60': 1.655, '75': 4.466, '90': 9.301, '95': 13.189}
- changepoint probability 0.0535, regime age 49.0 min
- agent weights: empirical 0.003, ewma 0.087, garch 0.122, har 0.203, bocpd 0.093, hmm 0.010, online_qr 0.236, lgbm 0.246

## Learning log

- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- HMM volatility states (sd, bp per minute): [4.39, 7.44, 21.16], current probabilities: [0.2, 0.736, 0.064]
- live generator: {'versions': 60, 'latest_effective': '2026-12-31 18:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.425, 'l_abs': 0.646, 'l_hi': 0.764, 'l_lo': 0.729, 'b05': 0.743, 'b25': 0.629, 'b75': 0.721, 'b95': 0.787}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [2.085, 1.461, 1.832, 2.052, 2.696, 2.588, 2.772, 4.484, 3.956, 3.687, 3.708, 4.448, 3.787, 3.347]}
- calibration offsets (in sigma): {'05': -0.015, '10': -0.01, '25': -0.145, '40': -0.09, '50': -0.07, '60': -0.04, '75': -0.065, '90': -0.04, '95': 0.015}
