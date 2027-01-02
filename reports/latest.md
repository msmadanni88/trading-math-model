# ETH-USD 60s candle generator - report

- generated: 2027-01-02 00:45 UTC
- last closed candle: 2027-01-02 00:45 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.504 (670) [0.490, 0.518] | 0.495 (2869) [0.484, 0.507] | 0.509 (11692) [0.502, 0.518] | 0.508 (8720) [0.499, 0.518] | 0.000 (3) | 0.500 | flat +0.026 (noise 0.027) |
| colour_clear | 0.535 (751) | 0.544 (5422) [0.535, 0.553] | 0.540 (22987) [0.536, 0.545] | 0.532 (95353) [0.528, 0.536] | 0.544 (71115) [0.541, 0.547] | 0.400 (25) | 0.500 | flat +0.011 (noise 0.010) |
| colour_confident | 0.537 (160) | 0.602 (1572) [0.583, 0.618] | 0.592 (4533) [0.579, 0.605] | 0.586 (13742) [0.579, 0.593] | 0.586 (13742) [0.579, 0.593] | 1.000 (2) | 0.500 | flat -0.002 (noise 0.020) |
| colour_next | 0.510 (1428) | 0.532 (10026) [0.523, 0.541] | 0.530 (42891) [0.527, 0.534] | 0.523 (174454) [0.520, 0.526] | 0.531 (130105) [0.529, 0.533] | 0.378 (45) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.499 (19992) | 0.503 (140364) [0.501, 0.506] | 0.502 (600397) [0.500, 0.503] | 0.501 (2442279) [0.501, 0.502] | 0.502 (1821393) [0.501, 0.502] | 0.489 (630) | 0.500 | flat +0.003 (noise 0.002) |
| colour_strong | 0.545 (44) | 0.635 (524) [0.608, 0.655] | 0.623 (1240) [0.604, 0.641] | 0.616 (3716) [0.604, 0.628] | 0.616 (3716) [0.604, 0.628] | - | 0.500 | flat -0.007 (noise 0.041) |
| reversal_k13_next | 0.319 (69) | 0.333 (471) [0.290, 0.372] | 0.322 (1706) [0.302, 0.343] | 0.319 (7695) [0.311, 0.328] | 0.326 (5590) [0.317, 0.336] | 0.000 (2) | 0.079 | flat -0.014 (noise 0.037) |
| reversal_k13_now | 0.537 (54) | 0.577 (369) [0.547, 0.613] | 0.574 (1555) [0.551, 0.597] | 0.577 (6300) [0.567, 0.587] | 0.576 (4828) [0.564, 0.588] | 0.000 (2) | 0.079 | flat -0.005 (noise 0.037) |
| reversal_k3_next | 0.649 (57) | 0.636 (434) [0.610, 0.662] | 0.624 (2855) [0.611, 0.637] | 0.602 (10970) [0.595, 0.609] | 0.606 (8530) [0.598, 0.614] | 0.000 (1) | 0.297 | flat -0.015 (noise 0.029) |
| reversal_k3_now | 0.958 (71) | 0.949 (469) [0.937, 0.960] | 0.937 (2032) [0.928, 0.946] | 0.936 (7304) [0.932, 0.941] | 0.935 (5541) [0.930, 0.940] | 0.750 (4) | 0.297 | flat +0.008 (noise 0.015) |
| reversal_k5_next | 0.667 (72) | 0.546 (502) [0.506, 0.584] | 0.494 (2655) [0.476, 0.514] | 0.489 (9430) [0.480, 0.498] | 0.488 (7440) [0.477, 0.498] | 0.000 (1) | 0.189 | flat +0.061 (noise 0.031) |
| reversal_k5_now | 0.794 (68) | 0.803 (397) [0.782, 0.822] | 0.825 (1732) [0.808, 0.841] | 0.820 (6758) [0.812, 0.827] | 0.814 (5147) [0.805, 0.823] | 0.333 (3) | 0.190 | flat -0.042 (noise 0.027) |
| reversal_k8_next | 0.434 (76) | 0.432 (467) [0.410, 0.456] | 0.408 (1998) [0.393, 0.425] | 0.402 (9091) [0.394, 0.410] | 0.404 (6985) [0.395, 0.413] | 1.000 (1) | 0.122 | flat +0.003 (noise 0.035) |
| reversal_k8_now | 0.597 (62) | 0.679 (396) [0.648, 0.709] | 0.710 (1595) [0.692, 0.729] | 0.700 (6489) [0.690, 0.710] | 0.695 (4902) [0.684, 0.706] | 0.500 (2) | 0.123 | flat -0.062 (noise 0.037) |
| overall | 0.503 (22045) | 0.508 (154565) [0.505, 0.510] | 0.506 (662285) [0.505, 0.508] | 0.505 (2692462) [0.504, 0.506] | 0.506 (2009181) [0.505, 0.507] | 0.477 (694) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09791, 0.1425] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5321, 'levels': [{'threshold': 0.09791, 'calls_per_day': 145.4, 'win_rate': 0.6227}, {'threshold': 0.1425, 'calls_per_day': 36.4, 'win_rate': 0.6094}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42890, 'rate': 0.5302}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14892 | 0.373 | 0.530 (14691) | 0.591 (2126) | 0.764 (2594) |
| volatility: normal | 14892 | 0.383 | 0.530 (14825) | 0.605 (1487) | 0.790 (2381) |
| volatility: wild | 14892 | 0.388 | 0.529 (14851) | 0.573 (1083) | 0.773 (2143) |
| session: Asia 00-08 | 14925 | 0.380 | 0.525 (14858) | 0.600 (1606) | 0.768 (2347) |
| session: Europe 08-13 | 9300 | 0.382 | 0.536 (9257) | 0.591 (1040) | 0.768 (1479) |
| session: US 13-21 | 14871 | 0.385 | 0.538 (14688) | 0.603 (1446) | 0.789 (2455) |
| session: late 21-24 | 5580 | 0.373 | 0.511 (5564) | 0.541 (604) | 0.768 (837) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.332 | 0.377 | 0.290 | 0.290 | 0.417 | 0.198 | 0.465 | 1.260 |
| 6h | 360 | 0.364 | 0.373 | 0.300 | 0.331 | 0.480 | 0.248 | 0.481 | 1.606 |
| 24h | 1440 | 0.364 | 0.365 | 0.278 | 0.298 | 0.506 | 0.257 | 0.471 | 1.195 |
| 7d | 10080 | 0.378 | 0.372 | 0.289 | 0.319 | 0.531 | 0.267 | 0.489 | 1.194 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.330 | 0.530 | 0.264 | 0.498 | 1.231 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.332 / 0.417 / 0.883; 2: 0.353 / 0.467 / 0.917; 3: 0.345 / 0.517 / 0.867; 4: 0.347 / 0.483 / 0.867; 5: 0.334 / 0.450 / 0.883; 6: 0.347 / 0.483 / 0.917; 7: 0.349 / 0.500 / 0.950; 8: 0.349 / 0.533 / 0.917; 9: 0.358 / 0.500 / 0.917; 10: 0.379 / 0.533 / 0.900; 11: 0.356 / 0.500 / 0.900; 12: 0.343 / 0.450 / 0.917; 13: 0.341 / 0.383 / 0.800; 14: 0.332 / 0.433 / 0.767; 15: 0.344 / 0.517 / 0.883
- 6h: 1: 0.364 / 0.480 / 0.883; 2: 0.358 / 0.489 / 0.903; 3: 0.357 / 0.483 / 0.850; 4: 0.356 / 0.506 / 0.858; 5: 0.354 / 0.464 / 0.836; 6: 0.364 / 0.534 / 0.850; 7: 0.356 / 0.508 / 0.869; 8: 0.354 / 0.500 / 0.856; 9: 0.352 / 0.497 / 0.836; 10: 0.355 / 0.483 / 0.822; 11: 0.350 / 0.494 / 0.831; 12: 0.351 / 0.475 / 0.811; 13: 0.359 / 0.503 / 0.797; 14: 0.348 / 0.447 / 0.769; 15: 0.356 / 0.497 / 0.811
- 24h: 1: 0.364 / 0.506 / 0.898; 2: 0.348 / 0.478 / 0.897; 3: 0.355 / 0.513 / 0.890; 4: 0.351 / 0.507 / 0.890; 5: 0.349 / 0.501 / 0.885; 6: 0.353 / 0.513 / 0.883; 7: 0.351 / 0.508 / 0.888; 8: 0.354 / 0.511 / 0.890; 9: 0.345 / 0.482 / 0.886; 10: 0.349 / 0.501 / 0.885; 11: 0.351 / 0.504 / 0.883; 12: 0.342 / 0.466 / 0.882; 13: 0.352 / 0.507 / 0.878; 14: 0.349 / 0.496 / 0.877; 15: 0.348 / 0.499 / 0.888
- 7d: 1: 0.378 / 0.531 / 0.897; 2: 0.360 / 0.488 / 0.900; 3: 0.367 / 0.512 / 0.899; 4: 0.360 / 0.492 / 0.900; 5: 0.363 / 0.503 / 0.899; 6: 0.363 / 0.505 / 0.900; 7: 0.362 / 0.503 / 0.900; 8: 0.364 / 0.517 / 0.900; 9: 0.360 / 0.503 / 0.899; 10: 0.359 / 0.500 / 0.899; 11: 0.361 / 0.507 / 0.899; 12: 0.360 / 0.502 / 0.899; 13: 0.360 / 0.507 / 0.899; 14: 0.361 / 0.507 / 0.898; 15: 0.358 / 0.500 / 0.900
- 30d: 1: 0.381 / 0.530 / 0.895; 2: 0.367 / 0.496 / 0.905; 3: 0.369 / 0.506 / 0.911; 4: 0.365 / 0.496 / 0.912; 5: 0.367 / 0.502 / 0.912; 6: 0.367 / 0.502 / 0.904; 7: 0.366 / 0.502 / 0.903; 8: 0.366 / 0.505 / 0.901; 9: 0.365 / 0.504 / 0.901; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.505 / 0.899; 12: 0.364 / 0.503 / 0.900; 13: 0.365 / 0.505 / 0.899; 14: 0.364 / 0.502 / 0.899; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.109 (body 0.065, range 0.152); 'price stays where it was' would score 0.157; colour right 0.533; typical miss of the close 24.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.107 (body 0.066, range 0.149); 'price stays where it was' would score 0.121; colour right 0.494; typical miss of the close 16.6 bp; chain ended on the right side 0.375 of 24 chains; n=360
- 24h: match 0.116 (body 0.076, range 0.156); 'price stays where it was' would score 0.111; colour right 0.499; typical miss of the close 10.3 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.125 (body 0.082, range 0.168); 'price stays where it was' would score 0.128; colour right 0.510; typical miss of the close 10.5 bp; chain ended on the right side 0.501 of 670 chains; n=10080
- 30d: match 0.122 (body 0.079, range 0.164); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 14.0 bp; chain ended on the right side 0.495 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.193 / 8.3; 3: 0.162 / 10.3; 4: 0.135 / 11.0; 5: 0.122 / 12.0; 6: 0.121 / 13.4; 7: 0.104 / 14.1; 8: 0.099 / 15.8; 9: 0.091 / 16.1; 10: 0.079 / 17.2; 11: 0.079 / 17.5; 12: 0.075 / 18.3; 13: 0.069 / 18.9; 14: 0.066 / 19.5; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 218679, probability skill vs chance 0.2318, widened contest next: False
  - now: threshold 0.8461, hit rate recent 0.9502 / long run 0.9433
    - 6h: 24 calls (97 a day), hit rate 0.917, chance 0.296, naive rule 0.500, lift 3.10x
    - 24h: 72 calls (72 a day), hit rate 0.944, chance 0.296, naive rule 0.529, lift 3.19x
    - 7d: 470 calls (67 a day), hit rate 0.947, chance 0.301, naive rule 0.522, lift 3.15x
    - 30d: 2034 calls (68 a day), hit rate 0.937, chance 0.304, naive rule 0.526, lift 3.09x
  - next: threshold 0.5952, hit rate recent 0.6177 / long run 0.6363
    - 6h: 13 calls (53 a day), hit rate 0.538, chance 0.296, lift 1.82x
    - 24h: 57 calls (57 a day), hit rate 0.632, chance 0.296, lift 2.14x
    - 7d: 434 calls (62 a day), hit rate 0.634, chance 0.301, lift 2.11x
    - 30d: 2852 calls (95 a day), hit rate 0.624, chance 0.304, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 537, 0.540; 0.40: 510, 0.563; 0.45: 461, 0.604; 0.50: 399, 0.659; 0.55: 345, 0.714; 0.60: 297, 0.760; 0.65: 247, 0.801; 0.70: 192, 0.840; 0.75: 142, 0.880; 0.80: 99, 0.917; 0.85: 53, 0.945; 0.90: 2, 0.955
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 614, 0.438; 0.35: 521, 0.479; 0.40: 433, 0.513; 0.45: 351, 0.545; 0.50: 263, 0.569; 0.55: 142, 0.606; 0.60: 39, 0.634; 0.65: 6, 0.701
- **K=5**: model 1798416000, labels learned 218677, probability skill vs chance 0.2227, widened contest next: True
  - now: threshold 0.7002, hit rate recent 0.7489 / long run 0.8168
    - 6h: 21 calls (86 a day), hit rate 0.619, chance 0.161, naive rule 0.378, lift 3.83x
    - 24h: 69 calls (69 a day), hit rate 0.768, chance 0.189, naive rule 0.435, lift 4.07x
    - 7d: 397 calls (57 a day), hit rate 0.798, chance 0.188, naive rule 0.431, lift 4.25x
    - 30d: 1733 calls (58 a day), hit rate 0.824, chance 0.193, naive rule 0.441, lift 4.26x
  - next: threshold 0.4723, hit rate recent 0.6111 / long run 0.5269
    - 6h: 17 calls (69 a day), hit rate 0.647, chance 0.161, lift 4.01x
    - 24h: 70 calls (70 a day), hit rate 0.657, chance 0.189, lift 3.48x
    - 7d: 502 calls (72 a day), hit rate 0.546, chance 0.188, lift 2.91x
    - 30d: 2654 calls (88 a day), hit rate 0.494, chance 0.193, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.475; 0.40: 315, 0.529; 0.45: 254, 0.591; 0.50: 195, 0.649; 0.55: 146, 0.704; 0.60: 114, 0.745; 0.65: 84, 0.781; 0.70: 56, 0.828; 0.75: 25, 0.859; 0.80: 2, 0.968
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 360, 0.398; 0.35: 272, 0.433; 0.40: 182, 0.468; 0.45: 91, 0.500; 0.50: 27, 0.553; 0.55: 4, 0.496; 0.60: 0, 0.571
- **K=8**: model 1798848000, labels learned 218674, probability skill vs chance 0.2053, widened contest next: True
  - now: threshold 0.5901, hit rate recent 0.6056 / long run 0.6989
    - 6h: 21 calls (86 a day), hit rate 0.429, chance 0.103, naive rule 0.295, lift 4.17x
    - 24h: 63 calls (63 a day), hit rate 0.587, chance 0.119, naive rule 0.350, lift 4.94x
    - 7d: 396 calls (57 a day), hit rate 0.679, chance 0.124, naive rule 0.365, lift 5.47x
    - 30d: 1595 calls (53 a day), hit rate 0.710, chance 0.127, naive rule 0.376, lift 5.60x
  - next: threshold 0.3845, hit rate recent 0.434 / long run 0.428
    - 6h: 15 calls (62 a day), hit rate 0.467, chance 0.103, lift 4.54x
    - 24h: 76 calls (77 a day), hit rate 0.434, chance 0.119, lift 3.65x
    - 7d: 466 calls (67 a day), hit rate 0.433, chance 0.124, lift 3.49x
    - 30d: 1997 calls (67 a day), hit rate 0.409, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.415; 0.35: 225, 0.469; 0.40: 166, 0.535; 0.45: 122, 0.589; 0.50: 91, 0.629; 0.55: 68, 0.673; 0.60: 47, 0.721; 0.65: 28, 0.750; 0.70: 11, 0.758; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.361; 0.35: 103, 0.392; 0.40: 36, 0.421; 0.45: 8, 0.455; 0.50: 1, 0.400
- **K=13**: model 1798416000, labels learned 218669, probability skill vs chance 0.171, widened contest next: True
  - now: threshold 0.4707, hit rate recent 0.5271 / long run 0.5765
    - 6h: 18 calls (75 a day), hit rate 0.389, chance 0.083, naive rule 0.275, lift 4.71x
    - 24h: 55 calls (56 a day), hit rate 0.509, chance 0.075, naive rule 0.286, lift 6.78x
    - 7d: 368 calls (53 a day), hit rate 0.576, chance 0.077, naive rule 0.303, lift 7.51x
    - 30d: 1556 calls (52 a day), hit rate 0.573, chance 0.081, naive rule 0.324, lift 7.07x
  - next: threshold 0.3072, hit rate recent 0.2695 / long run 0.3299
    - 6h: 15 calls (63 a day), hit rate 0.133, chance 0.083, lift 1.61x
    - 24h: 68 calls (69 a day), hit rate 0.324, chance 0.075, lift 4.31x
    - 7d: 472 calls (68 a day), hit rate 0.333, chance 0.077, lift 4.34x
    - 30d: 1707 calls (57 a day), hit rate 0.322, chance 0.081, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.392; 0.35: 114, 0.462; 0.40: 82, 0.515; 0.45: 60, 0.559; 0.50: 43, 0.589; 0.55: 27, 0.615; 0.60: 13, 0.625; 0.65: 3, 0.646
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.315; 0.35: 22, 0.349; 0.40: 6, 0.371; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 35.553 | 11.91% | 0.867 | 0.500 | 0.244 | 0.550 | 0.482 |
| 6h | 27.280 | 8.86% | 0.881 | 0.464 | 0.247 | 0.539 | 0.564 |
| 24h | 16.550 | 5.85% | 0.899 | 0.499 | 0.248 | 0.531 | 0.608 |
| 7d | 16.824 | 2.99% | 0.899 | 0.500 | 0.250 | 0.512 | 0.537 |
| 30d | 23.914 | 3.53% | 0.900 | 0.500 | 0.250 | 0.514 | 0.691 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 40.362 | 36.706 | 36.783 | 36.493 | 37.426 | 36.205 | 35.813 | 35.302 | 35.649 | 35.553 |
| 6h | 29.931 | 27.689 | 27.630 | 27.595 | 28.217 | 27.624 | 27.394 | 27.245 | 27.317 | 27.280 |
| 24h | 17.578 | 16.762 | 16.800 | 16.694 | 17.125 | 16.879 | 16.578 | 16.499 | 16.556 | 16.550 |
| 7d | 17.343 | 16.972 | 16.949 | 16.866 | 17.221 | 17.111 | 16.824 | 16.798 | 16.803 | 16.824 |
| 30d | 24.787 | 24.162 | 24.156 | 23.950 | 24.528 | 24.421 | 23.905 | 23.854 | 23.873 | 23.914 |

## Next candle

- candle starting 2027-01-02 00:45 UTC, last close 1528.79
- P(up) 0.4453, return quantiles (bp): {'05': -21.932, '10': -16.223, '25': -8.79, '40': -3.181, '50': -1.259, '60': 1.1, '75': 6.201, '90': 15.355, '95': 20.528}
- changepoint probability 0.0668, regime age 22.2 min
- agent weights: empirical 0.003, ewma 0.038, garch 0.046, har 0.084, bocpd 0.004, hmm 0.034, online_qr 0.251, lgbm 0.540

## Learning log

- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- 2027-01-01 12:00 UTC: {"garch": {"alpha": 0.066, "beta": 0.9149}, "hmm": {"sd_bp": [4.66, 8.1, 19.81], "stay": [0.973, 0.894, 0.694]}}
- 2027-01-02 00:00 UTC: {"garch": {"alpha": 0.0696, "beta": 0.9135}, "hmm": {"sd_bp": [4.64, 8.26, 22.03], "stay": [0.973, 0.899, 0.658]}, "lgbm": {"challenger_loss": 0.25089, "champion_loss": 0.25089, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48828, "challengers": 1, "chance_loss": 0.61349, "widened": false, "champion_loss": 0.48524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37771, "challengers": 3, "chance_loss": 0.49062, "widened": true, "champion_loss": 0.37735, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27907, "challengers": 3, "chance_loss": 0.3736, "widened": true, "champion_loss": 0.27912, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19798, "challengers": 3, "chance_loss": 0.26626, "widened": true, "champion_loss": 0.19717, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.64, 8.26, 22.03], current probabilities: [0.004, 0.804, 0.192]
- live generator: {'versions': 60, 'latest_effective': '2027-01-02 00:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.271, 'l_abs': 0.633, 'l_hi': 0.768, 'l_lo': 0.672, 'b05': 0.701, 'b25': 0.457, 'b75': 0.74, 'b95': 0.731}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [1.563, 2.39, 2.657, 3.424, 3.539, 3.466, 4.022, 4.819, 5.193, 5.457, 6.312, 6.99, 8.529, 6.959]}
- calibration offsets (in sigma): {'05': -0.048, '10': -0.056, '25': -0.09, '40': -0.054, '50': -0.1, '60': -0.116, '75': -0.09, '90': -0.024, '95': -0.062}
