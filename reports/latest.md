# ETH-USD 60s candle generator - report

- generated: 2026-11-29 16:20 UTC
- last closed candle: 2026-11-29 16:20 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.600 (95) | 0.503 (670) [0.473, 0.537] | 0.512 (2877) [0.496, 0.527] | 0.515 (8439) [0.505, 0.525] | 0.517 (5467) [0.504, 0.530] | 0.477 (65) | 0.500 | flat -0.024 (noise 0.027) |
| colour_clear | 0.538 (767) | 0.559 (5484) [0.545, 0.573] | 0.546 (23683) [0.538, 0.553] | 0.528 (69238) [0.523, 0.534] | 0.545 (45000) [0.541, 0.550] | 0.539 (488) | 0.500 | flat +0.010 (noise 0.011) |
| colour_confident | 0.606 (188) | 0.570 (1375) [0.553, 0.585] | 0.567 (4584) [0.557, 0.577] | 0.583 (8605) [0.575, 0.592] | 0.583 (8605) [0.575, 0.592] | 0.567 (104) | 0.500 | flat +0.006 (noise 0.019) |
| colour_next | 0.525 (1435) | 0.542 (10038) [0.533, 0.551] | 0.534 (42911) [0.529, 0.538] | 0.520 (125827) [0.517, 0.524] | 0.531 (81478) [0.528, 0.534] | 0.526 (975) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.506 (20090) | 0.501 (140532) [0.498, 0.504] | 0.502 (600754) [0.501, 0.503] | 0.501 (1761578) [0.500, 0.502] | 0.501 (1140692) [0.500, 0.502] | 0.501 (13650) | 0.500 | flat -0.003 (noise 0.002) |
| colour_strong | 0.612 (49) | 0.546 (416) [0.494, 0.591] | 0.589 (1221) [0.566, 0.610] | 0.610 (2313) [0.593, 0.627] | 0.610 (2313) [0.593, 0.627] | 0.667 (30) | 0.500 | flat -0.060 (noise 0.036) |
| reversal_k13_next | 0.409 (44) | 0.344 (361) [0.301, 0.391] | 0.337 (1822) [0.319, 0.357] | 0.317 (5715) [0.308, 0.327] | 0.328 (3610) [0.317, 0.339] | 0.457 (35) | 0.078 | flat +0.032 (noise 0.035) |
| reversal_k13_now | 0.639 (61) | 0.601 (371) [0.548, 0.656] | 0.584 (1585) [0.562, 0.606] | 0.576 (4547) [0.564, 0.588] | 0.574 (3075) [0.559, 0.589] | 0.667 (33) | 0.078 | flat +0.039 (noise 0.040) |
| reversal_k3_next | 0.692 (94) | 0.613 (914) [0.585, 0.643] | 0.607 (2688) [0.593, 0.622] | 0.592 (7806) [0.584, 0.600] | 0.594 (5366) [0.583, 0.604] | 0.589 (56) | 0.295 | flat +0.029 (noise 0.025) |
| reversal_k3_now | 0.921 (63) | 0.931 (423) [0.920, 0.944] | 0.926 (1733) [0.920, 0.933] | 0.935 (5055) [0.929, 0.940] | 0.931 (3292) [0.925, 0.937] | 1.000 (35) | 0.294 | flat -0.004 (noise 0.018) |
| reversal_k5_next | 0.571 (63) | 0.496 (413) [0.454, 0.541] | 0.508 (1724) [0.486, 0.531] | 0.486 (6448) [0.476, 0.497] | 0.483 (4458) [0.469, 0.497] | 0.422 (64) | 0.187 | flat +0.028 (noise 0.042) |
| reversal_k5_now | 0.894 (47) | 0.833 (424) [0.805, 0.862] | 0.795 (1767) [0.778, 0.811] | 0.817 (4842) [0.808, 0.826] | 0.807 (3231) [0.796, 0.818] | 0.846 (26) | 0.188 | flat +0.039 (noise 0.027) |
| reversal_k8_next | 0.491 (59) | 0.413 (509) [0.364, 0.462] | 0.421 (2108) [0.403, 0.441] | 0.399 (6820) [0.389, 0.409] | 0.401 (4714) [0.389, 0.412] | 0.447 (47) | 0.122 | flat +0.016 (noise 0.035) |
| reversal_k8_now | 0.758 (62) | 0.691 (421) [0.647, 0.730] | 0.680 (1673) [0.662, 0.698] | 0.694 (4689) [0.682, 0.706] | 0.684 (3102) [0.671, 0.698] | 0.806 (31) | 0.122 | flat +0.036 (noise 0.032) |
| overall | 0.512 (22113) | 0.506 (155076) [0.504, 0.509] | 0.507 (661642) [0.505, 0.508] | 0.504 (1941766) [0.504, 0.505] | 0.505 (1258485) [0.504, 0.506] | 0.505 (15017) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08986, 0.1288] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5417, 'levels': [{'threshold': 0.08986, 'calls_per_day': 144.4, 'win_rate': 0.5695}, {'threshold': 0.1288, 'calls_per_day': 35.7, 'win_rate': 0.5538}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42907, 'rate': 0.5336}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15207 | 0.356 | 0.538 (14997) | 0.561 (2048) | 0.750 (2599) |
| volatility: normal | 15206 | 0.381 | 0.526 (15151) | 0.562 (1565) | 0.754 (2395) |
| volatility: wild | 15207 | 0.391 | 0.534 (15171) | 0.587 (1194) | 0.755 (2147) |
| session: Asia 00-08 | 15360 | 0.375 | 0.533 (15261) | 0.559 (1713) | 0.749 (2302) |
| session: Europe 08-13 | 9600 | 0.370 | 0.532 (9524) | 0.582 (1137) | 0.781 (1505) |
| session: US 13-21 | 15080 | 0.383 | 0.536 (14988) | 0.591 (1367) | 0.739 (2452) |
| session: late 21-24 | 5580 | 0.371 | 0.523 (5546) | 0.512 (590) | 0.753 (882) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.382 | 0.407 | 0.371 | 0.371 | 0.475 | 0.254 | 0.511 | 1.385 |
| 6h | 360 | 0.375 | 0.384 | 0.303 | 0.324 | 0.528 | 0.262 | 0.489 | 1.351 |
| 24h | 1440 | 0.371 | 0.371 | 0.290 | 0.318 | 0.532 | 0.261 | 0.481 | 1.205 |
| 7d | 10080 | 0.384 | 0.375 | 0.291 | 0.326 | 0.542 | 0.272 | 0.496 | 1.234 |
| 30d | 43200 | 0.376 | 0.369 | 0.288 | 0.320 | 0.534 | 0.267 | 0.484 | 1.272 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.382 / 0.475 / 1.000; 2: 0.376 / 0.458 / 0.967; 3: 0.374 / 0.576 / 1.000; 4: 0.358 / 0.508 / 0.983; 5: 0.361 / 0.424 / 1.000; 6: 0.391 / 0.627 / 1.000; 7: 0.365 / 0.492 / 1.000; 8: 0.389 / 0.593 / 1.000; 9: 0.361 / 0.441 / 1.000; 10: 0.381 / 0.542 / 1.000; 11: 0.368 / 0.458 / 1.000; 12: 0.364 / 0.458 / 1.000; 13: 0.364 / 0.525 / 0.983; 14: 0.327 / 0.407 / 1.000; 15: 0.346 / 0.424 / 1.000
- 6h: 1: 0.375 / 0.528 / 0.942; 2: 0.356 / 0.480 / 0.925; 3: 0.361 / 0.542 / 0.956; 4: 0.357 / 0.517 / 0.939; 5: 0.354 / 0.528 / 0.944; 6: 0.354 / 0.561 / 0.919; 7: 0.345 / 0.480 / 0.931; 8: 0.351 / 0.514 / 0.928; 9: 0.345 / 0.458 / 0.897; 10: 0.348 / 0.520 / 0.875; 11: 0.345 / 0.492 / 0.875; 12: 0.334 / 0.489 / 0.861; 13: 0.342 / 0.497 / 0.844; 14: 0.330 / 0.494 / 0.883; 15: 0.336 / 0.469 / 0.864
- 24h: 1: 0.371 / 0.532 / 0.912; 2: 0.347 / 0.458 / 0.907; 3: 0.364 / 0.544 / 0.914; 4: 0.350 / 0.491 / 0.903; 5: 0.357 / 0.524 / 0.903; 6: 0.352 / 0.516 / 0.899; 7: 0.357 / 0.516 / 0.906; 8: 0.356 / 0.522 / 0.912; 9: 0.353 / 0.508 / 0.908; 10: 0.350 / 0.507 / 0.904; 11: 0.349 / 0.510 / 0.898; 12: 0.339 / 0.489 / 0.891; 13: 0.346 / 0.500 / 0.894; 14: 0.346 / 0.520 / 0.890; 15: 0.342 / 0.479 / 0.889
- 7d: 1: 0.384 / 0.542 / 0.898; 2: 0.363 / 0.484 / 0.900; 3: 0.370 / 0.518 / 0.901; 4: 0.364 / 0.498 / 0.900; 5: 0.366 / 0.503 / 0.900; 6: 0.362 / 0.497 / 0.900; 7: 0.367 / 0.512 / 0.900; 8: 0.364 / 0.507 / 0.900; 9: 0.363 / 0.500 / 0.899; 10: 0.362 / 0.506 / 0.899; 11: 0.362 / 0.501 / 0.898; 12: 0.361 / 0.502 / 0.898; 13: 0.360 / 0.491 / 0.898; 14: 0.360 / 0.500 / 0.898; 15: 0.359 / 0.497 / 0.898
- 30d: 1: 0.376 / 0.534 / 0.898; 2: 0.361 / 0.489 / 0.901; 3: 0.366 / 0.513 / 0.900; 4: 0.361 / 0.497 / 0.900; 5: 0.363 / 0.506 / 0.900; 6: 0.360 / 0.500 / 0.900; 7: 0.361 / 0.503 / 0.900; 8: 0.361 / 0.508 / 0.901; 9: 0.359 / 0.501 / 0.900; 10: 0.360 / 0.504 / 0.900; 11: 0.360 / 0.506 / 0.900; 12: 0.359 / 0.503 / 0.900; 13: 0.358 / 0.499 / 0.900; 14: 0.358 / 0.501 / 0.900; 15: 0.357 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.146 (body 0.090, range 0.203); 'price stays where it was' would score 0.170; colour right 0.373; typical miss of the close 8.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.129 (body 0.084, range 0.175); 'price stays where it was' would score 0.164; colour right 0.500; typical miss of the close 13.1 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.111 (body 0.072, range 0.150); 'price stays where it was' would score 0.120; colour right 0.489; typical miss of the close 8.4 bp; chain ended on the right side 0.505 of 95 chains; n=1440
- 7d: match 0.129 (body 0.083, range 0.175); 'price stays where it was' would score 0.140; colour right 0.494; typical miss of the close 11.0 bp; chain ended on the right side 0.504 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.169); 'price stays where it was' would score 0.131; colour right 0.502; typical miss of the close 10.8 bp; chain ended on the right side 0.512 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.370 / 5.9; 2: 0.204 / 6.7; 3: 0.168 / 8.5; 4: 0.136 / 9.0; 5: 0.122 / 9.7; 6: 0.119 / 10.7; 7: 0.115 / 10.9; 8: 0.103 / 11.9; 9: 0.091 / 12.7; 10: 0.088 / 13.0; 11: 0.086 / 13.4; 12: 0.083 / 13.8; 13: 0.076 / 14.4; 14: 0.069 / 14.8; 15: 0.068 / 14.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 170654, probability skill vs chance 0.2341, widened contest next: False
  - now: threshold 0.8221, hit rate recent 0.9529 / long run 0.934
    - 6h: 12 calls (49 a day), hit rate 1.000, chance 0.296, naive rule 0.542, lift 3.38x
    - 24h: 55 calls (55 a day), hit rate 0.945, chance 0.297, naive rule 0.516, lift 3.18x
    - 7d: 422 calls (60 a day), hit rate 0.934, chance 0.304, naive rule 0.525, lift 3.07x
    - 30d: 1738 calls (58 a day), hit rate 0.928, chance 0.296, naive rule 0.509, lift 3.13x
  - next: threshold 0.5549, hit rate recent 0.6211 / long run 0.6152
    - 6h: 17 calls (69 a day), hit rate 0.588, chance 0.296, lift 1.99x
    - 24h: 78 calls (78 a day), hit rate 0.641, chance 0.297, lift 2.16x
    - 7d: 848 calls (121 a day), hit rate 0.606, chance 0.304, lift 1.99x
    - 30d: 2675 calls (89 a day), hit rate 0.607, chance 0.296, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.506; 0.35: 530, 0.531; 0.40: 485, 0.572; 0.45: 424, 0.632; 0.50: 372, 0.680; 0.55: 325, 0.724; 0.60: 275, 0.766; 0.65: 229, 0.797; 0.70: 180, 0.829; 0.75: 144, 0.866; 0.80: 95, 0.898; 0.85: 41, 0.941; 0.90: 3, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.437; 0.35: 487, 0.473; 0.40: 382, 0.515; 0.45: 290, 0.549; 0.50: 188, 0.576; 0.55: 78, 0.600; 0.60: 9, 0.646; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 170652, probability skill vs chance 0.2167, widened contest next: False
  - now: threshold 0.7051, hit rate recent 0.8466 / long run 0.8119
    - 6h: 7 calls (29 a day), hit rate 0.857, chance 0.210, naive rule 0.503, lift 4.09x
    - 24h: 41 calls (41 a day), hit rate 0.854, chance 0.197, naive rule 0.438, lift 4.32x
    - 7d: 413 calls (59 a day), hit rate 0.831, chance 0.196, naive rule 0.442, lift 4.24x
    - 30d: 1760 calls (59 a day), hit rate 0.797, chance 0.190, naive rule 0.421, lift 4.19x
  - next: threshold 0.4215, hit rate recent 0.4695 / long run 0.4909
    - 6h: 22 calls (90 a day), hit rate 0.545, chance 0.210, lift 2.60x
    - 24h: 81 calls (81 a day), hit rate 0.444, chance 0.197, lift 2.25x
    - 7d: 456 calls (65 a day), hit rate 0.478, chance 0.196, lift 2.44x
    - 30d: 1769 calls (59 a day), hit rate 0.505, chance 0.190, lift 2.66x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 365, 0.478; 0.40: 296, 0.545; 0.45: 238, 0.605; 0.50: 186, 0.654; 0.55: 148, 0.686; 0.60: 116, 0.730; 0.65: 86, 0.766; 0.70: 55, 0.807; 0.75: 27, 0.846; 0.80: 5, 0.863
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 245, 0.437; 0.40: 157, 0.465; 0.45: 63, 0.504; 0.50: 9, 0.569; 0.55: 1, 0.588
- **K=8**: model 1794960000, labels learned 170649, probability skill vs chance 0.2139, widened contest next: False
  - now: threshold 0.5963, hit rate recent 0.7448 / long run 0.6902
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.127, naive rule 0.485, lift 6.29x
    - 24h: 54 calls (54 a day), hit rate 0.759, chance 0.126, naive rule 0.387, lift 6.02x
    - 7d: 417 calls (60 a day), hit rate 0.707, chance 0.128, naive rule 0.378, lift 5.53x
    - 30d: 1671 calls (56 a day), hit rate 0.685, chance 0.124, naive rule 0.356, lift 5.51x
  - next: threshold 0.3633, hit rate recent 0.46 / long run 0.4172
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.127, lift 5.24x
    - 24h: 68 calls (68 a day), hit rate 0.456, chance 0.126, lift 3.61x
    - 7d: 505 calls (72 a day), hit rate 0.412, chance 0.128, lift 3.22x
    - 30d: 2091 calls (70 a day), hit rate 0.424, chance 0.124, lift 3.41x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 262, 0.427; 0.35: 206, 0.487; 0.40: 160, 0.536; 0.45: 121, 0.578; 0.50: 88, 0.633; 0.55: 66, 0.672; 0.60: 45, 0.715; 0.65: 26, 0.771; 0.70: 9, 0.818; 0.75: 1, 0.846
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.378; 0.35: 85, 0.411; 0.40: 32, 0.443; 0.45: 8, 0.483; 0.50: 2, 0.636; 0.55: 0, 0.333
- **K=13**: model 1795478400, labels learned 170644, probability skill vs chance 0.1968, widened contest next: False
  - now: threshold 0.4631, hit rate recent 0.6176 / long run 0.5907
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.074, naive rule 0.387, lift 8.12x
    - 24h: 53 calls (54 a day), hit rate 0.623, chance 0.075, naive rule 0.327, lift 8.33x
    - 7d: 370 calls (53 a day), hit rate 0.611, chance 0.082, naive rule 0.332, lift 7.42x
    - 30d: 1573 calls (52 a day), hit rate 0.587, chance 0.081, naive rule 0.306, lift 7.28x
  - next: threshold 0.2951, hit rate recent 0.3871 / long run 0.3411
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.074, lift 7.38x
    - 24h: 50 calls (51 a day), hit rate 0.420, chance 0.075, lift 5.62x
    - 7d: 368 calls (53 a day), hit rate 0.348, chance 0.082, lift 4.23x
    - 30d: 1819 calls (61 a day), hit rate 0.341, chance 0.081, lift 4.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 144, 0.426; 0.35: 106, 0.473; 0.40: 73, 0.537; 0.45: 52, 0.587; 0.50: 36, 0.620; 0.55: 22, 0.650; 0.60: 10, 0.675; 0.65: 2, 0.551
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 55, 0.345; 0.35: 16, 0.382; 0.40: 2, 0.446

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 12.547 | 0.64% | 0.983 | 0.483 | 0.248 | 0.559 | 0.399 |
| 6h | 21.953 | 6.74% | 0.936 | 0.483 | 0.248 | 0.531 | 0.503 |
| 24h | 14.516 | 4.67% | 0.911 | 0.505 | 0.249 | 0.532 | 0.407 |
| 7d | 20.350 | 4.55% | 0.901 | 0.500 | 0.250 | 0.514 | 0.642 |
| 30d | 19.843 | 4.86% | 0.900 | 0.501 | 0.250 | 0.508 | 0.694 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 12.629 | 12.986 | 12.513 | 12.550 | 12.761 | 12.603 | 12.955 | 12.696 | 12.639 | 12.547 |
| 6h | 23.539 | 22.717 | 22.263 | 22.130 | 23.268 | 22.267 | 21.989 | 21.963 | 21.978 | 21.953 |
| 24h | 15.228 | 14.903 | 14.677 | 14.663 | 15.261 | 14.880 | 14.555 | 14.527 | 14.527 | 14.516 |
| 7d | 21.320 | 20.577 | 20.472 | 20.390 | 20.891 | 20.695 | 20.319 | 20.291 | 20.314 | 20.350 |
| 30d | 20.857 | 20.033 | 19.986 | 19.900 | 20.285 | 20.182 | 19.824 | 19.798 | 19.810 | 19.843 |

## Next candle

- candle starting 2026-11-29 16:20 UTC, last close 1657.45
- P(up) 0.5043, return quantiles (bp): {'05': -8.336, '10': -5.926, '25': -3.118, '40': -0.849, '50': 0.026, '60': 1.09, '75': 3.156, '90': 6.402, '95': 8.651}
- changepoint probability 0.0428, regime age 79.6 min
- agent weights: empirical 0.003, ewma 0.006, garch 0.090, har 0.248, bocpd 0.003, hmm 0.042, online_qr 0.240, lgbm 0.369

## Learning log

- 2026-11-27 12:00 UTC: {"garch": {"alpha": 0.0974, "beta": 0.8821}, "hmm": {"sd_bp": [5.02, 9.65, 29.47], "stay": [0.968, 0.955, 0.908]}}
- 2026-11-28 00:00 UTC: {"garch": {"alpha": 0.0767, "beta": 0.9088}, "hmm": {"sd_bp": [4.93, 9.34, 24.25], "stay": [0.971, 0.955, 0.925]}, "lgbm": {"challenger_loss": 0.24844, "champion_loss": 0.24848, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49387, "challengers": 1, "chance_loss": 0.6223, "widened": false, "champion_loss": 0.49186, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38744, "challengers": 3, "chance_loss": 0.50214, "widened": true, "champion_loss": 0.38761, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28933, "challengers": 3, "chance_loss": 0.38088, "widened": true, "champion_loss": 0.2893, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20501, "challengers": 3, "chance_loss": 0.27801, "widened": true, "champion_loss": 0.20422, "promoted": false}}
- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- 2026-11-29 12:00 UTC: {"garch": {"alpha": 0.1042, "beta": 0.8643}, "hmm": {"sd_bp": [3.99, 8.4, 24.78], "stay": [0.97, 0.936, 0.909]}}
- HMM volatility states (sd, bp per minute): [3.99, 8.4, 24.78], current probabilities: [0.891, 0.107, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-11-29 16:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.544, 'l_abs': 0.675, 'l_hi': 0.741, 'l_lo': 0.695, 'b05': 0.731, 'b25': 0.58, 'b75': 0.709, 'b95': 0.709}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.2, 1.5], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.1, 1.4], [1.1, 1.4], [1.1, 1.4], [1.2, 1.5], [1.1, 1.5], [1.2, 1.4], [1.1, 1.4]], 'cone_width': [1.126, 1.25, 1.697, 1.864, 2.307, 2.705, 2.784, 3.403, 4.052, 4.613, 5.336, 5.677, 5.56, 5.883]}
- calibration offsets (in sigma): {'05': 0.1495, '10': 0.119, '25': 0.0375, '40': 0.066, '50': 0.005, '60': -0.016, '75': -0.0375, '90': -0.049, '95': -0.1295}
