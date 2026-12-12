# ETH-USD 60s candle generator - report

- generated: 2026-12-12 03:37 UTC
- last closed candle: 2026-12-12 03:37 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: reversal_k3_next 0.601 in the last 7 days, -0.056 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.448 (96) | 0.487 (671) [0.466, 0.510] | 0.507 (2876) [0.493, 0.522] | 0.512 (9686) [0.503, 0.522] | 0.512 (6714) [0.501, 0.523] | 0.571 (14) | 0.500 | flat -0.027 (noise 0.027) |
| colour_clear | 0.537 (816) | 0.543 (5425) [0.535, 0.553] | 0.547 (23574) [0.541, 0.553] | 0.530 (79343) [0.525, 0.534] | 0.544 (55105) [0.540, 0.548] | 0.557 (106) | 0.500 | flat +0.008 (noise 0.010) |
| colour_confident | 0.527 (129) | 0.581 (739) [0.551, 0.614] | 0.565 (4425) [0.554, 0.576] | 0.580 (10175) [0.572, 0.589] | 0.580 (10175) [0.572, 0.589] | 0.696 (23) | 0.500 | flat +0.020 (noise 0.024) |
| colour_next | 0.518 (1438) | 0.528 (10049) [0.519, 0.539] | 0.532 (43051) [0.528, 0.536] | 0.521 (144484) [0.518, 0.525] | 0.531 (100135) [0.528, 0.533] | 0.556 (216) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.503 (20132) | 0.501 (140686) [0.499, 0.503] | 0.502 (602714) [0.501, 0.503] | 0.501 (2022776) [0.501, 0.502] | 0.502 (1401890) [0.501, 0.502] | 0.500 (3024) | 0.500 | flat -0.004 (noise 0.002) |
| colour_strong | 0.606 (33) | 0.601 (158) [0.569, 0.648] | 0.586 (1180) [0.562, 0.608] | 0.611 (2693) [0.595, 0.625] | 0.611 (2693) [0.595, 0.625] | 0.625 (8) | 0.500 | flat -0.022 (noise 0.049) |
| reversal_k13_next | 0.297 (64) | 0.285 (445) [0.258, 0.318] | 0.317 (1859) [0.299, 0.337] | 0.316 (6555) [0.307, 0.325] | 0.323 (4450) [0.313, 0.334] | 0.750 (4) | 0.078 | flat -0.045 (noise 0.031) |
| reversal_k13_now | 0.654 (52) | 0.554 (354) [0.515, 0.595] | 0.575 (1551) [0.551, 0.599] | 0.574 (5209) [0.562, 0.585] | 0.571 (3737) [0.558, 0.586] | 0.750 (8) | 0.078 | flat -0.024 (noise 0.039) |
| reversal_k3_next | 0.587 (104) | 0.601 (835) [0.582, 0.621] | 0.611 (3026) [0.596, 0.627] | 0.596 (9128) [0.588, 0.603] | 0.599 (6688) [0.589, 0.609] | 0.800 (5) | 0.295 | down -0.056 (noise 0.026) |
| reversal_k3_now | 0.961 (77) | 0.928 (557) [0.912, 0.943] | 0.933 (1866) [0.924, 0.942] | 0.935 (5948) [0.930, 0.940] | 0.932 (4185) [0.926, 0.937] | 1.000 (9) | 0.295 | flat -0.012 (noise 0.019) |
| reversal_k5_next | 0.410 (83) | 0.464 (470) [0.432, 0.504] | 0.483 (1941) [0.462, 0.506] | 0.484 (7398) [0.475, 0.495] | 0.481 (5408) [0.469, 0.493] | 0.600 (5) | 0.187 | flat -0.024 (noise 0.032) |
| reversal_k5_now | 0.839 (62) | 0.810 (436) [0.770, 0.849] | 0.804 (1755) [0.788, 0.821] | 0.817 (5560) [0.808, 0.825] | 0.808 (3949) [0.798, 0.819] | 1.000 (10) | 0.188 | flat -0.014 (noise 0.030) |
| reversal_k8_next | 0.317 (82) | 0.373 (528) [0.339, 0.411] | 0.402 (2194) [0.382, 0.422] | 0.398 (7766) [0.389, 0.407] | 0.398 (5660) [0.388, 0.410] | 0.667 (9) | 0.122 | flat -0.042 (noise 0.031) |
| reversal_k8_now | 0.640 (50) | 0.683 (366) [0.658, 0.708] | 0.685 (1680) [0.666, 0.705] | 0.695 (5375) [0.685, 0.706] | 0.688 (3788) [0.676, 0.701] | 0.778 (9) | 0.122 | flat -0.047 (noise 0.033) |
| overall | 0.505 (22240) | 0.505 (155397) [0.504, 0.507] | 0.506 (664513) [0.506, 0.507] | 0.505 (2229885) [0.504, 0.505] | 0.506 (1546604) [0.505, 0.506] | 0.509 (3313) | - | flat -0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07522, 0.1066] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5282, 'levels': [{'threshold': 0.07522, 'calls_per_day': 144.6, 'win_rate': 0.5783}, {'threshold': 0.1066, 'calls_per_day': 36.0, 'win_rate': 0.585}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43050, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14953 | 0.377 | 0.530 (14878) | 0.563 (1854) | 0.755 (2549) |
| volatility: normal | 14952 | 0.384 | 0.533 (14906) | 0.576 (1507) | 0.762 (2309) |
| volatility: wild | 14952 | 0.391 | 0.532 (14922) | 0.555 (1154) | 0.754 (2264) |
| session: Asia 00-08 | 15097 | 0.381 | 0.526 (15049) | 0.552 (1610) | 0.762 (2346) |
| session: Europe 08-13 | 9300 | 0.382 | 0.535 (9260) | 0.589 (968) | 0.769 (1491) |
| session: US 13-21 | 14880 | 0.391 | 0.536 (14837) | 0.587 (1321) | 0.743 (2384) |
| session: late 21-24 | 5580 | 0.378 | 0.530 (5560) | 0.516 (616) | 0.761 (901) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.348 | 0.379 | 0.244 | 0.244 | 0.500 | 0.215 | 0.482 | 1.438 |
| 6h | 360 | 0.377 | 0.376 | 0.273 | 0.323 | 0.529 | 0.266 | 0.488 | 1.122 |
| 24h | 1440 | 0.387 | 0.381 | 0.292 | 0.341 | 0.523 | 0.269 | 0.504 | 1.181 |
| 7d | 10080 | 0.387 | 0.381 | 0.301 | 0.340 | 0.529 | 0.266 | 0.508 | 1.201 |
| 30d | 43200 | 0.385 | 0.378 | 0.298 | 0.333 | 0.532 | 0.268 | 0.501 | 1.203 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.348 / 0.500 / 0.883; 2: 0.333 / 0.433 / 0.983; 3: 0.334 / 0.433 / 1.000; 4: 0.341 / 0.450 / 1.000; 5: 0.342 / 0.500 / 1.000; 6: 0.345 / 0.450 / 1.000; 7: 0.351 / 0.483 / 1.000; 8: 0.357 / 0.550 / 1.000; 9: 0.349 / 0.533 / 1.000; 10: 0.358 / 0.550 / 1.000; 11: 0.350 / 0.467 / 0.950; 12: 0.348 / 0.517 / 1.000; 13: 0.375 / 0.550 / 1.000; 14: 0.346 / 0.500 / 1.000; 15: 0.355 / 0.500 / 1.000
- 6h: 1: 0.377 / 0.529 / 0.911; 2: 0.365 / 0.513 / 0.933; 3: 0.360 / 0.487 / 1.000; 4: 0.357 / 0.482 / 1.000; 5: 0.354 / 0.476 / 1.000; 6: 0.355 / 0.482 / 1.000; 7: 0.358 / 0.471 / 1.000; 8: 0.364 / 0.496 / 1.000; 9: 0.358 / 0.485 / 1.000; 10: 0.357 / 0.487 / 1.000; 11: 0.364 / 0.493 / 0.831; 12: 0.360 / 0.496 / 1.000; 13: 0.369 / 0.521 / 1.000; 14: 0.359 / 0.482 / 1.000; 15: 0.363 / 0.518 / 1.000
- 24h: 1: 0.387 / 0.523 / 0.895; 2: 0.376 / 0.514 / 0.924; 3: 0.372 / 0.496 / 0.870; 4: 0.374 / 0.500 / 0.865; 5: 0.373 / 0.492 / 0.887; 6: 0.380 / 0.519 / 0.878; 7: 0.374 / 0.500 / 1.000; 8: 0.370 / 0.492 / 0.854; 9: 0.369 / 0.500 / 1.000; 10: 0.370 / 0.487 / 0.854; 11: 0.377 / 0.514 / 0.847; 12: 0.371 / 0.494 / 0.870; 13: 0.373 / 0.506 / 0.892; 14: 0.366 / 0.484 / 0.860; 15: 0.376 / 0.527 / 0.935
- 7d: 1: 0.387 / 0.529 / 0.896; 2: 0.374 / 0.497 / 0.903; 3: 0.374 / 0.502 / 0.906; 4: 0.371 / 0.496 / 0.903; 5: 0.373 / 0.501 / 0.909; 6: 0.373 / 0.506 / 0.887; 7: 0.372 / 0.502 / 0.896; 8: 0.371 / 0.497 / 0.908; 9: 0.372 / 0.504 / 0.936; 10: 0.369 / 0.496 / 0.891; 11: 0.372 / 0.506 / 0.897; 12: 0.370 / 0.499 / 0.926; 13: 0.370 / 0.504 / 0.927; 14: 0.369 / 0.499 / 0.919; 15: 0.372 / 0.508 / 0.941
- 30d: 1: 0.385 / 0.532 / 0.898; 2: 0.369 / 0.492 / 0.901; 3: 0.373 / 0.509 / 0.896; 4: 0.369 / 0.498 / 0.896; 5: 0.371 / 0.503 / 0.897; 6: 0.368 / 0.499 / 0.897; 7: 0.369 / 0.504 / 0.898; 8: 0.369 / 0.507 / 0.895; 9: 0.367 / 0.500 / 0.899; 10: 0.368 / 0.505 / 0.896; 11: 0.368 / 0.506 / 0.898; 12: 0.367 / 0.503 / 0.897; 13: 0.366 / 0.502 / 0.898; 14: 0.366 / 0.503 / 0.896; 15: 0.366 / 0.501 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.131 (body 0.077, range 0.185); 'price stays where it was' would score 0.149; colour right 0.500; typical miss of the close 6.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.121 (body 0.082, range 0.160); 'price stays where it was' would score 0.164; colour right 0.479; typical miss of the close 10.9 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.128 (body 0.085, range 0.170); 'price stays where it was' would score 0.144; colour right 0.511; typical miss of the close 13.7 bp; chain ended on the right side 0.458 of 96 chains; n=1440
- 7d: match 0.121 (body 0.078, range 0.165); 'price stays where it was' would score 0.134; colour right 0.509; typical miss of the close 18.1 bp; chain ended on the right side 0.486 of 671 chains; n=10080
- 30d: match 0.125 (body 0.080, range 0.169); 'price stays where it was' would score 0.136; colour right 0.504; typical miss of the close 14.9 bp; chain ended on the right side 0.507 of 2876 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 8.0; 2: 0.201 / 9.1; 3: 0.164 / 11.5; 4: 0.134 / 12.2; 5: 0.121 / 12.7; 6: 0.121 / 14.7; 7: 0.112 / 15.1; 8: 0.100 / 17.1; 9: 0.088 / 17.7; 10: 0.082 / 18.7; 11: 0.083 / 19.1; 12: 0.079 / 19.8; 13: 0.075 / 20.0; 14: 0.071 / 20.7; 15: 0.064 / 21.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 188611, probability skill vs chance 0.2265, widened contest next: False
  - now: threshold 0.8395, hit rate recent 0.9682 / long run 0.9329
    - 6h: 15 calls (61 a day), hit rate 1.000, chance 0.275, naive rule 0.459, lift 3.64x
    - 24h: 71 calls (71 a day), hit rate 0.972, chance 0.286, naive rule 0.473, lift 3.40x
    - 7d: 555 calls (79 a day), hit rate 0.928, chance 0.299, naive rule 0.510, lift 3.10x
    - 30d: 1867 calls (62 a day), hit rate 0.934, chance 0.297, naive rule 0.513, lift 3.14x
  - next: threshold 0.5857, hit rate recent 0.6631 / long run 0.6123
    - 6h: 16 calls (65 a day), hit rate 0.812, chance 0.275, lift 2.96x
    - 24h: 97 calls (97 a day), hit rate 0.619, chance 0.286, lift 2.16x
    - 7d: 828 calls (118 a day), hit rate 0.603, chance 0.299, lift 2.02x
    - 30d: 3019 calls (101 a day), hit rate 0.612, chance 0.297, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.508; 0.35: 531, 0.533; 0.40: 499, 0.561; 0.45: 445, 0.611; 0.50: 388, 0.665; 0.55: 339, 0.716; 0.60: 289, 0.763; 0.65: 239, 0.796; 0.70: 188, 0.828; 0.75: 145, 0.867; 0.80: 97, 0.907; 0.85: 39, 0.952; 0.90: 1, 0.905
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 587, 0.440; 0.35: 492, 0.480; 0.40: 391, 0.520; 0.45: 304, 0.552; 0.50: 208, 0.578; 0.55: 90, 0.607; 0.60: 16, 0.633; 0.65: 2, 0.775
- **K=5**: model 1797033600, labels learned 188609, probability skill vs chance 0.2105, widened contest next: False
  - now: threshold 0.6962, hit rate recent 0.8645 / long run 0.8123
    - 6h: 15 calls (61 a day), hit rate 1.000, chance 0.197, naive rule 0.408, lift 5.08x
    - 24h: 60 calls (60 a day), hit rate 0.850, chance 0.179, naive rule 0.370, lift 4.75x
    - 7d: 437 calls (62 a day), hit rate 0.810, chance 0.186, naive rule 0.415, lift 4.35x
    - 30d: 1758 calls (59 a day), hit rate 0.805, chance 0.190, naive rule 0.424, lift 4.24x
  - next: threshold 0.4488, hit rate recent 0.4485 / long run 0.4698
    - 6h: 12 calls (49 a day), hit rate 0.583, chance 0.197, lift 2.96x
    - 24h: 76 calls (76 a day), hit rate 0.421, chance 0.179, lift 2.35x
    - 7d: 469 calls (67 a day), hit rate 0.465, chance 0.186, lift 2.50x
    - 30d: 1939 calls (65 a day), hit rate 0.482, chance 0.190, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 376, 0.469; 0.40: 306, 0.535; 0.45: 245, 0.597; 0.50: 190, 0.646; 0.55: 147, 0.685; 0.60: 116, 0.727; 0.65: 88, 0.765; 0.70: 56, 0.813; 0.75: 24, 0.854; 0.80: 1, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 333, 0.401; 0.35: 252, 0.428; 0.40: 161, 0.458; 0.45: 65, 0.486; 0.50: 13, 0.549; 0.55: 2, 0.531
- **K=8**: model 1796601600, labels learned 188606, probability skill vs chance 0.199, widened contest next: False
  - now: threshold 0.5913, hit rate recent 0.6913 / long run 0.693
    - 6h: 13 calls (53 a day), hit rate 0.846, chance 0.134, naive rule 0.366, lift 6.30x
    - 24h: 51 calls (51 a day), hit rate 0.647, chance 0.116, naive rule 0.310, lift 5.57x
    - 7d: 368 calls (53 a day), hit rate 0.688, chance 0.121, naive rule 0.349, lift 5.68x
    - 30d: 1684 calls (56 a day), hit rate 0.685, chance 0.124, naive rule 0.358, lift 5.54x
  - next: threshold 0.3727, hit rate recent 0.403 / long run 0.3893
    - 6h: 20 calls (82 a day), hit rate 0.550, chance 0.134, lift 4.10x
    - 24h: 82 calls (83 a day), hit rate 0.366, chance 0.116, lift 3.15x
    - 7d: 528 calls (76 a day), hit rate 0.377, chance 0.121, lift 3.11x
    - 30d: 2193 calls (73 a day), hit rate 0.402, chance 0.124, lift 3.25x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 277, 0.410; 0.35: 223, 0.466; 0.40: 170, 0.525; 0.45: 122, 0.575; 0.50: 91, 0.621; 0.55: 70, 0.660; 0.60: 48, 0.708; 0.65: 27, 0.755; 0.70: 10, 0.774; 0.75: 0, 0.700
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 165, 0.364; 0.35: 94, 0.396; 0.40: 40, 0.422; 0.45: 11, 0.497; 0.50: 2, 0.586; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 188601, probability skill vs chance 0.1838, widened contest next: False
  - now: threshold 0.4817, hit rate recent 0.655 / long run 0.5704
    - 6h: 12 calls (50 a day), hit rate 0.833, chance 0.097, naive rule 0.389, lift 8.58x
    - 24h: 51 calls (52 a day), hit rate 0.667, chance 0.073, naive rule 0.248, lift 9.13x
    - 7d: 355 calls (51 a day), hit rate 0.555, chance 0.077, naive rule 0.288, lift 7.22x
    - 30d: 1554 calls (52 a day), hit rate 0.576, chance 0.080, naive rule 0.306, lift 7.24x
  - next: threshold 0.3193, hit rate recent 0.352 / long run 0.3104
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.097, lift 6.18x
    - 24h: 58 calls (59 a day), hit rate 0.345, chance 0.073, lift 4.72x
    - 7d: 444 calls (64 a day), hit rate 0.288, chance 0.077, lift 3.75x
    - 30d: 1852 calls (62 a day), hit rate 0.319, chance 0.080, lift 4.01x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 159, 0.400; 0.35: 113, 0.460; 0.40: 78, 0.517; 0.45: 56, 0.566; 0.50: 39, 0.593; 0.55: 24, 0.632; 0.60: 9, 0.650; 0.65: 2, 0.545
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.319; 0.35: 20, 0.381; 0.40: 4, 0.416; 0.45: 0, 0.385

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 10.890 | 8.61% | 0.900 | 0.567 | 0.248 | 0.583 | -0.168 |
| 6h | 13.951 | 5.33% | 0.908 | 0.506 | 0.250 | 0.521 | 0.227 |
| 24h | 19.951 | 2.35% | 0.904 | 0.508 | 0.250 | 0.520 | 0.564 |
| 7d | 29.700 | 3.11% | 0.900 | 0.500 | 0.250 | 0.513 | 0.685 |
| 30d | 25.955 | 4.24% | 0.900 | 0.500 | 0.250 | 0.512 | 0.707 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.917 | 10.881 | 11.127 | 10.947 | 11.032 | 11.802 | 10.959 | 10.891 | 10.915 | 10.890 |
| 6h | 14.736 | 14.093 | 14.169 | 14.007 | 14.386 | 14.594 | 13.916 | 13.867 | 13.934 | 13.951 |
| 24h | 20.431 | 20.027 | 20.042 | 19.928 | 20.265 | 20.240 | 19.953 | 19.896 | 19.909 | 19.951 |
| 7d | 30.655 | 29.934 | 29.964 | 29.747 | 30.400 | 30.340 | 29.677 | 29.633 | 29.650 | 29.700 |
| 30d | 27.104 | 26.221 | 26.159 | 25.986 | 26.556 | 26.440 | 25.938 | 25.899 | 25.912 | 25.955 |

## Next candle

- candle starting 2026-12-12 03:37 UTC, last close 1457.33
- P(up) 0.4983, return quantiles (bp): {'05': -7.046, '10': -4.941, '25': -2.342, '40': -1.001, '50': -0.022, '60': 1.066, '75': 2.645, '90': 5.211, '95': 6.839}
- changepoint probability 0.0393, regime age 80.6 min
- agent weights: empirical 0.009, ewma 0.119, garch 0.093, har 0.190, bocpd 0.028, hmm 0.020, online_qr 0.229, lgbm 0.312

## Learning log

- 2026-12-10 00:00 UTC: {"garch": {"alpha": 0.0738, "beta": 0.8835}, "hmm": {"sd_bp": [7.22, 15.19, 47.11], "stay": [0.953, 0.903, 0.516]}, "lgbm": {"challenger_loss": 0.24647, "champion_loss": 0.24653, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48422, "challengers": 3, "chance_loss": 0.61232, "widened": true, "champion_loss": 0.48455, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36734, "challengers": 3, "chance_loss": 0.47205, "widened": true, "champion_loss": 0.36656, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27871, "challengers": 3, "chance_loss": 0.36796, "widened": true, "champion_loss": 0.27779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19589, "challengers": 3, "chance_loss": 0.25896, "widened": true, "champion_loss": 0.19527, "promoted": false}}
- 2026-12-10 12:00 UTC: {"garch": {"alpha": 0.0812, "beta": 0.874}, "hmm": {"sd_bp": [6.89, 14.49, 44.9], "stay": [0.956, 0.898, 0.529]}}
- 2026-12-11 00:00 UTC: {"garch": {"alpha": 0.0778, "beta": 0.874}, "hmm": {"sd_bp": [6.77, 13.75, 39.9], "stay": [0.958, 0.899, 0.591]}, "lgbm": {"challenger_loss": 0.2469, "champion_loss": 0.24705, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48632, "challengers": 1, "chance_loss": 0.61292, "widened": false, "champion_loss": 0.48372, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37372, "challengers": 3, "chance_loss": 0.48222, "widened": true, "champion_loss": 0.37389, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2752, "challengers": 1, "chance_loss": 0.37169, "widened": false, "champion_loss": 0.27399, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19271, "challengers": 1, "chance_loss": 0.26445, "widened": false, "champion_loss": 0.19102, "promoted": false}}
- 2026-12-11 12:00 UTC: {"garch": {"alpha": 0.0804, "beta": 0.8737}, "hmm": {"sd_bp": [6.71, 13.34, 36.71], "stay": [0.961, 0.891, 0.664]}}
- 2026-12-12 00:00 UTC: {"garch": {"alpha": 0.0853, "beta": 0.8708}, "hmm": {"sd_bp": [6.5, 12.79, 35.95], "stay": [0.966, 0.894, 0.679]}, "lgbm": {"challenger_loss": 0.25136, "champion_loss": 0.25135, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48706, "challengers": 1, "chance_loss": 0.60819, "widened": false, "champion_loss": 0.48382, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37204, "challengers": 3, "chance_loss": 0.47932, "widened": true, "champion_loss": 0.37226, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2778, "challengers": 1, "chance_loss": 0.371, "widened": false, "champion_loss": 0.27568, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19793, "challengers": 1, "chance_loss": 0.27164, "widened": false, "champion_loss": 0.19636, "promoted": false}}
- HMM volatility states (sd, bp per minute): [6.5, 12.79, 35.95], current probabilities: [0.954, 0.045, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-12 03:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.286, 'l_abs': 0.669, 'l_hi': 0.739, 'l_lo': 0.678, 'b05': 0.733, 'b25': 0.659, 'b75': 0.65, 'b95': 0.723}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4]], 'cone_width': [0.759, 34.1, 81.057, 27.35, 40.523, 11.257, 115.552, 3.86, 106.197, 13.131, 45.625, 17.158, 78.377, 1.645]}
- calibration offsets (in sigma): {'05': 0.008, '10': 0.086, '25': 0.11, '40': 0.054, '50': 0.05, '60': 0.066, '75': 0.01, '90': -0.016, '95': -0.078}
