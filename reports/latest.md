# ETH-USD 60s candle generator - report

- generated: 2026-11-29 22:46 UTC
- last closed candle: 2026-11-29 22:46 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.600 (95) | 0.503 (670) [0.473, 0.537] | 0.512 (2877) [0.496, 0.527] | 0.515 (8439) [0.505, 0.525] | 0.517 (5467) [0.504, 0.530] | 0.516 (91) | 0.500 | flat -0.024 (noise 0.027) |
| colour_clear | 0.538 (767) | 0.559 (5484) [0.545, 0.573] | 0.546 (23683) [0.538, 0.553] | 0.528 (69238) [0.523, 0.534] | 0.545 (45000) [0.541, 0.550] | 0.548 (668) | 0.500 | flat +0.010 (noise 0.011) |
| colour_confident | 0.606 (188) | 0.570 (1375) [0.553, 0.585] | 0.567 (4584) [0.557, 0.577] | 0.583 (8605) [0.575, 0.592] | 0.583 (8605) [0.575, 0.592] | 0.588 (131) | 0.500 | flat +0.006 (noise 0.019) |
| colour_next | 0.525 (1435) | 0.542 (10038) [0.533, 0.551] | 0.534 (42911) [0.529, 0.538] | 0.520 (125827) [0.517, 0.524] | 0.531 (81478) [0.528, 0.534] | 0.532 (1359) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.506 (20090) | 0.501 (140532) [0.498, 0.504] | 0.502 (600754) [0.501, 0.503] | 0.501 (1761578) [0.500, 0.502] | 0.501 (1140692) [0.500, 0.502] | 0.506 (19026) | 0.500 | flat -0.003 (noise 0.002) |
| colour_strong | 0.612 (49) | 0.546 (416) [0.494, 0.591] | 0.589 (1221) [0.566, 0.610] | 0.610 (2313) [0.593, 0.627] | 0.610 (2313) [0.593, 0.627] | 0.658 (38) | 0.500 | flat -0.060 (noise 0.036) |
| reversal_k13_next | 0.409 (44) | 0.344 (361) [0.301, 0.391] | 0.337 (1822) [0.319, 0.357] | 0.317 (5715) [0.308, 0.327] | 0.328 (3610) [0.317, 0.339] | 0.434 (53) | 0.078 | flat +0.032 (noise 0.035) |
| reversal_k13_now | 0.639 (61) | 0.601 (371) [0.548, 0.656] | 0.584 (1585) [0.562, 0.606] | 0.576 (4547) [0.564, 0.588] | 0.574 (3075) [0.559, 0.589] | 0.691 (42) | 0.078 | flat +0.039 (noise 0.040) |
| reversal_k3_next | 0.692 (94) | 0.613 (914) [0.585, 0.643] | 0.607 (2688) [0.593, 0.622] | 0.592 (7806) [0.584, 0.600] | 0.594 (5366) [0.583, 0.604] | 0.619 (63) | 0.295 | flat +0.029 (noise 0.025) |
| reversal_k3_now | 0.921 (63) | 0.931 (423) [0.920, 0.944] | 0.926 (1733) [0.920, 0.933] | 0.935 (5055) [0.929, 0.940] | 0.931 (3292) [0.925, 0.937] | 1.000 (51) | 0.294 | flat -0.004 (noise 0.018) |
| reversal_k5_next | 0.571 (63) | 0.496 (413) [0.454, 0.541] | 0.508 (1724) [0.486, 0.531] | 0.486 (6448) [0.476, 0.497] | 0.483 (4458) [0.469, 0.497] | 0.488 (86) | 0.187 | flat +0.028 (noise 0.042) |
| reversal_k5_now | 0.894 (47) | 0.833 (424) [0.805, 0.862] | 0.795 (1767) [0.778, 0.811] | 0.817 (4842) [0.808, 0.826] | 0.807 (3231) [0.796, 0.818] | 0.879 (33) | 0.188 | flat +0.039 (noise 0.027) |
| reversal_k8_next | 0.491 (59) | 0.413 (509) [0.364, 0.462] | 0.421 (2108) [0.403, 0.441] | 0.399 (6820) [0.389, 0.409] | 0.401 (4714) [0.389, 0.412] | 0.455 (66) | 0.122 | flat +0.016 (noise 0.035) |
| reversal_k8_now | 0.758 (62) | 0.691 (421) [0.647, 0.730] | 0.680 (1673) [0.662, 0.698] | 0.694 (4689) [0.682, 0.706] | 0.684 (3102) [0.671, 0.698] | 0.805 (41) | 0.122 | flat +0.036 (noise 0.032) |
| overall | 0.512 (22113) | 0.506 (155076) [0.504, 0.509] | 0.507 (661642) [0.505, 0.508] | 0.504 (1941766) [0.504, 0.505] | 0.505 (1258485) [0.504, 0.506] | 0.510 (20911) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08969, 0.129] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5415, 'levels': [{'threshold': 0.08969, 'calls_per_day': 143.1, 'win_rate': 0.5676}, {'threshold': 0.129, 'calls_per_day': 36.1, 'win_rate': 0.5591}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42907, 'rate': 0.5336}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15336 | 0.356 | 0.537 (15125) | 0.560 (2060) | 0.752 (2624) |
| volatility: normal | 15335 | 0.381 | 0.527 (15279) | 0.563 (1575) | 0.754 (2402) |
| volatility: wild | 15335 | 0.392 | 0.535 (15299) | 0.590 (1199) | 0.756 (2157) |
| session: Asia 00-08 | 15360 | 0.375 | 0.533 (15261) | 0.559 (1713) | 0.749 (2302) |
| session: Europe 08-13 | 9600 | 0.370 | 0.532 (9524) | 0.582 (1137) | 0.781 (1505) |
| session: US 13-21 | 15360 | 0.382 | 0.536 (15266) | 0.592 (1391) | 0.741 (2478) |
| session: late 21-24 | 5686 | 0.372 | 0.524 (5652) | 0.513 (593) | 0.756 (898) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.432 | 0.415 | 0.309 | 0.309 | 0.583 | 0.347 | 0.517 | 1.256 |
| 6h | 360 | 0.387 | 0.378 | 0.305 | 0.327 | 0.550 | 0.282 | 0.492 | 1.345 |
| 24h | 1440 | 0.374 | 0.373 | 0.296 | 0.321 | 0.532 | 0.267 | 0.481 | 1.312 |
| 7d | 10080 | 0.385 | 0.375 | 0.292 | 0.327 | 0.542 | 0.273 | 0.496 | 1.245 |
| 30d | 43200 | 0.376 | 0.369 | 0.288 | 0.320 | 0.534 | 0.267 | 0.485 | 1.272 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.432 / 0.583 / 0.933; 2: 0.360 / 0.383 / 0.850; 3: 0.411 / 0.567 / 0.817; 4: 0.378 / 0.500 / 0.950; 5: 0.431 / 0.600 / 0.933; 6: 0.382 / 0.450 / 0.917; 7: 0.421 / 0.567 / 0.950; 8: 0.406 / 0.533 / 0.967; 9: 0.434 / 0.550 / 0.983; 10: 0.386 / 0.467 / 1.000; 11: 0.419 / 0.467 / 1.000; 12: 0.412 / 0.550 / 1.000; 13: 0.399 / 0.533 / 1.000; 14: 0.397 / 0.467 / 1.000; 15: 0.366 / 0.417 / 1.000
- 6h: 1: 0.387 / 0.550 / 0.925; 2: 0.353 / 0.441 / 0.853; 3: 0.368 / 0.545 / 0.814; 4: 0.348 / 0.480 / 0.867; 5: 0.370 / 0.550 / 0.867; 6: 0.349 / 0.458 / 0.869; 7: 0.363 / 0.528 / 0.889; 8: 0.370 / 0.584 / 0.883; 9: 0.362 / 0.511 / 0.906; 10: 0.359 / 0.520 / 0.925; 11: 0.372 / 0.575 / 0.919; 12: 0.370 / 0.559 / 0.914; 13: 0.362 / 0.534 / 0.911; 14: 0.355 / 0.489 / 0.897; 15: 0.357 / 0.517 / 0.897
- 24h: 1: 0.374 / 0.532 / 0.919; 2: 0.347 / 0.462 / 0.900; 3: 0.362 / 0.538 / 0.891; 4: 0.348 / 0.486 / 0.901; 5: 0.359 / 0.529 / 0.901; 6: 0.351 / 0.502 / 0.897; 7: 0.354 / 0.504 / 0.901; 8: 0.357 / 0.531 / 0.903; 9: 0.350 / 0.495 / 0.905; 10: 0.352 / 0.521 / 0.908; 11: 0.352 / 0.518 / 0.901; 12: 0.345 / 0.512 / 0.895; 13: 0.347 / 0.507 / 0.899; 14: 0.347 / 0.512 / 0.890; 15: 0.344 / 0.495 / 0.894
- 7d: 1: 0.385 / 0.542 / 0.899; 2: 0.363 / 0.482 / 0.899; 3: 0.371 / 0.519 / 0.899; 4: 0.364 / 0.498 / 0.900; 5: 0.367 / 0.504 / 0.900; 6: 0.362 / 0.496 / 0.900; 7: 0.367 / 0.512 / 0.900; 8: 0.365 / 0.512 / 0.901; 9: 0.363 / 0.501 / 0.901; 10: 0.363 / 0.505 / 0.900; 11: 0.363 / 0.504 / 0.900; 12: 0.362 / 0.503 / 0.900; 13: 0.360 / 0.493 / 0.899; 14: 0.360 / 0.499 / 0.900; 15: 0.360 / 0.499 / 0.899
- 30d: 1: 0.376 / 0.534 / 0.898; 2: 0.361 / 0.489 / 0.900; 3: 0.366 / 0.513 / 0.900; 4: 0.361 / 0.497 / 0.900; 5: 0.363 / 0.506 / 0.900; 6: 0.360 / 0.500 / 0.900; 7: 0.361 / 0.504 / 0.900; 8: 0.361 / 0.508 / 0.900; 9: 0.359 / 0.501 / 0.900; 10: 0.359 / 0.504 / 0.900; 11: 0.360 / 0.506 / 0.900; 12: 0.359 / 0.503 / 0.900; 13: 0.358 / 0.499 / 0.899; 14: 0.357 / 0.501 / 0.900; 15: 0.357 / 0.501 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.162 (body 0.105, range 0.218); 'price stays where it was' would score 0.115; colour right 0.517; typical miss of the close 10.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.162 (body 0.114, range 0.211); 'price stays where it was' would score 0.137; colour right 0.525; typical miss of the close 8.6 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.123 (body 0.081, range 0.164); 'price stays where it was' would score 0.129; colour right 0.491; typical miss of the close 8.9 bp; chain ended on the right side 0.516 of 95 chains; n=1440
- 7d: match 0.130 (body 0.085, range 0.175); 'price stays where it was' would score 0.140; colour right 0.496; typical miss of the close 11.1 bp; chain ended on the right side 0.506 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.131; colour right 0.502; typical miss of the close 10.8 bp; chain ended on the right side 0.514 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.370 / 5.8; 2: 0.205 / 6.7; 3: 0.169 / 8.4; 4: 0.137 / 8.9; 5: 0.123 / 9.6; 6: 0.120 / 10.6; 7: 0.116 / 10.8; 8: 0.104 / 11.8; 9: 0.091 / 12.6; 10: 0.089 / 13.0; 11: 0.087 / 13.4; 12: 0.084 / 13.7; 13: 0.077 / 14.4; 14: 0.070 / 14.9; 15: 0.068 / 15.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 171040, probability skill vs chance 0.2431, widened contest next: False
  - now: threshold 0.8203, hit rate recent 0.964 / long run 0.9357
    - 6h: 14 calls (57 a day), hit rate 1.000, chance 0.330, naive rule 0.639, lift 3.03x
    - 24h: 54 calls (54 a day), hit rate 1.000, chance 0.306, naive rule 0.553, lift 3.27x
    - 7d: 417 calls (60 a day), hit rate 0.935, chance 0.304, naive rule 0.527, lift 3.08x
    - 30d: 1741 calls (58 a day), hit rate 0.928, chance 0.296, naive rule 0.510, lift 3.13x
  - next: threshold 0.5512, hit rate recent 0.6481 / long run 0.618
    - 6h: 7 calls (28 a day), hit rate 0.857, chance 0.330, lift 2.60x
    - 24h: 66 calls (66 a day), hit rate 0.621, chance 0.306, lift 2.03x
    - 7d: 812 calls (116 a day), hit rate 0.603, chance 0.304, lift 1.98x
    - 30d: 2642 calls (88 a day), hit rate 0.607, chance 0.296, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.507; 0.35: 530, 0.532; 0.40: 485, 0.572; 0.45: 424, 0.633; 0.50: 372, 0.680; 0.55: 325, 0.725; 0.60: 275, 0.767; 0.65: 229, 0.798; 0.70: 180, 0.829; 0.75: 144, 0.866; 0.80: 96, 0.898; 0.85: 41, 0.941; 0.90: 3, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.437; 0.35: 486, 0.474; 0.40: 382, 0.516; 0.45: 289, 0.550; 0.50: 188, 0.577; 0.55: 78, 0.600; 0.60: 9, 0.648; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 171038, probability skill vs chance 0.2217, widened contest next: False
  - now: threshold 0.7046, hit rate recent 0.8636 / long run 0.8141
    - 6h: 6 calls (24 a day), hit rate 1.000, chance 0.211, naive rule 0.559, lift 4.74x
    - 24h: 35 calls (35 a day), hit rate 0.886, chance 0.201, naive rule 0.467, lift 4.41x
    - 7d: 402 calls (57 a day), hit rate 0.831, chance 0.196, naive rule 0.444, lift 4.24x
    - 30d: 1760 calls (59 a day), hit rate 0.797, chance 0.190, naive rule 0.422, lift 4.19x
  - next: threshold 0.4383, hit rate recent 0.538 / long run 0.4978
    - 6h: 20 calls (82 a day), hit rate 0.650, chance 0.211, lift 3.08x
    - 24h: 89 calls (89 a day), hit rate 0.483, chance 0.201, lift 2.40x
    - 7d: 464 calls (66 a day), hit rate 0.483, chance 0.196, lift 2.46x
    - 30d: 1777 calls (59 a day), hit rate 0.506, chance 0.190, lift 2.66x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.430; 0.35: 365, 0.478; 0.40: 296, 0.545; 0.45: 238, 0.605; 0.50: 186, 0.654; 0.55: 148, 0.686; 0.60: 116, 0.730; 0.65: 86, 0.766; 0.70: 55, 0.806; 0.75: 27, 0.846; 0.80: 5, 0.862
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 245, 0.437; 0.40: 156, 0.465; 0.45: 63, 0.504; 0.50: 9, 0.576; 0.55: 1, 0.611
- **K=8**: model 1794960000, labels learned 171035, probability skill vs chance 0.2176, widened contest next: False
  - now: threshold 0.5964, hit rate recent 0.7536 / long run 0.692
    - 6h: 9 calls (37 a day), hit rate 0.778, chance 0.129, naive rule 0.500, lift 6.05x
    - 24h: 43 calls (43 a day), hit rate 0.814, chance 0.128, naive rule 0.420, lift 6.34x
    - 7d: 406 calls (58 a day), hit rate 0.709, chance 0.127, naive rule 0.380, lift 5.59x
    - 30d: 1671 calls (56 a day), hit rate 0.685, chance 0.124, naive rule 0.356, lift 5.52x
  - next: threshold 0.3704, hit rate recent 0.4675 / long run 0.419
    - 6h: 15 calls (62 a day), hit rate 0.533, chance 0.129, lift 4.15x
    - 24h: 68 calls (68 a day), hit rate 0.456, chance 0.128, lift 3.55x
    - 7d: 502 calls (72 a day), hit rate 0.410, chance 0.127, lift 3.23x
    - 30d: 2087 calls (70 a day), hit rate 0.423, chance 0.124, lift 3.40x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 262, 0.426; 0.35: 206, 0.487; 0.40: 160, 0.536; 0.45: 121, 0.578; 0.50: 88, 0.634; 0.55: 66, 0.672; 0.60: 45, 0.716; 0.65: 26, 0.771; 0.70: 9, 0.820; 0.75: 1, 0.846
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.378; 0.35: 85, 0.411; 0.40: 32, 0.443; 0.45: 8, 0.487; 0.50: 2, 0.652; 0.55: 0, 0.333
- **K=13**: model 1795478400, labels learned 171030, probability skill vs chance 0.2019, widened contest next: False
  - now: threshold 0.4639, hit rate recent 0.6412 / long run 0.5935
    - 6h: 8 calls (33 a day), hit rate 0.750, chance 0.078, naive rule 0.446, lift 9.58x
    - 24h: 44 calls (44 a day), hit rate 0.705, chance 0.075, naive rule 0.353, lift 9.43x
    - 7d: 365 calls (52 a day), hit rate 0.616, chance 0.082, naive rule 0.334, lift 7.50x
    - 30d: 1572 calls (52 a day), hit rate 0.587, chance 0.081, naive rule 0.306, lift 7.28x
  - next: threshold 0.2961, hit rate recent 0.39 / long run 0.3425
    - 6h: 13 calls (54 a day), hit rate 0.385, chance 0.078, lift 4.91x
    - 24h: 55 calls (56 a day), hit rate 0.436, chance 0.075, lift 5.84x
    - 7d: 371 calls (53 a day), hit rate 0.345, chance 0.082, lift 4.20x
    - 30d: 1824 calls (61 a day), hit rate 0.341, chance 0.081, lift 4.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 144, 0.425; 0.35: 106, 0.473; 0.40: 74, 0.535; 0.45: 52, 0.587; 0.50: 36, 0.620; 0.55: 22, 0.650; 0.60: 10, 0.676; 0.65: 2, 0.560
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 55, 0.346; 0.35: 16, 0.385; 0.40: 2, 0.446

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 20.059 | 2.28% | 0.917 | 0.500 | 0.248 | 0.567 | 0.253 |
| 6h | 18.455 | 3.30% | 0.914 | 0.519 | 0.248 | 0.545 | 0.427 |
| 24h | 16.559 | 4.77% | 0.918 | 0.503 | 0.249 | 0.529 | 0.455 |
| 7d | 20.553 | 4.53% | 0.901 | 0.500 | 0.250 | 0.515 | 0.636 |
| 30d | 19.833 | 4.86% | 0.901 | 0.500 | 0.250 | 0.509 | 0.693 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 20.527 | 20.525 | 20.199 | 20.072 | 21.276 | 20.440 | 20.231 | 20.322 | 20.133 | 20.059 |
| 6h | 19.085 | 18.945 | 18.678 | 18.615 | 19.628 | 18.703 | 18.616 | 18.553 | 18.535 | 18.455 |
| 24h | 17.388 | 17.056 | 16.755 | 16.643 | 17.514 | 16.859 | 16.650 | 16.607 | 16.590 | 16.559 |
| 7d | 21.529 | 20.796 | 20.681 | 20.597 | 21.122 | 20.889 | 20.528 | 20.499 | 20.520 | 20.553 |
| 30d | 20.846 | 20.027 | 19.977 | 19.893 | 20.283 | 20.173 | 19.816 | 19.790 | 19.802 | 19.833 |

## Next candle

- candle starting 2026-11-29 22:46 UTC, last close 1635.8
- P(up) 0.5047, return quantiles (bp): {'05': -10.779, '10': -7.629, '25': -3.628, '40': -1.127, '50': 0.031, '60': 1.66, '75': 3.638, '90': 7.051, '95': 9.506}
- changepoint probability 0.053, regime age 47.9 min
- agent weights: empirical 0.003, ewma 0.011, garch 0.114, har 0.235, bocpd 0.003, hmm 0.068, online_qr 0.225, lgbm 0.341

## Learning log

- 2026-11-27 12:00 UTC: {"garch": {"alpha": 0.0974, "beta": 0.8821}, "hmm": {"sd_bp": [5.02, 9.65, 29.47], "stay": [0.968, 0.955, 0.908]}}
- 2026-11-28 00:00 UTC: {"garch": {"alpha": 0.0767, "beta": 0.9088}, "hmm": {"sd_bp": [4.93, 9.34, 24.25], "stay": [0.971, 0.955, 0.925]}, "lgbm": {"challenger_loss": 0.24844, "champion_loss": 0.24848, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49387, "challengers": 1, "chance_loss": 0.6223, "widened": false, "champion_loss": 0.49186, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38744, "challengers": 3, "chance_loss": 0.50214, "widened": true, "champion_loss": 0.38761, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28933, "challengers": 3, "chance_loss": 0.38088, "widened": true, "champion_loss": 0.2893, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20501, "challengers": 3, "chance_loss": 0.27801, "widened": true, "champion_loss": 0.20422, "promoted": false}}
- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- 2026-11-29 12:00 UTC: {"garch": {"alpha": 0.1042, "beta": 0.8643}, "hmm": {"sd_bp": [3.99, 8.4, 24.78], "stay": [0.97, 0.936, 0.909]}}
- HMM volatility states (sd, bp per minute): [3.99, 8.4, 24.78], current probabilities: [0.222, 0.769, 0.008]
- live generator: {'versions': 60, 'latest_effective': '2026-11-29 22:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.514, 'l_abs': 0.692, 'l_hi': 0.749, 'l_lo': 0.702, 'b05': 0.716, 'b25': 0.618, 'b75': 0.724, 'b95': 0.721}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.1, 1.4], [1.1, 1.4], [1.1, 1.4], [1.1, 1.5], [1.1, 1.4], [1.1, 1.4], [1.1, 1.4]], 'cone_width': [1.595, 2.343, 2.132, 2.341, 2.898, 2.781, 3.04, 3.296, 3.623, 4.125, 4.965, 5.61, 5.493, 6.05]}
- calibration offsets (in sigma): {'05': 0.1225, '10': 0.125, '25': 0.0725, '40': 0.03, '50': -0.015, '60': -0.01, '75': -0.0825, '90': -0.175, '95': -0.2125}
