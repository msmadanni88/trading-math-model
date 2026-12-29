# ETH-USD 60s candle generator - report

- generated: 2026-12-29 04:16 UTC
- last closed candle: 2026-12-29 04:16 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: reversal_k13_now 0.541 in the last 7 days, -0.098 against the 7 before
- WIN RATE FALLING: reversal_k8_now 0.689 in the last 7 days, -0.103 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.490 (670) [0.463, 0.513] | 0.492 (2869) [0.481, 0.504] | 0.509 (11308) [0.501, 0.518] | 0.508 (8336) [0.499, 0.518] | 0.471 (17) | 0.500 | flat -0.004 (noise 0.027) |
| colour_clear | 0.552 (784) | 0.540 (5337) [0.529, 0.550] | 0.541 (22968) [0.537, 0.546] | 0.532 (92206) [0.527, 0.536] | 0.544 (67968) [0.541, 0.547] | 0.504 (131) | 0.500 | flat -0.005 (noise 0.010) |
| colour_confident | 0.573 (276) | 0.597 (1412) [0.578, 0.615] | 0.587 (4377) [0.575, 0.599] | 0.585 (12982) [0.578, 0.592] | 0.585 (12982) [0.578, 0.592] | 0.579 (38) | 0.500 | flat -0.009 (noise 0.021) |
| colour_next | 0.550 (1431) | 0.534 (10031) [0.528, 0.539] | 0.531 (42897) [0.527, 0.534] | 0.523 (168724) [0.520, 0.526] | 0.531 (124375) [0.529, 0.534] | 0.543 (254) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.504 (20034) | 0.501 (140434) [0.498, 0.504] | 0.502 (600481) [0.501, 0.503] | 0.501 (2362059) [0.501, 0.502] | 0.502 (1741173) [0.501, 0.502] | 0.498 (3556) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.618 (89) | 0.646 (432) [0.617, 0.673] | 0.627 (1194) [0.608, 0.645] | 0.616 (3507) [0.603, 0.628] | 0.616 (3507) [0.603, 0.628] | 0.750 (8) | 0.500 | flat +0.058 (noise 0.041) |
| reversal_k13_next | 0.385 (65) | 0.344 (378) [0.301, 0.385] | 0.324 (1688) [0.305, 0.343] | 0.319 (7403) [0.310, 0.327] | 0.326 (5298) [0.317, 0.337] | 0.200 (10) | 0.079 | flat -0.020 (noise 0.036) |
| reversal_k13_now | 0.600 (50) | 0.541 (399) [0.515, 0.572] | 0.577 (1540) [0.555, 0.599] | 0.576 (6087) [0.566, 0.587] | 0.575 (4615) [0.563, 0.588] | 0.800 (5) | 0.079 | down -0.098 (noise 0.037) |
| reversal_k3_next | 0.658 (76) | 0.649 (541) [0.623, 0.674] | 0.626 (2906) [0.613, 0.640] | 0.601 (10712) [0.594, 0.608] | 0.605 (8272) [0.597, 0.614] | 0.500 (6) | 0.297 | flat +0.016 (noise 0.027) |
| reversal_k3_now | 0.946 (55) | 0.936 (487) [0.922, 0.946] | 0.938 (1987) [0.929, 0.947] | 0.936 (7042) [0.931, 0.940] | 0.934 (5279) [0.928, 0.939] | 1.000 (8) | 0.297 | flat +0.001 (noise 0.017) |
| reversal_k5_next | 0.559 (84) | 0.493 (558) [0.455, 0.542] | 0.485 (2670) [0.469, 0.502] | 0.486 (9118) [0.477, 0.496] | 0.484 (7128) [0.473, 0.495] | 0.350 (20) | 0.189 | flat -0.003 (noise 0.032) |
| reversal_k5_now | 0.792 (48) | 0.826 (396) [0.804, 0.848] | 0.829 (1682) [0.812, 0.846] | 0.821 (6524) [0.812, 0.829] | 0.815 (4913) [0.805, 0.824] | 0.857 (7) | 0.190 | flat -0.021 (noise 0.026) |
| reversal_k8_next | 0.500 (72) | 0.423 (416) [0.393, 0.456] | 0.407 (1993) [0.391, 0.424] | 0.401 (8813) [0.393, 0.410] | 0.403 (6707) [0.393, 0.413] | 0.308 (13) | 0.122 | flat -0.027 (noise 0.035) |
| reversal_k8_now | 0.720 (50) | 0.689 (399) [0.664, 0.710] | 0.721 (1572) [0.703, 0.740] | 0.701 (6261) [0.691, 0.711] | 0.697 (4674) [0.686, 0.709] | 0.667 (6) | 0.123 | down -0.103 (noise 0.033) |
| overall | 0.510 (22061) | 0.505 (154709) [0.502, 0.509] | 0.506 (662285) [0.505, 0.508] | 0.505 (2604051) [0.504, 0.506] | 0.506 (1920770) [0.505, 0.507] | 0.501 (3902) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08416, 0.1241] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5339, 'levels': [{'threshold': 0.08416, 'calls_per_day': 149.0, 'win_rate': 0.604}, {'threshold': 0.1241, 'calls_per_day': 38.7, 'win_rate': 0.6324}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42894, 'rate': 0.531}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14963 | 0.371 | 0.529 (14766) | 0.583 (2024) | 0.774 (2535) |
| volatility: normal | 14962 | 0.382 | 0.531 (14900) | 0.607 (1470) | 0.788 (2383) |
| volatility: wild | 14962 | 0.388 | 0.532 (14920) | 0.572 (1109) | 0.776 (2121) |
| session: Asia 00-08 | 15136 | 0.380 | 0.527 (15075) | 0.591 (1635) | 0.783 (2388) |
| session: Europe 08-13 | 9300 | 0.381 | 0.538 (9257) | 0.603 (955) | 0.768 (1489) |
| session: US 13-21 | 14871 | 0.383 | 0.535 (14687) | 0.595 (1418) | 0.787 (2360) |
| session: late 21-24 | 5580 | 0.373 | 0.516 (5567) | 0.539 (595) | 0.769 (802) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.380 | 0.368 | 0.267 | 0.267 | 0.583 | 0.264 | 0.496 | 1.331 |
| 6h | 360 | 0.367 | 0.361 | 0.283 | 0.326 | 0.532 | 0.256 | 0.479 | 1.310 |
| 24h | 1440 | 0.376 | 0.367 | 0.284 | 0.315 | 0.545 | 0.264 | 0.488 | 1.169 |
| 7d | 10080 | 0.377 | 0.370 | 0.284 | 0.316 | 0.534 | 0.264 | 0.490 | 1.258 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.497 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.380 / 0.583 / 0.883; 2: 0.336 / 0.417 / 1.000; 3: 0.331 / 0.400 / 1.000; 4: 0.348 / 0.467 / 1.000; 5: 0.334 / 0.450 / 1.000; 6: 0.342 / 0.467 / 1.000; 7: 0.336 / 0.467 / 1.000; 8: 0.386 / 0.633 / 1.000; 9: 0.386 / 0.533 / 1.000; 10: 0.367 / 0.517 / 1.000; 11: 0.370 / 0.533 / 1.000; 12: 0.359 / 0.483 / 1.000; 13: 0.373 / 0.583 / 0.967; 14: 0.339 / 0.400 / 0.950; 15: 0.344 / 0.467 / 0.967
- 6h: 1: 0.367 / 0.532 / 0.908; 2: 0.365 / 0.487 / 0.986; 3: 0.354 / 0.471 / 0.978; 4: 0.365 / 0.504 / 0.986; 5: 0.347 / 0.493 / 0.986; 6: 0.360 / 0.482 / 0.992; 7: 0.348 / 0.459 / 0.992; 8: 0.358 / 0.515 / 0.967; 9: 0.370 / 0.546 / 0.978; 10: 0.352 / 0.499 / 0.931; 11: 0.366 / 0.546 / 0.917; 12: 0.354 / 0.485 / 0.919; 13: 0.355 / 0.529 / 0.897; 14: 0.351 / 0.490 / 0.897; 15: 0.350 / 0.471 / 0.922
- 24h: 1: 0.376 / 0.545 / 0.886; 2: 0.360 / 0.485 / 0.877; 3: 0.359 / 0.488 / 0.896; 4: 0.359 / 0.487 / 0.894; 5: 0.358 / 0.502 / 0.894; 6: 0.364 / 0.508 / 0.902; 7: 0.360 / 0.501 / 0.896; 8: 0.360 / 0.510 / 0.906; 9: 0.364 / 0.521 / 0.906; 10: 0.354 / 0.495 / 0.905; 11: 0.365 / 0.524 / 0.907; 12: 0.359 / 0.506 / 0.905; 13: 0.360 / 0.520 / 0.907; 14: 0.359 / 0.506 / 0.903; 15: 0.353 / 0.485 / 0.909
- 7d: 1: 0.377 / 0.534 / 0.896; 2: 0.360 / 0.487 / 0.896; 3: 0.364 / 0.509 / 0.900; 4: 0.359 / 0.490 / 0.900; 5: 0.362 / 0.503 / 0.899; 6: 0.364 / 0.511 / 0.900; 7: 0.360 / 0.499 / 0.899; 8: 0.359 / 0.505 / 0.902; 9: 0.359 / 0.499 / 0.902; 10: 0.356 / 0.492 / 0.902; 11: 0.359 / 0.502 / 0.902; 12: 0.359 / 0.503 / 0.902; 13: 0.358 / 0.503 / 0.903; 14: 0.360 / 0.506 / 0.902; 15: 0.357 / 0.496 / 0.903
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.497 / 0.899; 3: 0.369 / 0.505 / 0.900; 4: 0.365 / 0.497 / 0.900; 5: 0.367 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.900; 7: 0.365 / 0.501 / 0.899; 8: 0.365 / 0.504 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.505 / 0.900; 12: 0.364 / 0.504 / 0.900; 13: 0.364 / 0.505 / 0.900; 14: 0.363 / 0.503 / 0.900; 15: 0.363 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.050 (body 0.023, range 0.077); 'price stays where it was' would score 0.087; colour right 0.467; typical miss of the close 17.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.081 (body 0.050, range 0.112); 'price stays where it was' would score 0.114; colour right 0.507; typical miss of the close 16.4 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.115 (body 0.076, range 0.154); 'price stays where it was' would score 0.113; colour right 0.515; typical miss of the close 12.1 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.121 (body 0.079, range 0.163); 'price stays where it was' would score 0.127; colour right 0.505; typical miss of the close 11.4 bp; chain ended on the right side 0.488 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 14.3 bp; chain ended on the right side 0.492 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.192 / 8.5; 3: 0.160 / 10.6; 4: 0.131 / 11.5; 5: 0.119 / 12.2; 6: 0.121 / 13.8; 7: 0.100 / 14.5; 8: 0.096 / 16.3; 9: 0.089 / 16.5; 10: 0.076 / 17.7; 11: 0.077 / 18.1; 12: 0.074 / 18.6; 13: 0.068 / 19.2; 14: 0.063 / 19.7; 15: 0.059 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 213130, probability skill vs chance 0.2337, widened contest next: False
  - now: threshold 0.844, hit rate recent 0.9426 / long run 0.9397
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.334, naive rule 0.560, lift 2.77x
    - 24h: 56 calls (56 a day), hit rate 0.946, chance 0.291, naive rule 0.511, lift 3.26x
    - 7d: 477 calls (68 a day), hit rate 0.937, chance 0.301, naive rule 0.528, lift 3.11x
    - 30d: 1989 calls (66 a day), hit rate 0.938, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5898, hit rate recent 0.6646 / long run 0.6399
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.334, lift 2.25x
    - 24h: 70 calls (70 a day), hit rate 0.614, chance 0.291, lift 2.11x
    - 7d: 531 calls (76 a day), hit rate 0.646, chance 0.301, lift 2.14x
    - 30d: 2891 calls (96 a day), hit rate 0.625, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 535, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.608; 0.50: 397, 0.663; 0.55: 343, 0.717; 0.60: 296, 0.764; 0.65: 245, 0.802; 0.70: 191, 0.842; 0.75: 142, 0.879; 0.80: 98, 0.916; 0.85: 50, 0.947; 0.90: 2, 0.942
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 611, 0.438; 0.35: 517, 0.479; 0.40: 426, 0.516; 0.45: 343, 0.549; 0.50: 254, 0.571; 0.55: 132, 0.605; 0.60: 34, 0.634; 0.65: 4, 0.725
- **K=5**: model 1798416000, labels learned 213128, probability skill vs chance 0.2242, widened contest next: False
  - now: threshold 0.7004, hit rate recent 0.8158 / long run 0.8305
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.186, naive rule 0.429, lift 3.92x
    - 24h: 48 calls (48 a day), hit rate 0.812, chance 0.187, naive rule 0.431, lift 4.34x
    - 7d: 391 calls (56 a day), hit rate 0.826, chance 0.193, naive rule 0.450, lift 4.28x
    - 30d: 1683 calls (56 a day), hit rate 0.829, chance 0.194, naive rule 0.441, lift 4.28x
  - next: threshold 0.464, hit rate recent 0.4892 / long run 0.4885
    - 6h: 28 calls (114 a day), hit rate 0.393, chance 0.186, lift 2.12x
    - 24h: 94 calls (94 a day), hit rate 0.532, chance 0.187, lift 2.84x
    - 7d: 542 calls (77 a day), hit rate 0.498, chance 0.193, lift 2.58x
    - 30d: 2670 calls (89 a day), hit rate 0.485, chance 0.194, lift 2.51x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 376, 0.477; 0.40: 312, 0.535; 0.45: 251, 0.596; 0.50: 195, 0.649; 0.55: 146, 0.703; 0.60: 112, 0.745; 0.65: 83, 0.782; 0.70: 54, 0.833; 0.75: 24, 0.863; 0.80: 1, 0.972
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.397; 0.35: 270, 0.433; 0.40: 176, 0.467; 0.45: 83, 0.497; 0.50: 23, 0.549; 0.55: 4, 0.479; 0.60: 0, 0.500
- **K=8**: model 1798416000, labels learned 213125, probability skill vs chance 0.2075, widened contest next: False
  - now: threshold 0.5836, hit rate recent 0.6923 / long run 0.7171
    - 6h: 10 calls (41 a day), hit rate 0.700, chance 0.120, naive rule 0.347, lift 5.83x
    - 24h: 48 calls (48 a day), hit rate 0.708, chance 0.124, naive rule 0.369, lift 5.71x
    - 7d: 395 calls (56 a day), hit rate 0.686, chance 0.123, naive rule 0.374, lift 5.58x
    - 30d: 1571 calls (52 a day), hit rate 0.720, chance 0.126, naive rule 0.377, lift 5.71x
  - next: threshold 0.386, hit rate recent 0.4554 / long run 0.4201
    - 6h: 18 calls (74 a day), hit rate 0.389, chance 0.120, lift 3.24x
    - 24h: 78 calls (79 a day), hit rate 0.487, chance 0.124, lift 3.92x
    - 7d: 415 calls (59 a day), hit rate 0.419, chance 0.123, lift 3.41x
    - 30d: 1988 calls (66 a day), hit rate 0.407, chance 0.126, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.415; 0.35: 224, 0.469; 0.40: 166, 0.535; 0.45: 121, 0.591; 0.50: 90, 0.635; 0.55: 68, 0.681; 0.60: 47, 0.730; 0.65: 28, 0.762; 0.70: 11, 0.778; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 180, 0.359; 0.35: 100, 0.392; 0.40: 34, 0.414; 0.45: 8, 0.477; 0.50: 1, 0.484
- **K=13**: model 1798416000, labels learned 213120, probability skill vs chance 0.1832, widened contest next: False
  - now: threshold 0.4748, hit rate recent 0.5819 / long run 0.5772
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.067, naive rule 0.255, lift 9.00x
    - 24h: 46 calls (46 a day), hit rate 0.630, chance 0.083, naive rule 0.331, lift 7.61x
    - 7d: 394 calls (56 a day), hit rate 0.543, chance 0.077, naive rule 0.320, lift 7.04x
    - 30d: 1539 calls (51 a day), hit rate 0.577, chance 0.081, naive rule 0.327, lift 7.08x
  - next: threshold 0.303, hit rate recent 0.355 / long run 0.3366
    - 6h: 15 calls (63 a day), hit rate 0.267, chance 0.067, lift 4.00x
    - 24h: 66 calls (67 a day), hit rate 0.364, chance 0.083, lift 4.39x
    - 7d: 378 calls (54 a day), hit rate 0.344, chance 0.077, lift 4.46x
    - 30d: 1687 calls (56 a day), hit rate 0.321, chance 0.081, lift 3.94x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.398; 0.35: 113, 0.468; 0.40: 81, 0.518; 0.45: 59, 0.559; 0.50: 42, 0.593; 0.55: 27, 0.631; 0.60: 13, 0.639; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 65, 0.317; 0.35: 22, 0.353; 0.40: 5, 0.358; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 12.901 | 1.54% | 0.900 | 0.550 | 0.251 | 0.467 | 0.424 |
| 6h | 18.351 | 0.22% | 0.903 | 0.519 | 0.251 | 0.496 | 0.230 |
| 24h | 17.421 | 1.60% | 0.891 | 0.507 | 0.250 | 0.504 | 0.421 |
| 7d | 18.574 | 2.82% | 0.899 | 0.500 | 0.250 | 0.512 | 0.534 |
| 30d | 24.094 | 3.50% | 0.900 | 0.500 | 0.250 | 0.514 | 0.685 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 13.104 | 13.005 | 12.944 | 12.992 | 13.174 | 12.910 | 13.053 | 12.734 | 12.875 | 12.901 |
| 6h | 18.391 | 18.408 | 18.446 | 18.373 | 19.097 | 18.500 | 18.411 | 18.258 | 18.301 | 18.351 |
| 24h | 17.704 | 17.513 | 17.516 | 17.435 | 17.866 | 17.558 | 17.436 | 17.366 | 17.381 | 17.421 |
| 7d | 19.113 | 18.728 | 18.770 | 18.613 | 19.059 | 18.878 | 18.564 | 18.533 | 18.545 | 18.574 |
| 30d | 24.967 | 24.362 | 24.347 | 24.128 | 24.733 | 24.600 | 24.085 | 24.033 | 24.052 | 24.094 |

## Next candle

- candle starting 2026-12-29 04:16 UTC, last close 1580.86
- P(up) 0.5128, return quantiles (bp): {'05': -6.734, '10': -5.035, '25': -2.266, '40': -0.79, '50': 0.113, '60': 0.846, '75': 2.752, '90': 5.475, '95': 7.68}
- changepoint probability 0.1152, regime age 82.2 min
- agent weights: empirical 0.055, ewma 0.098, garch 0.095, har 0.175, bocpd 0.007, hmm 0.074, online_qr 0.163, lgbm 0.333

## Learning log

- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.86, 7.04, 21.06], current probabilities: [0.958, 0.039, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-29 04:25 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.365, 'l_abs': 0.732, 'l_hi': 0.748, 'l_lo': 0.694, 'b05': 0.791, 'b25': 0.679, 'b75': 0.685, 'b95': 0.777}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [3.079, 2.292, 2.76, 3.154, 3.196, 4.141, 2.915, 3.289, 3.272, 3.303, 3.598, 3.753, 4.143, 4.129]}
- calibration offsets (in sigma): {'05': -0.0025, '10': -0.015, '25': 0.0675, '40': 0.03, '50': 0.035, '60': -0.0, '75': 0.0425, '90': 0.025, '95': 0.0725}
