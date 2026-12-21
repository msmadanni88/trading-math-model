# ETH-USD 60s candle generator - report

- generated: 2026-12-21 23:50 UTC
- last closed candle: 2026-12-21 23:50 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.453 (95) | 0.492 (664) [0.475, 0.508] | 0.496 (2869) [0.484, 0.509] | 0.511 (10542) [0.502, 0.519] | 0.510 (7570) [0.500, 0.521] | 0.484 (95) | 0.500 | flat +0.002 (noise 0.027) |
| colour_clear | 0.518 (704) | 0.545 (5219) [0.536, 0.553] | 0.546 (23048) [0.540, 0.551] | 0.531 (86097) [0.526, 0.535] | 0.544 (61859) [0.541, 0.548] | 0.542 (770) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.667 (69) | 0.596 (898) [0.580, 0.615] | 0.578 (4451) [0.567, 0.589] | 0.583 (11457) [0.575, 0.590] | 0.583 (11457) [0.575, 0.590] | 0.622 (111) | 0.500 | flat +0.001 (noise 0.023) |
| colour_next | 0.520 (1439) | 0.533 (9910) [0.527, 0.538] | 0.532 (42906) [0.528, 0.536] | 0.522 (157258) [0.519, 0.525] | 0.531 (112909) [0.528, 0.534] | 0.528 (1425) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.505 (20146) | 0.501 (138663) [0.497, 0.504] | 0.502 (600607) [0.501, 0.503] | 0.501 (2201535) [0.501, 0.502] | 0.502 (1580649) [0.501, 0.502] | 0.503 (19950) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 1.000 (4) | 0.598 (244) [0.568, 0.630] | 0.592 (1238) [0.569, 0.615] | 0.612 (3065) [0.598, 0.625] | 0.612 (3065) [0.598, 0.625] | 0.500 (10) | 0.500 | flat -0.021 (noise 0.043) |
| reversal_k13_next | 0.441 (34) | 0.356 (345) [0.316, 0.396] | 0.328 (1670) [0.308, 0.350] | 0.318 (6975) [0.309, 0.326] | 0.325 (4870) [0.316, 0.336] | 0.286 (49) | 0.079 | flat +0.055 (noise 0.034) |
| reversal_k13_now | 0.729 (48) | 0.627 (319) [0.591, 0.670] | 0.592 (1510) [0.569, 0.616] | 0.578 (5639) [0.567, 0.589] | 0.577 (4167) [0.564, 0.591] | 0.653 (49) | 0.079 | flat +0.043 (noise 0.038) |
| reversal_k3_next | 0.661 (118) | 0.627 (742) [0.600, 0.653] | 0.619 (3306) [0.606, 0.632] | 0.598 (10034) [0.591, 0.606] | 0.602 (7594) [0.593, 0.611] | 0.610 (136) | 0.297 | flat +0.022 (noise 0.025) |
| reversal_k3_now | 0.931 (58) | 0.941 (404) [0.920, 0.962] | 0.936 (1910) [0.927, 0.946] | 0.935 (6495) [0.931, 0.940] | 0.933 (4732) [0.927, 0.938] | 0.967 (60) | 0.296 | flat +0.008 (noise 0.017) |
| reversal_k5_next | 0.497 (185) | 0.505 (817) [0.482, 0.528] | 0.492 (2360) [0.476, 0.510] | 0.487 (8363) [0.477, 0.496] | 0.484 (6373) [0.473, 0.496] | 0.438 (194) | 0.189 | flat +0.042 (noise 0.028) |
| reversal_k5_now | 0.877 (57) | 0.860 (371) [0.822, 0.896] | 0.830 (1696) [0.812, 0.846] | 0.820 (6064) [0.812, 0.829] | 0.814 (4453) [0.804, 0.824] | 0.812 (64) | 0.189 | flat +0.052 (noise 0.032) |
| reversal_k8_next | 0.476 (42) | 0.442 (457) [0.416, 0.473] | 0.410 (2120) [0.391, 0.430] | 0.400 (8354) [0.391, 0.408] | 0.401 (6248) [0.391, 0.412] | 0.381 (42) | 0.122 | up +0.063 (noise 0.031) |
| reversal_k8_now | 0.896 (48) | 0.789 (318) [0.754, 0.829] | 0.716 (1596) [0.696, 0.737] | 0.701 (5814) [0.690, 0.712] | 0.696 (4227) [0.684, 0.709] | 0.792 (48) | 0.123 | up +0.102 (noise 0.033) |
| overall | 0.510 (22270) | 0.506 (153010) [0.503, 0.509] | 0.507 (662550) [0.505, 0.508] | 0.505 (2427073) [0.504, 0.506] | 0.506 (1743792) [0.505, 0.507] | 0.507 (22112) | - | flat -0.000 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07342, 0.1116] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5351, 'levels': [{'threshold': 0.07342, 'calls_per_day': 141.1, 'win_rate': 0.5916}, {'threshold': 0.1116, 'calls_per_day': 34.7, 'win_rate': 0.5911}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5326}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15354 | 0.375 | 0.533 (15154) | 0.572 (2017) | 0.776 (2632) |
| volatility: normal | 15353 | 0.384 | 0.531 (15298) | 0.591 (1490) | 0.788 (2361) |
| volatility: wild | 15354 | 0.390 | 0.534 (15317) | 0.574 (1151) | 0.779 (2172) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15298) | 0.578 (1588) | 0.790 (2339) |
| session: Europe 08-13 | 9600 | 0.385 | 0.541 (9566) | 0.591 (1039) | 0.777 (1545) |
| session: US 13-21 | 15351 | 0.386 | 0.536 (15175) | 0.594 (1435) | 0.765 (2413) |
| session: late 21-24 | 5750 | 0.376 | 0.520 (5730) | 0.525 (596) | 0.806 (868) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.377 | 0.355 | 0.266 | 0.266 | 0.500 | 0.250 | 0.503 | 1.134 |
| 6h | 360 | 0.374 | 0.375 | 0.276 | 0.336 | 0.508 | 0.244 | 0.503 | 1.076 |
| 24h | 1440 | 0.375 | 0.372 | 0.273 | 0.316 | 0.528 | 0.262 | 0.487 | 1.127 |
| 7d | 10080 | 0.379 | 0.374 | 0.297 | 0.333 | 0.533 | 0.266 | 0.492 | 1.243 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.332 | 0.533 | 0.266 | 0.499 | 1.221 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.377 / 0.500 / 0.867; 2: 0.367 / 0.567 / 0.933; 3: 0.345 / 0.467 / 0.900; 4: 0.377 / 0.517 / 0.917; 5: 0.363 / 0.433 / 0.983; 6: 0.362 / 0.483 / 0.967; 7: 0.374 / 0.517 / 1.000; 8: 0.375 / 0.500 / 1.000; 9: 0.387 / 0.550 / 1.000; 10: 0.378 / 0.483 / 0.933; 11: 0.395 / 0.567 / 1.000; 12: 0.355 / 0.450 / 1.000; 13: 0.365 / 0.500 / 0.983; 14: 0.392 / 0.517 / 0.967; 15: 0.375 / 0.517 / 0.967
- 6h: 1: 0.374 / 0.508 / 0.858; 2: 0.363 / 0.497 / 0.944; 3: 0.366 / 0.508 / 0.919; 4: 0.362 / 0.486 / 0.936; 5: 0.362 / 0.480 / 0.969; 6: 0.357 / 0.492 / 0.967; 7: 0.365 / 0.486 / 0.981; 8: 0.370 / 0.511 / 0.975; 9: 0.367 / 0.528 / 0.972; 10: 0.363 / 0.497 / 0.947; 11: 0.371 / 0.514 / 0.969; 12: 0.369 / 0.522 / 0.969; 13: 0.354 / 0.497 / 0.958; 14: 0.377 / 0.542 / 0.944; 15: 0.372 / 0.514 / 0.939
- 24h: 1: 0.375 / 0.528 / 0.864; 2: 0.360 / 0.494 / 0.905; 3: 0.365 / 0.510 / 0.906; 4: 0.361 / 0.489 / 0.906; 5: 0.362 / 0.498 / 0.905; 6: 0.360 / 0.496 / 0.910; 7: 0.366 / 0.514 / 0.907; 8: 0.361 / 0.503 / 0.910; 9: 0.359 / 0.509 / 0.912; 10: 0.360 / 0.507 / 0.914; 11: 0.359 / 0.491 / 0.912; 12: 0.359 / 0.511 / 0.911; 13: 0.355 / 0.497 / 0.915; 14: 0.365 / 0.521 / 0.912; 15: 0.361 / 0.507 / 0.916
- 7d: 1: 0.379 / 0.533 / 0.892; 2: 0.366 / 0.505 / 0.915; 3: 0.365 / 0.499 / 0.900; 4: 0.362 / 0.494 / 0.915; 5: 0.365 / 0.500 / 0.901; 6: 0.363 / 0.495 / 0.897; 7: 0.363 / 0.505 / 0.919; 8: 0.364 / 0.506 / 0.918; 9: 0.363 / 0.507 / 0.897; 10: 0.363 / 0.506 / 0.914; 11: 0.361 / 0.499 / 0.919; 12: 0.363 / 0.508 / 0.901; 13: 0.362 / 0.503 / 0.905; 14: 0.361 / 0.499 / 0.898; 15: 0.362 / 0.496 / 0.898
- 30d: 1: 0.382 / 0.533 / 0.895; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.368 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.505 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.365 / 0.504 / 0.900; 11: 0.365 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.364 / 0.502 / 0.900; 14: 0.364 / 0.502 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.062 (body 0.028, range 0.097); 'price stays where it was' would score 0.075; colour right 0.500; typical miss of the close 15.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.105 (body 0.070, range 0.140); 'price stays where it was' would score 0.115; colour right 0.489; typical miss of the close 13.5 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.126 (body 0.084, range 0.168); 'price stays where it was' would score 0.144; colour right 0.495; typical miss of the close 13.1 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.123 (body 0.080, range 0.166); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.0 bp; chain ended on the right side 0.495 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.136; colour right 0.501; typical miss of the close 14.2 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.7; 2: 0.196 / 8.7; 3: 0.162 / 10.8; 4: 0.129 / 11.7; 5: 0.116 / 12.3; 6: 0.120 / 13.9; 7: 0.106 / 14.4; 8: 0.099 / 16.0; 9: 0.090 / 16.6; 10: 0.079 / 18.0; 11: 0.081 / 17.9; 12: 0.076 / 18.5; 13: 0.072 / 18.9; 14: 0.068 / 19.7; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 202784, probability skill vs chance 0.2556, widened contest next: False
  - now: threshold 0.8448, hit rate recent 0.9621 / long run 0.9406
    - 6h: 14 calls (57 a day), hit rate 1.000, chance 0.297, naive rule 0.519, lift 3.36x
    - 24h: 60 calls (60 a day), hit rate 0.967, chance 0.309, naive rule 0.538, lift 3.13x
    - 7d: 405 calls (58 a day), hit rate 0.936, chance 0.317, naive rule 0.552, lift 2.95x
    - 30d: 1924 calls (64 a day), hit rate 0.937, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5597, hit rate recent 0.5991 / long run 0.6232
    - 6h: 37 calls (150 a day), hit rate 0.541, chance 0.297, lift 1.82x
    - 24h: 137 calls (137 a day), hit rate 0.613, chance 0.309, lift 1.98x
    - 7d: 766 calls (109 a day), hit rate 0.633, chance 0.317, lift 2.00x
    - 30d: 3279 calls (109 a day), hit rate 0.618, chance 0.304, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.518; 0.35: 535, 0.543; 0.40: 507, 0.566; 0.45: 456, 0.612; 0.50: 396, 0.666; 0.55: 345, 0.718; 0.60: 297, 0.762; 0.65: 245, 0.801; 0.70: 192, 0.840; 0.75: 145, 0.878; 0.80: 99, 0.914; 0.85: 45, 0.951; 0.90: 2, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 509, 0.484; 0.40: 412, 0.524; 0.45: 329, 0.557; 0.50: 238, 0.580; 0.55: 114, 0.615; 0.60: 26, 0.629; 0.65: 3, 0.697
- **K=5**: model 1797552000, labels learned 202782, probability skill vs chance 0.2391, widened contest next: True
  - now: threshold 0.6944, hit rate recent 0.8399 / long run 0.8347
    - 6h: 11 calls (45 a day), hit rate 0.909, chance 0.208, naive rule 0.452, lift 4.37x
    - 24h: 64 calls (64 a day), hit rate 0.812, chance 0.201, naive rule 0.455, lift 4.05x
    - 7d: 392 calls (56 a day), hit rate 0.847, chance 0.206, naive rule 0.475, lift 4.11x
    - 30d: 1710 calls (57 a day), hit rate 0.831, chance 0.194, naive rule 0.441, lift 4.28x
  - next: threshold 0.3921, hit rate recent 0.4025 / long run 0.4815
    - 6h: 52 calls (212 a day), hit rate 0.365, chance 0.208, lift 1.75x
    - 24h: 197 calls (198 a day), hit rate 0.437, chance 0.201, lift 2.18x
    - 7d: 903 calls (129 a day), hit rate 0.497, chance 0.206, lift 2.42x
    - 30d: 2522 calls (84 a day), hit rate 0.485, chance 0.194, lift 2.50x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.477; 0.40: 312, 0.539; 0.45: 251, 0.599; 0.50: 194, 0.652; 0.55: 147, 0.704; 0.60: 115, 0.745; 0.65: 86, 0.783; 0.70: 56, 0.836; 0.75: 24, 0.867; 0.80: 2, 0.922
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 349, 0.402; 0.35: 264, 0.439; 0.40: 168, 0.475; 0.45: 73, 0.502; 0.50: 19, 0.542; 0.55: 4, 0.467; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 202779, probability skill vs chance 0.2317, widened contest next: False
  - now: threshold 0.5685, hit rate recent 0.8277 / long run 0.7411
    - 6h: 7 calls (29 a day), hit rate 1.000, chance 0.099, naive rule 0.327, lift 10.14x
    - 24h: 48 calls (48 a day), hit rate 0.792, chance 0.121, naive rule 0.386, lift 6.52x
    - 7d: 319 calls (46 a day), hit rate 0.793, chance 0.138, naive rule 0.424, lift 5.75x
    - 30d: 1594 calls (53 a day), hit rate 0.721, chance 0.127, naive rule 0.377, lift 5.67x
  - next: threshold 0.3785, hit rate recent 0.4392 / long run 0.4172
    - 6h: 10 calls (41 a day), hit rate 0.500, chance 0.099, lift 5.07x
    - 24h: 43 calls (43 a day), hit rate 0.395, chance 0.121, lift 3.26x
    - 7d: 402 calls (57 a day), hit rate 0.450, chance 0.138, lift 3.26x
    - 30d: 2086 calls (70 a day), hit rate 0.406, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.417; 0.35: 225, 0.471; 0.40: 169, 0.534; 0.45: 123, 0.590; 0.50: 91, 0.636; 0.55: 70, 0.679; 0.60: 48, 0.729; 0.65: 28, 0.765; 0.70: 11, 0.783; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 173, 0.362; 0.35: 95, 0.398; 0.40: 35, 0.419; 0.45: 10, 0.479; 0.50: 2, 0.531; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 202774, probability skill vs chance 0.2221, widened contest next: False
  - now: threshold 0.4516, hit rate recent 0.6813 / long run 0.6052
    - 6h: 8 calls (33 a day), hit rate 0.875, chance 0.070, naive rule 0.284, lift 12.58x
    - 24h: 49 calls (50 a day), hit rate 0.653, chance 0.083, naive rule 0.338, lift 7.89x
    - 7d: 317 calls (45 a day), hit rate 0.640, chance 0.093, naive rule 0.387, lift 6.90x
    - 30d: 1512 calls (50 a day), hit rate 0.593, chance 0.083, naive rule 0.330, lift 7.15x
  - next: threshold 0.3091, hit rate recent 0.3502 / long run 0.3295
    - 6h: 13 calls (54 a day), hit rate 0.385, chance 0.070, lift 5.53x
    - 24h: 49 calls (50 a day), hit rate 0.286, chance 0.083, lift 3.45x
    - 7d: 340 calls (49 a day), hit rate 0.362, chance 0.093, lift 3.90x
    - 30d: 1671 calls (56 a day), hit rate 0.323, chance 0.083, lift 3.89x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.471; 0.40: 80, 0.528; 0.45: 59, 0.570; 0.50: 41, 0.604; 0.55: 26, 0.644; 0.60: 12, 0.656; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.316; 0.35: 22, 0.359; 0.40: 5, 0.387; 0.45: 1, 0.440

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.441 | 0.80% | 0.917 | 0.567 | 0.256 | 0.383 | 0.123 |
| 6h | 18.374 | 1.70% | 0.908 | 0.528 | 0.250 | 0.508 | 0.376 |
| 24h | 21.056 | 2.23% | 0.889 | 0.502 | 0.250 | 0.511 | 0.473 |
| 7d | 22.984 | 3.02% | 0.901 | 0.501 | 0.250 | 0.514 | 0.505 |
| 30d | 24.555 | 3.80% | 0.899 | 0.500 | 0.250 | 0.515 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.574 | 16.289 | 16.456 | 16.196 | 16.993 | 16.780 | 16.326 | 16.312 | 16.327 | 16.441 |
| 6h | 18.692 | 18.587 | 18.441 | 18.444 | 19.122 | 18.599 | 18.439 | 18.267 | 18.349 | 18.374 |
| 24h | 21.536 | 21.326 | 21.311 | 21.136 | 21.535 | 21.233 | 21.014 | 20.975 | 21.004 | 21.056 |
| 7d | 23.699 | 23.286 | 23.274 | 23.026 | 23.736 | 23.358 | 22.975 | 22.880 | 22.939 | 22.984 |
| 30d | 25.526 | 24.835 | 24.791 | 24.589 | 25.200 | 25.072 | 24.538 | 24.488 | 24.511 | 24.555 |

## Next candle

- candle starting 2026-12-21 23:50 UTC, last close 1485.11
- P(up) 0.4843, return quantiles (bp): {'05': -9.264, '10': -7.191, '25': -3.502, '40': -1.383, '50': -0.233, '60': 1.28, '75': 3.414, '90': 6.707, '95': 9.517}
- changepoint probability 0.0591, regime age 130.9 min
- agent weights: empirical 0.016, ewma 0.047, garch 0.070, har 0.150, bocpd 0.007, hmm 0.072, online_qr 0.237, lgbm 0.401

## Learning log

- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- HMM volatility states (sd, bp per minute): [5.39, 11.89, 54.6], current probabilities: [0.945, 0.054, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-22 00:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.582, 'l_abs': 0.687, 'l_hi': 0.763, 'l_lo': 0.704, 'b05': 0.777, 'b25': 0.565, 'b75': 0.773, 'b95': 0.776}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.2, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.3, 1.4], [1.4, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.3, 1.4]], 'cone_width': [1.457, 1.788, 2.028, 2.365, 2.396, 2.809, 2.834, 3.012, 3.246, 3.77, 4.025, 3.649, 3.949, 4.015]}
- calibration offsets (in sigma): {'05': -0.0155, '10': -0.021, '25': 0.0625, '40': 0.036, '50': 0.035, '60': 0.054, '75': 0.0075, '90': -0.069, '95': -0.0445}
