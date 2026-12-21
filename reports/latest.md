# ETH-USD 60s candle generator - report

- generated: 2026-12-21 01:47 UTC
- last closed candle: 2026-12-21 01:47 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.453 (95) | 0.492 (664) [0.475, 0.508] | 0.496 (2869) [0.484, 0.509] | 0.511 (10542) [0.502, 0.519] | 0.510 (7570) [0.500, 0.521] | 0.143 (7) | 0.500 | flat +0.002 (noise 0.027) |
| colour_clear | 0.518 (704) | 0.545 (5219) [0.536, 0.553] | 0.546 (23048) [0.540, 0.551] | 0.531 (86097) [0.526, 0.535] | 0.544 (61859) [0.541, 0.548] | 0.455 (55) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.667 (69) | 0.596 (898) [0.580, 0.615] | 0.578 (4451) [0.567, 0.589] | 0.583 (11457) [0.575, 0.590] | 0.583 (11457) [0.575, 0.590] | 0.500 (10) | 0.500 | flat +0.001 (noise 0.023) |
| colour_next | 0.520 (1439) | 0.533 (9910) [0.527, 0.538] | 0.532 (42906) [0.528, 0.536] | 0.522 (157258) [0.519, 0.525] | 0.531 (112909) [0.528, 0.534] | 0.514 (107) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.505 (20146) | 0.501 (138663) [0.497, 0.504] | 0.502 (600607) [0.501, 0.503] | 0.501 (2201535) [0.501, 0.502] | 0.502 (1580649) [0.501, 0.502] | 0.497 (1498) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 1.000 (4) | 0.598 (244) [0.568, 0.630] | 0.592 (1238) [0.569, 0.615] | 0.612 (3065) [0.598, 0.625] | 0.612 (3065) [0.598, 0.625] | - | 0.500 | flat -0.021 (noise 0.043) |
| reversal_k13_next | 0.441 (34) | 0.356 (345) [0.316, 0.396] | 0.328 (1670) [0.308, 0.350] | 0.318 (6975) [0.309, 0.326] | 0.325 (4870) [0.316, 0.336] | 0.000 (2) | 0.079 | flat +0.055 (noise 0.034) |
| reversal_k13_now | 0.729 (48) | 0.627 (319) [0.591, 0.670] | 0.592 (1510) [0.569, 0.616] | 0.578 (5639) [0.567, 0.589] | 0.577 (4167) [0.564, 0.591] | 0.000 (2) | 0.079 | flat +0.043 (noise 0.038) |
| reversal_k3_next | 0.661 (118) | 0.627 (742) [0.600, 0.653] | 0.619 (3306) [0.606, 0.632] | 0.598 (10034) [0.591, 0.606] | 0.602 (7594) [0.593, 0.611] | 0.857 (7) | 0.297 | flat +0.022 (noise 0.025) |
| reversal_k3_now | 0.931 (58) | 0.941 (404) [0.920, 0.962] | 0.936 (1910) [0.927, 0.946] | 0.935 (6495) [0.931, 0.940] | 0.933 (4732) [0.927, 0.938] | 1.000 (2) | 0.296 | flat +0.008 (noise 0.017) |
| reversal_k5_next | 0.497 (185) | 0.505 (817) [0.482, 0.528] | 0.492 (2360) [0.476, 0.510] | 0.487 (8363) [0.477, 0.496] | 0.484 (6373) [0.473, 0.496] | 0.533 (15) | 0.189 | flat +0.042 (noise 0.028) |
| reversal_k5_now | 0.877 (57) | 0.860 (371) [0.822, 0.896] | 0.830 (1696) [0.812, 0.846] | 0.820 (6064) [0.812, 0.829] | 0.814 (4453) [0.804, 0.824] | 0.750 (4) | 0.189 | flat +0.052 (noise 0.032) |
| reversal_k8_next | 0.476 (42) | 0.442 (457) [0.416, 0.473] | 0.410 (2120) [0.391, 0.430] | 0.400 (8354) [0.391, 0.408] | 0.401 (6248) [0.391, 0.412] | 0.250 (4) | 0.122 | up +0.063 (noise 0.031) |
| reversal_k8_now | 0.896 (48) | 0.789 (318) [0.754, 0.829] | 0.716 (1596) [0.696, 0.737] | 0.701 (5814) [0.690, 0.712] | 0.696 (4227) [0.684, 0.709] | 0.667 (3) | 0.123 | up +0.102 (noise 0.033) |
| overall | 0.510 (22270) | 0.506 (153010) [0.503, 0.509] | 0.507 (662550) [0.505, 0.508] | 0.505 (2427073) [0.504, 0.506] | 0.506 (1743792) [0.505, 0.507] | 0.498 (1651) | - | flat -0.000 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07519, 0.1146] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5328, 'levels': [{'threshold': 0.07519, 'calls_per_day': 140.8, 'win_rate': 0.5958}, {'threshold': 0.1146, 'calls_per_day': 34.0, 'win_rate': 0.5868}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42906, 'rate': 0.5323}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14913 | 0.375 | 0.532 (14715) | 0.573 (1982) | 0.776 (2566) |
| volatility: normal | 14914 | 0.384 | 0.530 (14862) | 0.588 (1453) | 0.785 (2279) |
| volatility: wild | 14911 | 0.390 | 0.535 (14874) | 0.573 (1122) | 0.779 (2110) |
| session: Asia 00-08 | 14987 | 0.382 | 0.528 (14926) | 0.576 (1571) | 0.790 (2273) |
| session: Europe 08-13 | 9300 | 0.385 | 0.541 (9267) | 0.594 (1013) | 0.778 (1494) |
| session: US 13-21 | 14871 | 0.386 | 0.536 (14698) | 0.591 (1399) | 0.761 (2334) |
| session: late 21-24 | 5580 | 0.376 | 0.521 (5560) | 0.519 (574) | 0.804 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.389 | 0.406 | 0.267 | 0.267 | 0.550 | 0.270 | 0.508 | 1.162 |
| 6h | 360 | 0.369 | 0.386 | 0.271 | 0.293 | 0.486 | 0.245 | 0.493 | 1.099 |
| 24h | 1440 | 0.370 | 0.371 | 0.266 | 0.308 | 0.518 | 0.258 | 0.482 | 1.103 |
| 7d | 10080 | 0.380 | 0.375 | 0.303 | 0.338 | 0.533 | 0.265 | 0.495 | 1.250 |
| 30d | 43200 | 0.383 | 0.377 | 0.297 | 0.332 | 0.532 | 0.265 | 0.500 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.389 / 0.550 / 0.833; 2: 0.376 / 0.600 / 0.933; 3: 0.403 / 0.517 / 0.933; 4: 0.395 / 0.567 / 0.950; 5: 0.379 / 0.500 / 0.933; 6: 0.356 / 0.383 / 0.950; 7: 0.422 / 0.650 / 0.933; 8: 0.336 / 0.317 / 0.933; 9: 0.397 / 0.583 / 0.950; 10: 0.378 / 0.500 / 0.967; 11: 0.361 / 0.350 / 0.967; 12: 0.364 / 0.500 / 0.967; 13: 0.377 / 0.483 / 0.967; 14: 0.372 / 0.450 / 0.950; 15: 0.352 / 0.400 / 0.950
- 6h: 1: 0.369 / 0.486 / 0.881; 2: 0.374 / 0.528 / 0.867; 3: 0.369 / 0.475 / 0.850; 4: 0.371 / 0.519 / 0.858; 5: 0.360 / 0.475 / 0.842; 6: 0.366 / 0.458 / 0.850; 7: 0.383 / 0.569 / 0.831; 8: 0.346 / 0.417 / 0.825; 9: 0.374 / 0.531 / 0.836; 10: 0.361 / 0.500 / 0.817; 11: 0.360 / 0.453 / 0.822; 12: 0.361 / 0.503 / 0.839; 13: 0.366 / 0.506 / 0.861; 14: 0.361 / 0.489 / 0.886; 15: 0.359 / 0.481 / 0.864
- 24h: 1: 0.370 / 0.518 / 0.903; 2: 0.356 / 0.491 / 0.912; 3: 0.365 / 0.520 / 0.910; 4: 0.358 / 0.494 / 0.910; 5: 0.363 / 0.510 / 0.908; 6: 0.356 / 0.482 / 0.949; 7: 0.362 / 0.526 / 0.903; 8: 0.359 / 0.498 / 0.903; 9: 0.363 / 0.530 / 0.940; 10: 0.357 / 0.513 / 0.900; 11: 0.358 / 0.495 / 0.896; 12: 0.358 / 0.515 / 0.898; 13: 0.361 / 0.515 / 0.898; 14: 0.358 / 0.506 / 0.899; 15: 0.356 / 0.498 / 0.895
- 7d: 1: 0.380 / 0.533 / 0.895; 2: 0.368 / 0.504 / 0.901; 3: 0.366 / 0.497 / 0.906; 4: 0.364 / 0.496 / 0.901; 5: 0.366 / 0.499 / 0.914; 6: 0.364 / 0.493 / 0.907; 7: 0.364 / 0.504 / 0.900; 8: 0.364 / 0.504 / 0.900; 9: 0.365 / 0.508 / 0.908; 10: 0.364 / 0.505 / 0.900; 11: 0.362 / 0.498 / 0.899; 12: 0.365 / 0.508 / 0.903; 13: 0.364 / 0.506 / 0.900; 14: 0.361 / 0.495 / 0.900; 15: 0.363 / 0.493 / 0.900
- 30d: 1: 0.383 / 0.532 / 0.897; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.505 / 0.900; 4: 0.367 / 0.500 / 0.900; 5: 0.369 / 0.502 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.505 / 0.899; 11: 0.366 / 0.505 / 0.899; 12: 0.365 / 0.503 / 0.899; 13: 0.365 / 0.502 / 0.899; 14: 0.363 / 0.500 / 0.899; 15: 0.364 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.127 (body 0.073, range 0.182); 'price stays where it was' would score 0.195; colour right 0.400; typical miss of the close 17.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.110 (body 0.068, range 0.152); 'price stays where it was' would score 0.139; colour right 0.458; typical miss of the close 14.5 bp; chain ended on the right side 0.333 of 24 chains; n=360
- 24h: match 0.111 (body 0.072, range 0.150); 'price stays where it was' would score 0.134; colour right 0.505; typical miss of the close 12.8 bp; chain ended on the right side 0.432 of 95 chains; n=1440
- 7d: match 0.120 (body 0.077, range 0.163); 'price stays where it was' would score 0.131; colour right 0.499; typical miss of the close 14.3 bp; chain ended on the right side 0.491 of 664 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.7; 2: 0.196 / 8.7; 3: 0.163 / 10.8; 4: 0.130 / 11.7; 5: 0.117 / 12.4; 6: 0.120 / 14.1; 7: 0.107 / 14.5; 8: 0.099 / 16.2; 9: 0.090 / 16.6; 10: 0.080 / 18.1; 11: 0.082 / 17.9; 12: 0.078 / 18.5; 13: 0.073 / 18.9; 14: 0.069 / 19.7; 15: 0.064 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 201461, probability skill vs chance 0.2628, widened contest next: False
  - now: threshold 0.8455, hit rate recent 0.9462 / long run 0.938
    - 6h: 11 calls (45 a day), hit rate 0.909, chance 0.300, naive rule 0.559, lift 3.03x
    - 24h: 54 calls (54 a day), hit rate 0.944, chance 0.313, naive rule 0.556, lift 3.02x
    - 7d: 402 calls (57 a day), hit rate 0.940, chance 0.314, naive rule 0.546, lift 3.00x
    - 30d: 1911 calls (64 a day), hit rate 0.936, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5588, hit rate recent 0.6849 / long run 0.6297
    - 6h: 20 calls (81 a day), hit rate 0.750, chance 0.300, lift 2.50x
    - 24h: 117 calls (117 a day), hit rate 0.675, chance 0.313, lift 2.16x
    - 7d: 742 calls (106 a day), hit rate 0.629, chance 0.314, lift 2.01x
    - 30d: 3305 calls (110 a day), hit rate 0.619, chance 0.304, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.518; 0.35: 534, 0.543; 0.40: 506, 0.567; 0.45: 455, 0.614; 0.50: 395, 0.668; 0.55: 344, 0.720; 0.60: 296, 0.764; 0.65: 244, 0.801; 0.70: 191, 0.839; 0.75: 145, 0.877; 0.80: 98, 0.912; 0.85: 44, 0.951; 0.90: 1, 0.930
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 508, 0.483; 0.40: 411, 0.523; 0.45: 326, 0.558; 0.50: 235, 0.581; 0.55: 112, 0.616; 0.60: 25, 0.624; 0.65: 3, 0.686
- **K=5**: model 1797552000, labels learned 201459, probability skill vs chance 0.2473, widened contest next: False
  - now: threshold 0.6931, hit rate recent 0.8564 / long run 0.8365
    - 6h: 16 calls (65 a day), hit rate 0.750, chance 0.193, naive rule 0.453, lift 3.89x
    - 24h: 57 calls (57 a day), hit rate 0.860, chance 0.204, naive rule 0.465, lift 4.22x
    - 7d: 370 calls (53 a day), hit rate 0.857, chance 0.204, naive rule 0.469, lift 4.20x
    - 30d: 1697 calls (57 a day), hit rate 0.829, chance 0.194, naive rule 0.441, lift 4.26x
  - next: threshold 0.393, hit rate recent 0.5227 / long run 0.5004
    - 6h: 49 calls (200 a day), hit rate 0.510, chance 0.193, lift 2.65x
    - 24h: 187 calls (188 a day), hit rate 0.508, chance 0.204, lift 2.49x
    - 7d: 819 calls (117 a day), hit rate 0.508, chance 0.204, lift 2.49x
    - 30d: 2374 calls (79 a day), hit rate 0.492, chance 0.194, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.478; 0.40: 311, 0.541; 0.45: 250, 0.602; 0.50: 193, 0.653; 0.55: 147, 0.703; 0.60: 115, 0.743; 0.65: 86, 0.781; 0.70: 55, 0.834; 0.75: 24, 0.866; 0.80: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 348, 0.403; 0.35: 262, 0.441; 0.40: 167, 0.477; 0.45: 71, 0.504; 0.50: 18, 0.545; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 201456, probability skill vs chance 0.2332, widened contest next: False
  - now: threshold 0.5705, hit rate recent 0.8373 / long run 0.7364
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.126, naive rule 0.400, lift 6.63x
    - 24h: 47 calls (47 a day), hit rate 0.872, chance 0.126, naive rule 0.389, lift 6.95x
    - 7d: 314 calls (45 a day), hit rate 0.790, chance 0.138, naive rule 0.417, lift 5.72x
    - 30d: 1596 calls (53 a day), hit rate 0.716, chance 0.128, naive rule 0.379, lift 5.61x
  - next: threshold 0.3801, hit rate recent 0.4657 / long run 0.4185
    - 6h: 12 calls (49 a day), hit rate 0.500, chance 0.126, lift 3.98x
    - 24h: 40 calls (40 a day), hit rate 0.425, chance 0.126, lift 3.39x
    - 7d: 449 calls (64 a day), hit rate 0.443, chance 0.138, lift 3.21x
    - 30d: 2119 calls (71 a day), hit rate 0.409, chance 0.128, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.419; 0.35: 225, 0.474; 0.40: 169, 0.535; 0.45: 122, 0.589; 0.50: 91, 0.635; 0.55: 70, 0.676; 0.60: 48, 0.725; 0.65: 28, 0.763; 0.70: 12, 0.784; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 94, 0.399; 0.40: 36, 0.423; 0.45: 10, 0.483; 0.50: 2, 0.529; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 201451, probability skill vs chance 0.2171, widened contest next: False
  - now: threshold 0.475, hit rate recent 0.6544 / long run 0.5989
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.075, naive rule 0.338, lift 7.96x
    - 24h: 46 calls (46 a day), hit rate 0.674, chance 0.077, naive rule 0.346, lift 8.73x
    - 7d: 315 calls (45 a day), hit rate 0.622, chance 0.092, naive rule 0.379, lift 6.73x
    - 30d: 1509 calls (50 a day), hit rate 0.590, chance 0.083, naive rule 0.330, lift 7.13x
  - next: threshold 0.3185, hit rate recent 0.395 / long run 0.3319
    - 6h: 6 calls (25 a day), hit rate 0.333, chance 0.075, lift 4.42x
    - 24h: 33 calls (33 a day), hit rate 0.424, chance 0.077, lift 5.50x
    - 7d: 340 calls (49 a day), hit rate 0.353, chance 0.092, lift 3.82x
    - 30d: 1669 calls (56 a day), hit rate 0.327, chance 0.083, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.470; 0.40: 80, 0.529; 0.45: 59, 0.568; 0.50: 41, 0.602; 0.55: 26, 0.645; 0.60: 12, 0.656; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.320; 0.35: 22, 0.362; 0.40: 5, 0.387; 0.45: 1, 0.435

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 26.488 | 2.12% | 0.833 | 0.483 | 0.250 | 0.533 | 0.328 |
| 6h | 22.854 | 2.56% | 0.886 | 0.475 | 0.251 | 0.508 | 0.360 |
| 24h | 20.603 | 3.18% | 0.898 | 0.477 | 0.250 | 0.516 | 0.383 |
| 7d | 23.120 | 3.06% | 0.901 | 0.500 | 0.250 | 0.512 | 0.506 |
| 30d | 24.827 | 3.97% | 0.900 | 0.500 | 0.250 | 0.515 | 0.691 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 27.062 | 26.797 | 27.036 | 26.608 | 27.238 | 27.089 | 26.266 | 26.207 | 26.381 | 26.488 |
| 6h | 23.455 | 23.383 | 23.029 | 22.971 | 23.909 | 22.960 | 22.961 | 22.862 | 22.836 | 22.854 |
| 24h | 21.280 | 20.994 | 20.807 | 20.690 | 21.670 | 20.883 | 20.695 | 20.540 | 20.558 | 20.603 |
| 7d | 23.849 | 23.410 | 23.407 | 23.144 | 23.868 | 23.494 | 23.122 | 23.030 | 23.077 | 23.120 |
| 30d | 25.853 | 25.122 | 25.071 | 24.859 | 25.492 | 25.356 | 24.815 | 24.761 | 24.784 | 24.827 |

## Next candle

- candle starting 2026-12-21 01:47 UTC, last close 1515.27
- P(up) 0.5047, return quantiles (bp): {'05': -13.717, '10': -9.562, '25': -5.076, '40': -2.296, '50': 0.128, '60': 1.747, '75': 4.442, '90': 8.664, '95': 12.034}
- changepoint probability 0.0594, regime age 43.5 min
- agent weights: empirical 0.007, ewma 0.028, garch 0.096, har 0.180, bocpd 0.003, hmm 0.083, online_qr 0.166, lgbm 0.437

## Learning log

- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.49, 12.16, 55.55], current probabilities: [0.474, 0.513, 0.013]
- live generator: {'versions': 60, 'latest_effective': '2026-12-21 01:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.258, 'l_abs': 0.556, 'l_hi': 0.598, 'l_lo': 0.572, 'b05': 0.577, 'b25': 0.555, 'b75': 0.576, 'b95': 0.585}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.2, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.466, 1.835, 2.124, 2.476, 2.773, 3.187, 3.482, 3.852, 4.235, 4.632, 4.657, 4.667, 4.757, 5.344]}
- calibration offsets (in sigma): {'05': 0.033, '10': 0.036, '25': -0.045, '40': -0.076, '50': -0.02, '60': -0.014, '75': -0.065, '90': -0.106, '95': -0.103}
