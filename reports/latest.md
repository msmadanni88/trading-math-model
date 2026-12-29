# ETH-USD 60s candle generator - report

- generated: 2026-12-29 12:48 UTC
- last closed candle: 2026-12-29 12:48 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: reversal_k13_now 0.541 in the last 7 days, -0.098 against the 7 before
- WIN RATE FALLING: reversal_k8_now 0.689 in the last 7 days, -0.103 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.490 (670) [0.463, 0.513] | 0.492 (2869) [0.481, 0.504] | 0.509 (11308) [0.501, 0.518] | 0.508 (8336) [0.499, 0.518] | 0.451 (51) | 0.500 | flat -0.004 (noise 0.027) |
| colour_clear | 0.552 (784) | 0.540 (5337) [0.529, 0.550] | 0.541 (22968) [0.537, 0.546] | 0.532 (92206) [0.527, 0.536] | 0.544 (67968) [0.541, 0.547] | 0.539 (423) | 0.500 | flat -0.005 (noise 0.010) |
| colour_confident | 0.573 (276) | 0.597 (1412) [0.578, 0.615] | 0.587 (4377) [0.575, 0.599] | 0.585 (12982) [0.578, 0.592] | 0.585 (12982) [0.578, 0.592] | 0.596 (146) | 0.500 | flat -0.009 (noise 0.021) |
| colour_next | 0.550 (1431) | 0.534 (10031) [0.528, 0.539] | 0.531 (42897) [0.527, 0.534] | 0.523 (168724) [0.520, 0.526] | 0.531 (124375) [0.529, 0.534] | 0.550 (764) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.504 (20034) | 0.501 (140434) [0.498, 0.504] | 0.502 (600481) [0.501, 0.503] | 0.501 (2362059) [0.501, 0.502] | 0.502 (1741173) [0.501, 0.502] | 0.496 (10696) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.618 (89) | 0.646 (432) [0.617, 0.673] | 0.627 (1194) [0.608, 0.645] | 0.616 (3507) [0.603, 0.628] | 0.616 (3507) [0.603, 0.628] | 0.692 (39) | 0.500 | flat +0.058 (noise 0.041) |
| reversal_k13_next | 0.385 (65) | 0.344 (378) [0.301, 0.385] | 0.324 (1688) [0.305, 0.343] | 0.319 (7403) [0.310, 0.327] | 0.326 (5298) [0.317, 0.337] | 0.368 (38) | 0.079 | flat -0.020 (noise 0.036) |
| reversal_k13_now | 0.600 (50) | 0.541 (399) [0.515, 0.572] | 0.577 (1540) [0.555, 0.599] | 0.576 (6087) [0.566, 0.587] | 0.575 (4615) [0.563, 0.588] | 0.583 (24) | 0.079 | down -0.098 (noise 0.037) |
| reversal_k3_next | 0.658 (76) | 0.649 (541) [0.623, 0.674] | 0.626 (2906) [0.613, 0.640] | 0.601 (10712) [0.594, 0.608] | 0.605 (8272) [0.597, 0.614] | 0.750 (36) | 0.297 | flat +0.016 (noise 0.027) |
| reversal_k3_now | 0.946 (55) | 0.936 (487) [0.922, 0.946] | 0.938 (1987) [0.929, 0.947] | 0.936 (7042) [0.931, 0.940] | 0.934 (5279) [0.928, 0.939] | 0.968 (31) | 0.297 | flat +0.001 (noise 0.017) |
| reversal_k5_next | 0.559 (84) | 0.493 (558) [0.455, 0.542] | 0.485 (2670) [0.469, 0.502] | 0.486 (9118) [0.477, 0.496] | 0.484 (7128) [0.473, 0.495] | 0.525 (59) | 0.189 | flat -0.003 (noise 0.032) |
| reversal_k5_now | 0.792 (48) | 0.826 (396) [0.804, 0.848] | 0.829 (1682) [0.812, 0.846] | 0.821 (6524) [0.812, 0.829] | 0.815 (4913) [0.805, 0.824] | 0.852 (27) | 0.190 | flat -0.021 (noise 0.026) |
| reversal_k8_next | 0.500 (72) | 0.423 (416) [0.393, 0.456] | 0.407 (1993) [0.391, 0.424] | 0.401 (8813) [0.393, 0.410] | 0.403 (6707) [0.393, 0.413] | 0.395 (38) | 0.122 | flat -0.027 (noise 0.035) |
| reversal_k8_now | 0.720 (50) | 0.689 (399) [0.664, 0.710] | 0.721 (1572) [0.703, 0.740] | 0.701 (6261) [0.691, 0.711] | 0.697 (4674) [0.686, 0.709] | 0.720 (25) | 0.123 | down -0.103 (noise 0.033) |
| overall | 0.510 (22061) | 0.505 (154709) [0.502, 0.509] | 0.506 (662285) [0.505, 0.508] | 0.505 (2604051) [0.504, 0.506] | 0.506 (1920770) [0.505, 0.507] | 0.502 (11789) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08656, 0.1273] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5364, 'levels': [{'threshold': 0.08656, 'calls_per_day': 151.7, 'win_rate': 0.6101}, {'threshold': 0.1273, 'calls_per_day': 38.5, 'win_rate': 0.6384}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42895, 'rate': 0.5313}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15133 | 0.372 | 0.529 (14938) | 0.586 (2097) | 0.774 (2571) |
| volatility: normal | 15133 | 0.382 | 0.531 (15067) | 0.604 (1491) | 0.788 (2408) |
| volatility: wild | 15133 | 0.388 | 0.532 (15091) | 0.572 (1123) | 0.777 (2141) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15299) | 0.589 (1685) | 0.783 (2426) |
| session: Europe 08-13 | 9588 | 0.381 | 0.539 (9543) | 0.606 (1013) | 0.769 (1532) |
| session: US 13-21 | 14871 | 0.383 | 0.535 (14687) | 0.595 (1418) | 0.787 (2360) |
| session: late 21-24 | 5580 | 0.373 | 0.516 (5567) | 0.539 (595) | 0.769 (802) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.366 | 0.399 | 0.283 | 0.283 | 0.483 | 0.239 | 0.494 | 1.084 |
| 6h | 360 | 0.383 | 0.385 | 0.295 | 0.334 | 0.545 | 0.273 | 0.493 | 1.160 |
| 24h | 1440 | 0.379 | 0.371 | 0.290 | 0.325 | 0.546 | 0.267 | 0.491 | 1.172 |
| 7d | 10080 | 0.378 | 0.371 | 0.284 | 0.317 | 0.536 | 0.266 | 0.490 | 1.240 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.222 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.366 / 0.483 / 0.883; 2: 0.348 / 0.417 / 1.000; 3: 0.370 / 0.433 / 0.967; 4: 0.372 / 0.467 / 1.000; 5: 0.394 / 0.500 / 1.000; 6: 0.336 / 0.417 / 1.000; 7: 0.353 / 0.483 / 1.000; 8: 0.392 / 0.517 / 0.933; 9: 0.382 / 0.483 / 0.967; 10: 0.376 / 0.500 / 0.967; 11: 0.370 / 0.500 / 0.967; 12: 0.365 / 0.433 / 0.983; 13: 0.372 / 0.467 / 1.000; 14: 0.403 / 0.600 / 1.000; 15: 0.360 / 0.433 / 1.000
- 6h: 1: 0.383 / 0.545 / 0.897; 2: 0.357 / 0.444 / 0.997; 3: 0.364 / 0.508 / 0.939; 4: 0.358 / 0.444 / 0.953; 5: 0.374 / 0.531 / 0.958; 6: 0.348 / 0.458 / 0.947; 7: 0.357 / 0.461 / 0.983; 8: 0.383 / 0.567 / 0.867; 9: 0.359 / 0.486 / 0.897; 10: 0.356 / 0.480 / 0.886; 11: 0.361 / 0.508 / 0.861; 12: 0.356 / 0.503 / 0.864; 13: 0.361 / 0.522 / 0.886; 14: 0.364 / 0.536 / 0.906; 15: 0.360 / 0.514 / 0.894
- 24h: 1: 0.379 / 0.546 / 0.884; 2: 0.362 / 0.481 / 0.901; 3: 0.362 / 0.494 / 0.901; 4: 0.358 / 0.472 / 0.906; 5: 0.361 / 0.505 / 0.903; 6: 0.355 / 0.471 / 0.903; 7: 0.357 / 0.483 / 0.908; 8: 0.366 / 0.524 / 0.890; 9: 0.363 / 0.507 / 0.896; 10: 0.357 / 0.495 / 0.897; 11: 0.364 / 0.515 / 0.891; 12: 0.357 / 0.492 / 0.891; 13: 0.361 / 0.511 / 0.897; 14: 0.358 / 0.503 / 0.900; 15: 0.355 / 0.488 / 0.898
- 7d: 1: 0.378 / 0.536 / 0.895; 2: 0.360 / 0.486 / 0.900; 3: 0.364 / 0.510 / 0.900; 4: 0.359 / 0.487 / 0.901; 5: 0.362 / 0.505 / 0.901; 6: 0.363 / 0.509 / 0.901; 7: 0.360 / 0.498 / 0.902; 8: 0.360 / 0.508 / 0.899; 9: 0.360 / 0.501 / 0.900; 10: 0.356 / 0.491 / 0.900; 11: 0.360 / 0.504 / 0.899; 12: 0.360 / 0.503 / 0.899; 13: 0.358 / 0.502 / 0.900; 14: 0.360 / 0.508 / 0.901; 15: 0.357 / 0.497 / 0.901
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.497 / 0.900; 3: 0.369 / 0.505 / 0.900; 4: 0.366 / 0.497 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.900; 7: 0.365 / 0.501 / 0.901; 8: 0.365 / 0.504 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.505 / 0.900; 12: 0.364 / 0.504 / 0.900; 13: 0.364 / 0.505 / 0.900; 14: 0.364 / 0.503 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.157 (body 0.116, range 0.198); 'price stays where it was' would score 0.169; colour right 0.550; typical miss of the close 10.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.128 (body 0.087, range 0.168); 'price stays where it was' would score 0.136; colour right 0.522; typical miss of the close 9.5 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.108 (body 0.069, range 0.147); 'price stays where it was' would score 0.122; colour right 0.522; typical miss of the close 12.4 bp; chain ended on the right side 0.438 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.127; colour right 0.508; typical miss of the close 11.1 bp; chain ended on the right side 0.488 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.133; colour right 0.505; typical miss of the close 14.3 bp; chain ended on the right side 0.492 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.192 / 8.5; 3: 0.161 / 10.6; 4: 0.131 / 11.4; 5: 0.120 / 12.1; 6: 0.122 / 13.7; 7: 0.101 / 14.4; 8: 0.097 / 16.1; 9: 0.090 / 16.5; 10: 0.076 / 17.6; 11: 0.077 / 18.1; 12: 0.073 / 18.7; 13: 0.068 / 19.1; 14: 0.063 / 19.6; 15: 0.060 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 213642, probability skill vs chance 0.2427, widened contest next: False
  - now: threshold 0.8436, hit rate recent 0.9487 / long run 0.9404
    - 6h: 17 calls (69 a day), hit rate 1.000, chance 0.285, naive rule 0.520, lift 3.51x
    - 24h: 59 calls (59 a day), hit rate 0.949, chance 0.302, naive rule 0.530, lift 3.15x
    - 7d: 481 calls (69 a day), hit rate 0.942, chance 0.302, naive rule 0.530, lift 3.12x
    - 30d: 1991 calls (66 a day), hit rate 0.938, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5901, hit rate recent 0.7135 / long run 0.6476
    - 6h: 23 calls (93 a day), hit rate 0.783, chance 0.285, lift 2.75x
    - 24h: 76 calls (76 a day), hit rate 0.737, chance 0.302, lift 2.44x
    - 7d: 508 calls (73 a day), hit rate 0.665, chance 0.302, lift 2.20x
    - 30d: 2894 calls (96 a day), hit rate 0.628, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.541; 0.40: 509, 0.564; 0.45: 458, 0.607; 0.50: 397, 0.662; 0.55: 344, 0.717; 0.60: 296, 0.764; 0.65: 246, 0.802; 0.70: 191, 0.843; 0.75: 143, 0.880; 0.80: 98, 0.917; 0.85: 50, 0.947; 0.90: 2, 0.943
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 611, 0.439; 0.35: 517, 0.480; 0.40: 426, 0.516; 0.45: 344, 0.550; 0.50: 255, 0.573; 0.55: 133, 0.607; 0.60: 34, 0.639; 0.65: 4, 0.728
- **K=5**: model 1798416000, labels learned 213640, probability skill vs chance 0.2323, widened contest next: False
  - now: threshold 0.7, hit rate recent 0.8252 / long run 0.8311
    - 6h: 15 calls (61 a day), hit rate 0.800, chance 0.191, naive rule 0.443, lift 4.18x
    - 24h: 53 calls (53 a day), hit rate 0.849, chance 0.195, naive rule 0.458, lift 4.36x
    - 7d: 391 calls (56 a day), hit rate 0.836, chance 0.193, naive rule 0.450, lift 4.34x
    - 30d: 1686 calls (56 a day), hit rate 0.829, chance 0.194, naive rule 0.442, lift 4.28x
  - next: threshold 0.467, hit rate recent 0.5408 / long run 0.4964
    - 6h: 26 calls (106 a day), hit rate 0.615, chance 0.191, lift 3.22x
    - 24h: 104 calls (105 a day), hit rate 0.558, chance 0.195, lift 2.86x
    - 7d: 520 calls (74 a day), hit rate 0.515, chance 0.193, lift 2.67x
    - 30d: 2676 calls (89 a day), hit rate 0.488, chance 0.194, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.477; 0.40: 313, 0.534; 0.45: 252, 0.595; 0.50: 195, 0.650; 0.55: 146, 0.704; 0.60: 113, 0.745; 0.65: 83, 0.781; 0.70: 54, 0.833; 0.75: 24, 0.862; 0.80: 1, 0.974
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.399; 0.35: 270, 0.435; 0.40: 177, 0.468; 0.45: 84, 0.499; 0.50: 23, 0.552; 0.55: 4, 0.487; 0.60: 0, 0.500
- **K=8**: model 1798416000, labels learned 213637, probability skill vs chance 0.2116, widened contest next: False
  - now: threshold 0.585, hit rate recent 0.7079 / long run 0.7177
    - 6h: 14 calls (58 a day), hit rate 0.786, chance 0.124, naive rule 0.381, lift 6.32x
    - 24h: 50 calls (50 a day), hit rate 0.720, chance 0.125, naive rule 0.381, lift 5.75x
    - 7d: 393 calls (56 a day), hit rate 0.700, chance 0.124, naive rule 0.378, lift 5.65x
    - 30d: 1571 calls (52 a day), hit rate 0.719, chance 0.126, naive rule 0.377, lift 5.70x
  - next: threshold 0.3878, hit rate recent 0.4444 / long run 0.4208
    - 6h: 19 calls (78 a day), hit rate 0.421, chance 0.124, lift 3.39x
    - 24h: 70 calls (70 a day), hit rate 0.500, chance 0.125, lift 3.99x
    - 7d: 416 calls (59 a day), hit rate 0.428, chance 0.124, lift 3.45x
    - 30d: 1990 calls (66 a day), hit rate 0.407, chance 0.126, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.416; 0.35: 224, 0.470; 0.40: 167, 0.534; 0.45: 122, 0.590; 0.50: 90, 0.634; 0.55: 68, 0.680; 0.60: 47, 0.729; 0.65: 28, 0.759; 0.70: 11, 0.778; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 181, 0.359; 0.35: 100, 0.392; 0.40: 35, 0.415; 0.45: 8, 0.471; 0.50: 1, 0.469
- **K=13**: model 1798416000, labels learned 213632, probability skill vs chance 0.1859, widened contest next: False
  - now: threshold 0.4768, hit rate recent 0.5689 / long run 0.5756
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.080, naive rule 0.310, lift 6.27x
    - 24h: 50 calls (51 a day), hit rate 0.600, chance 0.074, naive rule 0.308, lift 8.07x
    - 7d: 392 calls (56 a day), hit rate 0.548, chance 0.077, naive rule 0.321, lift 7.12x
    - 30d: 1535 calls (51 a day), hit rate 0.575, chance 0.082, naive rule 0.327, lift 7.06x
  - next: threshold 0.3015, hit rate recent 0.3806 / long run 0.3408
    - 6h: 19 calls (79 a day), hit rate 0.421, chance 0.080, lift 5.28x
    - 24h: 68 calls (69 a day), hit rate 0.412, chance 0.074, lift 5.54x
    - 7d: 385 calls (55 a day), hit rate 0.353, chance 0.077, lift 4.59x
    - 30d: 1696 calls (57 a day), hit rate 0.322, chance 0.082, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.396; 0.35: 113, 0.466; 0.40: 81, 0.516; 0.45: 59, 0.556; 0.50: 42, 0.590; 0.55: 27, 0.625; 0.60: 12, 0.637; 0.65: 3, 0.674; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 66, 0.317; 0.35: 22, 0.351; 0.40: 5, 0.358; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 14.952 | 0.15% | 0.900 | 0.467 | 0.250 | 0.533 | 0.015 |
| 6h | 15.302 | 1.63% | 0.911 | 0.475 | 0.251 | 0.522 | 0.428 |
| 24h | 17.025 | 1.20% | 0.895 | 0.498 | 0.250 | 0.516 | 0.364 |
| 7d | 18.141 | 2.82% | 0.898 | 0.500 | 0.250 | 0.513 | 0.534 |
| 30d | 24.064 | 3.46% | 0.899 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 14.974 | 14.969 | 14.970 | 15.010 | 15.281 | 15.116 | 14.977 | 14.957 | 14.957 | 14.952 |
| 6h | 15.556 | 15.455 | 15.369 | 15.277 | 15.589 | 15.427 | 15.355 | 15.244 | 15.277 | 15.302 |
| 24h | 17.231 | 17.138 | 17.120 | 17.039 | 17.441 | 17.178 | 17.034 | 16.961 | 16.989 | 17.025 |
| 7d | 18.667 | 18.287 | 18.332 | 18.173 | 18.615 | 18.438 | 18.132 | 18.100 | 18.112 | 18.141 |
| 30d | 24.928 | 24.326 | 24.315 | 24.098 | 24.694 | 24.568 | 24.054 | 24.001 | 24.022 | 24.064 |

## Next candle

- candle starting 2026-12-29 12:48 UTC, last close 1547.19
- P(up) 0.457, return quantiles (bp): {'05': -8.588, '10': -6.82, '25': -3.749, '40': -1.94, '50': -0.671, '60': 0.91, '75': 2.937, '90': 6.139, '95': 8.537}
- changepoint probability 0.0398, regime age 156.0 min
- agent weights: empirical 0.045, ewma 0.085, garch 0.111, har 0.203, bocpd 0.017, hmm 0.072, online_qr 0.165, lgbm 0.302

## Learning log

- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- HMM volatility states (sd, bp per minute): [3.79, 6.95, 20.98], current probabilities: [0.227, 0.755, 0.017]
- live generator: {'versions': 60, 'latest_effective': '2026-12-29 13:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.353, 'l_abs': 0.723, 'l_hi': 0.765, 'l_lo': 0.695, 'b05': 0.811, 'b25': 0.66, 'b75': 0.712, 'b95': 0.74}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.128, 1.561, 1.57, 1.759, 2.009, 1.853, 3.617, 3.211, 3.674, 4.623, 4.742, 4.131, 3.965, 4.031]}
- calibration offsets (in sigma): {'05': -0.0165, '10': -0.053, '25': -0.0725, '40': -0.112, '50': -0.085, '60': -0.028, '75': -0.0175, '90': -0.007, '95': 0.0365}
