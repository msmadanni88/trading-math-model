# ETH-USD 60s candle generator - report

- generated: 2026-12-22 23:50 UTC
- last closed candle: 2026-12-22 23:50 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.494 (664) [0.479, 0.509] | 0.496 (2869) [0.484, 0.508] | 0.510 (10638) [0.502, 0.519] | 0.510 (7666) [0.500, 0.520] | 0.516 (95) | 0.500 | flat +0.010 (noise 0.027) |
| colour_clear | 0.541 (772) | 0.545 (5173) [0.536, 0.552] | 0.546 (23115) [0.540, 0.551] | 0.531 (86869) [0.527, 0.535] | 0.544 (62631) [0.541, 0.548] | 0.535 (785) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.620 (113) | 0.606 (861) [0.594, 0.622] | 0.578 (4340) [0.567, 0.590] | 0.583 (11570) [0.576, 0.591] | 0.583 (11570) [0.576, 0.591] | 0.568 (148) | 0.500 | flat +0.015 (noise 0.023) |
| colour_next | 0.529 (1435) | 0.533 (9911) [0.528, 0.539] | 0.533 (42904) [0.529, 0.537] | 0.522 (158693) [0.519, 0.525] | 0.531 (114344) [0.528, 0.533] | 0.524 (1422) | 0.500 | flat +0.007 (noise 0.007) |
| colour_path | 0.504 (20090) | 0.502 (138677) [0.498, 0.505] | 0.502 (600579) [0.501, 0.503] | 0.501 (2221625) [0.501, 0.502] | 0.502 (1600739) [0.501, 0.503] | 0.496 (19908) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.500 (10) | 0.588 (216) [0.554, 0.622] | 0.592 (1178) [0.567, 0.617] | 0.612 (3075) [0.597, 0.625] | 0.612 (3075) [0.597, 0.625] | 0.579 (19) | 0.500 | flat -0.034 (noise 0.044) |
| reversal_k13_next | 0.300 (50) | 0.364 (341) [0.330, 0.401] | 0.323 (1671) [0.304, 0.342] | 0.317 (7025) [0.309, 0.326] | 0.325 (4920) [0.316, 0.335] | 0.242 (62) | 0.079 | flat +0.068 (noise 0.035) |
| reversal_k13_now | 0.653 (49) | 0.639 (316) [0.603, 0.678] | 0.593 (1512) [0.570, 0.617] | 0.579 (5688) [0.568, 0.590] | 0.578 (4216) [0.565, 0.592] | 0.491 (59) | 0.079 | flat +0.049 (noise 0.038) |
| reversal_k3_next | 0.613 (137) | 0.633 (766) [0.612, 0.655] | 0.618 (3279) [0.606, 0.632] | 0.599 (10171) [0.591, 0.606] | 0.602 (7731) [0.593, 0.611] | 0.590 (117) | 0.297 | flat +0.041 (noise 0.025) |
| reversal_k3_now | 0.967 (60) | 0.936 (404) [0.918, 0.951] | 0.937 (1923) [0.927, 0.946] | 0.936 (6555) [0.931, 0.941] | 0.933 (4792) [0.928, 0.939] | 0.885 (61) | 0.296 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.436 (197) | 0.496 (905) [0.468, 0.525] | 0.485 (2525) [0.469, 0.502] | 0.486 (8560) [0.476, 0.495] | 0.483 (6570) [0.472, 0.494] | 0.431 (137) | 0.189 | flat +0.044 (noise 0.027) |
| reversal_k5_now | 0.812 (64) | 0.847 (391) [0.810, 0.882] | 0.831 (1710) [0.815, 0.848] | 0.820 (6128) [0.812, 0.829] | 0.814 (4517) [0.804, 0.824] | 0.768 (56) | 0.189 | flat +0.021 (noise 0.031) |
| reversal_k8_next | 0.395 (43) | 0.450 (402) [0.427, 0.475] | 0.406 (2086) [0.387, 0.424] | 0.400 (8397) [0.391, 0.408] | 0.401 (6291) [0.391, 0.411] | 0.406 (64) | 0.122 | up +0.082 (noise 0.032) |
| reversal_k8_now | 0.792 (48) | 0.792 (318) [0.755, 0.830] | 0.721 (1594) [0.700, 0.743] | 0.702 (5862) [0.691, 0.713] | 0.697 (4275) [0.685, 0.710] | 0.596 (52) | 0.123 | up +0.098 (noise 0.033) |
| overall | 0.508 (22269) | 0.507 (153095) [0.503, 0.510] | 0.507 (662652) [0.505, 0.508] | 0.505 (2449342) [0.504, 0.506] | 0.506 (1766061) [0.505, 0.507] | 0.499 (22033) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07349, 0.1098] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.07349, 'calls_per_day': 144.5, 'win_rate': 0.585}, {'threshold': 0.1098, 'calls_per_day': 35.0, 'win_rate': 0.5823}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5324}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15354 | 0.375 | 0.533 (15153) | 0.572 (2008) | 0.775 (2615) |
| volatility: normal | 15353 | 0.383 | 0.530 (15296) | 0.593 (1514) | 0.781 (2397) |
| volatility: wild | 15354 | 0.389 | 0.533 (15314) | 0.571 (1190) | 0.776 (2148) |
| session: Asia 00-08 | 15360 | 0.381 | 0.528 (15294) | 0.574 (1604) | 0.784 (2349) |
| session: Europe 08-13 | 9600 | 0.384 | 0.539 (9562) | 0.595 (1044) | 0.771 (1548) |
| session: US 13-21 | 15351 | 0.385 | 0.536 (15176) | 0.594 (1456) | 0.770 (2402) |
| session: late 21-24 | 5750 | 0.375 | 0.520 (5731) | 0.528 (608) | 0.794 (861) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.381 | 0.351 | 0.314 | 0.314 | 0.550 | 0.259 | 0.502 | 1.447 |
| 6h | 360 | 0.391 | 0.382 | 0.309 | 0.329 | 0.514 | 0.271 | 0.511 | 1.587 |
| 24h | 1440 | 0.382 | 0.374 | 0.292 | 0.323 | 0.524 | 0.263 | 0.501 | 1.203 |
| 7d | 10080 | 0.378 | 0.373 | 0.296 | 0.330 | 0.532 | 0.266 | 0.490 | 1.213 |
| 30d | 43200 | 0.383 | 0.377 | 0.297 | 0.333 | 0.532 | 0.266 | 0.500 | 1.219 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.381 / 0.550 / 0.900; 2: 0.399 / 0.500 / 1.000; 3: 0.391 / 0.500 / 1.000; 4: 0.407 / 0.550 / 0.983; 5: 0.357 / 0.383 / 1.000; 6: 0.441 / 0.617 / 0.983; 7: 0.350 / 0.433 / 0.967; 8: 0.404 / 0.483 / 0.967; 9: 0.419 / 0.600 / 0.950; 10: 0.367 / 0.400 / 0.933; 11: 0.362 / 0.467 / 0.933; 12: 0.360 / 0.450 / 0.983; 13: 0.407 / 0.500 / 0.933; 14: 0.383 / 0.483 / 0.950; 15: 0.436 / 0.650 / 0.967
- 6h: 1: 0.391 / 0.514 / 0.886; 2: 0.378 / 0.506 / 0.908; 3: 0.384 / 0.531 / 0.903; 4: 0.371 / 0.456 / 0.886; 5: 0.373 / 0.481 / 0.869; 6: 0.371 / 0.467 / 0.867; 7: 0.381 / 0.522 / 0.833; 8: 0.379 / 0.497 / 0.817; 9: 0.381 / 0.528 / 0.817; 10: 0.359 / 0.461 / 0.800; 11: 0.375 / 0.494 / 0.800; 12: 0.365 / 0.489 / 0.811; 13: 0.372 / 0.492 / 0.764; 14: 0.364 / 0.494 / 0.772; 15: 0.365 / 0.511 / 0.783
- 24h: 1: 0.382 / 0.524 / 0.892; 2: 0.369 / 0.494 / 0.895; 3: 0.373 / 0.513 / 0.895; 4: 0.362 / 0.483 / 0.898; 5: 0.367 / 0.484 / 0.899; 6: 0.369 / 0.499 / 0.894; 7: 0.368 / 0.501 / 0.889; 8: 0.370 / 0.499 / 0.885; 9: 0.368 / 0.494 / 0.884; 10: 0.366 / 0.493 / 0.881; 11: 0.366 / 0.505 / 0.883; 12: 0.363 / 0.498 / 0.885; 13: 0.365 / 0.498 / 0.871; 14: 0.361 / 0.493 / 0.873; 15: 0.362 / 0.499 / 0.874
- 7d: 1: 0.378 / 0.532 / 0.893; 2: 0.364 / 0.501 / 0.919; 3: 0.364 / 0.502 / 0.902; 4: 0.360 / 0.490 / 0.900; 5: 0.364 / 0.498 / 0.920; 6: 0.362 / 0.494 / 0.942; 7: 0.361 / 0.503 / 0.903; 8: 0.362 / 0.502 / 0.902; 9: 0.361 / 0.504 / 0.940; 10: 0.361 / 0.502 / 0.897; 11: 0.360 / 0.498 / 0.902; 12: 0.361 / 0.506 / 0.894; 13: 0.360 / 0.503 / 0.897; 14: 0.359 / 0.497 / 0.920; 15: 0.360 / 0.496 / 0.923
- 30d: 1: 0.383 / 0.532 / 0.895; 2: 0.368 / 0.496 / 0.900; 3: 0.371 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.503 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.502 / 0.899; 14: 0.364 / 0.501 / 0.900; 15: 0.365 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.150 (body 0.119, range 0.180); 'price stays where it was' would score 0.157; colour right 0.483; typical miss of the close 25.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.137 (body 0.101, range 0.173); 'price stays where it was' would score 0.134; colour right 0.517; typical miss of the close 18.5 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.124 (body 0.083, range 0.165); 'price stays where it was' would score 0.134; colour right 0.497; typical miss of the close 15.1 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.165); 'price stays where it was' would score 0.135; colour right 0.498; typical miss of the close 13.8 bp; chain ended on the right side 0.498 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.4 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.7; 2: 0.195 / 8.7; 3: 0.163 / 11.0; 4: 0.128 / 11.8; 5: 0.116 / 12.5; 6: 0.120 / 14.1; 7: 0.105 / 14.6; 8: 0.099 / 16.2; 9: 0.090 / 16.7; 10: 0.080 / 18.1; 11: 0.081 / 18.1; 12: 0.076 / 18.8; 13: 0.072 / 19.0; 14: 0.067 / 19.8; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 204224, probability skill vs chance 0.2433, widened contest next: False
  - now: threshold 0.846, hit rate recent 0.9076 / long run 0.9352
    - 6h: 9 calls (37 a day), hit rate 0.889, chance 0.282, naive rule 0.488, lift 3.16x
    - 24h: 61 calls (61 a day), hit rate 0.885, chance 0.291, naive rule 0.502, lift 3.05x
    - 7d: 405 calls (58 a day), hit rate 0.931, chance 0.315, naive rule 0.551, lift 2.95x
    - 30d: 1925 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.525, lift 3.08x
  - next: threshold 0.5646, hit rate recent 0.5988 / long run 0.618
    - 6h: 22 calls (89 a day), hit rate 0.591, chance 0.282, lift 2.10x
    - 24h: 118 calls (118 a day), hit rate 0.593, chance 0.291, lift 2.04x
    - 7d: 771 calls (110 a day), hit rate 0.624, chance 0.315, lift 1.98x
    - 30d: 3227 calls (108 a day), hit rate 0.615, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.541; 0.40: 508, 0.564; 0.45: 458, 0.609; 0.50: 398, 0.664; 0.55: 346, 0.716; 0.60: 298, 0.760; 0.65: 246, 0.799; 0.70: 193, 0.839; 0.75: 146, 0.875; 0.80: 99, 0.913; 0.85: 46, 0.947; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 510, 0.484; 0.40: 415, 0.522; 0.45: 332, 0.555; 0.50: 240, 0.576; 0.55: 117, 0.611; 0.60: 27, 0.626; 0.65: 3, 0.691
- **K=5**: model 1797552000, labels learned 204222, probability skill vs chance 0.2256, widened contest next: False
  - now: threshold 0.6976, hit rate recent 0.8002 / long run 0.8288
    - 6h: 8 calls (33 a day), hit rate 0.875, chance 0.180, naive rule 0.402, lift 4.86x
    - 24h: 56 calls (56 a day), hit rate 0.768, chance 0.191, naive rule 0.421, lift 4.02x
    - 7d: 398 calls (57 a day), hit rate 0.827, chance 0.205, naive rule 0.473, lift 4.02x
    - 30d: 1708 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.439, lift 4.27x
  - next: threshold 0.4592, hit rate recent 0.4771 / long run 0.4717
    - 6h: 20 calls (82 a day), hit rate 0.550, chance 0.180, lift 3.06x
    - 24h: 138 calls (139 a day), hit rate 0.428, chance 0.191, lift 2.24x
    - 7d: 930 calls (133 a day), hit rate 0.480, chance 0.205, lift 2.33x
    - 30d: 2626 calls (88 a day), hit rate 0.480, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.437; 0.35: 379, 0.474; 0.40: 313, 0.536; 0.45: 252, 0.596; 0.50: 194, 0.649; 0.55: 147, 0.701; 0.60: 115, 0.741; 0.65: 85, 0.780; 0.70: 56, 0.833; 0.75: 24, 0.861; 0.80: 2, 0.935
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 350, 0.401; 0.35: 265, 0.436; 0.40: 170, 0.470; 0.45: 75, 0.499; 0.50: 19, 0.539; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 204219, probability skill vs chance 0.2142, widened contest next: True
  - now: threshold 0.5666, hit rate recent 0.6877 / long run 0.729
    - 6h: 8 calls (33 a day), hit rate 0.500, chance 0.113, naive rule 0.328, lift 4.43x
    - 24h: 52 calls (52 a day), hit rate 0.596, chance 0.113, naive rule 0.327, lift 5.28x
    - 7d: 317 calls (45 a day), hit rate 0.763, chance 0.135, naive rule 0.415, lift 5.65x
    - 30d: 1586 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.375, lift 5.68x
  - next: threshold 0.3781, hit rate recent 0.4326 / long run 0.4171
    - 6h: 15 calls (62 a day), hit rate 0.533, chance 0.113, lift 4.73x
    - 24h: 65 calls (65 a day), hit rate 0.415, chance 0.113, lift 3.68x
    - 7d: 364 calls (52 a day), hit rate 0.445, chance 0.135, lift 3.29x
    - 30d: 2075 calls (69 a day), hit rate 0.403, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.414; 0.35: 226, 0.469; 0.40: 168, 0.533; 0.45: 123, 0.588; 0.50: 91, 0.632; 0.55: 69, 0.676; 0.60: 48, 0.730; 0.65: 28, 0.768; 0.70: 11, 0.788; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 174, 0.360; 0.35: 96, 0.395; 0.40: 35, 0.413; 0.45: 10, 0.475; 0.50: 2, 0.543
- **K=13**: model 1796515200, labels learned 204214, probability skill vs chance 0.1977, widened contest next: True
  - now: threshold 0.4444, hit rate recent 0.5552 / long run 0.5945
    - 6h: 12 calls (50 a day), hit rate 0.333, chance 0.058, naive rule 0.206, lift 5.75x
    - 24h: 59 calls (60 a day), hit rate 0.492, chance 0.073, naive rule 0.281, lift 6.70x
    - 7d: 336 calls (48 a day), hit rate 0.604, chance 0.090, naive rule 0.378, lift 6.69x
    - 30d: 1519 calls (51 a day), hit rate 0.589, chance 0.083, naive rule 0.328, lift 7.14x
  - next: threshold 0.3098, hit rate recent 0.2799 / long run 0.3219
    - 6h: 17 calls (71 a day), hit rate 0.176, chance 0.058, lift 3.04x
    - 24h: 63 calls (64 a day), hit rate 0.254, chance 0.073, lift 3.46x
    - 7d: 355 calls (51 a day), hit rate 0.341, chance 0.090, lift 3.77x
    - 30d: 1689 calls (56 a day), hit rate 0.317, chance 0.083, lift 3.84x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.403; 0.35: 115, 0.468; 0.40: 80, 0.525; 0.45: 59, 0.566; 0.50: 41, 0.606; 0.55: 26, 0.645; 0.60: 12, 0.664; 0.65: 3, 0.683; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.312; 0.35: 22, 0.350; 0.40: 5, 0.374; 0.45: 1, 0.407

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 34.829 | 0.70% | 0.900 | 0.533 | 0.256 | 0.467 | 0.270 |
| 6h | 35.881 | 7.10% | 0.897 | 0.494 | 0.251 | 0.503 | 0.549 |
| 24h | 25.511 | 3.48% | 0.901 | 0.496 | 0.250 | 0.504 | 0.558 |
| 7d | 23.068 | 3.28% | 0.901 | 0.500 | 0.250 | 0.513 | 0.521 |
| 30d | 24.773 | 3.80% | 0.900 | 0.500 | 0.250 | 0.514 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 35.075 | 34.105 | 35.175 | 34.095 | 34.493 | 34.882 | 34.450 | 34.097 | 34.114 | 34.829 |
| 6h | 38.622 | 36.007 | 36.782 | 36.043 | 36.509 | 36.753 | 35.941 | 36.001 | 35.906 | 35.881 |
| 24h | 26.430 | 25.680 | 25.852 | 25.565 | 26.072 | 25.941 | 25.515 | 25.508 | 25.487 | 25.511 |
| 7d | 23.850 | 23.357 | 23.378 | 23.116 | 23.805 | 23.450 | 23.068 | 22.977 | 23.031 | 23.068 |
| 30d | 25.751 | 25.050 | 25.014 | 24.808 | 25.416 | 25.292 | 24.758 | 24.707 | 24.729 | 24.773 |

## Next candle

- candle starting 2026-12-22 23:50 UTC, last close 1545.57
- P(up) 0.5388, return quantiles (bp): {'05': -19.388, '10': -13.301, '25': -6.743, '40': -1.756, '50': 1.073, '60': 3.282, '75': 7.517, '90': 14.279, '95': 19.212}
- changepoint probability 0.0502, regime age 47.2 min
- agent weights: empirical 0.003, ewma 0.159, garch 0.019, har 0.213, bocpd 0.014, hmm 0.015, online_qr 0.303, lgbm 0.274

## Learning log

- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- HMM volatility states (sd, bp per minute): [5.34, 11.77, 52.74], current probabilities: [0.231, 0.762, 0.007]
- live generator: {'versions': 60, 'latest_effective': '2026-12-23 00:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.49, 'l_abs': 0.716, 'l_hi': 0.757, 'l_lo': 0.686, 'b05': 0.783, 'b25': 0.705, 'b75': 0.707, 'b95': 0.745}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.4, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6]], 'cone_width': [1.676, 2.057, 2.154, 2.461, 2.869, 3.869, 4.401, 4.771, 5.682, 6.215, 6.249, 8.453, 8.615, 8.585]}
- calibration offsets (in sigma): {'05': 0.0645, '10': 0.099, '25': 0.0225, '40': 0.036, '50': 0.055, '60': 0.044, '75': 0.0275, '90': 0.031, '95': 0.0255}
