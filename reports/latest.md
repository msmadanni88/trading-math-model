# ETH-USD 60s candle generator - report

- generated: 2026-11-30 14:37 UTC
- last closed candle: 2026-11-30 14:37 UTC (staleness 0.2 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: colour_strong 0.536 in the last 7 days, -0.079 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.500 (96) | 0.506 (670) [0.477, 0.537] | 0.512 (2877) [0.496, 0.528] | 0.515 (8535) [0.505, 0.525] | 0.516 (5563) [0.504, 0.529] | 0.483 (58) | 0.500 | flat -0.027 (noise 0.027) |
| colour_clear | 0.548 (713) | 0.562 (5417) [0.550, 0.574] | 0.546 (23625) [0.539, 0.553] | 0.528 (69951) [0.523, 0.533] | 0.545 (45713) [0.541, 0.550] | 0.537 (505) | 0.500 | flat +0.016 (noise 0.011) |
| colour_confident | 0.580 (143) | 0.567 (1246) [0.551, 0.583] | 0.567 (4649) [0.557, 0.577] | 0.583 (8748) [0.575, 0.592] | 0.583 (8748) [0.575, 0.592] | 0.589 (112) | 0.500 | flat -0.009 (noise 0.019) |
| colour_next | 0.533 (1433) | 0.542 (10036) [0.533, 0.551] | 0.534 (42909) [0.529, 0.538] | 0.521 (127260) [0.517, 0.524] | 0.531 (82911) [0.528, 0.534] | 0.541 (874) | 0.500 | flat +0.011 (noise 0.007) |
| colour_path | 0.506 (20062) | 0.502 (140504) [0.499, 0.504] | 0.502 (600726) [0.501, 0.503] | 0.501 (1781640) [0.500, 0.502] | 0.501 (1160754) [0.501, 0.502] | 0.500 (12236) | 0.500 | flat -0.001 (noise 0.002) |
| colour_strong | 0.667 (42) | 0.536 (362) [0.492, 0.582] | 0.592 (1250) [0.568, 0.613] | 0.611 (2355) [0.594, 0.627] | 0.611 (2355) [0.594, 0.627] | 0.690 (29) | 0.500 | down -0.079 (noise 0.036) |
| reversal_k13_next | 0.414 (58) | 0.341 (375) [0.301, 0.387] | 0.341 (1827) [0.322, 0.361] | 0.318 (5773) [0.308, 0.328] | 0.329 (3668) [0.318, 0.341] | 0.250 (36) | 0.078 | flat +0.016 (noise 0.038) |
| reversal_k13_now | 0.689 (45) | 0.615 (364) [0.558, 0.674] | 0.586 (1573) [0.564, 0.610] | 0.577 (4592) [0.565, 0.589] | 0.575 (3120) [0.559, 0.591] | 0.576 (33) | 0.078 | flat +0.060 (noise 0.041) |
| reversal_k3_next | 0.612 (67) | 0.603 (812) [0.579, 0.634] | 0.607 (2639) [0.593, 0.623] | 0.592 (7873) [0.584, 0.600] | 0.594 (5433) [0.584, 0.604] | 0.796 (49) | 0.295 | flat +0.004 (noise 0.025) |
| reversal_k3_now | 1.000 (56) | 0.938 (419) [0.921, 0.959] | 0.928 (1744) [0.921, 0.936] | 0.935 (5111) [0.930, 0.940] | 0.932 (3348) [0.926, 0.939] | 0.976 (41) | 0.294 | flat -0.000 (noise 0.017) |
| reversal_k5_next | 0.478 (92) | 0.482 (469) [0.448, 0.515] | 0.505 (1779) [0.484, 0.527] | 0.486 (6540) [0.476, 0.497] | 0.483 (4550) [0.470, 0.497] | 0.527 (55) | 0.188 | flat -0.005 (noise 0.044) |
| reversal_k5_now | 0.889 (36) | 0.833 (401) [0.804, 0.865] | 0.797 (1762) [0.779, 0.814] | 0.818 (4878) [0.809, 0.827] | 0.808 (3267) [0.797, 0.819] | 0.839 (31) | 0.188 | flat +0.032 (noise 0.027) |
| reversal_k8_next | 0.443 (70) | 0.409 (504) [0.360, 0.459] | 0.423 (2086) [0.405, 0.442] | 0.400 (6890) [0.390, 0.409] | 0.401 (4784) [0.390, 0.413] | 0.409 (44) | 0.122 | flat -0.003 (noise 0.036) |
| reversal_k8_now | 0.795 (44) | 0.708 (404) [0.663, 0.751] | 0.685 (1673) [0.666, 0.703] | 0.695 (4733) [0.683, 0.707] | 0.686 (3146) [0.672, 0.700] | 0.697 (33) | 0.122 | flat +0.046 (noise 0.032) |
| overall | 0.510 (22059) | 0.507 (154958) [0.504, 0.509] | 0.507 (661595) [0.506, 0.508] | 0.505 (1963825) [0.504, 0.505] | 0.505 (1280544) [0.504, 0.506] | 0.506 (13490) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08924, 0.1288] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.54, 'levels': [{'threshold': 0.08924, 'calls_per_day': 144.1, 'win_rate': 0.5647}, {'threshold': 0.1288, 'calls_per_day': 35.6, 'win_rate': 0.56}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42914, 'rate': 0.5336}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15173 | 0.356 | 0.538 (14964) | 0.559 (2050) | 0.748 (2592) |
| volatility: normal | 15172 | 0.381 | 0.526 (15118) | 0.564 (1576) | 0.760 (2371) |
| volatility: wild | 15172 | 0.392 | 0.537 (15136) | 0.589 (1213) | 0.753 (2114) |
| session: Asia 00-08 | 15360 | 0.375 | 0.533 (15264) | 0.557 (1730) | 0.753 (2286) |
| session: Europe 08-13 | 9600 | 0.370 | 0.532 (9525) | 0.587 (1143) | 0.780 (1528) |
| session: US 13-21 | 14977 | 0.383 | 0.538 (14883) | 0.593 (1369) | 0.738 (2383) |
| session: late 21-24 | 5580 | 0.372 | 0.527 (5546) | 0.509 (597) | 0.751 (880) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.397 | 0.397 | 0.307 | 0.307 | 0.627 | 0.304 | 0.490 | 0.892 |
| 6h | 360 | 0.384 | 0.389 | 0.316 | 0.330 | 0.560 | 0.265 | 0.503 | 0.956 |
| 24h | 1440 | 0.381 | 0.377 | 0.303 | 0.339 | 0.542 | 0.269 | 0.492 | 1.190 |
| 7d | 10080 | 0.384 | 0.375 | 0.293 | 0.328 | 0.540 | 0.271 | 0.496 | 1.245 |
| 30d | 43200 | 0.377 | 0.370 | 0.289 | 0.321 | 0.534 | 0.268 | 0.486 | 1.261 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.397 / 0.627 / 0.867; 2: 0.376 / 0.508 / 0.900; 3: 0.374 / 0.542 / 0.883; 4: 0.355 / 0.475 / 0.883; 5: 0.382 / 0.576 / 0.883; 6: 0.365 / 0.458 / 0.783; 7: 0.346 / 0.508 / 0.750; 8: 0.367 / 0.542 / 0.733; 9: 0.345 / 0.475 / 0.767; 10: 0.338 / 0.475 / 0.700; 11: 0.342 / 0.441 / 0.667; 12: 0.321 / 0.475 / 0.633; 13: 0.341 / 0.458 / 0.600; 14: 0.346 / 0.542 / 0.600; 15: 0.330 / 0.458 / 0.583
- 6h: 1: 0.384 / 0.560 / 0.878; 2: 0.367 / 0.479 / 0.906; 3: 0.370 / 0.527 / 0.911; 4: 0.367 / 0.493 / 0.911; 5: 0.370 / 0.499 / 0.906; 6: 0.360 / 0.482 / 0.853; 7: 0.369 / 0.541 / 0.861; 8: 0.361 / 0.499 / 0.875; 9: 0.356 / 0.490 / 0.900; 10: 0.363 / 0.493 / 0.886; 11: 0.360 / 0.501 / 0.867; 12: 0.360 / 0.504 / 0.850; 13: 0.357 / 0.493 / 0.853; 14: 0.359 / 0.499 / 0.858; 15: 0.365 / 0.490 / 0.844
- 24h: 1: 0.381 / 0.542 / 0.912; 2: 0.358 / 0.474 / 0.903; 3: 0.369 / 0.533 / 0.899; 4: 0.359 / 0.499 / 0.903; 5: 0.362 / 0.501 / 0.903; 6: 0.361 / 0.509 / 0.887; 7: 0.364 / 0.520 / 0.894; 8: 0.368 / 0.542 / 0.897; 9: 0.353 / 0.471 / 0.906; 10: 0.360 / 0.499 / 0.909; 11: 0.366 / 0.517 / 0.908; 12: 0.362 / 0.504 / 0.910; 13: 0.359 / 0.505 / 0.910; 14: 0.357 / 0.500 / 0.910; 15: 0.359 / 0.503 / 0.910
- 7d: 1: 0.384 / 0.540 / 0.901; 2: 0.363 / 0.482 / 0.903; 3: 0.371 / 0.520 / 0.903; 4: 0.365 / 0.500 / 0.904; 5: 0.366 / 0.503 / 0.902; 6: 0.362 / 0.498 / 0.900; 7: 0.367 / 0.514 / 0.899; 8: 0.365 / 0.515 / 0.899; 9: 0.362 / 0.498 / 0.900; 10: 0.362 / 0.504 / 0.900; 11: 0.363 / 0.504 / 0.901; 12: 0.361 / 0.501 / 0.900; 13: 0.360 / 0.494 / 0.900; 14: 0.360 / 0.499 / 0.900; 15: 0.360 / 0.498 / 0.900
- 30d: 1: 0.377 / 0.534 / 0.899; 2: 0.362 / 0.489 / 0.900; 3: 0.367 / 0.514 / 0.900; 4: 0.361 / 0.496 / 0.900; 5: 0.364 / 0.505 / 0.900; 6: 0.361 / 0.501 / 0.900; 7: 0.362 / 0.504 / 0.900; 8: 0.362 / 0.508 / 0.900; 9: 0.360 / 0.500 / 0.900; 10: 0.360 / 0.504 / 0.900; 11: 0.361 / 0.507 / 0.900; 12: 0.360 / 0.503 / 0.900; 13: 0.359 / 0.499 / 0.900; 14: 0.358 / 0.502 / 0.900; 15: 0.358 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.067 (body 0.031, range 0.103); 'price stays where it was' would score 0.071; colour right 0.593; typical miss of the close 21.9 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.119 (body 0.077, range 0.162); 'price stays where it was' would score 0.135; colour right 0.529; typical miss of the close 14.1 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.129 (body 0.085, range 0.173); 'price stays where it was' would score 0.127; colour right 0.503; typical miss of the close 12.3 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.129 (body 0.084, range 0.174); 'price stays where it was' would score 0.139; colour right 0.496; typical miss of the close 11.2 bp; chain ended on the right side 0.506 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.131; colour right 0.501; typical miss of the close 11.1 bp; chain ended on the right side 0.512 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 6.0; 2: 0.205 / 6.8; 3: 0.170 / 8.6; 4: 0.137 / 9.2; 5: 0.123 / 9.8; 6: 0.120 / 10.9; 7: 0.116 / 11.0; 8: 0.104 / 12.2; 9: 0.091 / 13.0; 10: 0.088 / 13.4; 11: 0.086 / 13.8; 12: 0.082 / 14.2; 13: 0.076 / 14.9; 14: 0.069 / 15.4; 15: 0.068 / 15.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 171991, probability skill vs chance 0.2562, widened contest next: False
  - now: threshold 0.8295, hit rate recent 0.9713 / long run 0.9388
    - 6h: 19 calls (77 a day), hit rate 1.000, chance 0.299, naive rule 0.535, lift 3.35x
    - 24h: 65 calls (65 a day), hit rate 0.985, chance 0.309, naive rule 0.560, lift 3.19x
    - 7d: 431 calls (62 a day), hit rate 0.937, chance 0.304, naive rule 0.526, lift 3.08x
    - 30d: 1737 calls (58 a day), hit rate 0.929, chance 0.296, naive rule 0.510, lift 3.13x
  - next: threshold 0.5479, hit rate recent 0.7251 / long run 0.6312
    - 6h: 24 calls (97 a day), hit rate 0.792, chance 0.299, lift 2.65x
    - 24h: 63 calls (63 a day), hit rate 0.794, chance 0.309, lift 2.57x
    - 7d: 769 calls (110 a day), hit rate 0.624, chance 0.304, lift 2.05x
    - 30d: 2588 calls (86 a day), hit rate 0.613, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.507; 0.35: 530, 0.532; 0.40: 486, 0.572; 0.45: 425, 0.632; 0.50: 373, 0.681; 0.55: 326, 0.725; 0.60: 276, 0.768; 0.65: 230, 0.799; 0.70: 181, 0.832; 0.75: 144, 0.867; 0.80: 96, 0.900; 0.85: 40, 0.941; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 581, 0.438; 0.35: 486, 0.475; 0.40: 381, 0.518; 0.45: 289, 0.552; 0.50: 188, 0.580; 0.55: 77, 0.606; 0.60: 9, 0.648; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 171989, probability skill vs chance 0.2271, widened contest next: False
  - now: threshold 0.7029, hit rate recent 0.8546 / long run 0.8162
    - 6h: 16 calls (65 a day), hit rate 0.812, chance 0.181, naive rule 0.412, lift 4.48x
    - 24h: 42 calls (42 a day), hit rate 0.857, chance 0.193, naive rule 0.456, lift 4.44x
    - 7d: 396 calls (57 a day), hit rate 0.836, chance 0.194, naive rule 0.440, lift 4.30x
    - 30d: 1752 calls (58 a day), hit rate 0.797, chance 0.190, naive rule 0.422, lift 4.20x
  - next: threshold 0.4469, hit rate recent 0.5064 / long run 0.4987
    - 6h: 21 calls (86 a day), hit rate 0.381, chance 0.181, lift 2.10x
    - 24h: 90 calls (90 a day), hit rate 0.556, chance 0.193, lift 2.88x
    - 7d: 501 calls (72 a day), hit rate 0.489, chance 0.194, lift 2.52x
    - 30d: 1793 calls (60 a day), hit rate 0.506, chance 0.190, lift 2.66x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 366, 0.477; 0.40: 297, 0.544; 0.45: 239, 0.604; 0.50: 186, 0.653; 0.55: 148, 0.686; 0.60: 116, 0.731; 0.65: 87, 0.764; 0.70: 55, 0.807; 0.75: 27, 0.846; 0.80: 5, 0.858
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.398; 0.35: 245, 0.436; 0.40: 156, 0.466; 0.45: 63, 0.506; 0.50: 10, 0.580; 0.55: 1, 0.611
- **K=8**: model 1794960000, labels learned 171986, probability skill vs chance 0.2157, widened contest next: False
  - now: threshold 0.5963, hit rate recent 0.7245 / long run 0.6921
    - 6h: 15 calls (62 a day), hit rate 0.667, chance 0.113, naive rule 0.358, lift 5.91x
    - 24h: 47 calls (47 a day), hit rate 0.702, chance 0.119, naive rule 0.387, lift 5.92x
    - 7d: 404 calls (58 a day), hit rate 0.710, chance 0.127, naive rule 0.378, lift 5.62x
    - 30d: 1668 calls (56 a day), hit rate 0.683, chance 0.124, naive rule 0.356, lift 5.52x
  - next: threshold 0.3745, hit rate recent 0.422 / long run 0.4171
    - 6h: 22 calls (91 a day), hit rate 0.364, chance 0.113, lift 3.22x
    - 24h: 70 calls (70 a day), hit rate 0.429, chance 0.119, lift 3.62x
    - 7d: 505 calls (72 a day), hit rate 0.416, chance 0.127, lift 3.29x
    - 30d: 2057 calls (69 a day), hit rate 0.422, chance 0.124, lift 3.41x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 262, 0.425; 0.35: 207, 0.484; 0.40: 161, 0.535; 0.45: 121, 0.576; 0.50: 89, 0.630; 0.55: 66, 0.669; 0.60: 45, 0.712; 0.65: 26, 0.766; 0.70: 9, 0.809; 0.75: 1, 0.826
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.376; 0.35: 85, 0.410; 0.40: 33, 0.443; 0.45: 8, 0.481; 0.50: 2, 0.638; 0.55: 0, 0.333
- **K=13**: model 1795478400, labels learned 171981, probability skill vs chance 0.2021, widened contest next: False
  - now: threshold 0.4657, hit rate recent 0.6074 / long run 0.5928
    - 6h: 20 calls (83 a day), hit rate 0.500, chance 0.067, naive rule 0.278, lift 7.50x
    - 24h: 46 calls (46 a day), hit rate 0.609, chance 0.075, naive rule 0.323, lift 8.11x
    - 7d: 368 calls (53 a day), hit rate 0.617, chance 0.082, naive rule 0.332, lift 7.53x
    - 30d: 1564 calls (52 a day), hit rate 0.584, chance 0.080, naive rule 0.306, lift 7.27x
  - next: threshold 0.2892, hit rate recent 0.3175 / long run 0.336
    - 6h: 15 calls (63 a day), hit rate 0.267, chance 0.067, lift 4.00x
    - 24h: 62 calls (63 a day), hit rate 0.290, chance 0.075, lift 3.87x
    - 7d: 387 calls (55 a day), hit rate 0.341, chance 0.082, lift 4.16x
    - 30d: 1824 calls (61 a day), hit rate 0.339, chance 0.080, lift 4.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 145, 0.424; 0.35: 107, 0.470; 0.40: 74, 0.533; 0.45: 52, 0.586; 0.50: 36, 0.619; 0.55: 22, 0.650; 0.60: 10, 0.673; 0.65: 2, 0.532
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 55, 0.345; 0.35: 16, 0.386; 0.40: 2, 0.444

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 35.357 | 7.50% | 0.867 | 0.417 | 0.248 | 0.610 | 0.501 |
| 6h | 20.683 | 3.16% | 0.875 | 0.475 | 0.248 | 0.555 | 0.567 |
| 24h | 19.452 | 3.10% | 0.894 | 0.485 | 0.249 | 0.528 | 0.487 |
| 7d | 20.132 | 4.27% | 0.901 | 0.500 | 0.250 | 0.515 | 0.622 |
| 30d | 20.109 | 4.70% | 0.900 | 0.499 | 0.250 | 0.509 | 0.687 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 38.222 | 35.859 | 35.989 | 35.727 | 35.925 | 36.246 | 35.112 | 35.589 | 35.369 | 35.357 |
| 6h | 21.358 | 20.947 | 20.896 | 20.831 | 21.020 | 21.023 | 20.591 | 20.655 | 20.648 | 20.683 |
| 24h | 20.074 | 19.764 | 19.690 | 19.532 | 20.018 | 19.699 | 19.465 | 19.464 | 19.439 | 19.452 |
| 7d | 21.030 | 20.369 | 20.284 | 20.187 | 20.686 | 20.453 | 20.112 | 20.088 | 20.098 | 20.132 |
| 30d | 21.100 | 20.305 | 20.253 | 20.168 | 20.560 | 20.445 | 20.090 | 20.064 | 20.076 | 20.109 |

## Next candle

- candle starting 2026-11-30 14:37 UTC, last close 1645.2
- P(up) 0.4458, return quantiles (bp): {'05': -24.619, '10': -19.336, '25': -12.047, '40': -5.766, '50': -2.058, '60': 1.798, '75': 9.481, '90': 19.758, '95': 27.134}
- changepoint probability 0.7315, regime age 11.5 min
- agent weights: empirical 0.004, ewma 0.040, garch 0.055, har 0.139, bocpd 0.012, hmm 0.033, online_qr 0.415, lgbm 0.302

## Learning log

- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- 2026-11-29 12:00 UTC: {"garch": {"alpha": 0.1042, "beta": 0.8643}, "hmm": {"sd_bp": [3.99, 8.4, 24.78], "stay": [0.97, 0.936, 0.909]}}
- 2026-11-30 00:00 UTC: {"garch": {"alpha": 0.1526, "beta": 0.7609}, "hmm": {"sd_bp": [3.91, 7.89, 27.16], "stay": [0.965, 0.928, 0.809]}, "lgbm": {"challenger_loss": 0.24261, "champion_loss": 0.24275, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47607, "challengers": 1, "chance_loss": 0.61091, "widened": false, "champion_loss": 0.47342, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38395, "challengers": 1, "chance_loss": 0.49955, "widened": false, "champion_loss": 0.38223, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2845, "challengers": 1, "chance_loss": 0.38428, "widened": false, "champion_loss": 0.28407, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19657, "challengers": 1, "chance_loss": 0.27631, "widened": false, "champion_loss": 0.19634, "promoted": false}}
- 2026-11-30 12:00 UTC: {"garch": {"alpha": 0.1385, "beta": 0.7806}, "hmm": {"sd_bp": [3.91, 7.87, 26.45], "stay": [0.964, 0.926, 0.789]}}
- HMM volatility states (sd, bp per minute): [3.91, 7.87, 26.45], current probabilities: [0.0, 0.419, 0.581]
- live generator: {'versions': 60, 'latest_effective': '2026-11-30 14:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.444, 'l_abs': 0.695, 'l_hi': 0.755, 'l_lo': 0.74, 'b05': 0.669, 'b25': 0.681, 'b75': 0.689, 'b95': 0.71}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5]], 'cone_width': [1.179, 1.599, 1.85, 2.072, 3.982, 3.9, 3.632, 3.289, 3.474, 4.035, 4.484, 4.584, 4.579, 4.845]}
- calibration offsets (in sigma): {'05': 0.088, '10': -0.024, '25': -0.11, '40': -0.096, '50': -0.07, '60': -0.064, '75': 0.01, '90': -0.016, '95': -0.018}
