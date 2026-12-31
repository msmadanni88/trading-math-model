# ETH-USD 60s candle generator - report

- generated: 2026-12-31 10:04 UTC
- last closed candle: 2026-12-31 10:04 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.498 (670) [0.469, 0.522] | 0.495 (2869) [0.484, 0.507] | 0.509 (11500) [0.501, 0.518] | 0.509 (8528) [0.500, 0.518] | 0.525 (40) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.534 (784) | 0.545 (5402) [0.535, 0.554] | 0.542 (23025) [0.537, 0.546] | 0.532 (93795) [0.528, 0.536] | 0.544 (69557) [0.541, 0.547] | 0.525 (316) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.641 (209) | 0.601 (1564) [0.584, 0.617] | 0.592 (4494) [0.580, 0.604] | 0.586 (13431) [0.579, 0.593] | 0.586 (13431) [0.579, 0.593] | 0.526 (57) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.526 (1436) | 0.536 (10033) [0.530, 0.543] | 0.531 (42896) [0.528, 0.535] | 0.523 (171593) [0.521, 0.526] | 0.531 (127244) [0.529, 0.534] | 0.492 (601) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.505 (20104) | 0.502 (140462) [0.499, 0.505] | 0.502 (600467) [0.501, 0.503] | 0.501 (2402225) [0.501, 0.502] | 0.502 (1781339) [0.501, 0.502] | 0.504 (8414) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.657 (67) | 0.657 (519) [0.639, 0.679] | 0.627 (1230) [0.607, 0.644] | 0.618 (3639) [0.605, 0.630] | 0.618 (3639) [0.605, 0.630] | 0.500 (16) | 0.500 | flat +0.073 (noise 0.041) |
| reversal_k13_next | 0.333 (78) | 0.363 (421) [0.330, 0.395] | 0.329 (1718) [0.310, 0.347] | 0.320 (7557) [0.311, 0.329] | 0.328 (5452) [0.319, 0.338] | 0.346 (26) | 0.079 | flat +0.013 (noise 0.034) |
| reversal_k13_now | 0.593 (54) | 0.564 (388) [0.529, 0.606] | 0.578 (1550) [0.556, 0.600] | 0.577 (6193) [0.568, 0.588] | 0.576 (4721) [0.565, 0.589] | 0.571 (21) | 0.079 | flat -0.044 (noise 0.036) |
| reversal_k3_next | 0.714 (56) | 0.664 (443) [0.640, 0.686] | 0.626 (2877) [0.613, 0.639] | 0.602 (10838) [0.595, 0.609] | 0.606 (8398) [0.597, 0.614] | 0.607 (28) | 0.297 | flat +0.036 (noise 0.028) |
| reversal_k3_now | 0.909 (55) | 0.943 (489) [0.933, 0.952] | 0.937 (1994) [0.928, 0.945] | 0.936 (7166) [0.932, 0.940] | 0.934 (5403) [0.929, 0.939] | 0.960 (25) | 0.297 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.574 (61) | 0.539 (473) [0.497, 0.576] | 0.491 (2657) [0.473, 0.509] | 0.487 (9281) [0.479, 0.497] | 0.486 (7291) [0.475, 0.497] | 0.552 (29) | 0.189 | up +0.065 (noise 0.028) |
| reversal_k5_now | 0.824 (51) | 0.835 (387) [0.817, 0.854] | 0.828 (1706) [0.812, 0.844] | 0.821 (6632) [0.813, 0.829] | 0.815 (5021) [0.806, 0.825] | 0.714 (21) | 0.189 | flat +0.017 (noise 0.027) |
| reversal_k8_next | 0.426 (68) | 0.433 (430) [0.402, 0.463] | 0.409 (1989) [0.392, 0.426] | 0.402 (8950) [0.393, 0.410] | 0.403 (6844) [0.394, 0.413] | 0.560 (25) | 0.122 | flat -0.010 (noise 0.035) |
| reversal_k8_now | 0.679 (53) | 0.704 (399) [0.688, 0.719] | 0.721 (1581) [0.704, 0.739] | 0.701 (6369) [0.691, 0.712] | 0.697 (4782) [0.686, 0.709] | 0.550 (20) | 0.123 | flat -0.044 (noise 0.036) |
| overall | 0.508 (22112) | 0.507 (154595) [0.504, 0.510] | 0.506 (662304) [0.505, 0.508] | 0.505 (2648304) [0.504, 0.506] | 0.506 (1965023) [0.505, 0.507] | 0.506 (9250) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09243, 0.1358] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5353, 'levels': [{'threshold': 0.09243, 'calls_per_day': 146.6, 'win_rate': 0.6285}, {'threshold': 0.1358, 'calls_per_day': 37.0, 'win_rate': 0.6615}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42893, 'rate': 0.5307}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15079 | 0.373 | 0.531 (14882) | 0.590 (2118) | 0.769 (2588) |
| volatility: normal | 15078 | 0.382 | 0.530 (15016) | 0.602 (1512) | 0.786 (2377) |
| volatility: wild | 15078 | 0.388 | 0.532 (15036) | 0.574 (1110) | 0.776 (2167) |
| session: Asia 00-08 | 15360 | 0.380 | 0.526 (15299) | 0.593 (1648) | 0.774 (2387) |
| session: Europe 08-13 | 9424 | 0.383 | 0.538 (9380) | 0.605 (1032) | 0.768 (1511) |
| session: US 13-21 | 14871 | 0.385 | 0.537 (14690) | 0.598 (1436) | 0.791 (2393) |
| session: late 21-24 | 5580 | 0.373 | 0.514 (5565) | 0.538 (624) | 0.762 (841) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.378 | 0.381 | 0.319 | 0.319 | 0.517 | 0.268 | 0.487 | 1.146 |
| 6h | 360 | 0.379 | 0.386 | 0.325 | 0.355 | 0.479 | 0.258 | 0.500 | 1.125 |
| 24h | 1440 | 0.384 | 0.379 | 0.310 | 0.340 | 0.518 | 0.269 | 0.499 | 1.217 |
| 7d | 10080 | 0.379 | 0.372 | 0.288 | 0.319 | 0.534 | 0.267 | 0.490 | 1.209 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.223 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.378 / 0.517 / 0.883; 2: 0.377 / 0.517 / 0.917; 3: 0.355 / 0.417 / 0.883; 4: 0.367 / 0.483 / 0.883; 5: 0.357 / 0.433 / 0.917; 6: 0.353 / 0.467 / 0.883; 7: 0.376 / 0.517 / 0.883; 8: 0.386 / 0.567 / 0.867; 9: 0.366 / 0.517 / 0.867; 10: 0.366 / 0.533 / 0.850; 11: 0.364 / 0.533 / 0.833; 12: 0.360 / 0.483 / 0.817; 13: 0.379 / 0.533 / 0.833; 14: 0.390 / 0.600 / 0.850; 15: 0.350 / 0.517 / 0.817
- 6h: 1: 0.379 / 0.479 / 0.892; 2: 0.370 / 0.513 / 0.908; 3: 0.381 / 0.496 / 0.836; 4: 0.373 / 0.496 / 0.847; 5: 0.375 / 0.471 / 0.864; 6: 0.373 / 0.496 / 0.883; 7: 0.379 / 0.496 / 0.881; 8: 0.381 / 0.513 / 0.869; 9: 0.377 / 0.526 / 0.911; 10: 0.387 / 0.532 / 0.911; 11: 0.379 / 0.524 / 0.908; 12: 0.373 / 0.504 / 0.919; 13: 0.374 / 0.499 / 0.936; 14: 0.377 / 0.490 / 0.933; 15: 0.366 / 0.474 / 0.933
- 24h: 1: 0.384 / 0.518 / 0.906; 2: 0.366 / 0.498 / 0.904; 3: 0.378 / 0.519 / 0.889; 4: 0.369 / 0.507 / 0.890; 5: 0.367 / 0.486 / 0.897; 6: 0.370 / 0.505 / 0.906; 7: 0.372 / 0.509 / 0.900; 8: 0.372 / 0.521 / 0.897; 9: 0.362 / 0.484 / 0.914; 10: 0.375 / 0.528 / 0.904; 11: 0.370 / 0.513 / 0.906; 12: 0.370 / 0.514 / 0.908; 13: 0.363 / 0.495 / 0.909; 14: 0.367 / 0.500 / 0.910; 15: 0.363 / 0.488 / 0.911
- 7d: 1: 0.379 / 0.534 / 0.897; 2: 0.361 / 0.488 / 0.901; 3: 0.366 / 0.510 / 0.899; 4: 0.360 / 0.488 / 0.900; 5: 0.362 / 0.498 / 0.901; 6: 0.364 / 0.509 / 0.901; 7: 0.361 / 0.499 / 0.901; 8: 0.362 / 0.515 / 0.900; 9: 0.359 / 0.500 / 0.901; 10: 0.359 / 0.499 / 0.902; 11: 0.361 / 0.504 / 0.901; 12: 0.362 / 0.510 / 0.902; 13: 0.360 / 0.507 / 0.903; 14: 0.361 / 0.510 / 0.903; 15: 0.358 / 0.498 / 0.902
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.497 / 0.901; 3: 0.369 / 0.505 / 0.900; 4: 0.366 / 0.497 / 0.900; 5: 0.368 / 0.501 / 0.900; 6: 0.367 / 0.501 / 0.902; 7: 0.366 / 0.501 / 0.901; 8: 0.365 / 0.503 / 0.901; 9: 0.366 / 0.506 / 0.900; 10: 0.365 / 0.502 / 0.901; 11: 0.365 / 0.505 / 0.901; 12: 0.365 / 0.504 / 0.901; 13: 0.365 / 0.505 / 0.901; 14: 0.365 / 0.504 / 0.901; 15: 0.364 / 0.499 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.087 (body 0.049, range 0.125); 'price stays where it was' would score 0.099; colour right 0.567; typical miss of the close 13.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.126 (body 0.084, range 0.168); 'price stays where it was' would score 0.113; colour right 0.510; typical miss of the close 11.6 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.128 (body 0.086, range 0.171); 'price stays where it was' would score 0.127; colour right 0.523; typical miss of the close 13.1 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.125 (body 0.083, range 0.168); 'price stays where it was' would score 0.128; colour right 0.512; typical miss of the close 10.8 bp; chain ended on the right side 0.506 of 670 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.132; colour right 0.506; typical miss of the close 14.2 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.190 / 8.4; 3: 0.160 / 10.5; 4: 0.134 / 11.1; 5: 0.121 / 12.1; 6: 0.120 / 13.6; 7: 0.102 / 14.3; 8: 0.098 / 16.0; 9: 0.090 / 16.4; 10: 0.077 / 17.6; 11: 0.078 / 17.9; 12: 0.075 / 18.6; 13: 0.069 / 19.1; 14: 0.066 / 19.6; 15: 0.062 / 20.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 216358, probability skill vs chance 0.2328, widened contest next: False
  - now: threshold 0.8439, hit rate recent 0.9436 / long run 0.9404
    - 6h: 16 calls (65 a day), hit rate 1.000, chance 0.331, naive rule 0.546, lift 3.02x
    - 24h: 68 calls (68 a day), hit rate 0.941, chance 0.315, naive rule 0.531, lift 2.99x
    - 7d: 482 calls (69 a day), hit rate 0.944, chance 0.302, naive rule 0.525, lift 3.13x
    - 30d: 1999 calls (67 a day), hit rate 0.936, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.592, hit rate recent 0.6525 / long run 0.643
    - 6h: 20 calls (81 a day), hit rate 0.700, chance 0.331, lift 2.11x
    - 24h: 57 calls (57 a day), hit rate 0.632, chance 0.315, lift 2.01x
    - 7d: 432 calls (62 a day), hit rate 0.657, chance 0.302, lift 2.18x
    - 30d: 2873 calls (96 a day), hit rate 0.625, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 537, 0.540; 0.40: 510, 0.562; 0.45: 460, 0.604; 0.50: 399, 0.659; 0.55: 344, 0.715; 0.60: 296, 0.761; 0.65: 246, 0.800; 0.70: 191, 0.840; 0.75: 142, 0.879; 0.80: 98, 0.917; 0.85: 52, 0.945; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 613, 0.438; 0.35: 519, 0.478; 0.40: 430, 0.514; 0.45: 348, 0.545; 0.50: 259, 0.569; 0.55: 139, 0.604; 0.60: 37, 0.635; 0.65: 5, 0.720
- **K=5**: model 1798416000, labels learned 216356, probability skill vs chance 0.232, widened contest next: False
  - now: threshold 0.6997, hit rate recent 0.8039 / long run 0.8268
    - 6h: 14 calls (57 a day), hit rate 0.714, chance 0.198, naive rule 0.438, lift 3.60x
    - 24h: 58 calls (58 a day), hit rate 0.828, chance 0.184, naive rule 0.424, lift 4.51x
    - 7d: 383 calls (55 a day), hit rate 0.822, chance 0.188, naive rule 0.438, lift 4.37x
    - 30d: 1704 calls (57 a day), hit rate 0.826, chance 0.193, naive rule 0.440, lift 4.28x
  - next: threshold 0.4714, hit rate recent 0.572 / long run 0.5127
    - 6h: 17 calls (69 a day), hit rate 0.647, chance 0.198, lift 3.26x
    - 24h: 55 calls (55 a day), hit rate 0.545, chance 0.184, lift 2.97x
    - 7d: 473 calls (68 a day), hit rate 0.533, chance 0.188, lift 2.83x
    - 30d: 2662 calls (89 a day), hit rate 0.491, chance 0.193, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.475; 0.40: 314, 0.531; 0.45: 253, 0.592; 0.50: 195, 0.649; 0.55: 146, 0.704; 0.60: 113, 0.744; 0.65: 83, 0.784; 0.70: 55, 0.831; 0.75: 24, 0.859; 0.80: 2, 0.963
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 359, 0.399; 0.35: 271, 0.435; 0.40: 179, 0.468; 0.45: 87, 0.502; 0.50: 25, 0.552; 0.55: 4, 0.488; 0.60: 0, 0.571
- **K=8**: model 1798588800, labels learned 216353, probability skill vs chance 0.2129, widened contest next: True
  - now: threshold 0.5884, hit rate recent 0.6569 / long run 0.7111
    - 6h: 16 calls (66 a day), hit rate 0.625, chance 0.111, naive rule 0.349, lift 5.61x
    - 24h: 56 calls (56 a day), hit rate 0.643, chance 0.115, naive rule 0.344, lift 5.61x
    - 7d: 390 calls (56 a day), hit rate 0.708, chance 0.125, naive rule 0.375, lift 5.66x
    - 30d: 1576 calls (53 a day), hit rate 0.717, chance 0.126, naive rule 0.375, lift 5.67x
  - next: threshold 0.3798, hit rate recent 0.4927 / long run 0.4314
    - 6h: 18 calls (74 a day), hit rate 0.611, chance 0.111, lift 5.48x
    - 24h: 61 calls (61 a day), hit rate 0.508, chance 0.115, lift 4.43x
    - 7d: 436 calls (62 a day), hit rate 0.440, chance 0.125, lift 3.52x
    - 30d: 1991 calls (66 a day), hit rate 0.409, chance 0.126, lift 3.24x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.415; 0.35: 224, 0.469; 0.40: 166, 0.535; 0.45: 121, 0.590; 0.50: 90, 0.631; 0.55: 67, 0.679; 0.60: 47, 0.728; 0.65: 28, 0.755; 0.70: 11, 0.766; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.359; 0.35: 102, 0.394; 0.40: 35, 0.419; 0.45: 8, 0.462; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 216348, probability skill vs chance 0.1919, widened contest next: False
  - now: threshold 0.4675, hit rate recent 0.5946 / long run 0.5852
    - 6h: 16 calls (67 a day), hit rate 0.625, chance 0.075, naive rule 0.304, lift 8.29x
    - 24h: 58 calls (59 a day), hit rate 0.569, chance 0.069, naive rule 0.283, lift 8.23x
    - 7d: 381 calls (55 a day), hit rate 0.567, chance 0.077, naive rule 0.316, lift 7.32x
    - 30d: 1550 calls (52 a day), hit rate 0.575, chance 0.081, naive rule 0.324, lift 7.09x
  - next: threshold 0.3109, hit rate recent 0.3671 / long run 0.3472
    - 6h: 16 calls (67 a day), hit rate 0.500, chance 0.075, lift 6.63x
    - 24h: 64 calls (65 a day), hit rate 0.359, chance 0.069, lift 5.20x
    - 7d: 430 calls (62 a day), hit rate 0.358, chance 0.077, lift 4.62x
    - 30d: 1712 calls (57 a day), hit rate 0.326, chance 0.081, lift 4.02x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.393; 0.35: 113, 0.465; 0.40: 82, 0.516; 0.45: 60, 0.557; 0.50: 43, 0.592; 0.55: 27, 0.620; 0.60: 13, 0.630; 0.65: 3, 0.660; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.320; 0.35: 22, 0.351; 0.40: 5, 0.361; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.277 | 3.60% | 0.900 | 0.450 | 0.248 | 0.567 | 0.469 |
| 6h | 14.457 | 2.63% | 0.900 | 0.478 | 0.249 | 0.554 | 0.355 |
| 24h | 20.541 | 2.85% | 0.903 | 0.503 | 0.250 | 0.507 | 0.541 |
| 7d | 17.516 | 2.56% | 0.899 | 0.500 | 0.250 | 0.509 | 0.520 |
| 30d | 23.964 | 3.43% | 0.900 | 0.500 | 0.250 | 0.514 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.886 | 16.640 | 16.239 | 16.284 | 16.876 | 16.109 | 16.204 | 16.246 | 16.244 | 16.277 |
| 6h | 14.847 | 14.527 | 14.436 | 14.513 | 14.589 | 14.479 | 14.510 | 14.450 | 14.439 | 14.457 |
| 24h | 21.143 | 20.682 | 20.654 | 20.568 | 21.015 | 20.827 | 20.543 | 20.562 | 20.514 | 20.541 |
| 7d | 17.977 | 17.675 | 17.647 | 17.540 | 17.954 | 17.783 | 17.496 | 17.486 | 17.484 | 17.516 |
| 30d | 24.816 | 24.216 | 24.204 | 23.996 | 24.580 | 24.464 | 23.952 | 23.904 | 23.921 | 23.964 |

## Next candle

- candle starting 2026-12-31 10:04 UTC, last close 1630.43
- P(up) 0.4635, return quantiles (bp): {'05': -7.638, '10': -5.776, '25': -2.752, '40': -1.281, '50': -0.529, '60': 0.944, '75': 3.216, '90': 6.126, '95': 8.704}
- changepoint probability 0.0532, regime age 32.9 min
- agent weights: empirical 0.011, ewma 0.108, garch 0.157, har 0.213, bocpd 0.024, hmm 0.065, online_qr 0.206, lgbm 0.216

## Learning log

- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.94, 7.03, 19.84], current probabilities: [0.885, 0.109, 0.006]
- live generator: {'versions': 60, 'latest_effective': '2026-12-31 10:15 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.52, 'l_abs': 0.639, 'l_hi': 0.768, 'l_lo': 0.724, 'b05': 0.748, 'b25': 0.631, 'b75': 0.736, 'b95': 0.79}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.282, 2.347, 2.507, 2.541, 2.474, 2.843, 3.17, 2.65, 2.972, 3.062, 3.141, 3.085, 3.339, 3.533]}
- calibration offsets (in sigma): {'05': 0.0715, '10': 0.013, '25': 0.0075, '40': -0.068, '50': -0.125, '60': -0.072, '75': -0.0275, '90': -0.013, '95': 0.0485}
