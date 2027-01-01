# ETH-USD 60s candle generator - report

- generated: 2027-01-01 11:51 UTC
- last closed candle: 2027-01-01 11:51 UTC (staleness 0.2 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.510 (670) [0.495, 0.524] | 0.495 (2869) [0.483, 0.507] | 0.509 (11596) [0.501, 0.517] | 0.509 (8624) [0.499, 0.518] | 0.447 (47) | 0.500 | flat +0.033 (noise 0.027) |
| colour_clear | 0.520 (807) | 0.546 (5445) [0.537, 0.554] | 0.540 (23044) [0.536, 0.545] | 0.532 (94602) [0.527, 0.536] | 0.544 (70364) [0.541, 0.547] | 0.540 (378) | 0.500 | flat +0.013 (noise 0.010) |
| colour_confident | 0.616 (151) | 0.607 (1564) [0.593, 0.620] | 0.593 (4534) [0.581, 0.605] | 0.586 (13582) [0.579, 0.593] | 0.586 (13582) [0.579, 0.593] | 0.550 (109) | 0.500 | flat +0.004 (noise 0.020) |
| colour_next | 0.516 (1433) | 0.536 (10030) [0.528, 0.543] | 0.531 (42894) [0.527, 0.534] | 0.523 (173026) [0.521, 0.526] | 0.531 (128677) [0.529, 0.534] | 0.503 (702) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.504 (20062) | 0.503 (140420) [0.500, 0.506] | 0.502 (600439) [0.501, 0.504] | 0.501 (2422287) [0.501, 0.502] | 0.502 (1801401) [0.501, 0.502] | 0.499 (9828) | 0.500 | flat +0.003 (noise 0.003) |
| colour_strong | 0.576 (33) | 0.645 (530) [0.626, 0.660] | 0.626 (1233) [0.607, 0.643] | 0.617 (3672) [0.605, 0.629] | 0.617 (3672) [0.605, 0.629] | 0.455 (33) | 0.500 | flat +0.029 (noise 0.043) |
| reversal_k13_next | 0.217 (69) | 0.333 (444) [0.286, 0.374] | 0.323 (1709) [0.304, 0.344] | 0.319 (7626) [0.310, 0.329] | 0.326 (5521) [0.317, 0.337] | 0.385 (39) | 0.079 | flat -0.036 (noise 0.040) |
| reversal_k13_now | 0.547 (53) | 0.575 (374) [0.544, 0.611] | 0.577 (1549) [0.555, 0.598] | 0.577 (6246) [0.567, 0.588] | 0.576 (4774) [0.564, 0.589] | 0.500 (22) | 0.079 | flat -0.015 (noise 0.037) |
| reversal_k3_next | 0.573 (75) | 0.642 (430) [0.614, 0.673] | 0.622 (2875) [0.609, 0.635] | 0.602 (10913) [0.594, 0.609] | 0.606 (8473) [0.597, 0.614] | 0.645 (31) | 0.297 | flat +0.005 (noise 0.029) |
| reversal_k3_now | 0.970 (67) | 0.946 (481) [0.934, 0.957] | 0.937 (2012) [0.928, 0.945] | 0.936 (7233) [0.932, 0.941] | 0.934 (5470) [0.929, 0.939] | 0.938 (32) | 0.297 | flat +0.005 (noise 0.015) |
| reversal_k5_next | 0.506 (77) | 0.519 (487) [0.486, 0.544] | 0.488 (2668) [0.473, 0.506] | 0.488 (9358) [0.479, 0.497] | 0.486 (7368) [0.475, 0.496] | 0.718 (39) | 0.189 | flat +0.030 (noise 0.028) |
| reversal_k5_now | 0.741 (58) | 0.812 (389) [0.788, 0.833] | 0.827 (1713) [0.810, 0.843] | 0.820 (6690) [0.812, 0.828] | 0.815 (5079) [0.805, 0.824] | 0.871 (31) | 0.190 | flat -0.020 (noise 0.027) |
| reversal_k8_next | 0.431 (65) | 0.425 (442) [0.399, 0.453] | 0.407 (1994) [0.391, 0.423] | 0.402 (9015) [0.393, 0.410] | 0.404 (6909) [0.395, 0.413] | 0.500 (36) | 0.122 | flat -0.028 (noise 0.035) |
| reversal_k8_now | 0.655 (58) | 0.697 (396) [0.676, 0.716] | 0.718 (1579) [0.701, 0.737] | 0.701 (6427) [0.691, 0.711] | 0.697 (4840) [0.686, 0.708] | 0.680 (25) | 0.123 | flat -0.045 (noise 0.035) |
| overall | 0.507 (22113) | 0.508 (154563) [0.505, 0.511] | 0.506 (662301) [0.505, 0.508] | 0.505 (2670417) [0.504, 0.506] | 0.506 (1987136) [0.505, 0.507] | 0.503 (10832) | - | flat +0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09577, 0.1396] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5347, 'levels': [{'threshold': 0.09577, 'calls_per_day': 147.1, 'win_rate': 0.628}, {'threshold': 0.1396, 'calls_per_day': 36.7, 'win_rate': 0.6202}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42890, 'rate': 0.5303}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15114 | 0.373 | 0.529 (14913) | 0.591 (2142) | 0.768 (2594) |
| volatility: normal | 15114 | 0.382 | 0.530 (15046) | 0.606 (1503) | 0.789 (2404) |
| volatility: wild | 15114 | 0.388 | 0.531 (15072) | 0.576 (1109) | 0.774 (2178) |
| session: Asia 00-08 | 15360 | 0.379 | 0.526 (15293) | 0.596 (1659) | 0.772 (2398) |
| session: Europe 08-13 | 9531 | 0.382 | 0.537 (9486) | 0.597 (1057) | 0.769 (1518) |
| session: US 13-21 | 14871 | 0.385 | 0.537 (14688) | 0.601 (1439) | 0.790 (2424) |
| session: late 21-24 | 5580 | 0.374 | 0.515 (5564) | 0.549 (599) | 0.769 (836) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.371 | 0.393 | 0.304 | 0.304 | 0.483 | 0.263 | 0.480 | 1.098 |
| 6h | 360 | 0.358 | 0.364 | 0.256 | 0.279 | 0.489 | 0.262 | 0.455 | 1.165 |
| 24h | 1440 | 0.378 | 0.378 | 0.286 | 0.316 | 0.518 | 0.268 | 0.489 | 1.202 |
| 7d | 10080 | 0.379 | 0.372 | 0.289 | 0.319 | 0.534 | 0.268 | 0.490 | 1.206 |
| 30d | 43200 | 0.381 | 0.377 | 0.296 | 0.331 | 0.530 | 0.264 | 0.498 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.371 / 0.483 / 0.883; 2: 0.359 / 0.417 / 0.883; 3: 0.358 / 0.517 / 0.867; 4: 0.383 / 0.583 / 0.833; 5: 0.344 / 0.417 / 0.767; 6: 0.376 / 0.583 / 0.750; 7: 0.336 / 0.400 / 0.750; 8: 0.363 / 0.467 / 0.750; 9: 0.378 / 0.583 / 0.800; 10: 0.359 / 0.467 / 0.783; 11: 0.386 / 0.517 / 0.767; 12: 0.346 / 0.467 / 0.800; 13: 0.384 / 0.550 / 0.800; 14: 0.350 / 0.417 / 0.817; 15: 0.328 / 0.367 / 0.883
- 6h: 1: 0.358 / 0.489 / 0.886; 2: 0.346 / 0.492 / 0.908; 3: 0.343 / 0.506 / 0.869; 4: 0.353 / 0.539 / 0.847; 5: 0.344 / 0.500 / 0.819; 6: 0.346 / 0.511 / 0.822; 7: 0.348 / 0.503 / 0.831; 8: 0.349 / 0.503 / 0.831; 9: 0.340 / 0.489 / 0.833; 10: 0.346 / 0.503 / 0.836; 11: 0.348 / 0.492 / 0.831; 12: 0.336 / 0.461 / 0.864; 13: 0.352 / 0.517 / 0.869; 14: 0.346 / 0.497 / 0.856; 15: 0.332 / 0.438 / 0.892
- 24h: 1: 0.378 / 0.518 / 0.894; 2: 0.357 / 0.465 / 0.904; 3: 0.368 / 0.506 / 0.905; 4: 0.363 / 0.499 / 0.898; 5: 0.372 / 0.517 / 0.891; 6: 0.366 / 0.502 / 0.887; 7: 0.372 / 0.520 / 0.894; 8: 0.376 / 0.531 / 0.894; 9: 0.365 / 0.498 / 0.889; 10: 0.364 / 0.498 / 0.891; 11: 0.363 / 0.493 / 0.887; 12: 0.358 / 0.473 / 0.893; 13: 0.369 / 0.514 / 0.891; 14: 0.362 / 0.496 / 0.887; 15: 0.361 / 0.498 / 0.894
- 7d: 1: 0.379 / 0.534 / 0.897; 2: 0.361 / 0.486 / 0.900; 3: 0.367 / 0.512 / 0.899; 4: 0.360 / 0.490 / 0.898; 5: 0.364 / 0.503 / 0.898; 6: 0.363 / 0.504 / 0.898; 7: 0.363 / 0.503 / 0.898; 8: 0.365 / 0.520 / 0.898; 9: 0.360 / 0.501 / 0.898; 10: 0.360 / 0.503 / 0.898; 11: 0.361 / 0.505 / 0.898; 12: 0.361 / 0.504 / 0.899; 13: 0.361 / 0.509 / 0.899; 14: 0.361 / 0.508 / 0.899; 15: 0.358 / 0.499 / 0.900
- 30d: 1: 0.381 / 0.530 / 0.895; 2: 0.367 / 0.496 / 0.904; 3: 0.370 / 0.506 / 0.907; 4: 0.366 / 0.496 / 0.907; 5: 0.368 / 0.501 / 0.907; 6: 0.367 / 0.502 / 0.906; 7: 0.366 / 0.502 / 0.905; 8: 0.366 / 0.505 / 0.903; 9: 0.366 / 0.505 / 0.899; 10: 0.365 / 0.502 / 0.900; 11: 0.366 / 0.505 / 0.901; 12: 0.365 / 0.503 / 0.902; 13: 0.365 / 0.506 / 0.901; 14: 0.365 / 0.503 / 0.901; 15: 0.364 / 0.500 / 0.902

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.136 (body 0.091, range 0.180); 'price stays where it was' would score 0.108; colour right 0.400; typical miss of the close 9.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.100 (body 0.063, range 0.137); 'price stays where it was' would score 0.095; colour right 0.461; typical miss of the close 8.4 bp; chain ended on the right side 0.333 of 24 chains; n=360
- 24h: match 0.124 (body 0.081, range 0.167); 'price stays where it was' would score 0.126; colour right 0.484; typical miss of the close 10.1 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.126 (body 0.083, range 0.168); 'price stays where it was' would score 0.128; colour right 0.508; typical miss of the close 10.3 bp; chain ended on the right side 0.501 of 670 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 14.1 bp; chain ended on the right side 0.493 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.193 / 8.3; 3: 0.162 / 10.4; 4: 0.135 / 11.1; 5: 0.122 / 12.1; 6: 0.120 / 13.5; 7: 0.103 / 14.2; 8: 0.098 / 15.9; 9: 0.090 / 16.2; 10: 0.078 / 17.5; 11: 0.078 / 17.8; 12: 0.075 / 18.4; 13: 0.068 / 19.0; 14: 0.066 / 19.6; 15: 0.061 / 20.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 217905, probability skill vs chance 0.2246, widened contest next: False
  - now: threshold 0.8445, hit rate recent 0.9542 / long run 0.9426
    - 6h: 16 calls (65 a day), hit rate 1.000, chance 0.265, naive rule 0.455, lift 3.78x
    - 24h: 71 calls (71 a day), hit rate 0.958, chance 0.302, naive rule 0.514, lift 3.17x
    - 7d: 465 calls (66 a day), hit rate 0.946, chance 0.302, naive rule 0.522, lift 3.14x
    - 30d: 2017 calls (67 a day), hit rate 0.937, chance 0.304, naive rule 0.525, lift 3.09x
  - next: threshold 0.5941, hit rate recent 0.6154 / long run 0.6367
    - 6h: 18 calls (73 a day), hit rate 0.611, chance 0.265, lift 2.31x
    - 24h: 72 calls (72 a day), hit rate 0.583, chance 0.302, lift 1.93x
    - 7d: 431 calls (62 a day), hit rate 0.640, chance 0.302, lift 2.12x
    - 30d: 2871 calls (96 a day), hit rate 0.623, chance 0.304, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 537, 0.540; 0.40: 510, 0.563; 0.45: 461, 0.603; 0.50: 400, 0.659; 0.55: 345, 0.713; 0.60: 298, 0.759; 0.65: 247, 0.801; 0.70: 192, 0.839; 0.75: 142, 0.880; 0.80: 98, 0.917; 0.85: 53, 0.946; 0.90: 2, 0.949
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 613, 0.438; 0.35: 520, 0.478; 0.40: 432, 0.513; 0.45: 350, 0.545; 0.50: 262, 0.569; 0.55: 141, 0.604; 0.60: 39, 0.632; 0.65: 5, 0.706
- **K=5**: model 1798416000, labels learned 217903, probability skill vs chance 0.2258, widened contest next: False
  - now: threshold 0.6997, hit rate recent 0.813 / long run 0.825
    - 6h: 16 calls (65 a day), hit rate 0.875, chance 0.188, naive rule 0.391, lift 4.64x
    - 24h: 64 calls (64 a day), hit rate 0.797, chance 0.202, naive rule 0.446, lift 3.94x
    - 7d: 388 calls (55 a day), hit rate 0.820, chance 0.190, naive rule 0.437, lift 4.32x
    - 30d: 1714 calls (57 a day), hit rate 0.828, chance 0.193, naive rule 0.440, lift 4.28x
  - next: threshold 0.4819, hit rate recent 0.6197 / long run 0.5232
    - 6h: 21 calls (86 a day), hit rate 0.762, chance 0.188, lift 4.04x
    - 24h: 78 calls (78 a day), hit rate 0.564, chance 0.202, lift 2.79x
    - 7d: 498 calls (71 a day), hit rate 0.544, chance 0.190, lift 2.87x
    - 30d: 2659 calls (89 a day), hit rate 0.492, chance 0.193, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.440; 0.35: 377, 0.475; 0.40: 316, 0.530; 0.45: 254, 0.591; 0.50: 195, 0.649; 0.55: 146, 0.704; 0.60: 113, 0.746; 0.65: 84, 0.784; 0.70: 55, 0.833; 0.75: 25, 0.861; 0.80: 2, 0.966
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 360, 0.399; 0.35: 272, 0.434; 0.40: 180, 0.468; 0.45: 90, 0.502; 0.50: 26, 0.549; 0.55: 4, 0.496; 0.60: 0, 0.571
- **K=8**: model 1798761600, labels learned 217900, probability skill vs chance 0.2108, widened contest next: True
  - now: threshold 0.5885, hit rate recent 0.6757 / long run 0.7097
    - 6h: 15 calls (62 a day), hit rate 0.600, chance 0.124, naive rule 0.331, lift 4.83x
    - 24h: 58 calls (58 a day), hit rate 0.672, chance 0.136, naive rule 0.388, lift 4.96x
    - 7d: 387 calls (55 a day), hit rate 0.698, chance 0.126, naive rule 0.374, lift 5.56x
    - 30d: 1578 calls (53 a day), hit rate 0.717, chance 0.127, naive rule 0.377, lift 5.65x
  - next: threshold 0.3815, hit rate recent 0.4609 / long run 0.4305
    - 6h: 20 calls (82 a day), hit rate 0.550, chance 0.124, lift 4.43x
    - 24h: 70 calls (70 a day), hit rate 0.414, chance 0.136, lift 3.05x
    - 7d: 451 calls (64 a day), hit rate 0.437, chance 0.126, lift 3.48x
    - 30d: 1995 calls (67 a day), hit rate 0.411, chance 0.127, lift 3.24x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.469; 0.40: 166, 0.535; 0.45: 122, 0.589; 0.50: 91, 0.632; 0.55: 68, 0.678; 0.60: 47, 0.729; 0.65: 28, 0.755; 0.70: 11, 0.764; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.360; 0.35: 102, 0.394; 0.40: 36, 0.422; 0.45: 8, 0.456; 0.50: 1, 0.379
- **K=13**: model 1798416000, labels learned 217895, probability skill vs chance 0.1738, widened contest next: True
  - now: threshold 0.4702, hit rate recent 0.5417 / long run 0.5793
    - 6h: 13 calls (54 a day), hit rate 0.385, chance 0.067, naive rule 0.239, lift 5.77x
    - 24h: 50 calls (51 a day), hit rate 0.480, chance 0.075, naive rule 0.276, lift 6.39x
    - 7d: 363 calls (52 a day), hit rate 0.581, chance 0.077, naive rule 0.312, lift 7.51x
    - 30d: 1543 calls (51 a day), hit rate 0.576, chance 0.081, naive rule 0.324, lift 7.11x
  - next: threshold 0.3085, hit rate recent 0.3115 / long run 0.3361
    - 6h: 20 calls (83 a day), hit rate 0.350, chance 0.067, lift 5.25x
    - 24h: 77 calls (78 a day), hit rate 0.247, chance 0.075, lift 3.29x
    - 7d: 462 calls (66 a day), hit rate 0.340, chance 0.077, lift 4.39x
    - 30d: 1713 calls (57 a day), hit rate 0.323, chance 0.081, lift 3.99x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.392; 0.35: 114, 0.463; 0.40: 82, 0.515; 0.45: 60, 0.559; 0.50: 42, 0.593; 0.55: 27, 0.619; 0.60: 12, 0.628; 0.65: 3, 0.649
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.317; 0.35: 22, 0.352; 0.40: 5, 0.360; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 11.411 | 2.82% | 0.917 | 0.450 | 0.245 | 0.550 | 0.259 |
| 6h | 10.830 | 5.36% | 0.894 | 0.492 | 0.247 | 0.542 | 0.292 |
| 24h | 16.069 | 4.41% | 0.903 | 0.501 | 0.249 | 0.524 | 0.647 |
| 7d | 16.575 | 2.70% | 0.900 | 0.501 | 0.250 | 0.509 | 0.519 |
| 30d | 23.857 | 3.47% | 0.900 | 0.500 | 0.250 | 0.514 | 0.692 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.743 | 11.598 | 11.601 | 11.418 | 11.672 | 11.689 | 11.356 | 11.498 | 11.431 | 11.411 |
| 6h | 11.443 | 10.949 | 11.072 | 10.943 | 11.133 | 11.284 | 10.832 | 10.810 | 10.840 | 10.830 |
| 24h | 16.811 | 16.173 | 16.237 | 16.155 | 16.270 | 16.481 | 16.090 | 16.048 | 16.069 | 16.069 |
| 7d | 17.036 | 16.719 | 16.692 | 16.605 | 16.960 | 16.866 | 16.568 | 16.550 | 16.550 | 16.575 |
| 30d | 24.714 | 24.104 | 24.097 | 23.891 | 24.465 | 24.362 | 23.846 | 23.798 | 23.815 | 23.857 |

## Next candle

- candle starting 2027-01-01 11:51 UTC, last close 1614.13
- P(up) 0.5574, return quantiles (bp): {'05': -6.251, '10': -4.316, '25': -2.159, '40': -0.362, '50': 0.464, '60': 1.202, '75': 2.421, '90': 4.799, '95': 6.329}
- changepoint probability 0.042, regime age 87.6 min
- agent weights: empirical 0.006, ewma 0.133, garch 0.065, har 0.149, bocpd 0.040, hmm 0.020, online_qr 0.259, lgbm 0.328

## Learning log

- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.76, 7.99, 19.16], current probabilities: [0.905, 0.09, 0.005]
- live generator: {'versions': 60, 'latest_effective': '2027-01-01 12:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.396, 'l_abs': 0.703, 'l_hi': 0.741, 'l_lo': 0.692, 'b05': 0.697, 'b25': 0.602, 'b75': 0.664, 'b95': 0.743}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6]], 'cone_width': [1.29, 1.973, 2.732, 3.383, 3.788, 3.494, 3.818, 4.058, 4.118, 4.688, 4.017, 4.106, 4.625, 3.928]}
- calibration offsets (in sigma): {'05': 0.015, '10': 0.08, '25': 0.055, '40': 0.11, '50': 0.1, '60': 0.05, '75': 0.005, '90': -0.01, '95': -0.035}
