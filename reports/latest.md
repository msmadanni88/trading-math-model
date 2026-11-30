# ETH-USD 60s candle generator - report

- generated: 2026-11-30 03:47 UTC
- last closed candle: 2026-11-30 03:47 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: colour_strong 0.536 in the last 7 days, -0.079 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.500 (96) | 0.506 (670) [0.477, 0.537] | 0.512 (2877) [0.496, 0.528] | 0.515 (8535) [0.505, 0.525] | 0.516 (5563) [0.504, 0.529] | 0.533 (15) | 0.500 | flat -0.027 (noise 0.027) |
| colour_clear | 0.548 (713) | 0.562 (5417) [0.550, 0.574] | 0.546 (23625) [0.539, 0.553] | 0.528 (69951) [0.523, 0.533] | 0.545 (45713) [0.541, 0.550] | 0.541 (133) | 0.500 | flat +0.016 (noise 0.011) |
| colour_confident | 0.580 (143) | 0.567 (1246) [0.551, 0.583] | 0.567 (4649) [0.557, 0.577] | 0.583 (8748) [0.575, 0.592] | 0.583 (8748) [0.575, 0.592] | 0.500 (26) | 0.500 | flat -0.009 (noise 0.019) |
| colour_next | 0.533 (1433) | 0.542 (10036) [0.533, 0.551] | 0.534 (42909) [0.529, 0.538] | 0.521 (127260) [0.517, 0.524] | 0.531 (82911) [0.528, 0.534] | 0.529 (227) | 0.500 | flat +0.011 (noise 0.007) |
| colour_path | 0.506 (20062) | 0.502 (140504) [0.499, 0.504] | 0.502 (600726) [0.501, 0.503] | 0.501 (1781640) [0.500, 0.502] | 0.501 (1160754) [0.501, 0.502] | 0.504 (3178) | 0.500 | flat -0.001 (noise 0.002) |
| colour_strong | 0.667 (42) | 0.536 (362) [0.492, 0.582] | 0.592 (1250) [0.568, 0.613] | 0.611 (2355) [0.594, 0.627] | 0.611 (2355) [0.594, 0.627] | 0.667 (9) | 0.500 | down -0.079 (noise 0.036) |
| reversal_k13_next | 0.414 (58) | 0.341 (375) [0.301, 0.387] | 0.341 (1827) [0.322, 0.361] | 0.318 (5773) [0.308, 0.328] | 0.329 (3668) [0.318, 0.341] | 0.000 (8) | 0.078 | flat +0.016 (noise 0.038) |
| reversal_k13_now | 0.689 (45) | 0.615 (364) [0.558, 0.674] | 0.586 (1573) [0.564, 0.610] | 0.577 (4592) [0.565, 0.589] | 0.575 (3120) [0.559, 0.591] | 0.500 (6) | 0.078 | flat +0.060 (noise 0.041) |
| reversal_k3_next | 0.612 (67) | 0.603 (812) [0.579, 0.634] | 0.607 (2639) [0.593, 0.623] | 0.592 (7873) [0.584, 0.600] | 0.594 (5433) [0.584, 0.604] | 0.692 (13) | 0.295 | flat +0.004 (noise 0.025) |
| reversal_k3_now | 1.000 (56) | 0.938 (419) [0.921, 0.959] | 0.928 (1744) [0.921, 0.936] | 0.935 (5111) [0.930, 0.940] | 0.932 (3348) [0.926, 0.939] | 1.000 (9) | 0.294 | flat -0.000 (noise 0.017) |
| reversal_k5_next | 0.478 (92) | 0.482 (469) [0.448, 0.515] | 0.505 (1779) [0.484, 0.527] | 0.486 (6540) [0.476, 0.497] | 0.483 (4550) [0.470, 0.497] | 0.571 (14) | 0.188 | flat -0.005 (noise 0.044) |
| reversal_k5_now | 0.889 (36) | 0.833 (401) [0.804, 0.865] | 0.797 (1762) [0.779, 0.814] | 0.818 (4878) [0.809, 0.827] | 0.808 (3267) [0.797, 0.819] | 0.750 (8) | 0.188 | flat +0.032 (noise 0.027) |
| reversal_k8_next | 0.443 (70) | 0.409 (504) [0.360, 0.459] | 0.423 (2086) [0.405, 0.442] | 0.400 (6890) [0.390, 0.409] | 0.401 (4784) [0.390, 0.413] | 0.286 (7) | 0.122 | flat -0.003 (noise 0.036) |
| reversal_k8_now | 0.795 (44) | 0.708 (404) [0.663, 0.751] | 0.685 (1673) [0.666, 0.703] | 0.695 (4733) [0.683, 0.707] | 0.686 (3146) [0.672, 0.700] | 0.500 (8) | 0.122 | flat +0.046 (noise 0.032) |
| overall | 0.510 (22059) | 0.507 (154958) [0.504, 0.509] | 0.507 (661595) [0.506, 0.508] | 0.505 (1963825) [0.504, 0.505] | 0.505 (1280544) [0.504, 0.506] | 0.507 (3493) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0893, 0.1286] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5418, 'levels': [{'threshold': 0.0893, 'calls_per_day': 141.1, 'win_rate': 0.5655}, {'threshold': 0.1286, 'calls_per_day': 35.6, 'win_rate': 0.556}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42909, 'rate': 0.5338}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14956 | 0.356 | 0.537 (14748) | 0.560 (2023) | 0.747 (2559) |
| volatility: normal | 14955 | 0.381 | 0.527 (14900) | 0.561 (1541) | 0.758 (2335) |
| volatility: wild | 14956 | 0.392 | 0.537 (14923) | 0.589 (1189) | 0.755 (2076) |
| session: Asia 00-08 | 15107 | 0.376 | 0.533 (15011) | 0.556 (1693) | 0.751 (2253) |
| session: Europe 08-13 | 9300 | 0.370 | 0.533 (9227) | 0.585 (1105) | 0.780 (1465) |
| session: US 13-21 | 14880 | 0.383 | 0.537 (14787) | 0.594 (1358) | 0.739 (2372) |
| session: late 21-24 | 5580 | 0.372 | 0.527 (5546) | 0.509 (597) | 0.751 (880) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.392 | 0.362 | 0.308 | 0.308 | 0.467 | 0.266 | 0.517 | 1.397 |
| 6h | 360 | 0.391 | 0.363 | 0.291 | 0.338 | 0.542 | 0.292 | 0.490 | 1.147 |
| 24h | 1440 | 0.378 | 0.370 | 0.297 | 0.325 | 0.535 | 0.271 | 0.484 | 1.508 |
| 7d | 10080 | 0.385 | 0.374 | 0.292 | 0.327 | 0.541 | 0.273 | 0.496 | 1.245 |
| 30d | 43200 | 0.376 | 0.369 | 0.288 | 0.320 | 0.534 | 0.268 | 0.485 | 1.273 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.392 / 0.467 / 0.967; 2: 0.350 / 0.400 / 0.950; 3: 0.422 / 0.617 / 0.950; 4: 0.360 / 0.400 / 0.917; 5: 0.389 / 0.567 / 0.917; 6: 0.419 / 0.667 / 0.933; 7: 0.377 / 0.467 / 0.933; 8: 0.389 / 0.550 / 0.917; 9: 0.338 / 0.333 / 0.967; 10: 0.399 / 0.533 / 1.000; 11: 0.413 / 0.550 / 1.000; 12: 0.388 / 0.467 / 1.000; 13: 0.365 / 0.400 / 1.000; 14: 0.381 / 0.483 / 1.000; 15: 0.414 / 0.617 / 1.000
- 6h: 1: 0.391 / 0.542 / 0.919; 2: 0.357 / 0.472 / 0.894; 3: 0.381 / 0.536 / 0.914; 4: 0.356 / 0.486 / 0.894; 5: 0.370 / 0.508 / 0.886; 6: 0.372 / 0.531 / 0.928; 7: 0.371 / 0.525 / 0.903; 8: 0.378 / 0.553 / 0.897; 9: 0.357 / 0.436 / 0.894; 10: 0.366 / 0.494 / 0.903; 11: 0.381 / 0.500 / 0.919; 12: 0.374 / 0.497 / 0.944; 13: 0.366 / 0.494 / 0.953; 14: 0.360 / 0.494 / 0.939; 15: 0.361 / 0.508 / 0.950
- 24h: 1: 0.378 / 0.535 / 0.920; 2: 0.350 / 0.464 / 0.895; 3: 0.363 / 0.539 / 0.897; 4: 0.349 / 0.488 / 0.895; 5: 0.356 / 0.520 / 0.896; 6: 0.352 / 0.507 / 0.899; 7: 0.355 / 0.512 / 0.899; 8: 0.360 / 0.544 / 0.897; 9: 0.346 / 0.472 / 0.895; 10: 0.352 / 0.515 / 0.894; 11: 0.357 / 0.521 / 0.895; 12: 0.349 / 0.508 / 0.895; 13: 0.350 / 0.510 / 0.895; 14: 0.343 / 0.502 / 0.894; 15: 0.345 / 0.502 / 0.893
- 7d: 1: 0.385 / 0.541 / 0.901; 2: 0.363 / 0.482 / 0.900; 3: 0.372 / 0.521 / 0.900; 4: 0.364 / 0.498 / 0.901; 5: 0.366 / 0.503 / 0.901; 6: 0.363 / 0.497 / 0.902; 7: 0.367 / 0.514 / 0.903; 8: 0.365 / 0.513 / 0.902; 9: 0.363 / 0.499 / 0.901; 10: 0.363 / 0.505 / 0.901; 11: 0.363 / 0.504 / 0.901; 12: 0.362 / 0.503 / 0.901; 13: 0.360 / 0.493 / 0.901; 14: 0.360 / 0.500 / 0.901; 15: 0.360 / 0.499 / 0.901
- 30d: 1: 0.376 / 0.534 / 0.898; 2: 0.361 / 0.489 / 0.900; 3: 0.366 / 0.514 / 0.900; 4: 0.361 / 0.497 / 0.900; 5: 0.363 / 0.506 / 0.900; 6: 0.360 / 0.501 / 0.900; 7: 0.361 / 0.504 / 0.900; 8: 0.361 / 0.508 / 0.900; 9: 0.359 / 0.501 / 0.900; 10: 0.360 / 0.504 / 0.900; 11: 0.360 / 0.506 / 0.900; 12: 0.359 / 0.503 / 0.900; 13: 0.358 / 0.499 / 0.900; 14: 0.358 / 0.501 / 0.899; 15: 0.357 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.138 (body 0.083, range 0.193); 'price stays where it was' would score 0.104; colour right 0.417; typical miss of the close 11.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.125 (body 0.087, range 0.164); 'price stays where it was' would score 0.112; colour right 0.467; typical miss of the close 16.6 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.127 (body 0.086, range 0.168); 'price stays where it was' would score 0.127; colour right 0.484; typical miss of the close 11.2 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.131 (body 0.086, range 0.176); 'price stays where it was' would score 0.140; colour right 0.495; typical miss of the close 11.1 bp; chain ended on the right side 0.510 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.131; colour right 0.501; typical miss of the close 10.9 bp; chain ended on the right side 0.512 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.370 / 5.9; 2: 0.205 / 6.7; 3: 0.169 / 8.5; 4: 0.137 / 9.0; 5: 0.123 / 9.7; 6: 0.120 / 10.7; 7: 0.116 / 10.9; 8: 0.104 / 11.9; 9: 0.091 / 12.8; 10: 0.089 / 13.1; 11: 0.087 / 13.5; 12: 0.083 / 13.9; 13: 0.076 / 14.5; 14: 0.069 / 15.1; 15: 0.068 / 15.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 171341, probability skill vs chance 0.2479, widened contest next: False
  - now: threshold 0.8254, hit rate recent 0.9715 / long run 0.9372
    - 6h: 17 calls (69 a day), hit rate 1.000, chance 0.308, naive rule 0.538, lift 3.25x
    - 24h: 59 calls (59 a day), hit rate 1.000, chance 0.311, naive rule 0.565, lift 3.22x
    - 7d: 421 calls (60 a day), hit rate 0.938, chance 0.305, naive rule 0.529, lift 3.07x
    - 30d: 1741 calls (58 a day), hit rate 0.929, chance 0.297, naive rule 0.510, lift 3.13x
  - next: threshold 0.5492, hit rate recent 0.649 / long run 0.6188
    - 6h: 18 calls (73 a day), hit rate 0.667, chance 0.308, lift 2.17x
    - 24h: 60 calls (60 a day), hit rate 0.617, chance 0.311, lift 1.99x
    - 7d: 800 calls (114 a day), hit rate 0.605, chance 0.305, lift 1.98x
    - 30d: 2625 calls (88 a day), hit rate 0.609, chance 0.297, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.508; 0.35: 530, 0.532; 0.40: 485, 0.572; 0.45: 424, 0.633; 0.50: 372, 0.681; 0.55: 325, 0.725; 0.60: 275, 0.768; 0.65: 229, 0.799; 0.70: 181, 0.831; 0.75: 144, 0.867; 0.80: 96, 0.900; 0.85: 40, 0.942; 0.90: 3, 0.948
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.438; 0.35: 486, 0.475; 0.40: 381, 0.517; 0.45: 289, 0.551; 0.50: 187, 0.578; 0.55: 78, 0.602; 0.60: 9, 0.648; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 171339, probability skill vs chance 0.2264, widened contest next: False
  - now: threshold 0.7036, hit rate recent 0.8549 / long run 0.8141
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.182, naive rule 0.423, lift 4.57x
    - 24h: 38 calls (38 a day), hit rate 0.868, chance 0.200, naive rule 0.474, lift 4.34x
    - 7d: 394 calls (56 a day), hit rate 0.827, chance 0.196, naive rule 0.443, lift 4.23x
    - 30d: 1759 calls (59 a day), hit rate 0.796, chance 0.190, naive rule 0.422, lift 4.19x
  - next: threshold 0.4382, hit rate recent 0.5318 / long run 0.4979
    - 6h: 23 calls (94 a day), hit rate 0.565, chance 0.182, lift 3.10x
    - 24h: 87 calls (87 a day), hit rate 0.529, chance 0.200, lift 2.64x
    - 7d: 476 calls (68 a day), hit rate 0.483, chance 0.196, lift 2.47x
    - 30d: 1782 calls (59 a day), hit rate 0.505, chance 0.190, lift 2.66x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.430; 0.35: 365, 0.478; 0.40: 296, 0.546; 0.45: 238, 0.606; 0.50: 186, 0.655; 0.55: 148, 0.688; 0.60: 116, 0.732; 0.65: 86, 0.767; 0.70: 55, 0.806; 0.75: 27, 0.847; 0.80: 5, 0.863
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 244, 0.438; 0.40: 156, 0.465; 0.45: 63, 0.505; 0.50: 9, 0.578; 0.55: 1, 0.611
- **K=8**: model 1794960000, labels learned 171336, probability skill vs chance 0.2115, widened contest next: False
  - now: threshold 0.5951, hit rate recent 0.7159 / long run 0.6893
    - 6h: 12 calls (49 a day), hit rate 0.583, chance 0.120, naive rule 0.352, lift 4.88x
    - 24h: 45 calls (45 a day), hit rate 0.733, chance 0.122, naive rule 0.404, lift 6.03x
    - 7d: 399 calls (57 a day), hit rate 0.704, chance 0.127, naive rule 0.378, lift 5.54x
    - 30d: 1669 calls (56 a day), hit rate 0.684, chance 0.124, naive rule 0.356, lift 5.51x
  - next: threshold 0.3668, hit rate recent 0.4349 / long run 0.4163
    - 6h: 11 calls (45 a day), hit rate 0.273, chance 0.120, lift 2.28x
    - 24h: 60 calls (60 a day), hit rate 0.450, chance 0.122, lift 3.70x
    - 7d: 496 calls (71 a day), hit rate 0.407, chance 0.127, lift 3.20x
    - 30d: 2070 calls (69 a day), hit rate 0.422, chance 0.124, lift 3.40x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 262, 0.426; 0.35: 206, 0.486; 0.40: 160, 0.536; 0.45: 121, 0.578; 0.50: 89, 0.632; 0.55: 66, 0.671; 0.60: 45, 0.713; 0.65: 26, 0.769; 0.70: 9, 0.816; 0.75: 1, 0.840
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.377; 0.35: 85, 0.410; 0.40: 33, 0.442; 0.45: 8, 0.487; 0.50: 2, 0.652; 0.55: 0, 0.333
- **K=13**: model 1795478400, labels learned 171331, probability skill vs chance 0.1948, widened contest next: False
  - now: threshold 0.464, hit rate recent 0.6276 / long run 0.5929
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.078, naive rule 0.312, lift 7.69x
    - 24h: 45 calls (45 a day), hit rate 0.644, chance 0.075, naive rule 0.341, lift 8.63x
    - 7d: 359 calls (51 a day), hit rate 0.613, chance 0.082, naive rule 0.332, lift 7.45x
    - 30d: 1567 calls (52 a day), hit rate 0.585, chance 0.081, naive rule 0.306, lift 7.27x
  - next: threshold 0.2966, hit rate recent 0.3273 / long run 0.3368
    - 6h: 13 calls (54 a day), hit rate 0.077, chance 0.078, lift 0.99x
    - 24h: 55 calls (56 a day), hit rate 0.327, chance 0.075, lift 4.38x
    - 7d: 374 calls (54 a day), hit rate 0.334, chance 0.082, lift 4.07x
    - 30d: 1826 calls (61 a day), hit rate 0.340, chance 0.081, lift 4.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 144, 0.425; 0.35: 107, 0.472; 0.40: 74, 0.534; 0.45: 52, 0.586; 0.50: 36, 0.619; 0.55: 22, 0.648; 0.60: 10, 0.672; 0.65: 2, 0.531
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 56, 0.345; 0.35: 16, 0.385; 0.40: 2, 0.446

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.769 | -1.01% | 0.900 | 0.567 | 0.252 | 0.400 | -0.041 |
| 6h | 23.784 | 3.95% | 0.875 | 0.453 | 0.251 | 0.458 | 0.364 |
| 24h | 19.666 | 4.92% | 0.909 | 0.497 | 0.249 | 0.509 | 0.430 |
| 7d | 20.506 | 4.59% | 0.902 | 0.500 | 0.250 | 0.512 | 0.638 |
| 30d | 19.941 | 4.80% | 0.900 | 0.500 | 0.250 | 0.509 | 0.691 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.600 | 16.812 | 16.752 | 16.727 | 17.089 | 16.799 | 16.799 | 16.845 | 16.748 | 16.769 |
| 6h | 24.763 | 23.957 | 24.187 | 23.719 | 24.080 | 23.918 | 23.716 | 23.716 | 23.668 | 23.784 |
| 24h | 20.684 | 20.174 | 19.944 | 19.717 | 20.590 | 19.916 | 19.742 | 19.692 | 19.670 | 19.666 |
| 7d | 21.492 | 20.743 | 20.639 | 20.545 | 21.058 | 20.835 | 20.482 | 20.453 | 20.471 | 20.506 |
| 30d | 20.947 | 20.136 | 20.087 | 20.000 | 20.390 | 20.280 | 19.923 | 19.897 | 19.909 | 19.941 |

## Next candle

- candle starting 2026-11-30 03:47 UTC, last close 1672.65
- P(up) 0.4785, return quantiles (bp): {'05': -10.215, '10': -7.765, '25': -4.435, '40': -1.911, '50': -0.45, '60': 1.68, '75': 4.202, '90': 8.01, '95': 10.264}
- changepoint probability 0.1729, regime age 52.3 min
- agent weights: empirical 0.003, ewma 0.026, garch 0.038, har 0.246, bocpd 0.004, hmm 0.074, online_qr 0.260, lgbm 0.348

## Learning log

- 2026-11-28 00:00 UTC: {"garch": {"alpha": 0.0767, "beta": 0.9088}, "hmm": {"sd_bp": [4.93, 9.34, 24.25], "stay": [0.971, 0.955, 0.925]}, "lgbm": {"challenger_loss": 0.24844, "champion_loss": 0.24848, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49387, "challengers": 1, "chance_loss": 0.6223, "widened": false, "champion_loss": 0.49186, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38744, "challengers": 3, "chance_loss": 0.50214, "widened": true, "champion_loss": 0.38761, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28933, "challengers": 3, "chance_loss": 0.38088, "widened": true, "champion_loss": 0.2893, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20501, "challengers": 3, "chance_loss": 0.27801, "widened": true, "champion_loss": 0.20422, "promoted": false}}
- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- 2026-11-29 12:00 UTC: {"garch": {"alpha": 0.1042, "beta": 0.8643}, "hmm": {"sd_bp": [3.99, 8.4, 24.78], "stay": [0.97, 0.936, 0.909]}}
- 2026-11-30 00:00 UTC: {"garch": {"alpha": 0.1526, "beta": 0.7609}, "hmm": {"sd_bp": [3.91, 7.89, 27.16], "stay": [0.965, 0.928, 0.809]}, "lgbm": {"challenger_loss": 0.24261, "champion_loss": 0.24275, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47607, "challengers": 1, "chance_loss": 0.61091, "widened": false, "champion_loss": 0.47342, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38395, "challengers": 1, "chance_loss": 0.49955, "widened": false, "champion_loss": 0.38223, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2845, "challengers": 1, "chance_loss": 0.38428, "widened": false, "champion_loss": 0.28407, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19657, "challengers": 1, "chance_loss": 0.27631, "widened": false, "champion_loss": 0.19634, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.91, 7.89, 27.16], current probabilities: [0.091, 0.844, 0.065]
- live generator: {'versions': 60, 'latest_effective': '2026-11-30 03:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.543, 'l_abs': 0.701, 'l_hi': 0.775, 'l_lo': 0.731, 'b05': 0.683, 'b25': 0.662, 'b75': 0.714, 'b95': 0.696}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.1, 1.5], [1.2, 1.4], [1.1, 1.5], [1.2, 1.5], [1.1, 1.5], [1.1, 1.5], [1.2, 1.5]], 'cone_width': [1.56, 1.914, 2.352, 2.688, 2.415, 2.889, 3.353, 3.783, 3.996, 4.035, 4.057, 4.317, 4.672, 4.749]}
- calibration offsets (in sigma): {'05': 0.123, '10': 0.106, '25': 0.045, '40': 0.004, '50': -0.01, '60': 0.056, '75': 0.055, '90': -0.006, '95': -0.113}
