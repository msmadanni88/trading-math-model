# ETH-USD 60s candle generator - report

- generated: 2026-12-21 07:57 UTC
- last closed candle: 2026-12-21 07:57 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.453 (95) | 0.492 (664) [0.475, 0.508] | 0.496 (2869) [0.484, 0.509] | 0.511 (10542) [0.502, 0.519] | 0.510 (7570) [0.500, 0.521] | 0.484 (31) | 0.500 | flat +0.002 (noise 0.027) |
| colour_clear | 0.518 (704) | 0.545 (5219) [0.536, 0.553] | 0.546 (23048) [0.540, 0.551] | 0.531 (86097) [0.526, 0.535] | 0.544 (61859) [0.541, 0.548] | 0.516 (256) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.667 (69) | 0.596 (898) [0.580, 0.615] | 0.578 (4451) [0.567, 0.589] | 0.583 (11457) [0.575, 0.590] | 0.583 (11457) [0.575, 0.590] | 0.630 (27) | 0.500 | flat +0.001 (noise 0.023) |
| colour_next | 0.520 (1439) | 0.533 (9910) [0.527, 0.538] | 0.532 (42906) [0.528, 0.536] | 0.522 (157258) [0.519, 0.525] | 0.531 (112909) [0.528, 0.534] | 0.527 (476) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.505 (20146) | 0.501 (138663) [0.497, 0.504] | 0.502 (600607) [0.501, 0.503] | 0.501 (2201535) [0.501, 0.502] | 0.502 (1580649) [0.501, 0.502] | 0.501 (6664) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 1.000 (4) | 0.598 (244) [0.568, 0.630] | 0.592 (1238) [0.569, 0.615] | 0.612 (3065) [0.598, 0.625] | 0.612 (3065) [0.598, 0.625] | - | 0.500 | flat -0.021 (noise 0.043) |
| reversal_k13_next | 0.441 (34) | 0.356 (345) [0.316, 0.396] | 0.328 (1670) [0.308, 0.350] | 0.318 (6975) [0.309, 0.326] | 0.325 (4870) [0.316, 0.336] | 0.083 (12) | 0.079 | flat +0.055 (noise 0.034) |
| reversal_k13_now | 0.729 (48) | 0.627 (319) [0.591, 0.670] | 0.592 (1510) [0.569, 0.616] | 0.578 (5639) [0.567, 0.589] | 0.577 (4167) [0.564, 0.591] | 0.526 (19) | 0.079 | flat +0.043 (noise 0.038) |
| reversal_k3_next | 0.661 (118) | 0.627 (742) [0.600, 0.653] | 0.619 (3306) [0.606, 0.632] | 0.598 (10034) [0.591, 0.606] | 0.602 (7594) [0.593, 0.611] | 0.618 (34) | 0.297 | flat +0.022 (noise 0.025) |
| reversal_k3_now | 0.931 (58) | 0.941 (404) [0.920, 0.962] | 0.936 (1910) [0.927, 0.946] | 0.935 (6495) [0.931, 0.940] | 0.933 (4732) [0.927, 0.938] | 1.000 (18) | 0.296 | flat +0.008 (noise 0.017) |
| reversal_k5_next | 0.497 (185) | 0.505 (817) [0.482, 0.528] | 0.492 (2360) [0.476, 0.510] | 0.487 (8363) [0.477, 0.496] | 0.484 (6373) [0.473, 0.496] | 0.475 (61) | 0.189 | flat +0.042 (noise 0.028) |
| reversal_k5_now | 0.877 (57) | 0.860 (371) [0.822, 0.896] | 0.830 (1696) [0.812, 0.846] | 0.820 (6064) [0.812, 0.829] | 0.814 (4453) [0.804, 0.824] | 0.773 (22) | 0.189 | flat +0.052 (noise 0.032) |
| reversal_k8_next | 0.476 (42) | 0.442 (457) [0.416, 0.473] | 0.410 (2120) [0.391, 0.430] | 0.400 (8354) [0.391, 0.408] | 0.401 (6248) [0.391, 0.412] | 0.333 (12) | 0.122 | up +0.063 (noise 0.031) |
| reversal_k8_now | 0.896 (48) | 0.789 (318) [0.754, 0.829] | 0.716 (1596) [0.696, 0.737] | 0.701 (5814) [0.690, 0.712] | 0.696 (4227) [0.684, 0.709] | 0.722 (18) | 0.123 | up +0.102 (noise 0.033) |
| overall | 0.510 (22270) | 0.506 (153010) [0.503, 0.509] | 0.507 (662550) [0.505, 0.508] | 0.505 (2427073) [0.504, 0.506] | 0.506 (1743792) [0.505, 0.507] | 0.504 (7367) | - | flat -0.000 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07455, 0.1133] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5333, 'levels': [{'threshold': 0.07455, 'calls_per_day': 139.8, 'win_rate': 0.593}, {'threshold': 0.1133, 'calls_per_day': 34.6, 'win_rate': 0.5854}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42907, 'rate': 0.5327}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15036 | 0.375 | 0.533 (14837) | 0.574 (1991) | 0.776 (2593) |
| volatility: normal | 15036 | 0.383 | 0.530 (14984) | 0.589 (1455) | 0.785 (2295) |
| volatility: wild | 15036 | 0.390 | 0.535 (14999) | 0.572 (1128) | 0.778 (2133) |
| session: Asia 00-08 | 15357 | 0.382 | 0.528 (15295) | 0.578 (1588) | 0.790 (2339) |
| session: Europe 08-13 | 9300 | 0.385 | 0.541 (9267) | 0.594 (1013) | 0.778 (1494) |
| session: US 13-21 | 14871 | 0.386 | 0.536 (14698) | 0.591 (1399) | 0.761 (2334) |
| session: late 21-24 | 5580 | 0.376 | 0.521 (5560) | 0.519 (574) | 0.804 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.374 | 0.333 | 0.293 | 0.293 | 0.583 | 0.250 | 0.498 | 1.525 |
| 6h | 360 | 0.371 | 0.363 | 0.275 | 0.321 | 0.532 | 0.259 | 0.483 | 1.105 |
| 24h | 1440 | 0.372 | 0.372 | 0.270 | 0.309 | 0.527 | 0.260 | 0.485 | 1.169 |
| 7d | 10080 | 0.380 | 0.375 | 0.302 | 0.337 | 0.534 | 0.266 | 0.494 | 1.249 |
| 30d | 43200 | 0.383 | 0.377 | 0.297 | 0.332 | 0.533 | 0.266 | 0.499 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.374 / 0.583 / 0.950; 2: 0.346 / 0.450 / 0.967; 3: 0.324 / 0.383 / 0.950; 4: 0.375 / 0.483 / 0.967; 5: 0.364 / 0.483 / 1.000; 6: 0.364 / 0.467 / 1.000; 7: 0.376 / 0.550 / 1.000; 8: 0.382 / 0.533 / 0.983; 9: 0.377 / 0.583 / 1.000; 10: 0.332 / 0.417 / 1.000; 11: 0.355 / 0.533 / 1.000; 12: 0.354 / 0.533 / 1.000; 13: 0.371 / 0.583 / 1.000; 14: 0.354 / 0.500 / 1.000; 15: 0.366 / 0.533 / 1.000
- 6h: 1: 0.371 / 0.532 / 0.878; 2: 0.357 / 0.479 / 0.906; 3: 0.366 / 0.501 / 0.903; 4: 0.360 / 0.482 / 0.894; 5: 0.366 / 0.515 / 0.914; 6: 0.362 / 0.501 / 0.914; 7: 0.356 / 0.487 / 0.931; 8: 0.361 / 0.501 / 0.942; 9: 0.367 / 0.552 / 0.953; 10: 0.354 / 0.476 / 0.953; 11: 0.362 / 0.518 / 0.972; 12: 0.361 / 0.518 / 0.961; 13: 0.356 / 0.493 / 0.947; 14: 0.356 / 0.515 / 0.944; 15: 0.371 / 0.529 / 0.956
- 24h: 1: 0.372 / 0.527 / 0.900; 2: 0.360 / 0.493 / 0.901; 3: 0.369 / 0.519 / 0.900; 4: 0.358 / 0.485 / 0.896; 5: 0.365 / 0.513 / 0.899; 6: 0.359 / 0.480 / 0.928; 7: 0.363 / 0.516 / 0.902; 8: 0.360 / 0.499 / 0.901; 9: 0.363 / 0.527 / 0.928; 10: 0.356 / 0.498 / 0.904; 11: 0.359 / 0.494 / 0.908; 12: 0.360 / 0.518 / 0.908; 13: 0.359 / 0.505 / 0.906; 14: 0.358 / 0.502 / 0.908; 15: 0.360 / 0.502 / 0.906
- 7d: 1: 0.380 / 0.534 / 0.896; 2: 0.367 / 0.503 / 0.899; 3: 0.366 / 0.498 / 0.902; 4: 0.364 / 0.496 / 0.915; 5: 0.366 / 0.501 / 0.911; 6: 0.365 / 0.494 / 0.904; 7: 0.364 / 0.502 / 0.917; 8: 0.364 / 0.503 / 0.917; 9: 0.365 / 0.509 / 0.906; 10: 0.364 / 0.504 / 0.914; 11: 0.362 / 0.499 / 0.918; 12: 0.365 / 0.508 / 0.902; 13: 0.364 / 0.505 / 0.908; 14: 0.361 / 0.495 / 0.902; 15: 0.363 / 0.494 / 0.902
- 30d: 1: 0.383 / 0.533 / 0.897; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.502 / 0.900; 6: 0.366 / 0.496 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.505 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.504 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.503 / 0.900; 14: 0.363 / 0.501 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.149 (body 0.102, range 0.195); 'price stays where it was' would score 0.178; colour right 0.550; typical miss of the close 7.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.145 (body 0.098, range 0.191); 'price stays where it was' would score 0.160; colour right 0.510; typical miss of the close 10.7 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.125 (body 0.082, range 0.168); 'price stays where it was' would score 0.144; colour right 0.508; typical miss of the close 12.0 bp; chain ended on the right side 0.474 of 95 chains; n=1440
- 7d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.133; colour right 0.501; typical miss of the close 14.2 bp; chain ended on the right side 0.505 of 664 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.2 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.7; 2: 0.197 / 8.7; 3: 0.163 / 10.8; 4: 0.130 / 11.6; 5: 0.117 / 12.3; 6: 0.120 / 13.9; 7: 0.106 / 14.4; 8: 0.099 / 16.1; 9: 0.090 / 16.5; 10: 0.080 / 18.0; 11: 0.082 / 17.8; 12: 0.078 / 18.3; 13: 0.073 / 18.8; 14: 0.070 / 19.5; 15: 0.065 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 201831, probability skill vs chance 0.2612, widened contest next: False
  - now: threshold 0.8451, hit rate recent 0.9589 / long run 0.9397
    - 6h: 15 calls (61 a day), hit rate 1.000, chance 0.301, naive rule 0.522, lift 3.32x
    - 24h: 51 calls (51 a day), hit rate 0.961, chance 0.301, naive rule 0.543, lift 3.20x
    - 7d: 400 calls (57 a day), hit rate 0.940, chance 0.314, naive rule 0.547, lift 2.99x
    - 30d: 1910 calls (64 a day), hit rate 0.937, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5561, hit rate recent 0.6286 / long run 0.6264
    - 6h: 26 calls (105 a day), hit rate 0.538, chance 0.301, lift 1.79x
    - 24h: 110 calls (110 a day), hit rate 0.636, chance 0.301, lift 2.12x
    - 7d: 741 calls (106 a day), hit rate 0.628, chance 0.314, lift 2.00x
    - 30d: 3291 calls (110 a day), hit rate 0.619, chance 0.304, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.518; 0.35: 534, 0.543; 0.40: 506, 0.567; 0.45: 455, 0.613; 0.50: 396, 0.667; 0.55: 345, 0.720; 0.60: 296, 0.764; 0.65: 244, 0.801; 0.70: 191, 0.840; 0.75: 145, 0.878; 0.80: 98, 0.912; 0.85: 45, 0.951; 0.90: 2, 0.932
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 605, 0.441; 0.35: 508, 0.484; 0.40: 412, 0.523; 0.45: 327, 0.557; 0.50: 236, 0.581; 0.55: 112, 0.616; 0.60: 25, 0.625; 0.65: 3, 0.693
- **K=5**: model 1797552000, labels learned 201829, probability skill vs chance 0.2454, widened contest next: False
  - now: threshold 0.693, hit rate recent 0.8334 / long run 0.8347
    - 6h: 17 calls (69 a day), hit rate 0.765, chance 0.191, naive rule 0.417, lift 4.00x
    - 24h: 60 calls (60 a day), hit rate 0.850, chance 0.203, naive rule 0.465, lift 4.19x
    - 7d: 376 calls (54 a day), hit rate 0.854, chance 0.203, naive rule 0.468, lift 4.20x
    - 30d: 1700 calls (57 a day), hit rate 0.829, chance 0.195, naive rule 0.441, lift 4.26x
  - next: threshold 0.3925, hit rate recent 0.4854 / long run 0.4972
    - 6h: 43 calls (175 a day), hit rate 0.465, chance 0.191, lift 2.43x
    - 24h: 184 calls (185 a day), hit rate 0.516, chance 0.203, lift 2.55x
    - 7d: 836 calls (120 a day), hit rate 0.505, chance 0.203, lift 2.48x
    - 30d: 2412 calls (80 a day), hit rate 0.491, chance 0.195, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.478; 0.40: 312, 0.540; 0.45: 250, 0.601; 0.50: 193, 0.653; 0.55: 147, 0.703; 0.60: 115, 0.742; 0.65: 86, 0.780; 0.70: 55, 0.834; 0.75: 24, 0.867; 0.80: 2, 0.923
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 348, 0.403; 0.35: 262, 0.441; 0.40: 168, 0.478; 0.45: 72, 0.504; 0.50: 18, 0.545; 0.55: 4, 0.467; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 201826, probability skill vs chance 0.2335, widened contest next: False
  - now: threshold 0.5692, hit rate recent 0.8137 / long run 0.7363
    - 6h: 14 calls (58 a day), hit rate 0.714, chance 0.120, naive rule 0.381, lift 5.95x
    - 24h: 50 calls (50 a day), hit rate 0.840, chance 0.128, naive rule 0.411, lift 6.55x
    - 7d: 318 calls (45 a day), hit rate 0.789, chance 0.138, naive rule 0.419, lift 5.71x
    - 30d: 1597 calls (53 a day), hit rate 0.717, chance 0.127, naive rule 0.378, lift 5.63x
  - next: threshold 0.3795, hit rate recent 0.4547 / long run 0.418
    - 6h: 8 calls (33 a day), hit rate 0.375, chance 0.120, lift 3.12x
    - 24h: 36 calls (36 a day), hit rate 0.472, chance 0.128, lift 3.68x
    - 7d: 436 calls (62 a day), hit rate 0.445, chance 0.138, lift 3.22x
    - 30d: 2108 calls (70 a day), hit rate 0.408, chance 0.127, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.419; 0.35: 225, 0.472; 0.40: 168, 0.534; 0.45: 122, 0.589; 0.50: 91, 0.635; 0.55: 70, 0.676; 0.60: 48, 0.726; 0.65: 28, 0.764; 0.70: 12, 0.786; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 95, 0.399; 0.40: 35, 0.422; 0.45: 10, 0.479; 0.50: 2, 0.540; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 201821, probability skill vs chance 0.2116, widened contest next: False
  - now: threshold 0.4745, hit rate recent 0.6353 / long run 0.5986
    - 6h: 16 calls (67 a day), hit rate 0.562, chance 0.078, naive rule 0.295, lift 7.19x
    - 24h: 54 calls (55 a day), hit rate 0.648, chance 0.081, naive rule 0.362, lift 7.96x
    - 7d: 318 calls (45 a day), hit rate 0.626, chance 0.093, naive rule 0.381, lift 6.75x
    - 30d: 1511 calls (50 a day), hit rate 0.591, chance 0.083, naive rule 0.331, lift 7.12x
  - next: threshold 0.3114, hit rate recent 0.3489 / long run 0.3281
    - 6h: 10 calls (42 a day), hit rate 0.100, chance 0.078, lift 1.28x
    - 24h: 35 calls (35 a day), hit rate 0.314, chance 0.081, lift 3.86x
    - 7d: 341 calls (49 a day), hit rate 0.346, chance 0.093, lift 3.73x
    - 30d: 1666 calls (56 a day), hit rate 0.325, chance 0.083, lift 3.92x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.471; 0.40: 80, 0.529; 0.45: 59, 0.569; 0.50: 41, 0.602; 0.55: 26, 0.644; 0.60: 12, 0.655; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.319; 0.35: 22, 0.361; 0.40: 5, 0.385; 0.45: 1, 0.417

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 10.782 | 7.56% | 0.950 | 0.600 | 0.252 | 0.433 | 0.030 |
| 6h | 18.955 | 2.19% | 0.897 | 0.511 | 0.251 | 0.507 | 0.546 |
| 24h | 21.012 | 3.53% | 0.902 | 0.501 | 0.250 | 0.511 | 0.394 |
| 7d | 23.115 | 3.05% | 0.902 | 0.501 | 0.250 | 0.513 | 0.507 |
| 30d | 24.582 | 3.90% | 0.900 | 0.500 | 0.250 | 0.515 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.664 | 10.666 | 10.984 | 10.708 | 11.114 | 11.204 | 10.789 | 10.726 | 10.784 | 10.782 |
| 6h | 19.380 | 19.031 | 19.119 | 18.991 | 19.176 | 19.082 | 18.963 | 18.913 | 18.914 | 18.955 |
| 24h | 21.782 | 21.392 | 21.257 | 21.138 | 22.046 | 21.280 | 21.141 | 20.981 | 20.996 | 21.012 |
| 7d | 23.843 | 23.406 | 23.396 | 23.143 | 23.861 | 23.492 | 23.115 | 23.025 | 23.072 | 23.115 |
| 30d | 25.580 | 24.864 | 24.822 | 24.615 | 25.237 | 25.102 | 24.568 | 24.517 | 24.539 | 24.582 |

## Next candle

- candle starting 2026-12-21 07:57 UTC, last close 1522.38
- P(up) 0.4963, return quantiles (bp): {'05': -6.717, '10': -4.927, '25': -2.481, '40': -0.877, '50': -0.028, '60': 0.783, '75': 2.709, '90': 5.157, '95': 7.169}
- changepoint probability 0.0202, regime age 86.0 min
- agent weights: empirical 0.012, ewma 0.069, garch 0.098, har 0.192, bocpd 0.008, hmm 0.086, online_qr 0.190, lgbm 0.345

## Learning log

- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.49, 12.16, 55.55], current probabilities: [0.978, 0.021, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-21 08:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.335, 'l_abs': 0.563, 'l_hi': 0.582, 'l_lo': 0.572, 'b05': 0.594, 'b25': 0.5, 'b75': 0.594, 'b95': 0.6}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.2, 'ahead': [[1.3, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4]], 'cone_width': [1.437, 1.799, 2.21, 2.196, 2.459, 2.507, 2.529, 2.582, 2.839, 2.699, 2.94, 3.256, 3.386, 3.511]}
- calibration offsets (in sigma): {'05': 0.078, '10': 0.086, '25': 0.06, '40': 0.024, '50': 0.01, '60': -0.014, '75': 0.02, '90': -0.056, '95': -0.038}
