# ETH-USD 60s candle generator - report

- generated: 2026-12-28 12:01 UTC
- last closed candle: 2026-12-28 12:01 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: reversal_k13_now 0.548 in the last 7 days, -0.079 against the 7 before
- WIN RATE FALLING: reversal_k8_now 0.698 in the last 7 days, -0.092 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.485 (670) [0.458, 0.509] | 0.495 (2868) [0.483, 0.508] | 0.509 (11212) [0.501, 0.518] | 0.508 (8240) [0.499, 0.518] | 0.583 (48) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.565 (749) | 0.538 (5325) [0.527, 0.549] | 0.541 (22951) [0.537, 0.545] | 0.531 (91422) [0.527, 0.535] | 0.544 (67184) [0.541, 0.547] | 0.559 (401) | 0.500 | flat -0.006 (noise 0.010) |
| colour_confident | 0.620 (292) | 0.605 (1249) [0.586, 0.621] | 0.589 (4289) [0.577, 0.601] | 0.585 (12706) [0.578, 0.592] | 0.585 (12706) [0.578, 0.592] | 0.556 (142) | 0.500 | flat +0.009 (noise 0.021) |
| colour_next | 0.539 (1434) | 0.531 (10035) [0.527, 0.534] | 0.530 (42901) [0.527, 0.533] | 0.523 (167293) [0.520, 0.526] | 0.531 (122944) [0.529, 0.533] | 0.566 (719) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.511 (20076) | 0.501 (140490) [0.498, 0.504] | 0.502 (600537) [0.501, 0.503] | 0.501 (2342025) [0.501, 0.502] | 0.502 (1721139) [0.501, 0.502] | 0.511 (10066) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.671 (140) | 0.649 (353) [0.609, 0.678] | 0.627 (1154) [0.607, 0.646] | 0.616 (3418) [0.602, 0.629] | 0.616 (3418) [0.602, 0.629] | 0.630 (46) | 0.500 | flat +0.050 (noise 0.040) |
| reversal_k13_next | 0.364 (66) | 0.331 (363) [0.290, 0.373] | 0.323 (1667) [0.303, 0.344] | 0.318 (7338) [0.310, 0.327] | 0.326 (5233) [0.316, 0.336] | 0.345 (29) | 0.079 | flat -0.026 (noise 0.036) |
| reversal_k13_now | 0.549 (51) | 0.548 (398) [0.517, 0.584] | 0.579 (1551) [0.557, 0.601] | 0.576 (6037) [0.566, 0.587] | 0.575 (4565) [0.563, 0.588] | 0.583 (24) | 0.079 | down -0.079 (noise 0.037) |
| reversal_k3_next | 0.625 (56) | 0.639 (602) [0.617, 0.667] | 0.627 (2924) [0.614, 0.641] | 0.601 (10636) [0.593, 0.608] | 0.605 (8196) [0.596, 0.613] | 0.618 (34) | 0.297 | flat +0.013 (noise 0.026) |
| reversal_k3_now | 0.947 (75) | 0.939 (492) [0.925, 0.950] | 0.937 (1995) [0.928, 0.946] | 0.936 (6987) [0.931, 0.940] | 0.934 (5224) [0.928, 0.939] | 0.960 (25) | 0.297 | flat -0.002 (noise 0.016) |
| reversal_k5_next | 0.448 (58) | 0.468 (671) [0.442, 0.516] | 0.485 (2649) [0.468, 0.502] | 0.485 (9034) [0.476, 0.494] | 0.483 (7044) [0.472, 0.494] | 0.543 (35) | 0.190 | flat -0.037 (noise 0.026) |
| reversal_k5_now | 0.823 (62) | 0.828 (412) [0.807, 0.849] | 0.832 (1681) [0.815, 0.849] | 0.821 (6476) [0.812, 0.829] | 0.815 (4865) [0.806, 0.824] | 0.714 (21) | 0.190 | flat -0.032 (noise 0.026) |
| reversal_k8_next | 0.375 (64) | 0.406 (387) [0.386, 0.431] | 0.407 (1980) [0.390, 0.423] | 0.400 (8741) [0.392, 0.409] | 0.402 (6635) [0.393, 0.411] | 0.417 (36) | 0.122 | flat -0.036 (noise 0.034) |
| reversal_k8_now | 0.710 (69) | 0.698 (397) [0.667, 0.728] | 0.722 (1584) [0.704, 0.741] | 0.701 (6211) [0.691, 0.711] | 0.696 (4624) [0.686, 0.708] | 0.720 (25) | 0.123 | down -0.092 (noise 0.033) |
| overall | 0.515 (22107) | 0.505 (154917) [0.502, 0.508] | 0.506 (662337) [0.505, 0.508] | 0.505 (2581990) [0.504, 0.506] | 0.506 (1898709) [0.505, 0.506] | 0.516 (11062) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08138, 0.1201] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5331, 'levels': [{'threshold': 0.08138, 'calls_per_day': 151.2, 'win_rate': 0.6068}, {'threshold': 0.1201, 'calls_per_day': 39.3, 'win_rate': 0.6449}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5306}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15118 | 0.372 | 0.530 (14924) | 0.579 (2018) | 0.772 (2571) |
| volatility: normal | 15117 | 0.382 | 0.531 (15054) | 0.609 (1445) | 0.787 (2410) |
| volatility: wild | 15117 | 0.388 | 0.533 (15077) | 0.571 (1123) | 0.769 (2154) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15300) | 0.589 (1658) | 0.781 (2438) |
| session: Europe 08-13 | 9541 | 0.382 | 0.539 (9498) | 0.599 (978) | 0.771 (1530) |
| session: US 13-21 | 14871 | 0.384 | 0.535 (14690) | 0.594 (1372) | 0.777 (2362) |
| session: late 21-24 | 5580 | 0.374 | 0.517 (5567) | 0.538 (578) | 0.769 (805) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.379 | 0.380 | 0.274 | 0.274 | 0.559 | 0.242 | 0.517 | 1.357 |
| 6h | 360 | 0.377 | 0.369 | 0.270 | 0.288 | 0.571 | 0.272 | 0.482 | 1.208 |
| 24h | 1440 | 0.382 | 0.370 | 0.285 | 0.318 | 0.552 | 0.280 | 0.485 | 1.258 |
| 7d | 10080 | 0.378 | 0.372 | 0.284 | 0.318 | 0.534 | 0.265 | 0.491 | 1.254 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.497 | 1.234 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.379 / 0.559 / 0.850; 2: 0.352 / 0.458 / 0.900; 3: 0.359 / 0.441 / 0.850; 4: 0.359 / 0.458 / 0.850; 5: 0.386 / 0.593 / 0.850; 6: 0.358 / 0.424 / 0.883; 7: 0.334 / 0.373 / 0.950; 8: 0.368 / 0.593 / 0.883; 9: 0.347 / 0.441 / 0.900; 10: 0.341 / 0.492 / 0.850; 11: 0.361 / 0.492 / 0.833; 12: 0.361 / 0.525 / 0.867; 13: 0.364 / 0.492 / 0.883; 14: 0.378 / 0.610 / 0.833; 15: 0.364 / 0.424 / 0.867
- 6h: 1: 0.377 / 0.571 / 0.900; 2: 0.347 / 0.485 / 0.944; 3: 0.356 / 0.507 / 0.928; 4: 0.340 / 0.440 / 0.936; 5: 0.352 / 0.510 / 0.939; 6: 0.363 / 0.552 / 0.953; 7: 0.357 / 0.521 / 0.964; 8: 0.355 / 0.507 / 0.933; 9: 0.363 / 0.538 / 0.942; 10: 0.334 / 0.462 / 0.919; 11: 0.355 / 0.529 / 0.914; 12: 0.355 / 0.540 / 0.914; 13: 0.351 / 0.546 / 0.914; 14: 0.355 / 0.535 / 0.908; 15: 0.342 / 0.479 / 0.931
- 24h: 1: 0.382 / 0.552 / 0.901; 2: 0.359 / 0.503 / 0.915; 3: 0.364 / 0.518 / 0.908; 4: 0.354 / 0.480 / 0.909; 5: 0.362 / 0.510 / 0.912; 6: 0.361 / 0.513 / 0.910; 7: 0.362 / 0.517 / 0.915; 8: 0.360 / 0.510 / 0.908; 9: 0.358 / 0.506 / 0.906; 10: 0.356 / 0.503 / 0.905; 11: 0.360 / 0.522 / 0.900; 12: 0.360 / 0.528 / 0.902; 13: 0.352 / 0.504 / 0.899; 14: 0.362 / 0.534 / 0.897; 15: 0.351 / 0.498 / 0.900
- 7d: 1: 0.378 / 0.534 / 0.894; 2: 0.360 / 0.486 / 0.902; 3: 0.366 / 0.513 / 0.901; 4: 0.359 / 0.488 / 0.902; 5: 0.363 / 0.504 / 0.902; 6: 0.364 / 0.512 / 0.902; 7: 0.362 / 0.501 / 0.902; 8: 0.360 / 0.504 / 0.901; 9: 0.360 / 0.498 / 0.901; 10: 0.357 / 0.494 / 0.900; 11: 0.359 / 0.501 / 0.900; 12: 0.360 / 0.505 / 0.901; 13: 0.358 / 0.502 / 0.901; 14: 0.361 / 0.509 / 0.901; 15: 0.358 / 0.500 / 0.901
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.901; 3: 0.369 / 0.506 / 0.900; 4: 0.365 / 0.497 / 0.900; 5: 0.367 / 0.502 / 0.900; 6: 0.366 / 0.501 / 0.900; 7: 0.365 / 0.502 / 0.900; 8: 0.365 / 0.504 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.899; 11: 0.365 / 0.505 / 0.899; 12: 0.364 / 0.504 / 0.899; 13: 0.364 / 0.505 / 0.899; 14: 0.363 / 0.503 / 0.900; 15: 0.363 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.078 (body 0.055, range 0.100); 'price stays where it was' would score 0.137; colour right 0.475; typical miss of the close 11.9 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.144 (body 0.105, range 0.183); 'price stays where it was' would score 0.118; colour right 0.501; typical miss of the close 8.4 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.126 (body 0.084, range 0.169); 'price stays where it was' would score 0.129; colour right 0.514; typical miss of the close 10.7 bp; chain ended on the right side 0.521 of 96 chains; n=1440
- 7d: match 0.124 (body 0.082, range 0.166); 'price stays where it was' would score 0.129; colour right 0.502; typical miss of the close 11.3 bp; chain ended on the right side 0.491 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.132; colour right 0.503; typical miss of the close 14.1 bp; chain ended on the right side 0.496 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.6; 2: 0.192 / 8.4; 3: 0.160 / 10.5; 4: 0.130 / 11.3; 5: 0.119 / 12.0; 6: 0.122 / 13.5; 7: 0.102 / 14.2; 8: 0.097 / 16.0; 9: 0.090 / 16.2; 10: 0.077 / 17.5; 11: 0.077 / 17.8; 12: 0.073 / 18.3; 13: 0.068 / 18.9; 14: 0.063 / 19.4; 15: 0.060 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 212155, probability skill vs chance 0.2335, widened contest next: False
  - now: threshold 0.8444, hit rate recent 0.9392 / long run 0.9392
    - 6h: 15 calls (61 a day), hit rate 0.933, chance 0.259, naive rule 0.471, lift 3.60x
    - 24h: 58 calls (58 a day), hit rate 0.931, chance 0.294, naive rule 0.522, lift 3.16x
    - 7d: 488 calls (70 a day), hit rate 0.941, chance 0.302, naive rule 0.529, lift 3.12x
    - 30d: 1985 calls (66 a day), hit rate 0.938, chance 0.303, naive rule 0.526, lift 3.10x
  - next: threshold 0.5888, hit rate recent 0.6225 / long run 0.6374
    - 6h: 17 calls (69 a day), hit rate 0.529, chance 0.259, lift 2.04x
    - 24h: 60 calls (60 a day), hit rate 0.633, chance 0.294, lift 2.15x
    - 7d: 574 calls (82 a day), hit rate 0.641, chance 0.302, lift 2.12x
    - 30d: 2903 calls (97 a day), hit rate 0.626, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 535, 0.541; 0.40: 508, 0.563; 0.45: 457, 0.608; 0.50: 396, 0.663; 0.55: 343, 0.718; 0.60: 295, 0.764; 0.65: 245, 0.802; 0.70: 191, 0.841; 0.75: 143, 0.878; 0.80: 98, 0.916; 0.85: 49, 0.947; 0.90: 2, 0.943
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 610, 0.438; 0.35: 516, 0.480; 0.40: 424, 0.516; 0.45: 341, 0.550; 0.50: 253, 0.572; 0.55: 130, 0.608; 0.60: 32, 0.636; 0.65: 4, 0.721
- **K=5**: model 1798416000, labels learned 212153, probability skill vs chance 0.2212, widened contest next: True
  - now: threshold 0.7012, hit rate recent 0.7962 / long run 0.8293
    - 6h: 9 calls (37 a day), hit rate 0.778, chance 0.173, naive rule 0.377, lift 4.50x
    - 24h: 54 calls (54 a day), hit rate 0.796, chance 0.186, naive rule 0.418, lift 4.29x
    - 7d: 397 calls (57 a day), hit rate 0.826, chance 0.194, naive rule 0.448, lift 4.27x
    - 30d: 1676 calls (56 a day), hit rate 0.830, chance 0.194, naive rule 0.441, lift 4.29x
  - next: threshold 0.464, hit rate recent 0.4959 / long run 0.4865
    - 6h: 18 calls (73 a day), hit rate 0.556, chance 0.173, lift 3.21x
    - 24h: 59 calls (59 a day), hit rate 0.492, chance 0.186, lift 2.65x
    - 7d: 611 calls (87 a day), hit rate 0.473, chance 0.194, lift 2.44x
    - 30d: 2651 calls (88 a day), hit rate 0.484, chance 0.194, lift 2.50x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.439; 0.35: 377, 0.476; 0.40: 312, 0.536; 0.45: 251, 0.596; 0.50: 194, 0.649; 0.55: 146, 0.702; 0.60: 112, 0.745; 0.65: 83, 0.782; 0.70: 54, 0.834; 0.75: 24, 0.865; 0.80: 1, 0.972
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.397; 0.35: 270, 0.435; 0.40: 176, 0.469; 0.45: 81, 0.496; 0.50: 22, 0.553; 0.55: 4, 0.478; 0.60: 0, 0.500
- **K=8**: model 1798416000, labels learned 212150, probability skill vs chance 0.2003, widened contest next: False
  - now: threshold 0.5823, hit rate recent 0.6878 / long run 0.7175
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.113, naive rule 0.311, lift 5.91x
    - 24h: 61 calls (61 a day), hit rate 0.672, chance 0.120, naive rule 0.355, lift 5.62x
    - 7d: 393 calls (56 a day), hit rate 0.697, chance 0.123, naive rule 0.373, lift 5.69x
    - 30d: 1579 calls (53 a day), hit rate 0.720, chance 0.126, naive rule 0.377, lift 5.70x
  - next: threshold 0.3801, hit rate recent 0.3911 / long run 0.4124
    - 6h: 22 calls (91 a day), hit rate 0.364, chance 0.113, lift 3.22x
    - 24h: 59 calls (59 a day), hit rate 0.390, chance 0.120, lift 3.26x
    - 7d: 401 calls (57 a day), hit rate 0.411, chance 0.123, lift 3.36x
    - 30d: 1991 calls (66 a day), hit rate 0.405, chance 0.126, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.416; 0.35: 224, 0.471; 0.40: 167, 0.535; 0.45: 121, 0.591; 0.50: 90, 0.634; 0.55: 68, 0.682; 0.60: 47, 0.730; 0.65: 28, 0.760; 0.70: 11, 0.783; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 180, 0.360; 0.35: 99, 0.391; 0.40: 34, 0.415; 0.45: 8, 0.476; 0.50: 1, 0.484
- **K=13**: model 1798416000, labels learned 212145, probability skill vs chance 0.1851, widened contest next: True
  - now: threshold 0.4697, hit rate recent 0.5402 / long run 0.5736
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.088, naive rule 0.326, lift 6.17x
    - 24h: 54 calls (55 a day), hit rate 0.519, chance 0.082, naive rule 0.325, lift 6.32x
    - 7d: 393 calls (56 a day), hit rate 0.550, chance 0.078, naive rule 0.324, lift 7.06x
    - 30d: 1542 calls (51 a day), hit rate 0.577, chance 0.082, naive rule 0.327, lift 7.07x
  - next: threshold 0.3084, hit rate recent 0.3442 / long run 0.334
    - 6h: 17 calls (71 a day), hit rate 0.353, chance 0.088, lift 3.99x
    - 24h: 62 calls (63 a day), hit rate 0.339, chance 0.082, lift 4.13x
    - 7d: 369 calls (53 a day), hit rate 0.339, chance 0.078, lift 4.35x
    - 30d: 1674 calls (56 a day), hit rate 0.321, chance 0.082, lift 3.94x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.399; 0.35: 113, 0.467; 0.40: 81, 0.516; 0.45: 59, 0.560; 0.50: 42, 0.592; 0.55: 27, 0.629; 0.60: 13, 0.646; 0.65: 3, 0.670; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.350; 0.40: 5, 0.358; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.861 | -0.39% | 0.850 | 0.567 | 0.251 | 0.508 | 0.226 |
| 6h | 16.663 | 3.68% | 0.889 | 0.536 | 0.251 | 0.507 | 0.557 |
| 24h | 17.187 | 3.22% | 0.903 | 0.503 | 0.251 | 0.497 | 0.392 |
| 7d | 18.870 | 2.93% | 0.900 | 0.500 | 0.250 | 0.512 | 0.540 |
| 30d | 23.942 | 3.52% | 0.900 | 0.500 | 0.250 | 0.515 | 0.686 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.799 | 15.988 | 15.888 | 15.880 | 16.108 | 15.833 | 15.947 | 16.022 | 15.901 | 15.861 |
| 6h | 17.300 | 16.782 | 16.756 | 16.659 | 17.041 | 16.783 | 16.715 | 16.634 | 16.631 | 16.663 |
| 24h | 17.759 | 17.455 | 17.416 | 17.213 | 17.617 | 17.335 | 17.195 | 17.142 | 17.159 | 17.187 |
| 7d | 19.440 | 19.042 | 19.083 | 18.914 | 19.372 | 19.183 | 18.857 | 18.830 | 18.842 | 18.870 |
| 30d | 24.816 | 24.210 | 24.194 | 23.980 | 24.578 | 24.453 | 23.932 | 23.881 | 23.901 | 23.942 |

## Next candle

- candle starting 2026-12-28 12:01 UTC, last close 1527.35
- P(up) 0.4858, return quantiles (bp): {'05': -9.659, '10': -6.795, '25': -3.6, '40': -1.376, '50': -0.153, '60': 0.949, '75': 3.08, '90': 6.277, '95': 8.525}
- changepoint probability 0.0856, regime age 39.4 min
- agent weights: empirical 0.008, ewma 0.078, garch 0.072, har 0.237, bocpd 0.022, hmm 0.083, online_qr 0.216, lgbm 0.284

## Learning log

- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- HMM volatility states (sd, bp per minute): [3.97, 7.52, 22.46], current probabilities: [0.731, 0.26, 0.009]
- live generator: {'versions': 60, 'latest_effective': '2026-12-28 12:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.43, 'l_abs': 0.749, 'l_hi': 0.747, 'l_lo': 0.674, 'b05': 0.806, 'b25': 0.733, 'b75': 0.707, 'b95': 0.764}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.6]], 'cone_width': [1.077, 1.583, 1.725, 1.894, 2.079, 2.119, 2.718, 2.775, 3.305, 3.687, 3.634, 3.79, 3.941, 3.774]}
- calibration offsets (in sigma): {'05': -0.05, '10': -0.04, '25': -0.07, '40': -0.06, '50': -0.06, '60': -0.07, '75': -0.06, '90': -0.05, '95': -0.07}
