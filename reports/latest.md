# ETH-USD 60s candle generator - report

- generated: 2027-01-01 03:37 UTC
- last closed candle: 2027-01-01 03:37 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.510 (670) [0.495, 0.524] | 0.495 (2869) [0.483, 0.507] | 0.509 (11596) [0.501, 0.517] | 0.509 (8624) [0.499, 0.518] | 0.500 (14) | 0.500 | flat +0.033 (noise 0.027) |
| colour_clear | 0.520 (807) | 0.546 (5445) [0.537, 0.554] | 0.540 (23044) [0.536, 0.545] | 0.532 (94602) [0.527, 0.536] | 0.544 (70364) [0.541, 0.547] | 0.538 (119) | 0.500 | flat +0.013 (noise 0.010) |
| colour_confident | 0.616 (151) | 0.607 (1564) [0.593, 0.620] | 0.593 (4534) [0.581, 0.605] | 0.586 (13582) [0.579, 0.593] | 0.586 (13582) [0.579, 0.593] | 0.812 (16) | 0.500 | flat +0.004 (noise 0.020) |
| colour_next | 0.516 (1433) | 0.536 (10030) [0.528, 0.543] | 0.531 (42894) [0.527, 0.534] | 0.523 (173026) [0.521, 0.526] | 0.531 (128677) [0.529, 0.534] | 0.537 (216) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.504 (20062) | 0.503 (140420) [0.500, 0.506] | 0.502 (600439) [0.501, 0.504] | 0.501 (2422287) [0.501, 0.502] | 0.502 (1801401) [0.501, 0.502] | 0.503 (3024) | 0.500 | flat +0.003 (noise 0.003) |
| colour_strong | 0.576 (33) | 0.645 (530) [0.626, 0.660] | 0.626 (1233) [0.607, 0.643] | 0.617 (3672) [0.605, 0.629] | 0.617 (3672) [0.605, 0.629] | 0.667 (3) | 0.500 | flat +0.029 (noise 0.043) |
| reversal_k13_next | 0.217 (69) | 0.333 (444) [0.286, 0.374] | 0.323 (1709) [0.304, 0.344] | 0.319 (7626) [0.310, 0.329] | 0.326 (5521) [0.317, 0.337] | 0.556 (9) | 0.079 | flat -0.036 (noise 0.040) |
| reversal_k13_now | 0.547 (53) | 0.575 (374) [0.544, 0.611] | 0.577 (1549) [0.555, 0.598] | 0.577 (6246) [0.567, 0.588] | 0.576 (4774) [0.564, 0.589] | 0.750 (4) | 0.079 | flat -0.015 (noise 0.037) |
| reversal_k3_next | 0.573 (75) | 0.642 (430) [0.614, 0.673] | 0.622 (2875) [0.609, 0.635] | 0.602 (10913) [0.594, 0.609] | 0.606 (8473) [0.597, 0.614] | 0.800 (5) | 0.297 | flat +0.005 (noise 0.029) |
| reversal_k3_now | 0.970 (67) | 0.946 (481) [0.934, 0.957] | 0.937 (2012) [0.928, 0.945] | 0.936 (7233) [0.932, 0.941] | 0.934 (5470) [0.929, 0.939] | 0.900 (10) | 0.297 | flat +0.005 (noise 0.015) |
| reversal_k5_next | 0.506 (77) | 0.519 (487) [0.486, 0.544] | 0.488 (2668) [0.473, 0.506] | 0.488 (9358) [0.479, 0.497] | 0.486 (7368) [0.475, 0.496] | 0.667 (9) | 0.189 | flat +0.030 (noise 0.028) |
| reversal_k5_now | 0.741 (58) | 0.812 (389) [0.788, 0.833] | 0.827 (1713) [0.810, 0.843] | 0.820 (6690) [0.812, 0.828] | 0.815 (5079) [0.805, 0.824] | 0.889 (9) | 0.190 | flat -0.020 (noise 0.027) |
| reversal_k8_next | 0.431 (65) | 0.425 (442) [0.399, 0.453] | 0.407 (1994) [0.391, 0.423] | 0.402 (9015) [0.393, 0.410] | 0.404 (6909) [0.395, 0.413] | 0.800 (5) | 0.122 | flat -0.028 (noise 0.035) |
| reversal_k8_now | 0.655 (58) | 0.697 (396) [0.676, 0.716] | 0.718 (1579) [0.701, 0.737] | 0.701 (6427) [0.691, 0.711] | 0.697 (4840) [0.686, 0.708] | 1.000 (5) | 0.123 | flat -0.045 (noise 0.035) |
| overall | 0.507 (22113) | 0.508 (154563) [0.505, 0.511] | 0.506 (662301) [0.505, 0.508] | 0.505 (2670417) [0.504, 0.506] | 0.506 (1987136) [0.505, 0.507] | 0.510 (3310) | - | flat +0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09467, 0.1388] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5362, 'levels': [{'threshold': 0.09467, 'calls_per_day': 146.4, 'win_rate': 0.6262}, {'threshold': 0.1388, 'calls_per_day': 37.4, 'win_rate': 0.635}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42893, 'rate': 0.5306}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14950 | 0.374 | 0.531 (14754) | 0.595 (2079) | 0.770 (2564) |
| volatility: normal | 14949 | 0.382 | 0.530 (14883) | 0.607 (1485) | 0.789 (2374) |
| volatility: wild | 14949 | 0.388 | 0.531 (14908) | 0.574 (1097) | 0.774 (2156) |
| session: Asia 00-08 | 15097 | 0.380 | 0.526 (15035) | 0.597 (1601) | 0.774 (2351) |
| session: Europe 08-13 | 9300 | 0.383 | 0.538 (9258) | 0.604 (1022) | 0.769 (1483) |
| session: US 13-21 | 14871 | 0.385 | 0.537 (14688) | 0.601 (1439) | 0.790 (2424) |
| session: late 21-24 | 5580 | 0.374 | 0.515 (5564) | 0.549 (599) | 0.769 (836) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.341 | 0.348 | 0.231 | 0.231 | 0.525 | 0.246 | 0.436 | 1.146 |
| 6h | 360 | 0.380 | 0.386 | 0.298 | 0.333 | 0.524 | 0.268 | 0.492 | 1.248 |
| 24h | 1440 | 0.385 | 0.385 | 0.310 | 0.341 | 0.521 | 0.267 | 0.503 | 1.132 |
| 7d | 10080 | 0.380 | 0.373 | 0.290 | 0.320 | 0.536 | 0.269 | 0.491 | 1.198 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.331 | 0.531 | 0.264 | 0.499 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.341 / 0.525 / 0.933; 2: 0.344 / 0.525 / 0.933; 3: 0.364 / 0.508 / 0.967; 4: 0.321 / 0.458 / 0.950; 5: 0.344 / 0.475 / 0.983; 6: 0.349 / 0.576 / 0.950; 7: 0.353 / 0.508 / 0.967; 8: 0.368 / 0.525 / 1.000; 9: 0.321 / 0.407 / 1.000; 10: 0.329 / 0.492 / 1.000; 11: 0.325 / 0.492 / 1.000; 12: 0.330 / 0.458 / 1.000; 13: 0.326 / 0.475 / 1.000; 14: 0.332 / 0.508 / 1.000; 15: 0.332 / 0.508 / 1.000
- 6h: 1: 0.380 / 0.524 / 0.906; 2: 0.354 / 0.440 / 0.903; 3: 0.379 / 0.496 / 0.900; 4: 0.359 / 0.471 / 0.900; 5: 0.383 / 0.546 / 0.911; 6: 0.366 / 0.476 / 0.903; 7: 0.387 / 0.543 / 0.897; 8: 0.392 / 0.554 / 0.908; 9: 0.366 / 0.454 / 0.942; 10: 0.374 / 0.513 / 0.928; 11: 0.366 / 0.479 / 0.917; 12: 0.375 / 0.490 / 0.906; 13: 0.376 / 0.493 / 0.906; 14: 0.369 / 0.510 / 0.906; 15: 0.370 / 0.521 / 0.878
- 24h: 1: 0.385 / 0.521 / 0.894; 2: 0.365 / 0.477 / 0.899; 3: 0.380 / 0.505 / 0.897; 4: 0.369 / 0.484 / 0.898; 5: 0.381 / 0.512 / 0.901; 6: 0.374 / 0.500 / 0.903; 7: 0.383 / 0.522 / 0.903; 8: 0.384 / 0.528 / 0.901; 9: 0.377 / 0.512 / 0.904; 10: 0.377 / 0.508 / 0.906; 11: 0.371 / 0.498 / 0.904; 12: 0.372 / 0.493 / 0.904; 13: 0.377 / 0.509 / 0.906; 14: 0.371 / 0.494 / 0.907; 15: 0.373 / 0.512 / 0.903
- 7d: 1: 0.380 / 0.536 / 0.897; 2: 0.361 / 0.487 / 0.900; 3: 0.368 / 0.512 / 0.901; 4: 0.361 / 0.487 / 0.901; 5: 0.365 / 0.504 / 0.901; 6: 0.364 / 0.505 / 0.901; 7: 0.364 / 0.503 / 0.901; 8: 0.365 / 0.519 / 0.901; 9: 0.361 / 0.500 / 0.901; 10: 0.361 / 0.501 / 0.901; 11: 0.362 / 0.504 / 0.901; 12: 0.362 / 0.507 / 0.900; 13: 0.362 / 0.507 / 0.900; 14: 0.362 / 0.508 / 0.900; 15: 0.359 / 0.502 / 0.899
- 30d: 1: 0.382 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.901; 3: 0.370 / 0.505 / 0.901; 4: 0.366 / 0.496 / 0.901; 5: 0.368 / 0.501 / 0.901; 6: 0.367 / 0.501 / 0.908; 7: 0.366 / 0.502 / 0.907; 8: 0.366 / 0.504 / 0.904; 9: 0.366 / 0.506 / 0.901; 10: 0.365 / 0.502 / 0.902; 11: 0.366 / 0.505 / 0.902; 12: 0.365 / 0.504 / 0.903; 13: 0.365 / 0.506 / 0.903; 14: 0.365 / 0.503 / 0.903; 15: 0.364 / 0.500 / 0.903

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.200 (body 0.132, range 0.269); 'price stays where it was' would score 0.144; colour right 0.407; typical miss of the close 4.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.154 (body 0.100, range 0.208); 'price stays where it was' would score 0.136; colour right 0.493; typical miss of the close 9.0 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.130 (body 0.086, range 0.175); 'price stays where it was' would score 0.130; colour right 0.496; typical miss of the close 11.7 bp; chain ended on the right side 0.490 of 96 chains; n=1440
- 7d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.130; colour right 0.511; typical miss of the close 10.5 bp; chain ended on the right side 0.513 of 670 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 14.1 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.192 / 8.4; 3: 0.161 / 10.5; 4: 0.135 / 11.1; 5: 0.122 / 12.2; 6: 0.120 / 13.6; 7: 0.103 / 14.3; 8: 0.098 / 16.0; 9: 0.090 / 16.4; 10: 0.078 / 17.5; 11: 0.078 / 17.9; 12: 0.075 / 18.5; 13: 0.068 / 19.1; 14: 0.066 / 19.6; 15: 0.061 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 217411, probability skill vs chance 0.2252, widened contest next: False
  - now: threshold 0.8442, hit rate recent 0.9519 / long run 0.9421
    - 6h: 16 calls (65 a day), hit rate 0.938, chance 0.306, naive rule 0.535, lift 3.07x
    - 24h: 69 calls (69 a day), hit rate 0.971, chance 0.318, naive rule 0.532, lift 3.05x
    - 7d: 478 calls (68 a day), hit rate 0.944, chance 0.302, naive rule 0.524, lift 3.12x
    - 30d: 2009 calls (67 a day), hit rate 0.936, chance 0.304, naive rule 0.525, lift 3.08x
  - next: threshold 0.5938, hit rate recent 0.6158 / long run 0.6376
    - 6h: 9 calls (37 a day), hit rate 0.667, chance 0.306, lift 2.18x
    - 24h: 72 calls (72 a day), hit rate 0.611, chance 0.318, lift 1.92x
    - 7d: 428 calls (61 a day), hit rate 0.640, chance 0.302, lift 2.12x
    - 30d: 2870 calls (96 a day), hit rate 0.622, chance 0.304, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 537, 0.540; 0.40: 510, 0.562; 0.45: 461, 0.603; 0.50: 399, 0.659; 0.55: 345, 0.714; 0.60: 297, 0.761; 0.65: 246, 0.801; 0.70: 191, 0.840; 0.75: 142, 0.880; 0.80: 98, 0.918; 0.85: 52, 0.945; 0.90: 2, 0.949
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 613, 0.438; 0.35: 520, 0.478; 0.40: 431, 0.513; 0.45: 349, 0.544; 0.50: 261, 0.568; 0.55: 141, 0.603; 0.60: 38, 0.632; 0.65: 5, 0.714
- **K=5**: model 1798416000, labels learned 217409, probability skill vs chance 0.2277, widened contest next: True
  - now: threshold 0.6999, hit rate recent 0.793 / long run 0.8236
    - 6h: 16 calls (65 a day), hit rate 0.812, chance 0.191, naive rule 0.465, lift 4.25x
    - 24h: 61 calls (61 a day), hit rate 0.770, chance 0.201, naive rule 0.454, lift 3.84x
    - 7d: 389 calls (56 a day), hit rate 0.815, chance 0.190, naive rule 0.439, lift 4.29x
    - 30d: 1711 calls (57 a day), hit rate 0.826, chance 0.193, naive rule 0.440, lift 4.28x
  - next: threshold 0.4806, hit rate recent 0.5335 / long run 0.5123
    - 6h: 14 calls (57 a day), hit rate 0.500, chance 0.191, lift 2.61x
    - 24h: 76 calls (76 a day), hit rate 0.539, chance 0.201, lift 2.69x
    - 7d: 483 calls (69 a day), hit rate 0.528, chance 0.190, lift 2.78x
    - 30d: 2666 calls (89 a day), hit rate 0.488, chance 0.193, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.476; 0.40: 315, 0.530; 0.45: 253, 0.592; 0.50: 195, 0.649; 0.55: 146, 0.703; 0.60: 113, 0.745; 0.65: 84, 0.783; 0.70: 55, 0.831; 0.75: 25, 0.860; 0.80: 2, 0.964
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 359, 0.399; 0.35: 272, 0.434; 0.40: 180, 0.467; 0.45: 89, 0.499; 0.50: 26, 0.547; 0.55: 4, 0.488; 0.60: 0, 0.571
- **K=8**: model 1798761600, labels learned 217406, probability skill vs chance 0.2199, widened contest next: False
  - now: threshold 0.5889, hit rate recent 0.7052 / long run 0.7135
    - 6h: 14 calls (58 a day), hit rate 0.786, chance 0.137, naive rule 0.429, lift 5.73x
    - 24h: 59 calls (59 a day), hit rate 0.712, chance 0.134, naive rule 0.396, lift 5.33x
    - 7d: 390 calls (56 a day), hit rate 0.703, chance 0.126, naive rule 0.376, lift 5.58x
    - 30d: 1576 calls (53 a day), hit rate 0.718, chance 0.127, naive rule 0.377, lift 5.67x
  - next: threshold 0.3811, hit rate recent 0.4583 / long run 0.4293
    - 6h: 9 calls (37 a day), hit rate 0.556, chance 0.137, lift 4.05x
    - 24h: 66 calls (66 a day), hit rate 0.455, chance 0.134, lift 3.40x
    - 7d: 435 calls (62 a day), hit rate 0.437, chance 0.126, lift 3.47x
    - 30d: 1995 calls (67 a day), hit rate 0.408, chance 0.127, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 224, 0.470; 0.40: 166, 0.536; 0.45: 122, 0.590; 0.50: 90, 0.632; 0.55: 67, 0.679; 0.60: 47, 0.730; 0.65: 28, 0.757; 0.70: 11, 0.762; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.360; 0.35: 102, 0.393; 0.40: 36, 0.417; 0.45: 8, 0.452; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 217401, probability skill vs chance 0.1799, widened contest next: True
  - now: threshold 0.4722, hit rate recent 0.5765 / long run 0.5834
    - 6h: 9 calls (38 a day), hit rate 0.667, chance 0.090, naive rule 0.333, lift 7.42x
    - 24h: 52 calls (53 a day), hit rate 0.577, chance 0.078, naive rule 0.299, lift 7.41x
    - 7d: 366 calls (52 a day), hit rate 0.582, chance 0.078, naive rule 0.316, lift 7.47x
    - 30d: 1543 calls (51 a day), hit rate 0.576, chance 0.081, naive rule 0.324, lift 7.10x
  - next: threshold 0.3003, hit rate recent 0.295 / long run 0.3362
    - 6h: 16 calls (67 a day), hit rate 0.438, chance 0.090, lift 4.87x
    - 24h: 70 calls (71 a day), hit rate 0.271, chance 0.078, lift 3.48x
    - 7d: 447 calls (64 a day), hit rate 0.342, chance 0.078, lift 4.39x
    - 30d: 1714 calls (57 a day), hit rate 0.323, chance 0.081, lift 3.99x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.392; 0.35: 113, 0.464; 0.40: 82, 0.515; 0.45: 60, 0.559; 0.50: 42, 0.594; 0.55: 27, 0.621; 0.60: 13, 0.628; 0.65: 3, 0.653
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.318; 0.35: 22, 0.352; 0.40: 5, 0.365; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 10.684 | 6.06% | 0.917 | 0.467 | 0.244 | 0.576 | 0.276 |
| 6h | 15.117 | 1.54% | 0.911 | 0.492 | 0.248 | 0.549 | 0.246 |
| 24h | 17.438 | 3.43% | 0.903 | 0.494 | 0.249 | 0.527 | 0.585 |
| 7d | 17.041 | 2.55% | 0.900 | 0.500 | 0.250 | 0.510 | 0.508 |
| 30d | 23.916 | 3.45% | 0.900 | 0.500 | 0.250 | 0.514 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.373 | 10.762 | 10.874 | 10.755 | 10.942 | 10.867 | 10.741 | 10.631 | 10.699 | 10.684 |
| 6h | 15.353 | 15.193 | 15.243 | 15.222 | 15.467 | 15.149 | 15.200 | 15.047 | 15.115 | 15.117 |
| 24h | 18.058 | 17.530 | 17.520 | 17.510 | 17.595 | 17.701 | 17.470 | 17.419 | 17.429 | 17.438 |
| 7d | 17.486 | 17.187 | 17.150 | 17.068 | 17.432 | 17.313 | 17.034 | 17.019 | 17.015 | 17.041 |
| 30d | 24.770 | 24.164 | 24.154 | 23.949 | 24.524 | 24.417 | 23.906 | 23.857 | 23.874 | 23.916 |

## Next candle

- candle starting 2027-01-01 03:37 UTC, last close 1591.55
- P(up) 0.5422, return quantiles (bp): {'05': -6.651, '10': -4.671, '25': -2.581, '40': -0.506, '50': 0.356, '60': 1.3, '75': 2.646, '90': 4.711, '95': 6.767}
- changepoint probability 0.0373, regime age 85.0 min
- agent weights: empirical 0.011, ewma 0.136, garch 0.115, har 0.142, bocpd 0.049, hmm 0.064, online_qr 0.182, lgbm 0.302

## Learning log

- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.76, 7.99, 19.16], current probabilities: [0.95, 0.048, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2027-01-01 03:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.444, 'l_abs': 0.694, 'l_hi': 0.735, 'l_lo': 0.698, 'b05': 0.75, 'b25': 0.646, 'b75': 0.688, 'b95': 0.763}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.437, 1.596, 1.846, 1.871, 2.138, 2.361, 2.479, 2.688, 2.896, 3.043, 3.382, 3.598, 3.668, 4.289]}
- calibration offsets (in sigma): {'05': 0.018, '10': 0.066, '25': 0.0, '40': 0.074, '50': 0.07, '60': 0.066, '75': 0.01, '90': -0.086, '95': -0.048}
