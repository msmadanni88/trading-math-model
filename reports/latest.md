# ETH-USD 60s candle generator - report

- generated: 2026-12-31 22:56 UTC
- last closed candle: 2026-12-31 22:55 UTC (staleness 1.6 min)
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
| chain_end_side | 0.510 (96) | 0.498 (670) [0.469, 0.522] | 0.495 (2869) [0.484, 0.507] | 0.509 (11500) [0.501, 0.518] | 0.509 (8528) [0.500, 0.518] | 0.483 (91) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.534 (784) | 0.545 (5402) [0.535, 0.554] | 0.542 (23025) [0.537, 0.546] | 0.532 (93795) [0.528, 0.536] | 0.544 (69557) [0.541, 0.547] | 0.519 (771) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.641 (209) | 0.601 (1564) [0.584, 0.617] | 0.592 (4494) [0.580, 0.604] | 0.586 (13431) [0.579, 0.593] | 0.586 (13431) [0.579, 0.593] | 0.612 (139) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.526 (1436) | 0.536 (10033) [0.530, 0.543] | 0.531 (42896) [0.528, 0.535] | 0.523 (171593) [0.521, 0.526] | 0.531 (127244) [0.529, 0.534] | 0.515 (1368) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.505 (20104) | 0.502 (140462) [0.499, 0.505] | 0.502 (600467) [0.501, 0.503] | 0.501 (2402225) [0.501, 0.502] | 0.502 (1781339) [0.501, 0.502] | 0.505 (19152) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.657 (67) | 0.657 (519) [0.639, 0.679] | 0.627 (1230) [0.607, 0.644] | 0.618 (3639) [0.605, 0.630] | 0.618 (3639) [0.605, 0.630] | 0.581 (31) | 0.500 | flat +0.073 (noise 0.041) |
| reversal_k13_next | 0.333 (78) | 0.363 (421) [0.330, 0.395] | 0.329 (1718) [0.310, 0.347] | 0.320 (7557) [0.311, 0.329] | 0.328 (5452) [0.319, 0.338] | 0.212 (66) | 0.079 | flat +0.013 (noise 0.034) |
| reversal_k13_now | 0.593 (54) | 0.564 (388) [0.529, 0.606] | 0.578 (1550) [0.556, 0.600] | 0.577 (6193) [0.568, 0.588] | 0.576 (4721) [0.565, 0.589] | 0.560 (50) | 0.079 | flat -0.044 (noise 0.036) |
| reversal_k3_next | 0.714 (56) | 0.664 (443) [0.640, 0.686] | 0.626 (2877) [0.613, 0.639] | 0.602 (10838) [0.595, 0.609] | 0.606 (8398) [0.597, 0.614] | 0.568 (74) | 0.297 | flat +0.036 (noise 0.028) |
| reversal_k3_now | 0.909 (55) | 0.943 (489) [0.933, 0.952] | 0.937 (1994) [0.928, 0.945] | 0.936 (7166) [0.932, 0.940] | 0.934 (5403) [0.929, 0.939] | 0.970 (66) | 0.297 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.574 (61) | 0.539 (473) [0.497, 0.576] | 0.491 (2657) [0.473, 0.509] | 0.487 (9281) [0.479, 0.497] | 0.486 (7291) [0.475, 0.497] | 0.500 (76) | 0.189 | up +0.065 (noise 0.028) |
| reversal_k5_now | 0.824 (51) | 0.835 (387) [0.817, 0.854] | 0.828 (1706) [0.812, 0.844] | 0.821 (6632) [0.813, 0.829] | 0.815 (5021) [0.806, 0.825] | 0.750 (56) | 0.189 | flat +0.017 (noise 0.027) |
| reversal_k8_next | 0.426 (68) | 0.433 (430) [0.402, 0.463] | 0.409 (1989) [0.392, 0.426] | 0.402 (8950) [0.393, 0.410] | 0.403 (6844) [0.394, 0.413] | 0.429 (63) | 0.122 | flat -0.010 (noise 0.035) |
| reversal_k8_now | 0.679 (53) | 0.704 (399) [0.688, 0.719] | 0.721 (1581) [0.704, 0.739] | 0.701 (6369) [0.691, 0.712] | 0.697 (4782) [0.686, 0.709] | 0.648 (54) | 0.123 | flat -0.044 (noise 0.036) |
| overall | 0.508 (22112) | 0.507 (154595) [0.504, 0.510] | 0.506 (662304) [0.505, 0.508] | 0.505 (2648304) [0.504, 0.506] | 0.506 (1965023) [0.505, 0.507] | 0.508 (21116) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09398, 0.1381] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5344, 'levels': [{'threshold': 0.09398, 'calls_per_day': 147.7, 'win_rate': 0.6295}, {'threshold': 0.1381, 'calls_per_day': 37.1, 'win_rate': 0.6398}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42892, 'rate': 0.5306}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15336 | 0.374 | 0.531 (15139) | 0.591 (2149) | 0.769 (2650) |
| volatility: normal | 15335 | 0.382 | 0.530 (15269) | 0.602 (1543) | 0.787 (2424) |
| volatility: wild | 15335 | 0.388 | 0.532 (15293) | 0.576 (1130) | 0.773 (2197) |
| session: Asia 00-08 | 15360 | 0.380 | 0.526 (15299) | 0.593 (1648) | 0.774 (2387) |
| session: Europe 08-13 | 9600 | 0.382 | 0.538 (9556) | 0.606 (1060) | 0.769 (1546) |
| session: US 13-21 | 15351 | 0.385 | 0.537 (15167) | 0.601 (1475) | 0.789 (2478) |
| session: late 21-24 | 5695 | 0.373 | 0.514 (5679) | 0.540 (639) | 0.763 (860) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.348 | 0.398 | 0.263 | 0.263 | 0.433 | 0.215 | 0.481 | 1.114 |
| 6h | 360 | 0.404 | 0.394 | 0.304 | 0.338 | 0.546 | 0.284 | 0.525 | 1.247 |
| 24h | 1440 | 0.383 | 0.382 | 0.311 | 0.341 | 0.517 | 0.263 | 0.502 | 1.122 |
| 7d | 10080 | 0.380 | 0.373 | 0.289 | 0.320 | 0.536 | 0.269 | 0.492 | 1.198 |
| 30d | 43200 | 0.381 | 0.377 | 0.296 | 0.331 | 0.531 | 0.264 | 0.499 | 1.223 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.348 / 0.433 / 0.850; 2: 0.339 / 0.417 / 0.983; 3: 0.373 / 0.467 / 0.817; 4: 0.373 / 0.500 / 0.850; 5: 0.396 / 0.583 / 0.817; 6: 0.363 / 0.467 / 0.883; 7: 0.360 / 0.467 / 0.833; 8: 0.395 / 0.617 / 0.800; 9: 0.387 / 0.550 / 0.950; 10: 0.354 / 0.433 / 0.867; 11: 0.361 / 0.483 / 0.850; 12: 0.373 / 0.500 / 0.800; 13: 0.367 / 0.467 / 0.817; 14: 0.365 / 0.500 / 0.733; 15: 0.372 / 0.517 / 0.700
- 6h: 1: 0.404 / 0.546 / 0.914; 2: 0.368 / 0.440 / 0.981; 3: 0.394 / 0.501 / 0.886; 4: 0.387 / 0.496 / 0.906; 5: 0.391 / 0.515 / 0.903; 6: 0.393 / 0.521 / 0.947; 7: 0.384 / 0.504 / 0.925; 8: 0.401 / 0.566 / 0.911; 9: 0.399 / 0.541 / 0.958; 10: 0.390 / 0.501 / 0.931; 11: 0.371 / 0.457 / 0.922; 12: 0.383 / 0.485 / 0.911; 13: 0.382 / 0.493 / 0.931; 14: 0.383 / 0.487 / 0.892; 15: 0.385 / 0.513 / 0.875
- 24h: 1: 0.383 / 0.517 / 0.896; 2: 0.365 / 0.479 / 0.901; 3: 0.376 / 0.507 / 0.906; 4: 0.370 / 0.495 / 0.907; 5: 0.377 / 0.505 / 0.909; 6: 0.373 / 0.511 / 0.917; 7: 0.377 / 0.514 / 0.912; 8: 0.379 / 0.522 / 0.901; 9: 0.373 / 0.511 / 0.906; 10: 0.376 / 0.512 / 0.898; 11: 0.369 / 0.504 / 0.910; 12: 0.369 / 0.496 / 0.912; 13: 0.375 / 0.514 / 0.914; 14: 0.369 / 0.498 / 0.908; 15: 0.370 / 0.509 / 0.912
- 7d: 1: 0.380 / 0.536 / 0.897; 2: 0.362 / 0.489 / 0.901; 3: 0.368 / 0.512 / 0.901; 4: 0.361 / 0.488 / 0.901; 5: 0.365 / 0.503 / 0.901; 6: 0.365 / 0.506 / 0.902; 7: 0.363 / 0.501 / 0.902; 8: 0.364 / 0.517 / 0.901; 9: 0.361 / 0.502 / 0.901; 10: 0.360 / 0.499 / 0.901; 11: 0.362 / 0.505 / 0.901; 12: 0.362 / 0.506 / 0.901; 13: 0.362 / 0.508 / 0.900; 14: 0.362 / 0.508 / 0.901; 15: 0.360 / 0.501 / 0.901
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.496 / 0.900; 3: 0.370 / 0.505 / 0.899; 4: 0.366 / 0.496 / 0.899; 5: 0.368 / 0.501 / 0.899; 6: 0.367 / 0.502 / 0.908; 7: 0.366 / 0.501 / 0.907; 8: 0.366 / 0.504 / 0.904; 9: 0.366 / 0.506 / 0.901; 10: 0.365 / 0.502 / 0.902; 11: 0.366 / 0.505 / 0.903; 12: 0.365 / 0.504 / 0.903; 13: 0.365 / 0.506 / 0.903; 14: 0.365 / 0.503 / 0.903; 15: 0.364 / 0.500 / 0.903

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.144 (body 0.100, range 0.188); 'price stays where it was' would score 0.101; colour right 0.467; typical miss of the close 11.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.150 (body 0.100, range 0.201); 'price stays where it was' would score 0.156; colour right 0.471; typical miss of the close 10.9 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.122 (body 0.081, range 0.163); 'price stays where it was' would score 0.121; colour right 0.502; typical miss of the close 13.8 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.126 (body 0.083, range 0.168); 'price stays where it was' would score 0.128; colour right 0.510; typical miss of the close 10.6 bp; chain ended on the right side 0.509 of 670 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.495 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.191 / 8.4; 3: 0.161 / 10.5; 4: 0.135 / 11.2; 5: 0.121 / 12.2; 6: 0.121 / 13.7; 7: 0.102 / 14.4; 8: 0.098 / 16.0; 9: 0.090 / 16.4; 10: 0.077 / 17.6; 11: 0.077 / 17.9; 12: 0.075 / 18.6; 13: 0.068 / 19.1; 14: 0.066 / 19.6; 15: 0.061 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 217129, probability skill vs chance 0.2251, widened contest next: True
  - now: threshold 0.8438, hit rate recent 0.9605 / long run 0.9427
    - 6h: 17 calls (69 a day), hit rate 1.000, chance 0.315, naive rule 0.519, lift 3.17x
    - 24h: 72 calls (72 a day), hit rate 0.958, chance 0.313, naive rule 0.526, lift 3.06x
    - 7d: 484 calls (69 a day), hit rate 0.944, chance 0.303, naive rule 0.524, lift 3.12x
    - 30d: 2014 calls (67 a day), hit rate 0.937, chance 0.304, naive rule 0.525, lift 3.09x
  - next: threshold 0.5933, hit rate recent 0.5928 / long run 0.6357
    - 6h: 19 calls (77 a day), hit rate 0.632, chance 0.315, lift 2.01x
    - 24h: 74 calls (74 a day), hit rate 0.568, chance 0.313, lift 1.81x
    - 7d: 431 calls (62 a day), hit rate 0.640, chance 0.303, lift 2.12x
    - 30d: 2876 calls (96 a day), hit rate 0.622, chance 0.304, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 538, 0.540; 0.40: 510, 0.562; 0.45: 461, 0.604; 0.50: 399, 0.659; 0.55: 345, 0.714; 0.60: 297, 0.761; 0.65: 246, 0.800; 0.70: 192, 0.840; 0.75: 142, 0.881; 0.80: 98, 0.918; 0.85: 52, 0.946; 0.90: 2, 0.949
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 613, 0.438; 0.35: 520, 0.478; 0.40: 431, 0.513; 0.45: 349, 0.545; 0.50: 260, 0.568; 0.55: 140, 0.603; 0.60: 38, 0.631; 0.65: 5, 0.714
- **K=5**: model 1798416000, labels learned 217127, probability skill vs chance 0.2216, widened contest next: True
  - now: threshold 0.6999, hit rate recent 0.7863 / long run 0.8236
    - 6h: 11 calls (45 a day), hit rate 0.818, chance 0.210, naive rule 0.443, lift 3.89x
    - 24h: 62 calls (62 a day), hit rate 0.774, chance 0.198, naive rule 0.441, lift 3.91x
    - 7d: 389 calls (56 a day), hit rate 0.812, chance 0.190, naive rule 0.438, lift 4.28x
    - 30d: 1712 calls (57 a day), hit rate 0.827, chance 0.193, naive rule 0.440, lift 4.28x
  - next: threshold 0.4791, hit rate recent 0.5035 / long run 0.5092
    - 6h: 19 calls (78 a day), hit rate 0.474, chance 0.210, lift 2.25x
    - 24h: 77 calls (77 a day), hit rate 0.506, chance 0.198, lift 2.56x
    - 7d: 489 calls (70 a day), hit rate 0.519, chance 0.190, lift 2.74x
    - 30d: 2670 calls (89 a day), hit rate 0.488, chance 0.193, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.476; 0.40: 315, 0.531; 0.45: 253, 0.592; 0.50: 195, 0.649; 0.55: 146, 0.703; 0.60: 113, 0.745; 0.65: 84, 0.784; 0.70: 55, 0.832; 0.75: 25, 0.861; 0.80: 2, 0.964
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 359, 0.399; 0.35: 272, 0.434; 0.40: 180, 0.466; 0.45: 88, 0.498; 0.50: 26, 0.547; 0.55: 4, 0.492; 0.60: 0, 0.571
- **K=8**: model 1798588800, labels learned 217124, probability skill vs chance 0.2088, widened contest next: True
  - now: threshold 0.5888, hit rate recent 0.6743 / long run 0.7108
    - 6h: 13 calls (54 a day), hit rate 0.692, chance 0.159, naive rule 0.452, lift 4.35x
    - 24h: 59 calls (59 a day), hit rate 0.644, chance 0.128, naive rule 0.375, lift 5.02x
    - 7d: 393 calls (56 a day), hit rate 0.697, chance 0.125, naive rule 0.372, lift 5.58x
    - 30d: 1576 calls (53 a day), hit rate 0.718, chance 0.127, naive rule 0.376, lift 5.67x
  - next: threshold 0.381, hit rate recent 0.4255 / long run 0.426
    - 6h: 15 calls (62 a day), hit rate 0.467, chance 0.159, lift 2.93x
    - 24h: 63 calls (63 a day), hit rate 0.429, chance 0.128, lift 3.34x
    - 7d: 442 calls (63 a day), hit rate 0.423, chance 0.125, lift 3.38x
    - 30d: 1994 calls (66 a day), hit rate 0.407, chance 0.127, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.470; 0.40: 166, 0.536; 0.45: 122, 0.590; 0.50: 90, 0.633; 0.55: 67, 0.679; 0.60: 47, 0.730; 0.65: 28, 0.756; 0.70: 11, 0.762; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.359; 0.35: 103, 0.393; 0.40: 35, 0.416; 0.45: 8, 0.452; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 217119, probability skill vs chance 0.1769, widened contest next: True
  - now: threshold 0.4728, hit rate recent 0.5771 / long run 0.5836
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.083, naive rule 0.329, lift 7.24x
    - 24h: 54 calls (55 a day), hit rate 0.556, chance 0.074, naive rule 0.283, lift 7.50x
    - 7d: 372 calls (53 a day), hit rate 0.578, chance 0.078, naive rule 0.315, lift 7.44x
    - 30d: 1548 calls (52 a day), hit rate 0.578, chance 0.081, naive rule 0.325, lift 7.11x
  - next: threshold 0.3037, hit rate recent 0.2464 / long run 0.3329
    - 6h: 19 calls (80 a day), hit rate 0.105, chance 0.083, lift 1.27x
    - 24h: 66 calls (67 a day), hit rate 0.212, chance 0.074, lift 2.86x
    - 7d: 442 calls (63 a day), hit rate 0.333, chance 0.078, lift 4.28x
    - 30d: 1708 calls (57 a day), hit rate 0.323, chance 0.081, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.393; 0.35: 113, 0.466; 0.40: 82, 0.518; 0.45: 60, 0.561; 0.50: 42, 0.596; 0.55: 27, 0.623; 0.60: 13, 0.632; 0.65: 3, 0.653
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.317; 0.35: 22, 0.352; 0.40: 5, 0.361; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 17.122 | -0.66% | 0.883 | 0.467 | 0.248 | 0.617 | 0.153 |
| 6h | 16.047 | 0.66% | 0.925 | 0.522 | 0.250 | 0.513 | 0.300 |
| 24h | 20.200 | 3.73% | 0.899 | 0.504 | 0.250 | 0.517 | 0.591 |
| 7d | 17.070 | 2.55% | 0.900 | 0.500 | 0.250 | 0.509 | 0.507 |
| 30d | 23.942 | 3.44% | 0.900 | 0.500 | 0.250 | 0.513 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 17.010 | 17.165 | 17.086 | 17.187 | 17.013 | 17.235 | 17.419 | 17.220 | 17.143 | 17.122 |
| 6h | 16.153 | 16.069 | 15.965 | 16.066 | 16.132 | 16.043 | 16.022 | 16.023 | 15.988 | 16.047 |
| 24h | 20.983 | 20.333 | 20.316 | 20.245 | 20.442 | 20.620 | 20.238 | 20.231 | 20.195 | 20.200 |
| 7d | 17.516 | 17.219 | 17.176 | 17.099 | 17.461 | 17.347 | 17.061 | 17.047 | 17.043 | 17.070 |
| 30d | 24.794 | 24.191 | 24.180 | 23.975 | 24.549 | 24.444 | 23.931 | 23.883 | 23.900 | 23.942 |

## Next candle

- candle starting 2026-12-31 22:55 UTC, last close 1606.31
- P(up) 0.5296, return quantiles (bp): {'05': -9.185, '10': -6.653, '25': -3.639, '40': -0.971, '50': 0.398, '60': 1.817, '75': 3.676, '90': 7.109, '95': 10.013}
- changepoint probability 0.0405, regime age 250.5 min
- agent weights: empirical 0.006, ewma 0.139, garch 0.152, har 0.155, bocpd 0.121, hmm 0.029, online_qr 0.185, lgbm 0.214

## Learning log

- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- HMM volatility states (sd, bp per minute): [4.39, 7.44, 21.16], current probabilities: [0.674, 0.313, 0.013]
- live generator: {'versions': 60, 'latest_effective': '2026-12-31 23:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.449, 'l_abs': 0.658, 'l_hi': 0.757, 'l_lo': 0.727, 'b05': 0.742, 'b25': 0.629, 'b75': 0.688, 'b95': 0.773}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.28, 1.806, 1.968, 2.25, 2.147, 2.418, 2.863, 3.296, 3.551, 3.515, 3.828, 3.993, 4.498, 4.482]}
- calibration offsets (in sigma): {'05': 0.047, '10': 0.074, '25': 0.005, '40': 0.066, '50': 0.08, '60': 0.084, '75': 0.005, '90': -0.024, '95': 0.023}
