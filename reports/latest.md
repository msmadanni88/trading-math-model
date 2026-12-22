# ETH-USD 60s candle generator - report

- generated: 2026-12-22 04:31 UTC
- last closed candle: 2026-12-22 04:31 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.494 (664) [0.479, 0.509] | 0.496 (2869) [0.484, 0.508] | 0.510 (10638) [0.502, 0.519] | 0.510 (7666) [0.500, 0.520] | 0.556 (18) | 0.500 | flat +0.010 (noise 0.027) |
| colour_clear | 0.541 (772) | 0.545 (5173) [0.536, 0.552] | 0.546 (23115) [0.540, 0.551] | 0.531 (86869) [0.527, 0.535] | 0.544 (62631) [0.541, 0.548] | 0.540 (150) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.620 (113) | 0.606 (861) [0.594, 0.622] | 0.578 (4340) [0.567, 0.590] | 0.583 (11570) [0.576, 0.591] | 0.583 (11570) [0.576, 0.591] | 0.438 (32) | 0.500 | flat +0.015 (noise 0.023) |
| colour_next | 0.529 (1435) | 0.533 (9911) [0.528, 0.539] | 0.533 (42904) [0.529, 0.537] | 0.522 (158693) [0.519, 0.525] | 0.531 (114344) [0.528, 0.533] | 0.515 (268) | 0.500 | flat +0.007 (noise 0.007) |
| colour_path | 0.504 (20090) | 0.502 (138677) [0.498, 0.505] | 0.502 (600579) [0.501, 0.503] | 0.501 (2221625) [0.501, 0.502] | 0.502 (1600739) [0.501, 0.503] | 0.511 (3752) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.500 (10) | 0.588 (216) [0.554, 0.622] | 0.592 (1178) [0.567, 0.617] | 0.612 (3075) [0.597, 0.625] | 0.612 (3075) [0.597, 0.625] | 0.500 (6) | 0.500 | flat -0.034 (noise 0.044) |
| reversal_k13_next | 0.300 (50) | 0.364 (341) [0.330, 0.401] | 0.323 (1671) [0.304, 0.342] | 0.317 (7025) [0.309, 0.326] | 0.325 (4920) [0.316, 0.335] | 0.200 (10) | 0.079 | flat +0.068 (noise 0.035) |
| reversal_k13_now | 0.653 (49) | 0.639 (316) [0.603, 0.678] | 0.593 (1512) [0.570, 0.617] | 0.579 (5688) [0.568, 0.590] | 0.578 (4216) [0.565, 0.592] | 0.600 (10) | 0.079 | flat +0.049 (noise 0.038) |
| reversal_k3_next | 0.613 (137) | 0.633 (766) [0.612, 0.655] | 0.618 (3279) [0.606, 0.632] | 0.599 (10171) [0.591, 0.606] | 0.602 (7731) [0.593, 0.611] | 0.667 (18) | 0.297 | flat +0.041 (noise 0.025) |
| reversal_k3_now | 0.967 (60) | 0.936 (404) [0.918, 0.951] | 0.937 (1923) [0.927, 0.946] | 0.936 (6555) [0.931, 0.941] | 0.933 (4792) [0.928, 0.939] | 0.944 (18) | 0.296 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.436 (197) | 0.496 (905) [0.468, 0.525] | 0.485 (2525) [0.469, 0.502] | 0.486 (8560) [0.476, 0.495] | 0.483 (6570) [0.472, 0.494] | 0.324 (37) | 0.189 | flat +0.044 (noise 0.027) |
| reversal_k5_now | 0.812 (64) | 0.847 (391) [0.810, 0.882] | 0.831 (1710) [0.815, 0.848] | 0.820 (6128) [0.812, 0.829] | 0.814 (4517) [0.804, 0.824] | 0.833 (12) | 0.189 | flat +0.021 (noise 0.031) |
| reversal_k8_next | 0.395 (43) | 0.450 (402) [0.427, 0.475] | 0.406 (2086) [0.387, 0.424] | 0.400 (8397) [0.391, 0.408] | 0.401 (6291) [0.391, 0.411] | 0.429 (14) | 0.122 | up +0.082 (noise 0.032) |
| reversal_k8_now | 0.792 (48) | 0.792 (318) [0.755, 0.830] | 0.721 (1594) [0.700, 0.743] | 0.702 (5862) [0.691, 0.713] | 0.697 (4275) [0.685, 0.710] | 0.800 (10) | 0.123 | up +0.098 (noise 0.033) |
| overall | 0.508 (22269) | 0.507 (153095) [0.503, 0.510] | 0.507 (662652) [0.505, 0.508] | 0.505 (2449342) [0.504, 0.506] | 0.506 (1766061) [0.505, 0.507] | 0.513 (4167) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07312, 0.1111] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5341, 'levels': [{'threshold': 0.07312, 'calls_per_day': 142.6, 'win_rate': 0.5921}, {'threshold': 0.1111, 'calls_per_day': 35.3, 'win_rate': 0.5697}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5326}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14968 | 0.374 | 0.533 (14767) | 0.570 (1980) | 0.778 (2545) |
| volatility: normal | 14967 | 0.383 | 0.530 (14913) | 0.595 (1470) | 0.785 (2336) |
| volatility: wild | 14967 | 0.389 | 0.533 (14929) | 0.570 (1146) | 0.780 (2101) |
| session: Asia 00-08 | 15151 | 0.381 | 0.528 (15086) | 0.574 (1584) | 0.787 (2316) |
| session: Europe 08-13 | 9300 | 0.384 | 0.539 (9266) | 0.596 (1007) | 0.776 (1499) |
| session: US 13-21 | 14871 | 0.385 | 0.536 (14696) | 0.592 (1410) | 0.770 (2317) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5561) | 0.526 (595) | 0.802 (850) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.388 | 0.365 | 0.277 | 0.277 | 0.542 | 0.256 | 0.520 | 1.341 |
| 6h | 360 | 0.370 | 0.363 | 0.286 | 0.325 | 0.513 | 0.251 | 0.489 | 1.140 |
| 24h | 1440 | 0.375 | 0.369 | 0.280 | 0.320 | 0.528 | 0.262 | 0.488 | 1.142 |
| 7d | 10080 | 0.379 | 0.374 | 0.297 | 0.333 | 0.533 | 0.266 | 0.491 | 1.227 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.533 | 0.265 | 0.499 | 1.218 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.388 / 0.542 / 0.883; 2: 0.398 / 0.525 / 0.917; 3: 0.388 / 0.542 / 0.950; 4: 0.383 / 0.525 / 0.950; 5: 0.353 / 0.407 / 0.950; 6: 0.384 / 0.525 / 0.967; 7: 0.379 / 0.508 / 0.967; 8: 0.386 / 0.525 / 0.967; 9: 0.400 / 0.559 / 0.967; 10: 0.425 / 0.644 / 0.967; 11: 0.378 / 0.542 / 0.967; 12: 0.399 / 0.559 / 0.983; 13: 0.366 / 0.458 / 0.967; 14: 0.378 / 0.441 / 0.983; 15: 0.400 / 0.610 / 0.967
- 6h: 1: 0.370 / 0.513 / 0.858; 2: 0.361 / 0.496 / 0.906; 3: 0.365 / 0.510 / 0.881; 4: 0.351 / 0.479 / 0.875; 5: 0.363 / 0.487 / 0.892; 6: 0.367 / 0.532 / 0.875; 7: 0.363 / 0.504 / 0.889; 8: 0.363 / 0.499 / 0.872; 9: 0.374 / 0.543 / 0.861; 10: 0.370 / 0.535 / 0.844; 11: 0.362 / 0.510 / 0.869; 12: 0.359 / 0.510 / 0.869; 13: 0.350 / 0.487 / 0.839; 14: 0.358 / 0.459 / 0.844; 15: 0.363 / 0.557 / 0.839
- 24h: 1: 0.375 / 0.528 / 0.868; 2: 0.358 / 0.485 / 0.902; 3: 0.366 / 0.517 / 0.897; 4: 0.355 / 0.477 / 0.896; 5: 0.360 / 0.499 / 0.895; 6: 0.361 / 0.506 / 0.896; 7: 0.363 / 0.508 / 0.892; 8: 0.361 / 0.513 / 0.890; 9: 0.360 / 0.513 / 0.886; 10: 0.361 / 0.515 / 0.885; 11: 0.358 / 0.500 / 0.884; 12: 0.359 / 0.514 / 0.884; 13: 0.353 / 0.497 / 0.881; 14: 0.363 / 0.512 / 0.882; 15: 0.361 / 0.520 / 0.884
- 7d: 1: 0.379 / 0.533 / 0.892; 2: 0.366 / 0.504 / 0.922; 3: 0.365 / 0.498 / 0.899; 4: 0.361 / 0.494 / 0.911; 5: 0.364 / 0.500 / 0.898; 6: 0.363 / 0.498 / 0.893; 7: 0.362 / 0.505 / 0.915; 8: 0.363 / 0.506 / 0.914; 9: 0.362 / 0.506 / 0.893; 10: 0.363 / 0.507 / 0.909; 11: 0.360 / 0.498 / 0.914; 12: 0.362 / 0.507 / 0.899; 13: 0.361 / 0.503 / 0.899; 14: 0.360 / 0.497 / 0.894; 15: 0.361 / 0.497 / 0.893
- 30d: 1: 0.382 / 0.533 / 0.895; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.507 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.365 / 0.504 / 0.900; 11: 0.365 / 0.505 / 0.900; 12: 0.365 / 0.504 / 0.900; 13: 0.364 / 0.502 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.108 (body 0.079, range 0.136); 'price stays where it was' would score 0.134; colour right 0.525; typical miss of the close 10.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.105 (body 0.067, range 0.143); 'price stays where it was' would score 0.116; colour right 0.482; typical miss of the close 12.0 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.122 (body 0.083, range 0.162); 'price stays where it was' would score 0.134; colour right 0.492; typical miss of the close 12.5 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.123 (body 0.080, range 0.165); 'price stays where it was' would score 0.134; colour right 0.501; typical miss of the close 13.9 bp; chain ended on the right side 0.492 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.501; typical miss of the close 14.3 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.7; 2: 0.196 / 8.7; 3: 0.162 / 10.9; 4: 0.128 / 11.7; 5: 0.116 / 12.3; 6: 0.120 / 13.9; 7: 0.106 / 14.5; 8: 0.099 / 16.0; 9: 0.090 / 16.6; 10: 0.079 / 18.0; 11: 0.082 / 17.9; 12: 0.076 / 18.5; 13: 0.072 / 18.9; 14: 0.068 / 19.7; 15: 0.063 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 203065, probability skill vs chance 0.2519, widened contest next: False
  - now: threshold 0.8451, hit rate recent 0.9576 / long run 0.9407
    - 6h: 20 calls (81 a day), hit rate 0.950, chance 0.292, naive rule 0.502, lift 3.26x
    - 24h: 69 calls (69 a day), hit rate 0.957, chance 0.304, naive rule 0.519, lift 3.14x
    - 7d: 410 calls (59 a day), hit rate 0.934, chance 0.316, naive rule 0.550, lift 2.95x
    - 30d: 1928 calls (64 a day), hit rate 0.937, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5623, hit rate recent 0.6233 / long run 0.6252
    - 6h: 25 calls (101 a day), hit rate 0.640, chance 0.292, lift 2.20x
    - 24h: 136 calls (136 a day), hit rate 0.603, chance 0.304, lift 1.98x
    - 7d: 764 calls (109 a day), hit rate 0.630, chance 0.316, lift 1.99x
    - 30d: 3266 calls (109 a day), hit rate 0.618, chance 0.304, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 535, 0.542; 0.40: 507, 0.565; 0.45: 456, 0.612; 0.50: 396, 0.666; 0.55: 345, 0.717; 0.60: 297, 0.762; 0.65: 245, 0.800; 0.70: 192, 0.840; 0.75: 145, 0.877; 0.80: 99, 0.914; 0.85: 45, 0.950; 0.90: 2, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.442; 0.35: 508, 0.484; 0.40: 412, 0.524; 0.45: 330, 0.557; 0.50: 238, 0.579; 0.55: 115, 0.614; 0.60: 26, 0.630; 0.65: 3, 0.700
- **K=5**: model 1797552000, labels learned 203063, probability skill vs chance 0.2328, widened contest next: True
  - now: threshold 0.6957, hit rate recent 0.838 / long run 0.8347
    - 6h: 15 calls (61 a day), hit rate 0.867, chance 0.178, naive rule 0.366, lift 4.86x
    - 24h: 65 calls (65 a day), hit rate 0.815, chance 0.195, naive rule 0.431, lift 4.17x
    - 7d: 392 calls (56 a day), hit rate 0.842, chance 0.205, naive rule 0.471, lift 4.10x
    - 30d: 1709 calls (57 a day), hit rate 0.830, chance 0.194, naive rule 0.440, lift 4.27x
  - next: threshold 0.4182, hit rate recent 0.3732 / long run 0.4715
    - 6h: 50 calls (204 a day), hit rate 0.340, chance 0.178, lift 1.91x
    - 24h: 199 calls (200 a day), hit rate 0.407, chance 0.195, lift 2.08x
    - 7d: 921 calls (132 a day), hit rate 0.486, chance 0.205, lift 2.37x
    - 30d: 2557 calls (85 a day), hit rate 0.483, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.438; 0.35: 379, 0.476; 0.40: 313, 0.538; 0.45: 251, 0.598; 0.50: 194, 0.650; 0.55: 147, 0.702; 0.60: 115, 0.743; 0.65: 86, 0.783; 0.70: 56, 0.835; 0.75: 24, 0.866; 0.80: 2, 0.920
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 349, 0.402; 0.35: 264, 0.439; 0.40: 169, 0.473; 0.45: 73, 0.501; 0.50: 19, 0.543; 0.55: 4, 0.467; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 203060, probability skill vs chance 0.2265, widened contest next: False
  - now: threshold 0.5679, hit rate recent 0.8223 / long run 0.7421
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.111, naive rule 0.308, lift 7.48x
    - 24h: 48 calls (48 a day), hit rate 0.812, chance 0.121, naive rule 0.366, lift 6.70x
    - 7d: 318 calls (45 a day), hit rate 0.789, chance 0.137, naive rule 0.419, lift 5.77x
    - 30d: 1592 calls (53 a day), hit rate 0.723, chance 0.127, naive rule 0.377, lift 5.68x
  - next: threshold 0.3781, hit rate recent 0.4463 / long run 0.4184
    - 6h: 17 calls (70 a day), hit rate 0.471, chance 0.111, lift 4.22x
    - 24h: 51 calls (51 a day), hit rate 0.412, chance 0.121, lift 3.39x
    - 7d: 396 calls (57 a day), hit rate 0.447, chance 0.137, lift 3.27x
    - 30d: 2089 calls (70 a day), hit rate 0.406, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.417; 0.35: 226, 0.471; 0.40: 168, 0.534; 0.45: 123, 0.590; 0.50: 91, 0.636; 0.55: 69, 0.680; 0.60: 48, 0.731; 0.65: 28, 0.767; 0.70: 11, 0.788; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 173, 0.362; 0.35: 95, 0.398; 0.40: 35, 0.419; 0.45: 10, 0.477; 0.50: 2, 0.521; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 203055, probability skill vs chance 0.2182, widened contest next: False
  - now: threshold 0.4476, hit rate recent 0.668 / long run 0.6051
    - 6h: 12 calls (50 a day), hit rate 0.667, chance 0.087, naive rule 0.309, lift 7.67x
    - 24h: 50 calls (51 a day), hit rate 0.660, chance 0.085, naive rule 0.335, lift 7.77x
    - 7d: 319 calls (46 a day), hit rate 0.633, chance 0.092, naive rule 0.384, lift 6.86x
    - 30d: 1509 calls (50 a day), hit rate 0.593, chance 0.083, naive rule 0.330, lift 7.15x
  - next: threshold 0.3127, hit rate recent 0.3369 / long run 0.3285
    - 6h: 13 calls (54 a day), hit rate 0.231, chance 0.087, lift 2.65x
    - 24h: 55 calls (56 a day), hit rate 0.309, chance 0.085, lift 3.64x
    - 7d: 344 calls (49 a day), hit rate 0.352, chance 0.092, lift 3.81x
    - 30d: 1672 calls (56 a day), hit rate 0.322, chance 0.083, lift 3.89x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.472; 0.40: 80, 0.530; 0.45: 59, 0.570; 0.50: 41, 0.605; 0.55: 26, 0.645; 0.60: 12, 0.659; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.316; 0.35: 22, 0.358; 0.40: 5, 0.390; 0.45: 1, 0.440

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.332 | 0.33% | 0.900 | 0.567 | 0.250 | 0.492 | 0.240 |
| 6h | 18.792 | 0.85% | 0.903 | 0.511 | 0.251 | 0.465 | 0.405 |
| 24h | 20.061 | 2.09% | 0.895 | 0.507 | 0.250 | 0.504 | 0.477 |
| 7d | 22.929 | 3.04% | 0.900 | 0.500 | 0.250 | 0.513 | 0.507 |
| 30d | 24.569 | 3.77% | 0.900 | 0.500 | 0.250 | 0.515 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.387 | 16.272 | 16.339 | 16.230 | 16.583 | 16.419 | 16.329 | 16.236 | 16.246 | 16.332 |
| 6h | 18.953 | 18.890 | 18.897 | 18.714 | 19.296 | 19.033 | 18.797 | 18.757 | 18.741 | 18.792 |
| 24h | 20.490 | 20.325 | 20.275 | 20.111 | 20.592 | 20.241 | 20.031 | 20.002 | 20.017 | 20.061 |
| 7d | 23.648 | 23.229 | 23.220 | 22.971 | 23.685 | 23.304 | 22.919 | 22.826 | 22.885 | 22.929 |
| 30d | 25.532 | 24.849 | 24.805 | 24.602 | 25.217 | 25.084 | 24.552 | 24.502 | 24.525 | 24.569 |

## Next candle

- candle starting 2026-12-22 04:31 UTC, last close 1497.43
- P(up) 0.5403, return quantiles (bp): {'05': -14.422, '10': -10.057, '25': -4.247, '40': -1.093, '50': 0.718, '60': 2.383, '75': 5.31, '90': 10.121, '95': 13.015}
- changepoint probability 0.1608, regime age 64.9 min
- agent weights: empirical 0.032, ewma 0.065, garch 0.086, har 0.205, bocpd 0.008, hmm 0.071, online_qr 0.211, lgbm 0.321

## Learning log

- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.37, 12.05, 53.52], current probabilities: [0.231, 0.762, 0.007]
- live generator: {'versions': 60, 'latest_effective': '2026-12-22 04:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.589, 'l_abs': 0.748, 'l_hi': 0.791, 'l_lo': 0.736, 'b05': 0.788, 'b25': 0.681, 'b75': 0.79, 'b95': 0.771}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.2, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4], [1.4, 1.4], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.484, 2.094, 2.522, 2.883, 3.228, 3.564, 4.054, 4.667, 5.235, 5.501, 5.874, 6.504, 6.629, 7.015]}
- calibration offsets (in sigma): {'05': 0.005, '10': 0.02, '25': 0.045, '40': 0.02, '50': 0.02, '60': -0.0, '75': -0.025, '90': -0.03, '95': -0.015}
