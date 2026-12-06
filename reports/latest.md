# ETH-USD 60s candle generator - report

- generated: 2026-12-06 23:15 UTC
- last closed candle: 2026-12-06 23:15 UTC (staleness 0.7 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.536 in the last 7 days, -0.023 against the 7 before
- WIN RATE FALLING: colour_next 0.527 in the last 7 days, -0.014 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.501 (672) [0.478, 0.534] | 0.516 (2877) [0.502, 0.531] | 0.514 (9111) [0.504, 0.523] | 0.515 (6139) [0.503, 0.527] | 0.473 (93) | 0.500 | flat -0.002 (noise 0.027) |
| colour_clear | 0.544 (744) | 0.536 (5424) [0.528, 0.545] | 0.548 (23615) [0.542, 0.554] | 0.529 (74662) [0.524, 0.534] | 0.544 (50424) [0.540, 0.548] | 0.531 (725) | 0.500 | down -0.023 (noise 0.010) |
| colour_confident | 0.529 (68) | 0.548 (899) [0.526, 0.567] | 0.563 (4613) [0.552, 0.573] | 0.580 (9504) [0.572, 0.588] | 0.580 (9504) [0.572, 0.588] | 0.617 (81) | 0.500 | flat -0.021 (noise 0.021) |
| colour_next | 0.537 (1438) | 0.527 (10046) [0.522, 0.533] | 0.534 (42978) [0.530, 0.538] | 0.521 (135873) [0.518, 0.524] | 0.531 (91524) [0.528, 0.534] | 0.518 (1390) | 0.500 | down -0.014 (noise 0.007) |
| colour_path | 0.505 (20132) | 0.505 (140644) [0.503, 0.506] | 0.502 (601692) [0.501, 0.504] | 0.501 (1902222) [0.501, 0.502] | 0.502 (1281336) [0.501, 0.503] | 0.500 (19460) | 0.500 | flat +0.004 (noise 0.002) |
| colour_strong | 0.667 (6) | 0.627 (228) [0.581, 0.658] | 0.592 (1258) [0.569, 0.615] | 0.612 (2541) [0.596, 0.626] | 0.612 (2541) [0.596, 0.626] | 0.800 (15) | 0.500 | up +0.082 (noise 0.040) |
| reversal_k13_next | 0.255 (51) | 0.314 (446) [0.276, 0.351] | 0.327 (1899) [0.309, 0.345] | 0.317 (6161) [0.308, 0.326] | 0.326 (4056) [0.316, 0.337] | 0.238 (63) | 0.078 | flat -0.030 (noise 0.035) |
| reversal_k13_now | 0.562 (64) | 0.565 (372) [0.513, 0.613] | 0.580 (1556) [0.557, 0.603] | 0.575 (4919) [0.563, 0.587] | 0.573 (3447) [0.557, 0.587] | 0.526 (57) | 0.078 | flat -0.037 (noise 0.044) |
| reversal_k3_next | 0.611 (95) | 0.644 (582) [0.611, 0.678] | 0.615 (2585) [0.599, 0.632] | 0.596 (8388) [0.587, 0.604] | 0.599 (5948) [0.589, 0.609] | 0.579 (126) | 0.295 | flat +0.032 (noise 0.027) |
| reversal_k3_now | 0.941 (84) | 0.943 (420) [0.914, 0.968] | 0.933 (1746) [0.924, 0.941] | 0.935 (5475) [0.930, 0.940] | 0.932 (3712) [0.926, 0.939] | 0.927 (82) | 0.294 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.488 (41) | 0.478 (521) [0.449, 0.519] | 0.492 (1849) [0.471, 0.515] | 0.486 (6969) [0.476, 0.496] | 0.483 (4979) [0.470, 0.496] | 0.547 (53) | 0.187 | flat -0.018 (noise 0.034) |
| reversal_k5_now | 0.892 (65) | 0.827 (347) [0.793, 0.861] | 0.798 (1724) [0.779, 0.816] | 0.818 (5189) [0.809, 0.827] | 0.809 (3578) [0.799, 0.819] | 0.855 (55) | 0.188 | flat -0.005 (noise 0.027) |
| reversal_k8_next | 0.364 (66) | 0.399 (484) [0.371, 0.434] | 0.410 (2134) [0.392, 0.428] | 0.399 (7304) [0.390, 0.409] | 0.400 (5198) [0.389, 0.412] | 0.371 (62) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.691 (55) | 0.720 (375) [0.681, 0.765] | 0.687 (1690) [0.668, 0.706] | 0.696 (5064) [0.685, 0.707] | 0.688 (3477) [0.675, 0.702] | 0.722 (54) | 0.122 | flat +0.029 (noise 0.035) |
| overall | 0.510 (22187) | 0.508 (154909) [0.506, 0.510] | 0.507 (662730) [0.506, 0.508] | 0.505 (2096675) [0.504, 0.505] | 0.506 (1413394) [0.505, 0.507] | 0.504 (21495) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08576, 0.1246] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5274, 'levels': [{'threshold': 0.08576, 'calls_per_day': 140.7, 'win_rate': 0.5486}, {'threshold': 0.1246, 'calls_per_day': 34.8, 'win_rate': 0.6148}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42975, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15345 | 0.369 | 0.533 (15192) | 0.562 (2063) | 0.747 (2526) |
| volatility: normal | 15345 | 0.384 | 0.533 (15298) | 0.564 (1583) | 0.770 (2358) |
| volatility: wild | 15345 | 0.390 | 0.532 (15312) | 0.567 (1136) | 0.750 (2289) |
| session: Asia 00-08 | 15360 | 0.378 | 0.527 (15274) | 0.548 (1725) | 0.759 (2324) |
| session: Europe 08-13 | 9600 | 0.376 | 0.535 (9539) | 0.581 (1090) | 0.775 (1546) |
| session: US 13-21 | 15360 | 0.388 | 0.537 (15297) | 0.597 (1347) | 0.739 (2396) |
| session: late 21-24 | 5715 | 0.377 | 0.531 (5692) | 0.505 (620) | 0.756 (907) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.375 | 0.388 | 0.262 | 0.262 | 0.550 | 0.240 | 0.510 | 1.549 |
| 6h | 360 | 0.367 | 0.370 | 0.291 | 0.318 | 0.511 | 0.245 | 0.490 | 1.187 |
| 24h | 1440 | 0.376 | 0.371 | 0.295 | 0.330 | 0.520 | 0.259 | 0.493 | 1.206 |
| 7d | 10080 | 0.381 | 0.379 | 0.300 | 0.335 | 0.525 | 0.261 | 0.501 | 1.265 |
| 30d | 43200 | 0.380 | 0.374 | 0.293 | 0.327 | 0.533 | 0.268 | 0.493 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.375 / 0.550 / 0.850; 2: 0.351 / 0.450 / 0.833; 3: 0.374 / 0.583 / 0.783; 4: 0.342 / 0.467 / 0.750; 5: 0.360 / 0.483 / 0.783; 6: 0.343 / 0.383 / 0.633; 7: 0.357 / 0.533 / 0.733; 8: 0.343 / 0.517 / 1.000; 9: 0.346 / 0.500 / 1.000; 10: 0.360 / 0.483 / 0.800; 11: 0.368 / 0.583 / 0.767; 12: 0.332 / 0.467 / 1.000; 13: 0.358 / 0.600 / 1.000; 14: 0.325 / 0.417 / 1.000; 15: 0.330 / 0.450 / 1.000
- 6h: 1: 0.367 / 0.511 / 0.889; 2: 0.363 / 0.483 / 0.833; 3: 0.369 / 0.534 / 0.856; 4: 0.358 / 0.480 / 0.872; 5: 0.365 / 0.514 / 0.897; 6: 0.356 / 0.472 / 0.839; 7: 0.359 / 0.517 / 0.850; 8: 0.358 / 0.525 / 0.997; 9: 0.368 / 0.517 / 1.000; 10: 0.358 / 0.483 / 0.894; 11: 0.355 / 0.478 / 0.897; 12: 0.361 / 0.528 / 1.000; 13: 0.369 / 0.556 / 1.000; 14: 0.355 / 0.486 / 1.000; 15: 0.357 / 0.492 / 1.000
- 24h: 1: 0.376 / 0.520 / 0.897; 2: 0.361 / 0.484 / 0.892; 3: 0.367 / 0.507 / 0.956; 4: 0.361 / 0.489 / 0.962; 5: 0.363 / 0.498 / 0.971; 6: 0.358 / 0.495 / 0.891; 7: 0.362 / 0.518 / 0.889; 8: 0.363 / 0.511 / 0.999; 9: 0.365 / 0.508 / 1.000; 10: 0.356 / 0.490 / 0.898; 11: 0.357 / 0.511 / 0.901; 12: 0.361 / 0.506 / 1.000; 13: 0.363 / 0.511 / 1.000; 14: 0.356 / 0.486 / 1.000; 15: 0.360 / 0.493 / 1.000
- 7d: 1: 0.381 / 0.525 / 0.893; 2: 0.370 / 0.502 / 0.900; 3: 0.371 / 0.504 / 0.901; 4: 0.370 / 0.506 / 0.900; 5: 0.369 / 0.499 / 0.900; 6: 0.365 / 0.491 / 0.899; 7: 0.365 / 0.497 / 0.899; 8: 0.366 / 0.502 / 0.900; 9: 0.368 / 0.508 / 0.890; 10: 0.367 / 0.505 / 0.901; 11: 0.367 / 0.509 / 0.901; 12: 0.366 / 0.507 / 0.889; 13: 0.368 / 0.512 / 0.893; 14: 0.367 / 0.511 / 0.893; 15: 0.365 / 0.499 / 0.891
- 30d: 1: 0.380 / 0.533 / 0.898; 2: 0.365 / 0.491 / 0.900; 3: 0.369 / 0.512 / 0.900; 4: 0.365 / 0.498 / 0.900; 5: 0.367 / 0.503 / 0.900; 6: 0.363 / 0.496 / 0.900; 7: 0.364 / 0.503 / 0.900; 8: 0.365 / 0.507 / 0.900; 9: 0.363 / 0.501 / 0.898; 10: 0.364 / 0.506 / 0.900; 11: 0.364 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.897; 13: 0.362 / 0.502 / 0.898; 14: 0.362 / 0.504 / 0.899; 15: 0.361 / 0.499 / 0.897

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.067 (body 0.037, range 0.097); 'price stays where it was' would score 0.062; colour right 0.517; typical miss of the close 23.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.097 (body 0.061, range 0.133); 'price stays where it was' would score 0.089; colour right 0.550; typical miss of the close 17.5 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.101 (body 0.065, range 0.137); 'price stays where it was' would score 0.111; colour right 0.517; typical miss of the close 24.0 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.109 (body 0.068, range 0.149); 'price stays where it was' would score 0.128; colour right 0.509; typical miss of the close 21.6 bp; chain ended on the right side 0.497 of 672 chains; n=10080
- 30d: match 0.124 (body 0.081, range 0.167); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 13.4 bp; chain ended on the right side 0.516 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.0; 2: 0.202 / 8.1; 3: 0.167 / 10.1; 4: 0.134 / 10.8; 5: 0.118 / 11.9; 6: 0.116 / 13.1; 7: 0.111 / 13.5; 8: 0.102 / 14.8; 9: 0.088 / 15.6; 10: 0.085 / 16.4; 11: 0.083 / 16.9; 12: 0.079 / 17.2; 13: 0.073 / 18.1; 14: 0.068 / 18.3; 15: 0.065 / 18.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 181149, probability skill vs chance 0.2386, widened contest next: False
  - now: threshold 0.8178, hit rate recent 0.9343 / long run 0.9339
    - 6h: 21 calls (85 a day), hit rate 0.952, chance 0.290, naive rule 0.491, lift 3.28x
    - 24h: 82 calls (82 a day), hit rate 0.927, chance 0.303, naive rule 0.532, lift 3.06x
    - 7d: 448 calls (64 a day), hit rate 0.933, chance 0.295, naive rule 0.512, lift 3.16x
    - 30d: 1770 calls (59 a day), hit rate 0.933, chance 0.296, naive rule 0.513, lift 3.15x
  - next: threshold 0.5513, hit rate recent 0.611 / long run 0.6235
    - 6h: 36 calls (146 a day), hit rate 0.583, chance 0.290, lift 2.01x
    - 24h: 127 calls (127 a day), hit rate 0.583, chance 0.303, lift 1.92x
    - 7d: 644 calls (92 a day), hit rate 0.634, chance 0.295, lift 2.15x
    - 30d: 2671 calls (89 a day), hit rate 0.613, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.533; 0.40: 492, 0.567; 0.45: 434, 0.622; 0.50: 380, 0.672; 0.55: 333, 0.718; 0.60: 283, 0.764; 0.65: 235, 0.795; 0.70: 185, 0.828; 0.75: 145, 0.865; 0.80: 96, 0.904; 0.85: 38, 0.948; 0.90: 2, 0.929
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.439; 0.35: 489, 0.478; 0.40: 384, 0.520; 0.45: 294, 0.554; 0.50: 194, 0.580; 0.55: 80, 0.609; 0.60: 10, 0.659; 0.65: 1, 0.647
- **K=5**: model 1795824000, labels learned 181147, probability skill vs chance 0.214, widened contest next: False
  - now: threshold 0.6833, hit rate recent 0.8535 / long run 0.8212
    - 6h: 18 calls (73 a day), hit rate 0.778, chance 0.207, naive rule 0.428, lift 3.76x
    - 24h: 55 calls (55 a day), hit rate 0.855, chance 0.194, naive rule 0.437, lift 4.41x
    - 7d: 367 calls (52 a day), hit rate 0.826, chance 0.186, naive rule 0.417, lift 4.44x
    - 30d: 1723 calls (57 a day), hit rate 0.798, chance 0.190, naive rule 0.423, lift 4.21x
  - next: threshold 0.453, hit rate recent 0.5228 / long run 0.4899
    - 6h: 19 calls (78 a day), hit rate 0.526, chance 0.207, lift 2.55x
    - 24h: 53 calls (53 a day), hit rate 0.547, chance 0.194, lift 2.83x
    - 7d: 485 calls (69 a day), hit rate 0.482, chance 0.186, lift 2.59x
    - 30d: 1866 calls (62 a day), hit rate 0.493, chance 0.190, lift 2.60x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 372, 0.472; 0.40: 302, 0.538; 0.45: 241, 0.601; 0.50: 189, 0.646; 0.55: 148, 0.681; 0.60: 116, 0.727; 0.65: 86, 0.765; 0.70: 55, 0.808; 0.75: 25, 0.839; 0.80: 3, 0.864
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.400; 0.35: 247, 0.432; 0.40: 158, 0.459; 0.45: 62, 0.496; 0.50: 10, 0.580; 0.55: 1, 0.542
- **K=8**: model 1796515200, labels learned 181144, probability skill vs chance 0.1958, widened contest next: True
  - now: threshold 0.5921, hit rate recent 0.7228 / long run 0.7018
    - 6h: 15 calls (62 a day), hit rate 0.800, chance 0.120, naive rule 0.315, lift 6.67x
    - 24h: 54 calls (54 a day), hit rate 0.722, chance 0.120, naive rule 0.344, lift 6.04x
    - 7d: 386 calls (55 a day), hit rate 0.710, chance 0.122, naive rule 0.352, lift 5.80x
    - 30d: 1689 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.358, lift 5.53x
  - next: threshold 0.3708, hit rate recent 0.3616 / long run 0.3988
    - 6h: 17 calls (70 a day), hit rate 0.294, chance 0.120, lift 2.45x
    - 24h: 62 calls (62 a day), hit rate 0.371, chance 0.120, lift 3.10x
    - 7d: 478 calls (68 a day), hit rate 0.387, chance 0.122, lift 3.16x
    - 30d: 2148 calls (72 a day), hit rate 0.408, chance 0.124, lift 3.28x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 271, 0.416; 0.35: 216, 0.474; 0.40: 166, 0.527; 0.45: 121, 0.575; 0.50: 91, 0.623; 0.55: 69, 0.664; 0.60: 47, 0.713; 0.65: 26, 0.764; 0.70: 9, 0.804; 0.75: 0, 0.769
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.369; 0.35: 91, 0.398; 0.40: 38, 0.433; 0.45: 10, 0.486; 0.50: 2, 0.608; 0.55: 0, 0.333
- **K=13**: model 1796515200, labels learned 181139, probability skill vs chance 0.1704, widened contest next: True
  - now: threshold 0.4774, hit rate recent 0.5294 / long run 0.5686
    - 6h: 15 calls (63 a day), hit rate 0.533, chance 0.083, naive rule 0.280, lift 6.46x
    - 24h: 57 calls (58 a day), hit rate 0.526, chance 0.079, naive rule 0.296, lift 6.67x
    - 7d: 385 calls (55 a day), hit rate 0.543, chance 0.078, naive rule 0.296, lift 6.98x
    - 30d: 1567 calls (52 a day), hit rate 0.576, chance 0.080, naive rule 0.307, lift 7.20x
  - next: threshold 0.3017, hit rate recent 0.247 / long run 0.3118
    - 6h: 14 calls (58 a day), hit rate 0.143, chance 0.083, lift 1.73x
    - 24h: 63 calls (64 a day), hit rate 0.238, chance 0.079, lift 3.02x
    - 7d: 454 calls (65 a day), hit rate 0.289, chance 0.078, lift 3.71x
    - 30d: 1911 calls (64 a day), hit rate 0.323, chance 0.080, lift 4.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 153, 0.410; 0.35: 110, 0.465; 0.40: 77, 0.520; 0.45: 54, 0.574; 0.50: 38, 0.604; 0.55: 23, 0.639; 0.60: 10, 0.646; 0.65: 1, 0.488
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 60, 0.333; 0.35: 18, 0.377; 0.40: 3, 0.405

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 31.673 | 0.42% | 0.850 | 0.550 | 0.247 | 0.583 | 0.442 |
| 6h | 26.041 | 2.62% | 0.889 | 0.511 | 0.250 | 0.522 | 0.346 |
| 24h | 32.508 | 4.10% | 0.899 | 0.508 | 0.250 | 0.515 | 0.425 |
| 7d | 34.247 | 4.74% | 0.898 | 0.500 | 0.250 | 0.514 | 0.737 |
| 30d | 24.280 | 4.77% | 0.900 | 0.500 | 0.250 | 0.511 | 0.724 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 31.805 | 32.017 | 32.131 | 31.247 | 32.774 | 32.189 | 31.561 | 31.881 | 31.593 | 31.673 |
| 6h | 26.743 | 26.177 | 26.315 | 26.010 | 26.939 | 26.960 | 26.008 | 25.978 | 25.996 | 26.041 |
| 24h | 33.898 | 32.754 | 32.916 | 32.605 | 33.534 | 33.412 | 32.446 | 32.408 | 32.459 | 32.508 |
| 7d | 35.952 | 34.638 | 34.581 | 34.281 | 34.999 | 35.171 | 34.215 | 34.171 | 34.179 | 34.247 |
| 30d | 25.496 | 24.535 | 24.477 | 24.335 | 24.837 | 24.756 | 24.259 | 24.224 | 24.238 | 24.280 |

## Next candle

- candle starting 2026-12-06 23:15 UTC, last close 1435.67
- P(up) 0.4611, return quantiles (bp): {'05': -20.134, '10': -15.501, '25': -7.748, '40': -3.13, '50': -1.085, '60': 1.757, '75': 6.649, '90': 15.738, '95': 21.485}
- changepoint probability 0.0622, regime age 54.2 min
- agent weights: empirical 0.016, ewma 0.115, garch 0.073, har 0.226, bocpd 0.011, hmm 0.017, online_qr 0.260, lgbm 0.282

## Learning log

- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- 2026-12-06 12:00 UTC: {"garch": {"alpha": 0.0952, "beta": 0.9005}, "hmm": {"sd_bp": [5.75, 14.31, 49.58], "stay": [0.97, 0.968, 0.886]}}
- HMM volatility states (sd, bp per minute): [5.75, 14.31, 49.58], current probabilities: [0.217, 0.775, 0.008]
- live generator: {'versions': 60, 'latest_effective': '2026-12-06 23:25 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.373, 'l_abs': 0.739, 'l_hi': 0.77, 'l_lo': 0.753, 'b05': 0.795, 'b25': 0.759, 'b75': 0.583, 'b95': 0.772}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.4]], 'cone_width': [1.766, 2.041, 2.224, 2.209, 3.209, 3.271, 3.299, 28.067, 3.032, 3.317, 44.901, 21.041, 19.797, 34.537]}
- calibration offsets (in sigma): {'05': 0.107, '10': 0.054, '25': 0.035, '40': -0.004, '50': -0.06, '60': -0.066, '75': -0.065, '90': 0.006, '95': 0.003}
