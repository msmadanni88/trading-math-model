# ETH-USD 60s candle generator - report

- generated: 2026-12-06 00:31 UTC
- last closed candle: 2026-12-06 00:31 UTC (staleness 0.4 min)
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
| chain_end_side | 0.510 (96) | 0.501 (672) [0.478, 0.534] | 0.516 (2877) [0.502, 0.531] | 0.514 (9111) [0.504, 0.523] | 0.515 (6139) [0.503, 0.527] | 0.000 (2) | 0.500 | flat -0.002 (noise 0.027) |
| colour_clear | 0.544 (744) | 0.536 (5424) [0.528, 0.545] | 0.548 (23615) [0.542, 0.554] | 0.529 (74662) [0.524, 0.534] | 0.544 (50424) [0.540, 0.548] | 0.611 (18) | 0.500 | down -0.023 (noise 0.010) |
| colour_confident | 0.529 (68) | 0.548 (899) [0.526, 0.567] | 0.563 (4613) [0.552, 0.573] | 0.580 (9504) [0.572, 0.588] | 0.580 (9504) [0.572, 0.588] | 0.667 (3) | 0.500 | flat -0.021 (noise 0.021) |
| colour_next | 0.537 (1438) | 0.527 (10046) [0.522, 0.533] | 0.534 (42978) [0.530, 0.538] | 0.521 (135873) [0.518, 0.524] | 0.531 (91524) [0.528, 0.534] | 0.600 (30) | 0.500 | down -0.014 (noise 0.007) |
| colour_path | 0.505 (20132) | 0.505 (140644) [0.503, 0.506] | 0.502 (601692) [0.501, 0.504] | 0.501 (1902222) [0.501, 0.502] | 0.502 (1281336) [0.501, 0.503] | 0.498 (420) | 0.500 | flat +0.004 (noise 0.002) |
| colour_strong | 0.667 (6) | 0.627 (228) [0.581, 0.658] | 0.592 (1258) [0.569, 0.615] | 0.612 (2541) [0.596, 0.626] | 0.612 (2541) [0.596, 0.626] | - | 0.500 | up +0.082 (noise 0.040) |
| reversal_k13_next | 0.255 (51) | 0.314 (446) [0.276, 0.351] | 0.327 (1899) [0.309, 0.345] | 0.317 (6161) [0.308, 0.326] | 0.326 (4056) [0.316, 0.337] | - | 0.078 | flat -0.030 (noise 0.035) |
| reversal_k13_now | 0.562 (64) | 0.565 (372) [0.513, 0.613] | 0.580 (1556) [0.557, 0.603] | 0.575 (4919) [0.563, 0.587] | 0.573 (3447) [0.557, 0.587] | 0.000 (1) | 0.078 | flat -0.037 (noise 0.044) |
| reversal_k3_next | 0.611 (95) | 0.644 (582) [0.611, 0.678] | 0.615 (2585) [0.599, 0.632] | 0.596 (8388) [0.587, 0.604] | 0.599 (5948) [0.589, 0.609] | 1.000 (2) | 0.295 | flat +0.032 (noise 0.027) |
| reversal_k3_now | 0.941 (84) | 0.943 (420) [0.914, 0.968] | 0.933 (1746) [0.924, 0.941] | 0.935 (5475) [0.930, 0.940] | 0.932 (3712) [0.926, 0.939] | 1.000 (2) | 0.294 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.488 (41) | 0.478 (521) [0.449, 0.519] | 0.492 (1849) [0.471, 0.515] | 0.486 (6969) [0.476, 0.496] | 0.483 (4979) [0.470, 0.496] | 1.000 (1) | 0.187 | flat -0.018 (noise 0.034) |
| reversal_k5_now | 0.892 (65) | 0.827 (347) [0.793, 0.861] | 0.798 (1724) [0.779, 0.816] | 0.818 (5189) [0.809, 0.827] | 0.809 (3578) [0.799, 0.819] | - | 0.188 | flat -0.005 (noise 0.027) |
| reversal_k8_next | 0.364 (66) | 0.399 (484) [0.371, 0.434] | 0.410 (2134) [0.392, 0.428] | 0.399 (7304) [0.390, 0.409] | 0.400 (5198) [0.389, 0.412] | - | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.691 (55) | 0.720 (375) [0.681, 0.765] | 0.687 (1690) [0.668, 0.706] | 0.696 (5064) [0.685, 0.707] | 0.688 (3477) [0.675, 0.702] | - | 0.122 | flat +0.029 (noise 0.035) |
| overall | 0.510 (22187) | 0.508 (154909) [0.506, 0.510] | 0.507 (662730) [0.506, 0.508] | 0.505 (2096675) [0.504, 0.505] | 0.506 (1413394) [0.505, 0.507] | 0.507 (458) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0877, 0.1275] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5272, 'levels': [{'threshold': 0.0877, 'calls_per_day': 140.5, 'win_rate': 0.5471}, {'threshold': 0.1275, 'calls_per_day': 34.5, 'win_rate': 0.624}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42976, 'rate': 0.5337}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14891 | 0.368 | 0.534 (14742) | 0.566 (1999) | 0.747 (2468) |
| volatility: normal | 14890 | 0.384 | 0.533 (14844) | 0.561 (1576) | 0.767 (2315) |
| volatility: wild | 14890 | 0.390 | 0.533 (14856) | 0.561 (1129) | 0.751 (2145) |
| session: Asia 00-08 | 14911 | 0.378 | 0.528 (14825) | 0.548 (1702) | 0.759 (2239) |
| session: Europe 08-13 | 9300 | 0.376 | 0.534 (9239) | 0.581 (1068) | 0.774 (1483) |
| session: US 13-21 | 14880 | 0.389 | 0.538 (14820) | 0.594 (1322) | 0.739 (2325) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5558) | 0.506 (612) | 0.755 (881) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.387 | 0.399 | 0.341 | 0.341 | 0.576 | 0.270 | 0.505 | 1.290 |
| 6h | 360 | 0.394 | 0.381 | 0.291 | 0.338 | 0.556 | 0.289 | 0.499 | 1.169 |
| 24h | 1440 | 0.388 | 0.378 | 0.303 | 0.338 | 0.537 | 0.271 | 0.506 | 1.255 |
| 7d | 10080 | 0.381 | 0.379 | 0.300 | 0.334 | 0.528 | 0.263 | 0.499 | 1.234 |
| 30d | 43200 | 0.381 | 0.374 | 0.294 | 0.327 | 0.534 | 0.268 | 0.493 | 1.224 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.387 / 0.576 / 0.917; 2: 0.371 / 0.475 / 0.883; 3: 0.372 / 0.508 / 1.000; 4: 0.368 / 0.441 / 1.000; 5: 0.365 / 0.424 / 1.000; 6: 0.386 / 0.525 / 1.000; 7: 0.393 / 0.542 / 0.983; 8: 0.361 / 0.441 / 1.000; 9: 0.371 / 0.492 / 1.000; 10: 0.378 / 0.475 / 0.900; 11: 0.396 / 0.559 / 1.000; 12: 0.382 / 0.559 / 1.000; 13: 0.387 / 0.559 / 1.000; 14: 0.366 / 0.458 / 1.000; 15: 0.380 / 0.593 / 1.000
- 6h: 1: 0.394 / 0.556 / 0.900; 2: 0.379 / 0.517 / 0.911; 3: 0.363 / 0.464 / 1.000; 4: 0.367 / 0.478 / 1.000; 5: 0.367 / 0.483 / 1.000; 6: 0.381 / 0.503 / 0.992; 7: 0.380 / 0.506 / 0.989; 8: 0.363 / 0.469 / 1.000; 9: 0.365 / 0.492 / 1.000; 10: 0.377 / 0.517 / 0.931; 11: 0.376 / 0.511 / 0.997; 12: 0.366 / 0.494 / 1.000; 13: 0.375 / 0.528 / 1.000; 14: 0.374 / 0.514 / 1.000; 15: 0.379 / 0.528 / 1.000
- 24h: 1: 0.388 / 0.537 / 0.901; 2: 0.380 / 0.514 / 0.905; 3: 0.375 / 0.504 / 1.000; 4: 0.377 / 0.510 / 1.000; 5: 0.373 / 0.495 / 1.000; 6: 0.378 / 0.502 / 0.912; 7: 0.373 / 0.485 / 0.945; 8: 0.371 / 0.493 / 1.000; 9: 0.372 / 0.502 / 1.000; 10: 0.369 / 0.495 / 0.977; 11: 0.376 / 0.511 / 0.942; 12: 0.372 / 0.509 / 1.000; 13: 0.373 / 0.516 / 1.000; 14: 0.373 / 0.508 / 1.000; 15: 0.375 / 0.521 / 1.000
- 7d: 1: 0.381 / 0.528 / 0.896; 2: 0.368 / 0.499 / 0.900; 3: 0.370 / 0.509 / 0.892; 4: 0.369 / 0.505 / 0.892; 5: 0.369 / 0.503 / 0.891; 6: 0.364 / 0.492 / 0.901; 7: 0.364 / 0.495 / 0.901; 8: 0.365 / 0.505 / 0.886; 9: 0.366 / 0.506 / 0.876; 10: 0.366 / 0.508 / 0.902; 11: 0.366 / 0.510 / 0.901; 12: 0.364 / 0.508 / 0.875; 13: 0.366 / 0.514 / 0.879; 14: 0.365 / 0.514 / 0.878; 15: 0.363 / 0.500 / 0.876
- 30d: 1: 0.381 / 0.534 / 0.898; 2: 0.366 / 0.491 / 0.900; 3: 0.370 / 0.512 / 0.898; 4: 0.365 / 0.498 / 0.898; 5: 0.367 / 0.504 / 0.898; 6: 0.364 / 0.497 / 0.900; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.507 / 0.897; 9: 0.364 / 0.501 / 0.894; 10: 0.365 / 0.507 / 0.900; 11: 0.365 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.894; 13: 0.363 / 0.501 / 0.895; 14: 0.363 / 0.504 / 0.895; 15: 0.362 / 0.499 / 0.894

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.041 (body 0.022, range 0.060); 'price stays where it was' would score 0.103; colour right 0.525; typical miss of the close 52.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.096 (body 0.067, range 0.125); 'price stays where it was' would score 0.120; colour right 0.514; typical miss of the close 37.9 bp; chain ended on the right side 0.292 of 24 chains; n=360
- 24h: match 0.122 (body 0.083, range 0.161); 'price stays where it was' would score 0.127; colour right 0.520; typical miss of the close 38.2 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.112 (body 0.071, range 0.153); 'price stays where it was' would score 0.131; colour right 0.506; typical miss of the close 19.2 bp; chain ended on the right side 0.500 of 672 chains; n=10080
- 30d: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 13.0 bp; chain ended on the right side 0.516 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.375 / 6.8; 2: 0.203 / 7.9; 3: 0.167 / 9.9; 4: 0.134 / 10.6; 5: 0.119 / 11.6; 6: 0.117 / 12.7; 7: 0.112 / 13.3; 8: 0.103 / 14.3; 9: 0.089 / 15.1; 10: 0.086 / 15.6; 11: 0.085 / 16.6; 12: 0.080 / 16.9; 13: 0.075 / 17.8; 14: 0.068 / 17.8; 15: 0.066 / 18.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 179785, probability skill vs chance 0.2421, widened contest next: False
  - now: threshold 0.8162, hit rate recent 0.9363 / long run 0.935
    - 6h: 19 calls (77 a day), hit rate 0.947, chance 0.308, naive rule 0.553, lift 3.07x
    - 24h: 84 calls (84 a day), hit rate 0.940, chance 0.299, naive rule 0.511, lift 3.15x
    - 7d: 420 calls (60 a day), hit rate 0.943, chance 0.295, naive rule 0.516, lift 3.19x
    - 30d: 1747 calls (58 a day), hit rate 0.933, chance 0.297, naive rule 0.512, lift 3.15x
  - next: threshold 0.5498, hit rate recent 0.6332 / long run 0.6343
    - 6h: 20 calls (81 a day), hit rate 0.650, chance 0.308, lift 2.11x
    - 24h: 96 calls (96 a day), hit rate 0.615, chance 0.299, lift 2.06x
    - 7d: 578 calls (83 a day), hit rate 0.647, chance 0.295, lift 2.19x
    - 30d: 2587 calls (86 a day), hit rate 0.615, chance 0.297, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.533; 0.40: 491, 0.567; 0.45: 434, 0.623; 0.50: 380, 0.672; 0.55: 334, 0.718; 0.60: 283, 0.764; 0.65: 235, 0.796; 0.70: 185, 0.829; 0.75: 145, 0.867; 0.80: 96, 0.905; 0.85: 39, 0.947; 0.90: 2, 0.932
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.440; 0.35: 488, 0.478; 0.40: 382, 0.521; 0.45: 292, 0.554; 0.50: 192, 0.582; 0.55: 78, 0.611; 0.60: 9, 0.663; 0.65: 0, 0.643
- **K=5**: model 1795824000, labels learned 179783, probability skill vs chance 0.2143, widened contest next: False
  - now: threshold 0.6836, hit rate recent 0.8528 / long run 0.8179
    - 6h: 11 calls (45 a day), hit rate 0.909, chance 0.195, naive rule 0.444, lift 4.65x
    - 24h: 64 calls (64 a day), hit rate 0.891, chance 0.185, naive rule 0.423, lift 4.82x
    - 7d: 347 calls (50 a day), hit rate 0.827, chance 0.187, naive rule 0.421, lift 4.43x
    - 30d: 1723 calls (57 a day), hit rate 0.798, chance 0.190, naive rule 0.423, lift 4.21x
  - next: threshold 0.4538, hit rate recent 0.4732 / long run 0.4853
    - 6h: 11 calls (45 a day), hit rate 0.273, chance 0.195, lift 1.40x
    - 24h: 42 calls (42 a day), hit rate 0.500, chance 0.185, lift 2.70x
    - 7d: 518 calls (74 a day), hit rate 0.481, chance 0.187, lift 2.57x
    - 30d: 1849 calls (62 a day), hit rate 0.493, chance 0.190, lift 2.60x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 372, 0.472; 0.40: 302, 0.539; 0.45: 242, 0.600; 0.50: 189, 0.646; 0.55: 149, 0.682; 0.60: 117, 0.728; 0.65: 86, 0.765; 0.70: 55, 0.808; 0.75: 25, 0.838; 0.80: 3, 0.851
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.399; 0.35: 247, 0.433; 0.40: 158, 0.461; 0.45: 62, 0.497; 0.50: 10, 0.576; 0.55: 1, 0.545
- **K=8**: model 1796515200, labels learned 179780, probability skill vs chance 0.1972, widened contest next: True
  - now: threshold 0.5915, hit rate recent 0.7146 / long run 0.6999
    - 6h: 9 calls (37 a day), hit rate 0.778, chance 0.139, naive rule 0.375, lift 5.61x
    - 24h: 54 calls (54 a day), hit rate 0.704, chance 0.121, naive rule 0.341, lift 5.83x
    - 7d: 373 calls (53 a day), hit rate 0.721, chance 0.123, naive rule 0.362, lift 5.86x
    - 30d: 1689 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.358, lift 5.53x
  - next: threshold 0.375, hit rate recent 0.3401 / long run 0.4019
    - 6h: 11 calls (45 a day), hit rate 0.091, chance 0.139, lift 0.66x
    - 24h: 66 calls (66 a day), hit rate 0.364, chance 0.121, lift 3.01x
    - 7d: 479 calls (68 a day), hit rate 0.401, chance 0.123, lift 3.26x
    - 30d: 2134 calls (71 a day), hit rate 0.410, chance 0.124, lift 3.30x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 270, 0.417; 0.35: 215, 0.474; 0.40: 166, 0.527; 0.45: 122, 0.574; 0.50: 91, 0.624; 0.55: 69, 0.665; 0.60: 46, 0.713; 0.65: 26, 0.763; 0.70: 9, 0.790; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 159, 0.370; 0.35: 90, 0.401; 0.40: 37, 0.433; 0.45: 9, 0.487; 0.50: 2, 0.617; 0.55: 0, 0.333
- **K=13**: model 1796515200, labels learned 179775, probability skill vs chance 0.1696, widened contest next: True
  - now: threshold 0.455, hit rate recent 0.5235 / long run 0.5718
    - 6h: 11 calls (46 a day), hit rate 0.455, chance 0.065, naive rule 0.237, lift 6.97x
    - 24h: 65 calls (66 a day), hit rate 0.554, chance 0.069, naive rule 0.260, lift 7.97x
    - 7d: 371 calls (53 a day), hit rate 0.563, chance 0.077, naive rule 0.302, lift 7.33x
    - 30d: 1556 calls (52 a day), hit rate 0.579, chance 0.080, naive rule 0.308, lift 7.23x
  - next: threshold 0.3006, hit rate recent 0.2637 / long run 0.32
    - 6h: 6 calls (25 a day), hit rate 0.000, chance 0.065, lift 0.00x
    - 24h: 51 calls (52 a day), hit rate 0.255, chance 0.069, lift 3.67x
    - 7d: 442 calls (63 a day), hit rate 0.314, chance 0.077, lift 4.09x
    - 30d: 1898 calls (63 a day), hit rate 0.327, chance 0.080, lift 4.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 152, 0.410; 0.35: 110, 0.464; 0.40: 76, 0.521; 0.45: 54, 0.576; 0.50: 38, 0.608; 0.55: 23, 0.641; 0.60: 10, 0.648; 0.65: 1, 0.500
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.338; 0.35: 17, 0.388; 0.40: 2, 0.444

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 29.739 | 10.88% | 0.933 | 0.533 | 0.249 | 0.593 | -0.099 |
| 6h | 39.774 | 5.29% | 0.906 | 0.506 | 0.250 | 0.508 | 0.205 |
| 24h | 57.271 | 4.19% | 0.906 | 0.494 | 0.250 | 0.490 | 0.649 |
| 7d | 32.179 | 4.88% | 0.900 | 0.499 | 0.250 | 0.516 | 0.748 |
| 30d | 23.854 | 4.80% | 0.900 | 0.500 | 0.250 | 0.511 | 0.728 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 33.370 | 29.633 | 29.981 | 30.128 | 30.141 | 30.324 | 29.646 | 29.575 | 29.698 | 29.739 |
| 6h | 41.996 | 39.784 | 39.987 | 40.102 | 40.437 | 40.515 | 39.756 | 39.608 | 39.718 | 39.774 |
| 24h | 59.773 | 57.705 | 57.784 | 57.429 | 58.306 | 59.041 | 57.262 | 57.209 | 57.194 | 57.271 |
| 7d | 33.830 | 32.606 | 32.487 | 32.213 | 32.919 | 33.016 | 32.168 | 32.122 | 32.122 | 32.179 |
| 30d | 25.056 | 24.105 | 24.041 | 23.908 | 24.390 | 24.309 | 23.832 | 23.799 | 23.812 | 23.854 |

## Next candle

- candle starting 2026-12-06 00:31 UTC, last close 1336.95
- P(up) 0.5115, return quantiles (bp): {'05': -17.364, '10': -12.968, '25': -5.791, '40': -2.442, '50': 0.311, '60': 2.523, '75': 6.736, '90': 11.408, '95': 15.617}
- changepoint probability 0.0271, regime age 187.3 min
- agent weights: empirical 0.003, ewma 0.103, garch 0.088, har 0.172, bocpd 0.032, hmm 0.009, online_qr 0.281, lgbm 0.311

## Learning log

- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- HMM volatility states (sd, bp per minute): [5.7, 14.55, 50.8], current probabilities: [0.292, 0.701, 0.007]
- live generator: {'versions': 60, 'latest_effective': '2026-12-06 00:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.267, 'l_abs': 0.793, 'l_hi': 0.8, 'l_lo': 0.77, 'b05': 0.822, 'b25': 0.787, 'b75': 0.733, 'b95': 0.78}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.6], [1.2, 1.6], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.4, 8.858, 11.327, 14.596, 2.125, 2.081, 49.488, 429.496, 2.766, 2.965, 687.082, 321.975, 302.938, 528.491]}
- calibration offsets (in sigma): {'05': 0.025, '10': 0.01, '25': 0.065, '40': 0.02, '50': 0.04, '60': 0.03, '75': 0.065, '90': -0.07, '95': -0.105}
