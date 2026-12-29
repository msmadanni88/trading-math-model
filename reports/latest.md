# ETH-USD 60s candle generator - report

- generated: 2026-12-29 20:31 UTC
- last closed candle: 2026-12-29 20:31 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: reversal_k13_now 0.541 in the last 7 days, -0.098 against the 7 before
- WIN RATE FALLING: reversal_k8_now 0.689 in the last 7 days, -0.103 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.490 (670) [0.463, 0.513] | 0.492 (2869) [0.481, 0.504] | 0.509 (11308) [0.501, 0.518] | 0.508 (8336) [0.499, 0.518] | 0.561 (82) | 0.500 | flat -0.004 (noise 0.027) |
| colour_clear | 0.552 (784) | 0.540 (5337) [0.529, 0.550] | 0.541 (22968) [0.537, 0.546] | 0.532 (92206) [0.527, 0.536] | 0.544 (67968) [0.541, 0.547] | 0.548 (692) | 0.500 | flat -0.005 (noise 0.010) |
| colour_confident | 0.573 (276) | 0.597 (1412) [0.578, 0.615] | 0.587 (4377) [0.575, 0.599] | 0.585 (12982) [0.578, 0.592] | 0.585 (12982) [0.578, 0.592] | 0.613 (204) | 0.500 | flat -0.009 (noise 0.021) |
| colour_next | 0.550 (1431) | 0.534 (10031) [0.528, 0.539] | 0.531 (42897) [0.527, 0.534] | 0.523 (168724) [0.520, 0.526] | 0.531 (124375) [0.529, 0.534] | 0.550 (1225) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.504 (20034) | 0.501 (140434) [0.498, 0.504] | 0.502 (600481) [0.501, 0.503] | 0.501 (2362059) [0.501, 0.502] | 0.502 (1741173) [0.501, 0.502] | 0.503 (17150) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.618 (89) | 0.646 (432) [0.617, 0.673] | 0.627 (1194) [0.608, 0.645] | 0.616 (3507) [0.603, 0.628] | 0.616 (3507) [0.603, 0.628] | 0.673 (55) | 0.500 | flat +0.058 (noise 0.041) |
| reversal_k13_next | 0.385 (65) | 0.344 (378) [0.301, 0.385] | 0.324 (1688) [0.305, 0.343] | 0.319 (7403) [0.310, 0.327] | 0.326 (5298) [0.317, 0.337] | 0.429 (70) | 0.079 | flat -0.020 (noise 0.036) |
| reversal_k13_now | 0.600 (50) | 0.541 (399) [0.515, 0.572] | 0.577 (1540) [0.555, 0.599] | 0.576 (6087) [0.566, 0.587] | 0.575 (4615) [0.563, 0.588] | 0.691 (42) | 0.079 | down -0.098 (noise 0.037) |
| reversal_k3_next | 0.658 (76) | 0.649 (541) [0.623, 0.674] | 0.626 (2906) [0.613, 0.640] | 0.601 (10712) [0.594, 0.608] | 0.605 (8272) [0.597, 0.614] | 0.635 (63) | 0.297 | flat +0.016 (noise 0.027) |
| reversal_k3_now | 0.946 (55) | 0.936 (487) [0.922, 0.946] | 0.938 (1987) [0.929, 0.947] | 0.936 (7042) [0.931, 0.940] | 0.934 (5279) [0.928, 0.939] | 0.963 (54) | 0.297 | flat +0.001 (noise 0.017) |
| reversal_k5_next | 0.559 (84) | 0.493 (558) [0.455, 0.542] | 0.485 (2670) [0.469, 0.502] | 0.486 (9118) [0.477, 0.496] | 0.484 (7128) [0.473, 0.495] | 0.556 (90) | 0.189 | flat -0.003 (noise 0.032) |
| reversal_k5_now | 0.792 (48) | 0.826 (396) [0.804, 0.848] | 0.829 (1682) [0.812, 0.846] | 0.821 (6524) [0.812, 0.829] | 0.815 (4913) [0.805, 0.824] | 0.841 (44) | 0.190 | flat -0.021 (noise 0.026) |
| reversal_k8_next | 0.500 (72) | 0.423 (416) [0.393, 0.456] | 0.407 (1993) [0.391, 0.424] | 0.401 (8813) [0.393, 0.410] | 0.403 (6707) [0.393, 0.413] | 0.458 (59) | 0.122 | flat -0.027 (noise 0.035) |
| reversal_k8_now | 0.720 (50) | 0.689 (399) [0.664, 0.710] | 0.721 (1572) [0.703, 0.740] | 0.701 (6261) [0.691, 0.711] | 0.697 (4674) [0.686, 0.709] | 0.744 (43) | 0.123 | down -0.103 (noise 0.033) |
| overall | 0.510 (22061) | 0.505 (154709) [0.502, 0.509] | 0.506 (662285) [0.505, 0.508] | 0.505 (2604051) [0.504, 0.506] | 0.506 (1920770) [0.505, 0.507] | 0.509 (18922) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08738, 0.1285] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5363, 'levels': [{'threshold': 0.08738, 'calls_per_day': 150.9, 'win_rate': 0.6183}, {'threshold': 0.1285, 'calls_per_day': 37.8, 'win_rate': 0.6278}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42896, 'rate': 0.5315}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15288 | 0.372 | 0.530 (15092) | 0.587 (2121) | 0.774 (2599) |
| volatility: normal | 15287 | 0.382 | 0.531 (15220) | 0.605 (1507) | 0.788 (2431) |
| volatility: wild | 15287 | 0.388 | 0.532 (15245) | 0.572 (1141) | 0.779 (2166) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15299) | 0.589 (1685) | 0.783 (2426) |
| session: Europe 08-13 | 9600 | 0.382 | 0.539 (9555) | 0.606 (1014) | 0.769 (1536) |
| session: US 13-21 | 15322 | 0.383 | 0.535 (15136) | 0.597 (1475) | 0.789 (2432) |
| session: late 21-24 | 5580 | 0.373 | 0.516 (5567) | 0.539 (595) | 0.769 (802) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.415 | 0.374 | 0.271 | 0.271 | 0.650 | 0.325 | 0.505 | 0.995 |
| 6h | 360 | 0.398 | 0.397 | 0.300 | 0.344 | 0.546 | 0.276 | 0.521 | 1.024 |
| 24h | 1440 | 0.383 | 0.376 | 0.294 | 0.326 | 0.547 | 0.270 | 0.495 | 1.121 |
| 7d | 10080 | 0.378 | 0.371 | 0.284 | 0.317 | 0.537 | 0.266 | 0.490 | 1.228 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.532 | 0.264 | 0.498 | 1.218 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.415 / 0.650 / 0.900; 2: 0.357 / 0.433 / 0.817; 3: 0.390 / 0.500 / 0.867; 4: 0.336 / 0.450 / 0.850; 5: 0.384 / 0.517 / 0.867; 6: 0.367 / 0.483 / 0.883; 7: 0.359 / 0.450 / 0.800; 8: 0.363 / 0.483 / 0.983; 9: 0.371 / 0.583 / 0.917; 10: 0.376 / 0.483 / 0.967; 11: 0.363 / 0.500 / 0.983; 12: 0.371 / 0.517 / 0.983; 13: 0.372 / 0.517 / 0.950; 14: 0.399 / 0.583 / 0.933; 15: 0.346 / 0.467 / 0.917
- 6h: 1: 0.398 / 0.546 / 0.903; 2: 0.381 / 0.485 / 0.811; 3: 0.393 / 0.521 / 0.856; 4: 0.379 / 0.468 / 0.800; 5: 0.382 / 0.485 / 0.794; 6: 0.405 / 0.549 / 0.836; 7: 0.390 / 0.518 / 0.753; 8: 0.379 / 0.518 / 0.964; 9: 0.397 / 0.557 / 0.908; 10: 0.384 / 0.504 / 0.956; 11: 0.381 / 0.501 / 0.972; 12: 0.386 / 0.540 / 0.981; 13: 0.387 / 0.526 / 0.958; 14: 0.400 / 0.565 / 0.950; 15: 0.360 / 0.432 / 0.947
- 24h: 1: 0.383 / 0.547 / 0.896; 2: 0.365 / 0.477 / 0.913; 3: 0.370 / 0.509 / 0.909; 4: 0.363 / 0.470 / 0.898; 5: 0.366 / 0.507 / 0.899; 6: 0.364 / 0.483 / 0.908; 7: 0.363 / 0.489 / 0.890; 8: 0.370 / 0.528 / 0.921; 9: 0.372 / 0.523 / 0.911; 10: 0.361 / 0.492 / 0.913; 11: 0.368 / 0.514 / 0.910; 12: 0.366 / 0.514 / 0.914; 13: 0.367 / 0.521 / 0.912; 14: 0.369 / 0.528 / 0.915; 15: 0.354 / 0.471 / 0.915
- 7d: 1: 0.378 / 0.537 / 0.896; 2: 0.360 / 0.485 / 0.899; 3: 0.365 / 0.510 / 0.900; 4: 0.359 / 0.487 / 0.897; 5: 0.362 / 0.506 / 0.897; 6: 0.364 / 0.510 / 0.898; 7: 0.360 / 0.499 / 0.895; 8: 0.360 / 0.508 / 0.902; 9: 0.360 / 0.504 / 0.900; 10: 0.356 / 0.492 / 0.902; 11: 0.359 / 0.503 / 0.902; 12: 0.360 / 0.506 / 0.903; 13: 0.359 / 0.505 / 0.903; 14: 0.361 / 0.510 / 0.903; 15: 0.357 / 0.496 / 0.903
- 30d: 1: 0.381 / 0.532 / 0.894; 2: 0.367 / 0.497 / 0.899; 3: 0.369 / 0.504 / 0.900; 4: 0.366 / 0.497 / 0.899; 5: 0.368 / 0.501 / 0.899; 6: 0.367 / 0.500 / 0.900; 7: 0.365 / 0.501 / 0.899; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.506 / 0.900; 10: 0.364 / 0.501 / 0.901; 11: 0.365 / 0.505 / 0.901; 12: 0.365 / 0.504 / 0.901; 13: 0.365 / 0.505 / 0.901; 14: 0.364 / 0.503 / 0.901; 15: 0.364 / 0.499 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.092 (body 0.078, range 0.106); 'price stays where it was' would score 0.160; colour right 0.467; typical miss of the close 13.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.147 (body 0.103, range 0.190); 'price stays where it was' would score 0.142; colour right 0.549; typical miss of the close 12.7 bp; chain ended on the right side 0.667 of 24 chains; n=360
- 24h: match 0.117 (body 0.077, range 0.156); 'price stays where it was' would score 0.131; colour right 0.522; typical miss of the close 11.9 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.127; colour right 0.508; typical miss of the close 11.1 bp; chain ended on the right side 0.493 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 14.3 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.191 / 8.5; 3: 0.160 / 10.7; 4: 0.131 / 11.4; 5: 0.119 / 12.2; 6: 0.121 / 13.8; 7: 0.100 / 14.5; 8: 0.097 / 16.1; 9: 0.090 / 16.5; 10: 0.076 / 17.7; 11: 0.077 / 18.1; 12: 0.073 / 18.7; 13: 0.068 / 19.1; 14: 0.063 / 19.6; 15: 0.061 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 214105, probability skill vs chance 0.2434, widened contest next: False
  - now: threshold 0.8435, hit rate recent 0.9508 / long run 0.941
    - 6h: 18 calls (73 a day), hit rate 0.944, chance 0.308, naive rule 0.506, lift 3.06x
    - 24h: 63 calls (63 a day), hit rate 0.952, chance 0.305, naive rule 0.526, lift 3.12x
    - 7d: 485 calls (69 a day), hit rate 0.944, chance 0.302, naive rule 0.529, lift 3.13x
    - 30d: 1997 calls (67 a day), hit rate 0.937, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5908, hit rate recent 0.6382 / long run 0.6404
    - 6h: 18 calls (73 a day), hit rate 0.556, chance 0.308, lift 1.80x
    - 24h: 73 calls (73 a day), hit rate 0.685, chance 0.305, lift 2.25x
    - 7d: 494 calls (71 a day), hit rate 0.660, chance 0.302, lift 2.19x
    - 30d: 2909 calls (97 a day), hit rate 0.626, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.516; 0.35: 536, 0.540; 0.40: 509, 0.563; 0.45: 459, 0.605; 0.50: 398, 0.661; 0.55: 344, 0.716; 0.60: 296, 0.763; 0.65: 247, 0.802; 0.70: 192, 0.842; 0.75: 143, 0.880; 0.80: 98, 0.917; 0.85: 50, 0.947; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 611, 0.438; 0.35: 518, 0.479; 0.40: 427, 0.516; 0.45: 345, 0.549; 0.50: 257, 0.572; 0.55: 135, 0.607; 0.60: 35, 0.635; 0.65: 5, 0.714
- **K=5**: model 1798416000, labels learned 214103, probability skill vs chance 0.2402, widened contest next: False
  - now: threshold 0.6999, hit rate recent 0.8218 / long run 0.8309
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.195, naive rule 0.445, lift 3.84x
    - 24h: 52 calls (52 a day), hit rate 0.808, chance 0.191, naive rule 0.440, lift 4.23x
    - 7d: 388 calls (55 a day), hit rate 0.835, chance 0.193, naive rule 0.451, lift 4.32x
    - 30d: 1696 calls (57 a day), hit rate 0.829, chance 0.193, naive rule 0.440, lift 4.29x
  - next: threshold 0.4681, hit rate recent 0.5758 / long run 0.5023
    - 6h: 20 calls (82 a day), hit rate 0.650, chance 0.195, lift 3.33x
    - 24h: 107 calls (108 a day), hit rate 0.570, chance 0.191, lift 2.99x
    - 7d: 517 calls (74 a day), hit rate 0.522, chance 0.193, lift 2.70x
    - 30d: 2681 calls (89 a day), hit rate 0.488, chance 0.193, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.439; 0.35: 377, 0.476; 0.40: 313, 0.534; 0.45: 252, 0.595; 0.50: 196, 0.649; 0.55: 147, 0.704; 0.60: 113, 0.745; 0.65: 83, 0.781; 0.70: 55, 0.833; 0.75: 24, 0.861; 0.80: 1, 0.977
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.399; 0.35: 270, 0.435; 0.40: 178, 0.468; 0.45: 84, 0.499; 0.50: 24, 0.552; 0.55: 4, 0.487; 0.60: 0, 0.500
- **K=8**: model 1798416000, labels learned 214100, probability skill vs chance 0.2242, widened contest next: False
  - now: threshold 0.5861, hit rate recent 0.7237 / long run 0.7195
    - 6h: 13 calls (53 a day), hit rate 0.769, chance 0.140, naive rule 0.402, lift 5.49x
    - 24h: 52 calls (52 a day), hit rate 0.712, chance 0.130, naive rule 0.379, lift 5.47x
    - 7d: 394 calls (56 a day), hit rate 0.703, chance 0.125, naive rule 0.381, lift 5.62x
    - 30d: 1579 calls (53 a day), hit rate 0.719, chance 0.126, naive rule 0.376, lift 5.69x
  - next: threshold 0.383, hit rate recent 0.4853 / long run 0.426
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.140, lift 4.76x
    - 24h: 71 calls (71 a day), hit rate 0.507, chance 0.130, lift 3.90x
    - 7d: 418 calls (60 a day), hit rate 0.431, chance 0.125, lift 3.44x
    - 30d: 1989 calls (66 a day), hit rate 0.408, chance 0.126, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.415; 0.35: 225, 0.470; 0.40: 168, 0.535; 0.45: 122, 0.591; 0.50: 90, 0.634; 0.55: 68, 0.681; 0.60: 47, 0.729; 0.65: 28, 0.759; 0.70: 11, 0.775; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 182, 0.360; 0.35: 101, 0.393; 0.40: 35, 0.416; 0.45: 8, 0.467; 0.50: 1, 0.433
- **K=13**: model 1798416000, labels learned 214095, probability skill vs chance 0.2113, widened contest next: False
  - now: threshold 0.4768, hit rate recent 0.6358 / long run 0.5832
    - 6h: 12 calls (50 a day), hit rate 0.833, chance 0.091, naive rule 0.376, lift 9.13x
    - 24h: 53 calls (54 a day), hit rate 0.660, chance 0.079, naive rule 0.329, lift 8.33x
    - 7d: 387 calls (55 a day), hit rate 0.561, chance 0.078, naive rule 0.329, lift 7.15x
    - 30d: 1543 calls (51 a day), hit rate 0.578, chance 0.082, naive rule 0.327, lift 7.07x
  - next: threshold 0.3018, hit rate recent 0.4289 / long run 0.3491
    - 6h: 24 calls (100 a day), hit rate 0.500, chance 0.091, lift 5.48x
    - 24h: 81 calls (82 a day), hit rate 0.432, chance 0.079, lift 5.45x
    - 7d: 391 calls (56 a day), hit rate 0.373, chance 0.078, lift 4.76x
    - 30d: 1709 calls (57 a day), hit rate 0.325, chance 0.082, lift 3.98x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.398; 0.35: 114, 0.469; 0.40: 82, 0.519; 0.45: 60, 0.559; 0.50: 42, 0.593; 0.55: 27, 0.625; 0.60: 13, 0.637; 0.65: 3, 0.670; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 66, 0.320; 0.35: 22, 0.355; 0.40: 5, 0.356; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.503 | 0.04% | 0.917 | 0.517 | 0.250 | 0.517 | 0.059 |
| 6h | 23.481 | 3.35% | 0.906 | 0.494 | 0.249 | 0.552 | 0.493 |
| 24h | 18.157 | 1.62% | 0.900 | 0.497 | 0.250 | 0.514 | 0.468 |
| 7d | 18.107 | 2.89% | 0.899 | 0.498 | 0.250 | 0.514 | 0.539 |
| 30d | 24.093 | 3.45% | 0.899 | 0.499 | 0.250 | 0.514 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.509 | 15.508 | 15.468 | 15.476 | 15.639 | 15.453 | 15.414 | 15.493 | 15.436 | 15.503 |
| 6h | 24.296 | 23.645 | 23.546 | 23.463 | 23.842 | 23.798 | 23.453 | 23.488 | 23.463 | 23.481 |
| 24h | 18.456 | 18.281 | 18.231 | 18.159 | 18.553 | 18.341 | 18.168 | 18.101 | 18.124 | 18.157 |
| 7d | 18.647 | 18.255 | 18.298 | 18.141 | 18.575 | 18.404 | 18.097 | 18.068 | 18.079 | 18.107 |
| 30d | 24.953 | 24.349 | 24.342 | 24.125 | 24.712 | 24.598 | 24.080 | 24.029 | 24.049 | 24.093 |

## Next candle

- candle starting 2026-12-29 20:31 UTC, last close 1530.86
- P(up) 0.4648, return quantiles (bp): {'05': -8.112, '10': -6.199, '25': -3.504, '40': -1.463, '50': -0.311, '60': 0.597, '75': 3.163, '90': 6.194, '95': 8.109}
- changepoint probability 0.0599, regime age 82.0 min
- agent weights: empirical 0.014, ewma 0.090, garch 0.134, har 0.209, bocpd 0.025, hmm 0.052, online_qr 0.221, lgbm 0.256

## Learning log

- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- HMM volatility states (sd, bp per minute): [3.79, 6.95, 20.98], current probabilities: [0.926, 0.069, 0.005]
- live generator: {'versions': 60, 'latest_effective': '2026-12-29 20:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.619, 'l_abs': 0.619, 'l_hi': 0.793, 'l_lo': 0.711, 'b05': 0.793, 'b25': 0.561, 'b75': 0.713, 'b95': 0.708}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.5, 1.6], [1.5, 1.6], [1.5, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.5], [1.5, 1.6], [1.5, 1.6], [1.4, 1.6]], 'cone_width': [2.814, 2.362, 3.995, 4.476, 3.713, 7.178, 2.054, 3.006, 2.26, 2.328, 2.249, 2.253, 2.297, 2.43]}
- calibration offsets (in sigma): {'05': -0.015, '10': -0.04, '25': -0.085, '40': -0.06, '50': -0.04, '60': -0.06, '75': 0.045, '90': 0.03, '95': 0.025}
