# ETH-USD 60s candle generator - report

- generated: 2026-12-21 17:46 UTC
- last closed candle: 2026-12-21 17:46 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.453 (95) | 0.492 (664) [0.475, 0.508] | 0.496 (2869) [0.484, 0.509] | 0.511 (10542) [0.502, 0.519] | 0.510 (7570) [0.500, 0.521] | 0.479 (71) | 0.500 | flat +0.002 (noise 0.027) |
| colour_clear | 0.518 (704) | 0.545 (5219) [0.536, 0.553] | 0.546 (23048) [0.540, 0.551] | 0.531 (86097) [0.526, 0.535] | 0.544 (61859) [0.541, 0.548] | 0.550 (596) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.667 (69) | 0.596 (898) [0.580, 0.615] | 0.578 (4451) [0.567, 0.589] | 0.583 (11457) [0.575, 0.590] | 0.583 (11457) [0.575, 0.590] | 0.589 (73) | 0.500 | flat +0.001 (noise 0.023) |
| colour_next | 0.520 (1439) | 0.533 (9910) [0.527, 0.538] | 0.532 (42906) [0.528, 0.536] | 0.522 (157258) [0.519, 0.525] | 0.531 (112909) [0.528, 0.534] | 0.535 (1063) | 0.500 | flat +0.001 (noise 0.007) |
| colour_path | 0.505 (20146) | 0.501 (138663) [0.497, 0.504] | 0.502 (600607) [0.501, 0.503] | 0.501 (2201535) [0.501, 0.502] | 0.502 (1580649) [0.501, 0.502] | 0.503 (14882) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 1.000 (4) | 0.598 (244) [0.568, 0.630] | 0.592 (1238) [0.569, 0.615] | 0.612 (3065) [0.598, 0.625] | 0.612 (3065) [0.598, 0.625] | 0.571 (7) | 0.500 | flat -0.021 (noise 0.043) |
| reversal_k13_next | 0.441 (34) | 0.356 (345) [0.316, 0.396] | 0.328 (1670) [0.308, 0.350] | 0.318 (6975) [0.309, 0.326] | 0.325 (4870) [0.316, 0.336] | 0.250 (36) | 0.079 | flat +0.055 (noise 0.034) |
| reversal_k13_now | 0.729 (48) | 0.627 (319) [0.591, 0.670] | 0.592 (1510) [0.569, 0.616] | 0.578 (5639) [0.567, 0.589] | 0.577 (4167) [0.564, 0.591] | 0.610 (41) | 0.079 | flat +0.043 (noise 0.038) |
| reversal_k3_next | 0.661 (118) | 0.627 (742) [0.600, 0.653] | 0.619 (3306) [0.606, 0.632] | 0.598 (10034) [0.591, 0.606] | 0.602 (7594) [0.593, 0.611] | 0.639 (97) | 0.297 | flat +0.022 (noise 0.025) |
| reversal_k3_now | 0.931 (58) | 0.941 (404) [0.920, 0.962] | 0.936 (1910) [0.927, 0.946] | 0.935 (6495) [0.931, 0.940] | 0.933 (4732) [0.927, 0.938] | 0.957 (46) | 0.296 | flat +0.008 (noise 0.017) |
| reversal_k5_next | 0.497 (185) | 0.505 (817) [0.482, 0.528] | 0.492 (2360) [0.476, 0.510] | 0.487 (8363) [0.477, 0.496] | 0.484 (6373) [0.473, 0.496] | 0.460 (139) | 0.189 | flat +0.042 (noise 0.028) |
| reversal_k5_now | 0.877 (57) | 0.860 (371) [0.822, 0.896] | 0.830 (1696) [0.812, 0.846] | 0.820 (6064) [0.812, 0.829] | 0.814 (4453) [0.804, 0.824] | 0.792 (53) | 0.189 | flat +0.052 (noise 0.032) |
| reversal_k8_next | 0.476 (42) | 0.442 (457) [0.416, 0.473] | 0.410 (2120) [0.391, 0.430] | 0.400 (8354) [0.391, 0.408] | 0.401 (6248) [0.391, 0.412] | 0.344 (32) | 0.122 | up +0.063 (noise 0.031) |
| reversal_k8_now | 0.896 (48) | 0.789 (318) [0.754, 0.829] | 0.716 (1596) [0.696, 0.737] | 0.701 (5814) [0.690, 0.712] | 0.696 (4227) [0.684, 0.709] | 0.756 (41) | 0.123 | up +0.102 (noise 0.033) |
| overall | 0.510 (22270) | 0.506 (153010) [0.503, 0.509] | 0.507 (662550) [0.505, 0.508] | 0.505 (2427073) [0.504, 0.506] | 0.506 (1743792) [0.505, 0.507] | 0.508 (16501) | - | flat -0.000 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07396, 0.1124] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5345, 'levels': [{'threshold': 0.07396, 'calls_per_day': 140.1, 'win_rate': 0.5868}, {'threshold': 0.1124, 'calls_per_day': 35.1, 'win_rate': 0.588}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42905, 'rate': 0.5327}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15233 | 0.375 | 0.533 (15034) | 0.572 (2005) | 0.775 (2621) |
| volatility: normal | 15232 | 0.384 | 0.531 (15178) | 0.591 (1476) | 0.786 (2343) |
| volatility: wild | 15232 | 0.390 | 0.534 (15195) | 0.572 (1139) | 0.779 (2161) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15298) | 0.578 (1588) | 0.790 (2339) |
| session: Europe 08-13 | 9600 | 0.385 | 0.541 (9566) | 0.591 (1039) | 0.777 (1545) |
| session: US 13-21 | 15157 | 0.386 | 0.536 (14983) | 0.593 (1419) | 0.763 (2387) |
| session: late 21-24 | 5580 | 0.376 | 0.521 (5560) | 0.519 (574) | 0.804 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.361 | 0.373 | 0.336 | 0.336 | 0.492 | 0.229 | 0.493 | 0.905 |
| 6h | 360 | 0.391 | 0.387 | 0.287 | 0.336 | 0.543 | 0.282 | 0.500 | 1.081 |
| 24h | 1440 | 0.375 | 0.373 | 0.272 | 0.306 | 0.524 | 0.264 | 0.485 | 1.142 |
| 7d | 10080 | 0.379 | 0.374 | 0.298 | 0.333 | 0.535 | 0.267 | 0.492 | 1.247 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.332 | 0.533 | 0.266 | 0.499 | 1.224 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.361 / 0.492 / 0.800; 2: 0.336 / 0.356 / 0.833; 3: 0.370 / 0.559 / 0.833; 4: 0.334 / 0.356 / 0.783; 5: 0.371 / 0.542 / 0.733; 6: 0.367 / 0.492 / 0.800; 7: 0.365 / 0.492 / 0.783; 8: 0.394 / 0.610 / 0.800; 9: 0.360 / 0.475 / 0.800; 10: 0.388 / 0.576 / 0.833; 11: 0.350 / 0.424 / 0.783; 12: 0.380 / 0.542 / 0.833; 13: 0.360 / 0.508 / 0.850; 14: 0.403 / 0.610 / 0.917; 15: 0.349 / 0.458 / 0.917
- 6h: 1: 0.391 / 0.543 / 0.861; 2: 0.360 / 0.457 / 0.878; 3: 0.381 / 0.543 / 0.897; 4: 0.366 / 0.465 / 0.894; 5: 0.371 / 0.504 / 0.858; 6: 0.365 / 0.490 / 0.869; 7: 0.380 / 0.532 / 0.844; 8: 0.374 / 0.526 / 0.858; 9: 0.362 / 0.474 / 0.850; 10: 0.376 / 0.540 / 0.872; 11: 0.363 / 0.490 / 0.844; 12: 0.364 / 0.490 / 0.847; 13: 0.364 / 0.504 / 0.869; 14: 0.379 / 0.538 / 0.883; 15: 0.368 / 0.518 / 0.889
- 24h: 1: 0.375 / 0.524 / 0.875; 2: 0.361 / 0.495 / 0.884; 3: 0.366 / 0.507 / 0.887; 4: 0.360 / 0.491 / 0.887; 5: 0.360 / 0.496 / 0.874; 6: 0.361 / 0.482 / 0.880; 7: 0.367 / 0.523 / 0.870; 8: 0.357 / 0.490 / 0.872; 9: 0.359 / 0.510 / 0.876; 10: 0.357 / 0.504 / 0.878; 11: 0.356 / 0.489 / 0.871; 12: 0.358 / 0.509 / 0.872; 13: 0.357 / 0.500 / 0.883; 14: 0.360 / 0.516 / 0.892; 15: 0.359 / 0.502 / 0.890
- 7d: 1: 0.379 / 0.535 / 0.894; 2: 0.366 / 0.503 / 0.906; 3: 0.365 / 0.499 / 0.901; 4: 0.362 / 0.494 / 0.917; 5: 0.365 / 0.502 / 0.902; 6: 0.364 / 0.494 / 0.897; 7: 0.363 / 0.504 / 0.919; 8: 0.364 / 0.506 / 0.919; 9: 0.364 / 0.508 / 0.897; 10: 0.363 / 0.507 / 0.916; 11: 0.361 / 0.500 / 0.920; 12: 0.363 / 0.508 / 0.897; 13: 0.363 / 0.504 / 0.906; 14: 0.361 / 0.498 / 0.897; 15: 0.362 / 0.496 / 0.897
- 30d: 1: 0.382 / 0.533 / 0.896; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.368 / 0.501 / 0.899; 6: 0.366 / 0.497 / 0.899; 7: 0.366 / 0.504 / 0.899; 8: 0.366 / 0.505 / 0.899; 9: 0.366 / 0.505 / 0.899; 10: 0.365 / 0.504 / 0.899; 11: 0.365 / 0.505 / 0.899; 12: 0.365 / 0.503 / 0.899; 13: 0.365 / 0.503 / 0.899; 14: 0.364 / 0.501 / 0.899; 15: 0.364 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.194 (body 0.151, range 0.237); 'price stays where it was' would score 0.154; colour right 0.508; typical miss of the close 12.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.151 (body 0.109, range 0.193); 'price stays where it was' would score 0.150; colour right 0.496; typical miss of the close 12.9 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.130 (body 0.086, range 0.174); 'price stays where it was' would score 0.149; colour right 0.499; typical miss of the close 12.7 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.123 (body 0.080, range 0.166); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.1 bp; chain ended on the right side 0.505 of 664 chains; n=10080
- 30d: match 0.122 (body 0.079, range 0.166); 'price stays where it was' would score 0.136; colour right 0.501; typical miss of the close 14.1 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.7; 2: 0.196 / 8.7; 3: 0.163 / 10.7; 4: 0.130 / 11.6; 5: 0.117 / 12.2; 6: 0.120 / 13.9; 7: 0.107 / 14.4; 8: 0.100 / 16.0; 9: 0.090 / 16.4; 10: 0.080 / 17.9; 11: 0.082 / 17.8; 12: 0.077 / 18.3; 13: 0.072 / 18.8; 14: 0.069 / 19.5; 15: 0.063 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 202420, probability skill vs chance 0.2594, widened contest next: False
  - now: threshold 0.8449, hit rate recent 0.952 / long run 0.9392
    - 6h: 18 calls (73 a day), hit rate 1.000, chance 0.320, naive rule 0.541, lift 3.13x
    - 24h: 61 calls (61 a day), hit rate 0.951, chance 0.310, naive rule 0.543, lift 3.06x
    - 7d: 400 calls (57 a day), hit rate 0.935, chance 0.317, naive rule 0.551, lift 2.95x
    - 30d: 1923 calls (64 a day), hit rate 0.937, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5548, hit rate recent 0.6566 / long run 0.629
    - 6h: 36 calls (146 a day), hit rate 0.667, chance 0.320, lift 2.09x
    - 24h: 116 calls (116 a day), hit rate 0.655, chance 0.310, lift 2.11x
    - 7d: 751 calls (107 a day), hit rate 0.632, chance 0.317, lift 1.99x
    - 30d: 3289 calls (110 a day), hit rate 0.619, chance 0.304, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.518; 0.35: 535, 0.543; 0.40: 507, 0.566; 0.45: 456, 0.612; 0.50: 397, 0.666; 0.55: 346, 0.718; 0.60: 297, 0.762; 0.65: 245, 0.800; 0.70: 192, 0.839; 0.75: 146, 0.877; 0.80: 99, 0.912; 0.85: 45, 0.950; 0.90: 2, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 508, 0.484; 0.40: 412, 0.523; 0.45: 329, 0.557; 0.50: 237, 0.580; 0.55: 114, 0.617; 0.60: 26, 0.627; 0.65: 3, 0.693
- **K=5**: model 1797552000, labels learned 202418, probability skill vs chance 0.2429, widened contest next: True
  - now: threshold 0.6937, hit rate recent 0.8243 / long run 0.8333
    - 6h: 18 calls (73 a day), hit rate 0.833, chance 0.200, naive rule 0.451, lift 4.17x
    - 24h: 71 calls (71 a day), hit rate 0.803, chance 0.197, naive rule 0.449, lift 4.07x
    - 7d: 387 calls (55 a day), hit rate 0.845, chance 0.204, naive rule 0.472, lift 4.13x
    - 30d: 1711 calls (57 a day), hit rate 0.830, chance 0.194, naive rule 0.440, lift 4.27x
  - next: threshold 0.3922, hit rate recent 0.4532 / long run 0.4912
    - 6h: 45 calls (184 a day), hit rate 0.444, chance 0.200, lift 2.23x
    - 24h: 188 calls (189 a day), hit rate 0.479, chance 0.197, lift 2.43x
    - 7d: 879 calls (126 a day), hit rate 0.503, chance 0.204, lift 2.46x
    - 30d: 2480 calls (83 a day), hit rate 0.489, chance 0.194, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.438; 0.35: 379, 0.477; 0.40: 313, 0.539; 0.45: 251, 0.599; 0.50: 194, 0.651; 0.55: 148, 0.702; 0.60: 116, 0.742; 0.65: 86, 0.781; 0.70: 56, 0.835; 0.75: 24, 0.867; 0.80: 2, 0.922
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 349, 0.401; 0.35: 263, 0.440; 0.40: 168, 0.476; 0.45: 73, 0.503; 0.50: 19, 0.540; 0.55: 4, 0.467; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 202415, probability skill vs chance 0.2292, widened contest next: False
  - now: threshold 0.5688, hit rate recent 0.8061 / long run 0.7381
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.149, naive rule 0.432, lift 5.61x
    - 24h: 54 calls (54 a day), hit rate 0.796, chance 0.128, naive rule 0.404, lift 6.22x
    - 7d: 321 calls (46 a day), hit rate 0.785, chance 0.139, naive rule 0.425, lift 5.65x
    - 30d: 1600 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.377, lift 5.65x
  - next: threshold 0.3789, hit rate recent 0.4301 / long run 0.4158
    - 6h: 11 calls (45 a day), hit rate 0.455, chance 0.149, lift 3.06x
    - 24h: 41 calls (41 a day), hit rate 0.415, chance 0.128, lift 3.24x
    - 7d: 425 calls (61 a day), hit rate 0.452, chance 0.139, lift 3.25x
    - 30d: 2101 calls (70 a day), hit rate 0.407, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.417; 0.35: 226, 0.471; 0.40: 169, 0.534; 0.45: 123, 0.588; 0.50: 91, 0.635; 0.55: 70, 0.678; 0.60: 48, 0.728; 0.65: 28, 0.764; 0.70: 11, 0.784; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 173, 0.363; 0.35: 95, 0.399; 0.40: 35, 0.421; 0.45: 10, 0.479; 0.50: 2, 0.531; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 202410, probability skill vs chance 0.2162, widened contest next: False
  - now: threshold 0.459, hit rate recent 0.6539 / long run 0.6016
    - 6h: 12 calls (50 a day), hit rate 0.750, chance 0.094, naive rule 0.440, lift 7.96x
    - 24h: 52 calls (53 a day), hit rate 0.654, chance 0.087, naive rule 0.373, lift 7.48x
    - 7d: 316 calls (45 a day), hit rate 0.630, chance 0.093, naive rule 0.389, lift 6.74x
    - 30d: 1514 calls (50 a day), hit rate 0.592, chance 0.083, naive rule 0.330, lift 7.14x
  - next: threshold 0.3019, hit rate recent 0.3465 / long run 0.3283
    - 6h: 14 calls (58 a day), hit rate 0.357, chance 0.094, lift 3.79x
    - 24h: 42 calls (42 a day), hit rate 0.286, chance 0.087, lift 3.27x
    - 7d: 340 calls (49 a day), hit rate 0.359, chance 0.093, lift 3.84x
    - 30d: 1671 calls (56 a day), hit rate 0.324, chance 0.083, lift 3.90x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.406; 0.35: 115, 0.471; 0.40: 80, 0.528; 0.45: 59, 0.570; 0.50: 42, 0.604; 0.55: 26, 0.644; 0.60: 12, 0.656; 0.65: 3, 0.662
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.355; 0.40: 5, 0.382; 0.45: 1, 0.417

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 27.288 | 3.42% | 0.867 | 0.483 | 0.246 | 0.525 | 0.400 |
| 6h | 24.878 | 3.52% | 0.883 | 0.503 | 0.248 | 0.526 | 0.495 |
| 24h | 21.548 | 2.55% | 0.890 | 0.493 | 0.250 | 0.511 | 0.447 |
| 7d | 23.265 | 3.08% | 0.901 | 0.500 | 0.250 | 0.513 | 0.506 |
| 30d | 24.506 | 3.89% | 0.900 | 0.500 | 0.250 | 0.515 | 0.691 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 28.255 | 28.297 | 27.483 | 27.416 | 28.467 | 27.062 | 27.409 | 27.315 | 27.293 | 27.288 |
| 6h | 25.786 | 25.269 | 25.436 | 25.058 | 25.547 | 25.120 | 24.746 | 24.816 | 24.832 | 24.878 |
| 24h | 22.113 | 21.899 | 21.818 | 21.675 | 22.172 | 21.705 | 21.525 | 21.510 | 21.515 | 21.548 |
| 7d | 24.003 | 23.576 | 23.548 | 23.299 | 24.026 | 23.641 | 23.256 | 23.170 | 23.218 | 23.265 |
| 30d | 25.497 | 24.785 | 24.743 | 24.540 | 25.149 | 25.024 | 24.489 | 24.439 | 24.462 | 24.506 |

## Next candle

- candle starting 2026-12-21 17:46 UTC, last close 1481.57
- P(up) 0.5092, return quantiles (bp): {'05': -10.745, '10': -7.909, '25': -4.155, '40': -1.199, '50': 0.117, '60': 1.479, '75': 3.944, '90': 7.847, '95': 10.844}
- changepoint probability 0.0497, regime age 40.8 min
- agent weights: empirical 0.007, ewma 0.029, garch 0.029, har 0.123, bocpd 0.009, hmm 0.082, online_qr 0.365, lgbm 0.357

## Learning log

- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- HMM volatility states (sd, bp per minute): [5.39, 11.89, 54.6], current probabilities: [0.793, 0.204, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-21 17:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.468, 'l_abs': 0.638, 'l_hi': 0.571, 'l_lo': 0.517, 'b05': 0.631, 'b25': 0.537, 'b75': 0.69, 'b95': 0.614}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.2, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.4, 1.4], [1.4, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.3, 1.4]], 'cone_width': [2.023, 2.074, 2.652, 3.93, 3.904, 5.058, 4.902, 5.107, 4.596, 6.265, 6.689, 5.598, 5.482, 5.355]}
- calibration offsets (in sigma): {'05': -0.0575, '10': -0.035, '25': -0.0175, '40': 0.04, '50': 0.045, '60': 0.04, '75': 0.0275, '90': -0.035, '95': -0.0525}
