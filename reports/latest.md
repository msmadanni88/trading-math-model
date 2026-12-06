# ETH-USD 60s candle generator - report

- generated: 2026-12-06 08:04 UTC
- last closed candle: 2026-12-06 08:04 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.536 in the last 7 days, -0.023 against the 7 before
- WIN RATE FALLING: colour_next 0.527 in the last 7 days, -0.014 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.501 (672) [0.478, 0.534] | 0.516 (2877) [0.502, 0.531] | 0.514 (9111) [0.504, 0.523] | 0.515 (6139) [0.503, 0.527] | 0.281 (32) | 0.500 | flat -0.002 (noise 0.027) |
| colour_clear | 0.544 (744) | 0.536 (5424) [0.528, 0.545] | 0.548 (23615) [0.542, 0.554] | 0.529 (74662) [0.524, 0.534] | 0.544 (50424) [0.540, 0.548] | 0.522 (270) | 0.500 | down -0.023 (noise 0.010) |
| colour_confident | 0.529 (68) | 0.548 (899) [0.526, 0.567] | 0.563 (4613) [0.552, 0.573] | 0.580 (9504) [0.572, 0.588] | 0.580 (9504) [0.572, 0.588] | 0.586 (29) | 0.500 | flat -0.021 (noise 0.021) |
| colour_next | 0.537 (1438) | 0.527 (10046) [0.522, 0.533] | 0.534 (42978) [0.530, 0.538] | 0.521 (135873) [0.518, 0.524] | 0.531 (91524) [0.528, 0.534] | 0.501 (483) | 0.500 | down -0.014 (noise 0.007) |
| colour_path | 0.505 (20132) | 0.505 (140644) [0.503, 0.506] | 0.502 (601692) [0.501, 0.504] | 0.501 (1902222) [0.501, 0.502] | 0.502 (1281336) [0.501, 0.503] | 0.493 (6762) | 0.500 | flat +0.004 (noise 0.002) |
| colour_strong | 0.667 (6) | 0.627 (228) [0.581, 0.658] | 0.592 (1258) [0.569, 0.615] | 0.612 (2541) [0.596, 0.626] | 0.612 (2541) [0.596, 0.626] | 0.500 (4) | 0.500 | up +0.082 (noise 0.040) |
| reversal_k13_next | 0.255 (51) | 0.314 (446) [0.276, 0.351] | 0.327 (1899) [0.309, 0.345] | 0.317 (6161) [0.308, 0.326] | 0.326 (4056) [0.316, 0.337] | 0.200 (20) | 0.078 | flat -0.030 (noise 0.035) |
| reversal_k13_now | 0.562 (64) | 0.565 (372) [0.513, 0.613] | 0.580 (1556) [0.557, 0.603] | 0.575 (4919) [0.563, 0.587] | 0.573 (3447) [0.557, 0.587] | 0.524 (21) | 0.078 | flat -0.037 (noise 0.044) |
| reversal_k3_next | 0.611 (95) | 0.644 (582) [0.611, 0.678] | 0.615 (2585) [0.599, 0.632] | 0.596 (8388) [0.587, 0.604] | 0.599 (5948) [0.589, 0.609] | 0.474 (38) | 0.295 | flat +0.032 (noise 0.027) |
| reversal_k3_now | 0.941 (84) | 0.943 (420) [0.914, 0.968] | 0.933 (1746) [0.924, 0.941] | 0.935 (5475) [0.930, 0.940] | 0.932 (3712) [0.926, 0.939] | 0.900 (30) | 0.294 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.488 (41) | 0.478 (521) [0.449, 0.519] | 0.492 (1849) [0.471, 0.515] | 0.486 (6969) [0.476, 0.496] | 0.483 (4979) [0.470, 0.496] | 0.364 (11) | 0.187 | flat -0.018 (noise 0.034) |
| reversal_k5_now | 0.892 (65) | 0.827 (347) [0.793, 0.861] | 0.798 (1724) [0.779, 0.816] | 0.818 (5189) [0.809, 0.827] | 0.809 (3578) [0.799, 0.819] | 0.833 (18) | 0.188 | flat -0.005 (noise 0.027) |
| reversal_k8_next | 0.364 (66) | 0.399 (484) [0.371, 0.434] | 0.410 (2134) [0.392, 0.428] | 0.399 (7304) [0.390, 0.409] | 0.400 (5198) [0.389, 0.412] | 0.421 (19) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.691 (55) | 0.720 (375) [0.681, 0.765] | 0.687 (1690) [0.668, 0.706] | 0.696 (5064) [0.685, 0.707] | 0.688 (3477) [0.675, 0.702] | 0.737 (19) | 0.122 | flat +0.029 (noise 0.035) |
| overall | 0.510 (22187) | 0.508 (154909) [0.506, 0.510] | 0.507 (662730) [0.506, 0.508] | 0.505 (2096675) [0.504, 0.505] | 0.506 (1413394) [0.505, 0.507] | 0.495 (7453) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08702, 0.1265] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5267, 'levels': [{'threshold': 0.08702, 'calls_per_day': 139.8, 'win_rate': 0.5407}, {'threshold': 0.1265, 'calls_per_day': 34.7, 'win_rate': 0.6066}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42976, 'rate': 0.5331}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15042 | 0.368 | 0.534 (14893) | 0.566 (2026) | 0.746 (2495) |
| volatility: normal | 15041 | 0.384 | 0.533 (14995) | 0.560 (1578) | 0.768 (2329) |
| volatility: wild | 15041 | 0.390 | 0.532 (15007) | 0.562 (1126) | 0.751 (2189) |
| session: Asia 00-08 | 15360 | 0.378 | 0.527 (15274) | 0.548 (1725) | 0.759 (2324) |
| session: Europe 08-13 | 9304 | 0.376 | 0.534 (9243) | 0.581 (1071) | 0.774 (1483) |
| session: US 13-21 | 14880 | 0.389 | 0.538 (14820) | 0.594 (1322) | 0.739 (2325) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5558) | 0.506 (612) | 0.755 (881) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.366 | 0.354 | 0.319 | 0.319 | 0.517 | 0.274 | 0.459 | 0.954 |
| 6h | 360 | 0.368 | 0.363 | 0.287 | 0.315 | 0.489 | 0.254 | 0.482 | 1.195 |
| 24h | 1440 | 0.384 | 0.375 | 0.300 | 0.334 | 0.528 | 0.271 | 0.497 | 1.107 |
| 7d | 10080 | 0.381 | 0.379 | 0.300 | 0.334 | 0.526 | 0.262 | 0.500 | 1.257 |
| 30d | 43200 | 0.381 | 0.374 | 0.293 | 0.326 | 0.533 | 0.268 | 0.493 | 1.225 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.366 / 0.517 / 0.900; 2: 0.349 / 0.483 / 0.800; 3: 0.366 / 0.500 / 1.000; 4: 0.353 / 0.483 / 1.000; 5: 0.364 / 0.467 / 1.000; 6: 0.348 / 0.533 / 0.783; 7: 0.351 / 0.517 / 0.700; 8: 0.363 / 0.467 / 1.000; 9: 0.364 / 0.450 / 1.000; 10: 0.344 / 0.517 / 0.817; 11: 0.339 / 0.483 / 0.833; 12: 0.381 / 0.550 / 1.000; 13: 0.360 / 0.450 / 1.000; 14: 0.374 / 0.483 / 1.000; 15: 0.354 / 0.450 / 1.000
- 6h: 1: 0.368 / 0.489 / 0.897; 2: 0.352 / 0.478 / 0.861; 3: 0.359 / 0.483 / 1.000; 4: 0.354 / 0.478 / 1.000; 5: 0.358 / 0.486 / 1.000; 6: 0.359 / 0.536 / 0.833; 7: 0.351 / 0.506 / 0.806; 8: 0.360 / 0.506 / 1.000; 9: 0.362 / 0.506 / 1.000; 10: 0.348 / 0.506 / 0.842; 11: 0.350 / 0.508 / 0.861; 12: 0.357 / 0.506 / 1.000; 13: 0.359 / 0.481 / 1.000; 14: 0.352 / 0.467 / 1.000; 15: 0.357 / 0.469 / 1.000
- 24h: 1: 0.384 / 0.528 / 0.893; 2: 0.371 / 0.509 / 0.885; 3: 0.369 / 0.491 / 1.000; 4: 0.368 / 0.494 / 1.000; 5: 0.366 / 0.494 / 1.000; 6: 0.372 / 0.516 / 0.880; 7: 0.366 / 0.495 / 0.885; 8: 0.367 / 0.500 / 1.000; 9: 0.367 / 0.504 / 1.000; 10: 0.364 / 0.500 / 0.931; 11: 0.366 / 0.509 / 0.901; 12: 0.366 / 0.503 / 1.000; 13: 0.368 / 0.510 / 1.000; 14: 0.364 / 0.491 / 1.000; 15: 0.368 / 0.506 / 1.000
- 7d: 1: 0.381 / 0.526 / 0.896; 2: 0.369 / 0.500 / 0.898; 3: 0.370 / 0.506 / 0.897; 4: 0.369 / 0.506 / 0.897; 5: 0.368 / 0.501 / 0.896; 6: 0.364 / 0.494 / 0.899; 7: 0.363 / 0.495 / 0.899; 8: 0.365 / 0.505 / 0.892; 9: 0.366 / 0.505 / 0.881; 10: 0.366 / 0.508 / 0.899; 11: 0.367 / 0.510 / 0.900; 12: 0.364 / 0.508 / 0.879; 13: 0.366 / 0.512 / 0.882; 14: 0.365 / 0.511 / 0.884; 15: 0.363 / 0.498 / 0.880
- 30d: 1: 0.381 / 0.533 / 0.898; 2: 0.365 / 0.490 / 0.900; 3: 0.370 / 0.512 / 0.899; 4: 0.365 / 0.498 / 0.899; 5: 0.367 / 0.504 / 0.899; 6: 0.363 / 0.497 / 0.899; 7: 0.365 / 0.503 / 0.899; 8: 0.365 / 0.507 / 0.897; 9: 0.363 / 0.501 / 0.895; 10: 0.364 / 0.507 / 0.900; 11: 0.365 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.895; 13: 0.362 / 0.501 / 0.896; 14: 0.362 / 0.504 / 0.896; 15: 0.361 / 0.499 / 0.895

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.104 (body 0.081, range 0.126); 'price stays where it was' would score 0.091; colour right 0.500; typical miss of the close 24.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.110 (body 0.072, range 0.148); 'price stays where it was' would score 0.106; colour right 0.508; typical miss of the close 24.5 bp; chain ended on the right side 0.333 of 24 chains; n=360
- 24h: match 0.117 (body 0.078, range 0.157); 'price stays where it was' would score 0.123; colour right 0.518; typical miss of the close 33.6 bp; chain ended on the right side 0.427 of 96 chains; n=1440
- 7d: match 0.112 (body 0.071, range 0.153); 'price stays where it was' would score 0.131; colour right 0.508; typical miss of the close 20.6 bp; chain ended on the right side 0.490 of 672 chains; n=10080
- 30d: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.1 bp; chain ended on the right side 0.515 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 6.9; 2: 0.203 / 7.9; 3: 0.167 / 10.0; 4: 0.135 / 10.6; 5: 0.119 / 11.7; 6: 0.117 / 12.8; 7: 0.111 / 13.4; 8: 0.103 / 14.4; 9: 0.089 / 15.2; 10: 0.086 / 15.7; 11: 0.084 / 16.7; 12: 0.080 / 17.0; 13: 0.074 / 17.8; 14: 0.068 / 17.9; 15: 0.065 / 18.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 180238, probability skill vs chance 0.2325, widened contest next: True
  - now: threshold 0.8162, hit rate recent 0.9219 / long run 0.9331
    - 6h: 23 calls (93 a day), hit rate 0.913, chance 0.308, naive rule 0.537, lift 2.96x
    - 24h: 85 calls (85 a day), hit rate 0.918, chance 0.295, naive rule 0.507, lift 3.11x
    - 7d: 432 calls (62 a day), hit rate 0.938, chance 0.295, naive rule 0.516, lift 3.18x
    - 30d: 1748 calls (58 a day), hit rate 0.932, chance 0.296, naive rule 0.512, lift 3.15x
  - next: threshold 0.5498, hit rate recent 0.554 / long run 0.6233
    - 6h: 29 calls (118 a day), hit rate 0.517, chance 0.308, lift 1.68x
    - 24h: 103 calls (103 a day), hit rate 0.563, chance 0.295, lift 1.91x
    - 7d: 587 calls (84 a day), hit rate 0.635, chance 0.295, lift 2.15x
    - 30d: 2601 calls (87 a day), hit rate 0.612, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.533; 0.40: 492, 0.567; 0.45: 434, 0.622; 0.50: 380, 0.672; 0.55: 334, 0.718; 0.60: 283, 0.763; 0.65: 235, 0.795; 0.70: 185, 0.828; 0.75: 145, 0.865; 0.80: 96, 0.904; 0.85: 38, 0.947; 0.90: 2, 0.931
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 583, 0.439; 0.35: 488, 0.478; 0.40: 382, 0.520; 0.45: 292, 0.553; 0.50: 192, 0.579; 0.55: 79, 0.608; 0.60: 9, 0.660; 0.65: 0, 0.667
- **K=5**: model 1795824000, labels learned 180236, probability skill vs chance 0.207, widened contest next: True
  - now: threshold 0.6831, hit rate recent 0.852 / long run 0.8184
    - 6h: 15 calls (61 a day), hit rate 0.867, chance 0.191, naive rule 0.426, lift 4.53x
    - 24h: 63 calls (63 a day), hit rate 0.841, chance 0.181, naive rule 0.402, lift 4.65x
    - 7d: 348 calls (50 a day), hit rate 0.828, chance 0.187, naive rule 0.423, lift 4.42x
    - 30d: 1719 calls (57 a day), hit rate 0.797, chance 0.189, naive rule 0.422, lift 4.21x
  - next: threshold 0.4533, hit rate recent 0.4465 / long run 0.4822
    - 6h: 7 calls (29 a day), hit rate 0.286, chance 0.191, lift 1.49x
    - 24h: 38 calls (38 a day), hit rate 0.447, chance 0.181, lift 2.47x
    - 7d: 497 calls (71 a day), hit rate 0.485, chance 0.187, lift 2.59x
    - 30d: 1843 calls (61 a day), hit rate 0.491, chance 0.189, lift 2.59x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 372, 0.471; 0.40: 302, 0.538; 0.45: 242, 0.600; 0.50: 189, 0.645; 0.55: 149, 0.680; 0.60: 116, 0.726; 0.65: 86, 0.764; 0.70: 55, 0.807; 0.75: 25, 0.836; 0.80: 3, 0.857
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.398; 0.35: 247, 0.430; 0.40: 158, 0.459; 0.45: 61, 0.495; 0.50: 10, 0.574; 0.55: 1, 0.545
- **K=8**: model 1796515200, labels learned 180233, probability skill vs chance 0.2011, widened contest next: True
  - now: threshold 0.591, hit rate recent 0.7256 / long run 0.7011
    - 6h: 15 calls (62 a day), hit rate 0.733, chance 0.129, naive rule 0.369, lift 5.70x
    - 24h: 55 calls (55 a day), hit rate 0.727, chance 0.122, naive rule 0.343, lift 5.98x
    - 7d: 376 calls (54 a day), hit rate 0.718, chance 0.123, naive rule 0.361, lift 5.86x
    - 30d: 1688 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.358, lift 5.53x
  - next: threshold 0.3749, hit rate recent 0.3632 / long run 0.4025
    - 6h: 14 calls (58 a day), hit rate 0.429, chance 0.129, lift 3.33x
    - 24h: 62 calls (62 a day), hit rate 0.355, chance 0.122, lift 2.92x
    - 7d: 470 calls (67 a day), hit rate 0.402, chance 0.123, lift 3.28x
    - 30d: 2135 calls (71 a day), hit rate 0.409, chance 0.124, lift 3.29x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 270, 0.416; 0.35: 215, 0.474; 0.40: 166, 0.527; 0.45: 122, 0.575; 0.50: 91, 0.624; 0.55: 69, 0.665; 0.60: 46, 0.712; 0.65: 26, 0.762; 0.70: 9, 0.794; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 159, 0.369; 0.35: 90, 0.399; 0.40: 37, 0.434; 0.45: 9, 0.489; 0.50: 2, 0.625; 0.55: 0, 0.333
- **K=13**: model 1796515200, labels learned 180228, probability skill vs chance 0.1735, widened contest next: True
  - now: threshold 0.4543, hit rate recent 0.538 / long run 0.5712
    - 6h: 16 calls (67 a day), hit rate 0.625, chance 0.091, naive rule 0.361, lift 6.85x
    - 24h: 63 calls (64 a day), hit rate 0.508, chance 0.073, naive rule 0.275, lift 6.99x
    - 7d: 374 calls (54 a day), hit rate 0.553, chance 0.077, naive rule 0.304, lift 7.14x
    - 30d: 1561 calls (52 a day), hit rate 0.578, chance 0.080, naive rule 0.307, lift 7.22x
  - next: threshold 0.3005, hit rate recent 0.2482 / long run 0.3161
    - 6h: 15 calls (63 a day), hit rate 0.267, chance 0.091, lift 2.92x
    - 24h: 55 calls (56 a day), hit rate 0.255, chance 0.073, lift 3.50x
    - 7d: 445 calls (64 a day), hit rate 0.303, chance 0.077, lift 3.91x
    - 30d: 1901 calls (63 a day), hit rate 0.325, chance 0.080, lift 4.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 153, 0.409; 0.35: 110, 0.463; 0.40: 76, 0.521; 0.45: 54, 0.576; 0.50: 38, 0.607; 0.55: 23, 0.642; 0.60: 10, 0.647; 0.65: 1, 0.500
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.337; 0.35: 17, 0.385; 0.40: 2, 0.432

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 32.005 | 5.51% | 0.883 | 0.433 | 0.246 | 0.583 | 0.002 |
| 6h | 33.418 | 5.30% | 0.889 | 0.492 | 0.250 | 0.539 | 0.377 |
| 24h | 52.579 | 4.66% | 0.893 | 0.490 | 0.250 | 0.503 | 0.688 |
| 7d | 33.314 | 4.93% | 0.900 | 0.499 | 0.250 | 0.517 | 0.738 |
| 30d | 24.015 | 4.83% | 0.900 | 0.500 | 0.250 | 0.511 | 0.727 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 33.872 | 32.002 | 32.432 | 32.602 | 32.305 | 32.983 | 32.114 | 31.969 | 32.064 | 32.005 |
| 6h | 35.287 | 33.640 | 33.800 | 33.585 | 34.117 | 34.413 | 33.294 | 33.352 | 33.354 | 33.418 |
| 24h | 55.151 | 53.068 | 53.151 | 52.696 | 53.678 | 54.119 | 52.475 | 52.496 | 52.484 | 52.579 |
| 7d | 35.040 | 33.752 | 33.638 | 33.357 | 34.081 | 34.182 | 33.300 | 33.256 | 33.256 | 33.314 |
| 30d | 25.234 | 24.269 | 24.206 | 24.072 | 24.556 | 24.479 | 23.993 | 23.960 | 23.974 | 24.015 |

## Next candle

- candle starting 2026-12-06 08:04 UTC, last close 1407.6
- P(up) 0.4789, return quantiles (bp): {'05': -22.942, '10': -17.668, '25': -10.855, '40': -4.024, '50': -0.738, '60': 2.803, '75': 8.756, '90': 19.217, '95': 25.981}
- changepoint probability 0.2953, regime age 126.2 min
- agent weights: empirical 0.004, ewma 0.122, garch 0.090, har 0.149, bocpd 0.039, hmm 0.015, online_qr 0.291, lgbm 0.289

## Learning log

- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- HMM volatility states (sd, bp per minute): [5.7, 14.55, 50.8], current probabilities: [0.02, 0.836, 0.144]
- live generator: {'versions': 60, 'latest_effective': '2026-12-06 08:15 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.306, 'l_abs': 0.777, 'l_hi': 0.799, 'l_lo': 0.779, 'b05': 0.811, 'b25': 0.769, 'b75': 0.619, 'b95': 0.786}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [2.076, 3.58, 4.577, 5.899, 3.773, 4.697, 20.0, 173.575, 4.269, 3.979, 277.676, 130.122, 122.429, 213.583]}
- calibration offsets (in sigma): {'05': 0.0715, '10': 0.073, '25': -0.0225, '40': 0.062, '50': 0.055, '60': 0.048, '75': 0.0425, '90': 0.077, '95': -0.0115}
