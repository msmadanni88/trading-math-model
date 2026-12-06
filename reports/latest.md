# ETH-USD 60s candle generator - report

- generated: 2026-12-06 17:01 UTC
- last closed candle: 2026-12-06 17:01 UTC (staleness 0.9 min)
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
| chain_end_side | 0.510 (96) | 0.501 (672) [0.478, 0.534] | 0.516 (2877) [0.502, 0.531] | 0.514 (9111) [0.504, 0.523] | 0.515 (6139) [0.503, 0.527] | 0.412 (68) | 0.500 | flat -0.002 (noise 0.027) |
| colour_clear | 0.544 (744) | 0.536 (5424) [0.528, 0.545] | 0.548 (23615) [0.542, 0.554] | 0.529 (74662) [0.524, 0.534] | 0.544 (50424) [0.540, 0.548] | 0.538 (539) | 0.500 | down -0.023 (noise 0.010) |
| colour_confident | 0.529 (68) | 0.548 (899) [0.526, 0.567] | 0.563 (4613) [0.552, 0.573] | 0.580 (9504) [0.572, 0.588] | 0.580 (9504) [0.572, 0.588] | 0.600 (60) | 0.500 | flat -0.021 (noise 0.021) |
| colour_next | 0.537 (1438) | 0.527 (10046) [0.522, 0.533] | 0.534 (42978) [0.530, 0.538] | 0.521 (135873) [0.518, 0.524] | 0.531 (91524) [0.528, 0.534] | 0.523 (1018) | 0.500 | down -0.014 (noise 0.007) |
| colour_path | 0.505 (20132) | 0.505 (140644) [0.503, 0.506] | 0.502 (601692) [0.501, 0.504] | 0.501 (1902222) [0.501, 0.502] | 0.502 (1281336) [0.501, 0.503] | 0.500 (14252) | 0.500 | flat +0.004 (noise 0.002) |
| colour_strong | 0.667 (6) | 0.627 (228) [0.581, 0.658] | 0.592 (1258) [0.569, 0.615] | 0.612 (2541) [0.596, 0.626] | 0.612 (2541) [0.596, 0.626] | 0.800 (10) | 0.500 | up +0.082 (noise 0.040) |
| reversal_k13_next | 0.255 (51) | 0.314 (446) [0.276, 0.351] | 0.327 (1899) [0.309, 0.345] | 0.317 (6161) [0.308, 0.326] | 0.326 (4056) [0.316, 0.337] | 0.265 (49) | 0.078 | flat -0.030 (noise 0.035) |
| reversal_k13_now | 0.562 (64) | 0.565 (372) [0.513, 0.613] | 0.580 (1556) [0.557, 0.603] | 0.575 (4919) [0.563, 0.587] | 0.573 (3447) [0.557, 0.587] | 0.537 (41) | 0.078 | flat -0.037 (noise 0.044) |
| reversal_k3_next | 0.611 (95) | 0.644 (582) [0.611, 0.678] | 0.615 (2585) [0.599, 0.632] | 0.596 (8388) [0.587, 0.604] | 0.599 (5948) [0.589, 0.609] | 0.580 (88) | 0.295 | flat +0.032 (noise 0.027) |
| reversal_k3_now | 0.941 (84) | 0.943 (420) [0.914, 0.968] | 0.933 (1746) [0.924, 0.941] | 0.935 (5475) [0.930, 0.940] | 0.932 (3712) [0.926, 0.939] | 0.918 (61) | 0.294 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.488 (41) | 0.478 (521) [0.449, 0.519] | 0.492 (1849) [0.471, 0.515] | 0.486 (6969) [0.476, 0.496] | 0.483 (4979) [0.470, 0.496] | 0.545 (33) | 0.187 | flat -0.018 (noise 0.034) |
| reversal_k5_now | 0.892 (65) | 0.827 (347) [0.793, 0.861] | 0.798 (1724) [0.779, 0.816] | 0.818 (5189) [0.809, 0.827] | 0.809 (3578) [0.799, 0.819] | 0.892 (37) | 0.188 | flat -0.005 (noise 0.027) |
| reversal_k8_next | 0.364 (66) | 0.399 (484) [0.371, 0.434] | 0.410 (2134) [0.392, 0.428] | 0.399 (7304) [0.390, 0.409] | 0.400 (5198) [0.389, 0.412] | 0.386 (44) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.691 (55) | 0.720 (375) [0.681, 0.765] | 0.687 (1690) [0.668, 0.706] | 0.696 (5064) [0.685, 0.707] | 0.688 (3477) [0.675, 0.702] | 0.692 (39) | 0.122 | flat +0.029 (noise 0.035) |
| overall | 0.510 (22187) | 0.508 (154909) [0.506, 0.510] | 0.507 (662730) [0.506, 0.508] | 0.505 (2096675) [0.504, 0.505] | 0.506 (1413394) [0.505, 0.507] | 0.503 (15730) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08626, 0.1255] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5269, 'levels': [{'threshold': 0.08626, 'calls_per_day': 140.9, 'win_rate': 0.549}, {'threshold': 0.1255, 'calls_per_day': 34.8, 'win_rate': 0.6107}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42975, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15221 | 0.368 | 0.534 (15069) | 0.564 (2046) | 0.747 (2513) |
| volatility: normal | 15220 | 0.385 | 0.533 (15173) | 0.560 (1581) | 0.768 (2348) |
| volatility: wild | 15220 | 0.390 | 0.532 (15188) | 0.566 (1134) | 0.752 (2242) |
| session: Asia 00-08 | 15360 | 0.378 | 0.527 (15274) | 0.548 (1725) | 0.759 (2324) |
| session: Europe 08-13 | 9600 | 0.376 | 0.535 (9539) | 0.581 (1090) | 0.775 (1546) |
| session: US 13-21 | 15121 | 0.389 | 0.538 (15059) | 0.595 (1334) | 0.739 (2352) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5558) | 0.506 (612) | 0.755 (881) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.398 | 0.375 | 0.308 | 0.308 | 0.517 | 0.283 | 0.512 | 1.354 |
| 6h | 360 | 0.389 | 0.379 | 0.292 | 0.329 | 0.525 | 0.270 | 0.509 | 1.170 |
| 24h | 1440 | 0.382 | 0.372 | 0.294 | 0.334 | 0.525 | 0.269 | 0.495 | 1.159 |
| 7d | 10080 | 0.382 | 0.379 | 0.300 | 0.334 | 0.527 | 0.263 | 0.501 | 1.280 |
| 30d | 43200 | 0.380 | 0.374 | 0.294 | 0.327 | 0.533 | 0.268 | 0.493 | 1.229 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.398 / 0.517 / 0.933; 2: 0.385 / 0.550 / 0.917; 3: 0.372 / 0.533 / 0.950; 4: 0.386 / 0.600 / 0.983; 5: 0.352 / 0.450 / 1.000; 6: 0.385 / 0.517 / 0.983; 7: 0.361 / 0.467 / 1.000; 8: 0.393 / 0.550 / 1.000; 9: 0.356 / 0.467 / 1.000; 10: 0.372 / 0.483 / 0.917; 11: 0.385 / 0.550 / 0.883; 12: 0.362 / 0.483 / 1.000; 13: 0.378 / 0.550 / 1.000; 14: 0.328 / 0.383 / 1.000; 15: 0.379 / 0.567 / 1.000
- 6h: 1: 0.389 / 0.525 / 0.914; 2: 0.369 / 0.514 / 0.961; 3: 0.382 / 0.531 / 0.975; 4: 0.376 / 0.520 / 0.978; 5: 0.374 / 0.517 / 0.986; 6: 0.355 / 0.475 / 0.961; 7: 0.374 / 0.522 / 0.964; 8: 0.368 / 0.497 / 1.000; 9: 0.374 / 0.528 / 1.000; 10: 0.355 / 0.489 / 0.928; 11: 0.357 / 0.528 / 0.911; 12: 0.364 / 0.492 / 1.000; 13: 0.366 / 0.511 / 1.000; 14: 0.356 / 0.483 / 1.000; 15: 0.367 / 0.520 / 1.000
- 24h: 1: 0.382 / 0.525 / 0.900; 2: 0.367 / 0.500 / 0.911; 3: 0.366 / 0.490 / 0.992; 4: 0.364 / 0.491 / 0.994; 5: 0.365 / 0.494 / 0.997; 6: 0.364 / 0.502 / 0.917; 7: 0.366 / 0.514 / 0.915; 8: 0.365 / 0.499 / 1.000; 9: 0.364 / 0.502 / 1.000; 10: 0.360 / 0.495 / 0.910; 11: 0.361 / 0.515 / 0.913; 12: 0.362 / 0.495 / 1.000; 13: 0.365 / 0.505 / 1.000; 14: 0.361 / 0.494 / 1.000; 15: 0.365 / 0.496 / 1.000
- 7d: 1: 0.382 / 0.527 / 0.894; 2: 0.370 / 0.501 / 0.900; 3: 0.371 / 0.505 / 0.899; 4: 0.370 / 0.506 / 0.899; 5: 0.369 / 0.500 / 0.899; 6: 0.365 / 0.490 / 0.900; 7: 0.365 / 0.497 / 0.900; 8: 0.367 / 0.505 / 0.895; 9: 0.368 / 0.508 / 0.886; 10: 0.367 / 0.506 / 0.902; 11: 0.368 / 0.512 / 0.902; 12: 0.366 / 0.509 / 0.886; 13: 0.367 / 0.512 / 0.890; 14: 0.367 / 0.511 / 0.890; 15: 0.365 / 0.500 / 0.887
- 30d: 1: 0.380 / 0.533 / 0.898; 2: 0.365 / 0.491 / 0.900; 3: 0.369 / 0.512 / 0.900; 4: 0.365 / 0.498 / 0.900; 5: 0.367 / 0.503 / 0.900; 6: 0.363 / 0.496 / 0.901; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.507 / 0.899; 9: 0.363 / 0.501 / 0.896; 10: 0.364 / 0.506 / 0.900; 11: 0.364 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.896; 13: 0.362 / 0.501 / 0.897; 14: 0.362 / 0.504 / 0.897; 15: 0.361 / 0.499 / 0.897

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.094 (body 0.077, range 0.111); 'price stays where it was' would score 0.148; colour right 0.500; typical miss of the close 28.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.103 (body 0.066, range 0.140); 'price stays where it was' would score 0.112; colour right 0.520; typical miss of the close 27.5 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.106 (body 0.070, range 0.141); 'price stays where it was' would score 0.119; colour right 0.511; typical miss of the close 29.2 bp; chain ended on the right side 0.406 of 96 chains; n=1440
- 7d: match 0.111 (body 0.070, range 0.152); 'price stays where it was' would score 0.130; colour right 0.509; typical miss of the close 21.4 bp; chain ended on the right side 0.494 of 672 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.168); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.2 bp; chain ended on the right side 0.514 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.0; 2: 0.202 / 8.0; 3: 0.167 / 10.0; 4: 0.135 / 10.7; 5: 0.119 / 11.8; 6: 0.117 / 12.9; 7: 0.111 / 13.4; 8: 0.103 / 14.6; 9: 0.088 / 15.5; 10: 0.085 / 16.2; 11: 0.084 / 16.9; 12: 0.079 / 17.1; 13: 0.073 / 18.0; 14: 0.068 / 18.2; 15: 0.065 / 18.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 180775, probability skill vs chance 0.2378, widened contest next: False
  - now: threshold 0.8173, hit rate recent 0.929 / long run 0.9332
    - 6h: 18 calls (73 a day), hit rate 0.944, chance 0.321, naive rule 0.567, lift 2.94x
    - 24h: 81 calls (81 a day), hit rate 0.926, chance 0.306, naive rule 0.543, lift 3.03x
    - 7d: 444 calls (63 a day), hit rate 0.935, chance 0.296, naive rule 0.517, lift 3.16x
    - 30d: 1761 calls (59 a day), hit rate 0.933, chance 0.296, naive rule 0.513, lift 3.15x
  - next: threshold 0.5505, hit rate recent 0.6215 / long run 0.6263
    - 6h: 31 calls (126 a day), hit rate 0.710, chance 0.321, lift 2.21x
    - 24h: 114 calls (114 a day), hit rate 0.561, chance 0.306, lift 1.84x
    - 7d: 614 calls (88 a day), hit rate 0.640, chance 0.296, lift 2.16x
    - 30d: 2637 calls (88 a day), hit rate 0.614, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.509; 0.35: 530, 0.533; 0.40: 492, 0.567; 0.45: 434, 0.623; 0.50: 380, 0.672; 0.55: 333, 0.719; 0.60: 283, 0.764; 0.65: 235, 0.795; 0.70: 185, 0.828; 0.75: 145, 0.865; 0.80: 96, 0.904; 0.85: 38, 0.948; 0.90: 2, 0.930
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.440; 0.35: 488, 0.478; 0.40: 383, 0.521; 0.45: 293, 0.554; 0.50: 193, 0.580; 0.55: 79, 0.609; 0.60: 10, 0.647; 0.65: 1, 0.647
- **K=5**: model 1795824000, labels learned 180773, probability skill vs chance 0.2133, widened contest next: False
  - now: threshold 0.6833, hit rate recent 0.8779 / long run 0.8225
    - 6h: 9 calls (37 a day), hit rate 0.889, chance 0.184, naive rule 0.442, lift 4.83x
    - 24h: 51 calls (51 a day), hit rate 0.882, chance 0.187, naive rule 0.429, lift 4.73x
    - 7d: 357 calls (51 a day), hit rate 0.832, chance 0.186, naive rule 0.420, lift 4.47x
    - 30d: 1717 calls (57 a day), hit rate 0.799, chance 0.190, naive rule 0.423, lift 4.21x
  - next: threshold 0.4528, hit rate recent 0.5068 / long run 0.4878
    - 6h: 16 calls (65 a day), hit rate 0.688, chance 0.184, lift 3.73x
    - 24h: 46 calls (46 a day), hit rate 0.435, chance 0.187, lift 2.33x
    - 7d: 488 calls (70 a day), hit rate 0.488, chance 0.186, lift 2.62x
    - 30d: 1848 calls (62 a day), hit rate 0.492, chance 0.190, lift 2.59x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 371, 0.472; 0.40: 302, 0.539; 0.45: 242, 0.601; 0.50: 189, 0.646; 0.55: 148, 0.682; 0.60: 116, 0.727; 0.65: 86, 0.765; 0.70: 55, 0.808; 0.75: 25, 0.839; 0.80: 3, 0.863
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.400; 0.35: 247, 0.431; 0.40: 158, 0.459; 0.45: 62, 0.496; 0.50: 10, 0.579; 0.55: 1, 0.522
- **K=8**: model 1796515200, labels learned 180770, probability skill vs chance 0.198, widened contest next: True
  - now: threshold 0.5922, hit rate recent 0.6997 / long run 0.6994
    - 6h: 12 calls (49 a day), hit rate 0.500, chance 0.119, naive rule 0.350, lift 4.22x
    - 24h: 50 calls (50 a day), hit rate 0.700, chance 0.123, naive rule 0.352, lift 5.67x
    - 7d: 382 calls (55 a day), hit rate 0.709, chance 0.122, naive rule 0.356, lift 5.79x
    - 30d: 1685 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.358, lift 5.52x
  - next: threshold 0.3749, hit rate recent 0.3653 / long run 0.4008
    - 6h: 19 calls (78 a day), hit rate 0.368, chance 0.119, lift 3.11x
    - 24h: 62 calls (62 a day), hit rate 0.290, chance 0.123, lift 2.35x
    - 7d: 477 calls (68 a day), hit rate 0.394, chance 0.122, lift 3.22x
    - 30d: 2135 calls (71 a day), hit rate 0.408, chance 0.124, lift 3.29x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 270, 0.417; 0.35: 215, 0.474; 0.40: 166, 0.528; 0.45: 121, 0.575; 0.50: 90, 0.623; 0.55: 69, 0.664; 0.60: 47, 0.712; 0.65: 26, 0.764; 0.70: 9, 0.802; 0.75: 0, 0.769
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 159, 0.369; 0.35: 90, 0.398; 0.40: 37, 0.434; 0.45: 9, 0.487; 0.50: 2, 0.608; 0.55: 0, 0.333
- **K=13**: model 1796515200, labels learned 180765, probability skill vs chance 0.1707, widened contest next: True
  - now: threshold 0.4697, hit rate recent 0.5357 / long run 0.5704
    - 6h: 12 calls (50 a day), hit rate 0.333, chance 0.065, naive rule 0.258, lift 5.11x
    - 24h: 53 calls (54 a day), hit rate 0.528, chance 0.075, naive rule 0.281, lift 7.07x
    - 7d: 379 calls (54 a day), hit rate 0.551, chance 0.077, naive rule 0.300, lift 7.12x
    - 30d: 1563 calls (52 a day), hit rate 0.577, chance 0.080, naive rule 0.307, lift 7.22x
  - next: threshold 0.3011, hit rate recent 0.2733 / long run 0.3158
    - 6h: 21 calls (88 a day), hit rate 0.286, chance 0.065, lift 4.38x
    - 24h: 59 calls (60 a day), hit rate 0.220, chance 0.075, lift 2.95x
    - 7d: 455 calls (65 a day), hit rate 0.297, chance 0.077, lift 3.83x
    - 30d: 1904 calls (63 a day), hit rate 0.325, chance 0.080, lift 4.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 153, 0.409; 0.35: 110, 0.464; 0.40: 76, 0.521; 0.45: 54, 0.575; 0.50: 38, 0.605; 0.55: 23, 0.641; 0.60: 10, 0.645; 0.65: 1, 0.488
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 60, 0.335; 0.35: 18, 0.381; 0.40: 3, 0.405

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 39.682 | 0.43% | 0.933 | 0.500 | 0.248 | 0.500 | 0.193 |
| 6h | 38.524 | 1.52% | 0.914 | 0.519 | 0.251 | 0.492 | 0.399 |
| 24h | 38.782 | 4.22% | 0.903 | 0.502 | 0.250 | 0.504 | 0.517 |
| 7d | 33.997 | 4.78% | 0.899 | 0.500 | 0.250 | 0.515 | 0.738 |
| 30d | 24.171 | 4.80% | 0.900 | 0.500 | 0.250 | 0.511 | 0.725 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 39.852 | 40.513 | 40.969 | 39.876 | 41.532 | 41.224 | 39.484 | 39.363 | 39.663 | 39.682 |
| 6h | 39.119 | 38.861 | 39.104 | 38.537 | 40.151 | 39.303 | 38.507 | 38.383 | 38.463 | 38.524 |
| 24h | 40.489 | 39.060 | 39.225 | 38.934 | 39.819 | 39.828 | 38.721 | 38.696 | 38.732 | 38.782 |
| 7d | 35.703 | 34.401 | 34.332 | 34.037 | 34.757 | 34.895 | 33.971 | 33.926 | 33.933 | 33.997 |
| 30d | 25.390 | 24.427 | 24.367 | 24.229 | 24.723 | 24.640 | 24.151 | 24.115 | 24.130 | 24.171 |

## Next candle

- candle starting 2026-12-06 17:01 UTC, last close 1450.67
- P(up) 0.4848, return quantiles (bp): {'05': -18.682, '10': -13.624, '25': -6.778, '40': -2.225, '50': -0.377, '60': 2.16, '75': 7.117, '90': 16.582, '95': 21.422}
- changepoint probability 0.0634, regime age 36.8 min
- agent weights: empirical 0.009, ewma 0.101, garch 0.062, har 0.192, bocpd 0.011, hmm 0.021, online_qr 0.273, lgbm 0.332

## Learning log

- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- 2026-12-06 12:00 UTC: {"garch": {"alpha": 0.0952, "beta": 0.9005}, "hmm": {"sd_bp": [5.75, 14.31, 49.58], "stay": [0.97, 0.968, 0.886]}}
- HMM volatility states (sd, bp per minute): [5.75, 14.31, 49.58], current probabilities: [0.599, 0.398, 0.004]
- live generator: {'versions': 60, 'latest_effective': '2026-12-06 17:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.402, 'l_abs': 0.74, 'l_hi': 0.78, 'l_lo': 0.765, 'b05': 0.816, 'b25': 0.762, 'b75': 0.607, 'b95': 0.792}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.101, 1.524, 1.872, 2.227, 2.125, 2.347, 6.833, 59.3, 2.996, 3.343, 94.865, 44.455, 41.826, 72.968]}
- calibration offsets (in sigma): {'05': 0.13, '10': 0.11, '25': 0.05, '40': 0.03, '50': -0.01, '60': -0.02, '75': -0.0, '90': 0.04, '95': -0.01}
