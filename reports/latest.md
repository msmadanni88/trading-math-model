# ETH-USD 60s candle generator - report

- generated: 2026-12-22 19:10 UTC
- last closed candle: 2026-12-22 19:10 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.494 (664) [0.479, 0.509] | 0.496 (2869) [0.484, 0.508] | 0.510 (10638) [0.502, 0.519] | 0.510 (7666) [0.500, 0.520] | 0.500 (76) | 0.500 | flat +0.010 (noise 0.027) |
| colour_clear | 0.541 (772) | 0.545 (5173) [0.536, 0.552] | 0.546 (23115) [0.540, 0.551] | 0.531 (86869) [0.527, 0.535] | 0.544 (62631) [0.541, 0.548] | 0.537 (637) | 0.500 | flat -0.000 (noise 0.010) |
| colour_confident | 0.620 (113) | 0.606 (861) [0.594, 0.622] | 0.578 (4340) [0.567, 0.590] | 0.583 (11570) [0.576, 0.591] | 0.583 (11570) [0.576, 0.591] | 0.565 (124) | 0.500 | flat +0.015 (noise 0.023) |
| colour_next | 0.529 (1435) | 0.533 (9911) [0.528, 0.539] | 0.533 (42904) [0.529, 0.537] | 0.522 (158693) [0.519, 0.525] | 0.531 (114344) [0.528, 0.533] | 0.524 (1142) | 0.500 | flat +0.007 (noise 0.007) |
| colour_path | 0.504 (20090) | 0.502 (138677) [0.498, 0.505] | 0.502 (600579) [0.501, 0.503] | 0.501 (2221625) [0.501, 0.502] | 0.502 (1600739) [0.501, 0.503] | 0.497 (15988) | 0.500 | flat -0.001 (noise 0.003) |
| colour_strong | 0.500 (10) | 0.588 (216) [0.554, 0.622] | 0.592 (1178) [0.567, 0.617] | 0.612 (3075) [0.597, 0.625] | 0.612 (3075) [0.597, 0.625] | 0.692 (13) | 0.500 | flat -0.034 (noise 0.044) |
| reversal_k13_next | 0.300 (50) | 0.364 (341) [0.330, 0.401] | 0.323 (1671) [0.304, 0.342] | 0.317 (7025) [0.309, 0.326] | 0.325 (4920) [0.316, 0.335] | 0.235 (51) | 0.079 | flat +0.068 (noise 0.035) |
| reversal_k13_now | 0.653 (49) | 0.639 (316) [0.603, 0.678] | 0.593 (1512) [0.570, 0.617] | 0.579 (5688) [0.568, 0.590] | 0.578 (4216) [0.565, 0.592] | 0.521 (48) | 0.079 | flat +0.049 (noise 0.038) |
| reversal_k3_next | 0.613 (137) | 0.633 (766) [0.612, 0.655] | 0.618 (3279) [0.606, 0.632] | 0.599 (10171) [0.591, 0.606] | 0.602 (7731) [0.593, 0.611] | 0.583 (103) | 0.297 | flat +0.041 (noise 0.025) |
| reversal_k3_now | 0.967 (60) | 0.936 (404) [0.918, 0.951] | 0.937 (1923) [0.927, 0.946] | 0.936 (6555) [0.931, 0.941] | 0.933 (4792) [0.928, 0.939] | 0.887 (53) | 0.296 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.436 (197) | 0.496 (905) [0.468, 0.525] | 0.485 (2525) [0.469, 0.502] | 0.486 (8560) [0.476, 0.495] | 0.483 (6570) [0.472, 0.494] | 0.416 (125) | 0.189 | flat +0.044 (noise 0.027) |
| reversal_k5_now | 0.812 (64) | 0.847 (391) [0.810, 0.882] | 0.831 (1710) [0.815, 0.848] | 0.820 (6128) [0.812, 0.829] | 0.814 (4517) [0.804, 0.824] | 0.760 (50) | 0.189 | flat +0.021 (noise 0.031) |
| reversal_k8_next | 0.395 (43) | 0.450 (402) [0.427, 0.475] | 0.406 (2086) [0.387, 0.424] | 0.400 (8397) [0.391, 0.408] | 0.401 (6291) [0.391, 0.411] | 0.372 (51) | 0.122 | up +0.082 (noise 0.032) |
| reversal_k8_now | 0.792 (48) | 0.792 (318) [0.755, 0.830] | 0.721 (1594) [0.700, 0.743] | 0.702 (5862) [0.691, 0.713] | 0.697 (4275) [0.685, 0.710] | 0.614 (44) | 0.123 | up +0.098 (noise 0.033) |
| overall | 0.508 (22269) | 0.507 (153095) [0.503, 0.510] | 0.507 (662652) [0.505, 0.508] | 0.505 (2449342) [0.504, 0.506] | 0.506 (1766061) [0.505, 0.507] | 0.500 (17731) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07349, 0.1098] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.07349, 'calls_per_day': 144.5, 'win_rate': 0.585}, {'threshold': 0.1098, 'calls_per_day': 35.0, 'win_rate': 0.5823}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42899, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15261 | 0.375 | 0.533 (15060) | 0.572 (2002) | 0.776 (2602) |
| volatility: normal | 15260 | 0.383 | 0.530 (15203) | 0.593 (1509) | 0.782 (2387) |
| volatility: wild | 15260 | 0.389 | 0.533 (15220) | 0.572 (1177) | 0.777 (2138) |
| session: Asia 00-08 | 15360 | 0.381 | 0.528 (15294) | 0.574 (1604) | 0.784 (2349) |
| session: Europe 08-13 | 9600 | 0.384 | 0.539 (9562) | 0.595 (1044) | 0.771 (1548) |
| session: US 13-21 | 15241 | 0.385 | 0.536 (15066) | 0.595 (1445) | 0.769 (2380) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5561) | 0.526 (595) | 0.802 (850) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.382 | 0.367 | 0.321 | 0.321 | 0.483 | 0.239 | 0.525 | 1.251 |
| 6h | 360 | 0.389 | 0.376 | 0.295 | 0.339 | 0.533 | 0.266 | 0.512 | 1.211 |
| 24h | 1440 | 0.378 | 0.372 | 0.287 | 0.328 | 0.522 | 0.257 | 0.499 | 1.205 |
| 7d | 10080 | 0.377 | 0.373 | 0.296 | 0.331 | 0.531 | 0.264 | 0.490 | 1.223 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.533 | 0.266 | 0.499 | 1.220 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.382 / 0.483 / 0.883; 2: 0.426 / 0.633 / 0.783; 3: 0.389 / 0.517 / 0.867; 4: 0.399 / 0.500 / 0.900; 5: 0.388 / 0.450 / 0.867; 6: 0.378 / 0.433 / 0.900; 7: 0.412 / 0.550 / 0.917; 8: 0.419 / 0.517 / 0.917; 9: 0.393 / 0.450 / 0.883; 10: 0.369 / 0.450 / 0.950; 11: 0.413 / 0.533 / 0.933; 12: 0.391 / 0.500 / 0.950; 13: 0.371 / 0.467 / 0.967; 14: 0.391 / 0.533 / 0.967; 15: 0.379 / 0.517 / 0.983
- 6h: 1: 0.389 / 0.533 / 0.878; 2: 0.382 / 0.500 / 0.822; 3: 0.376 / 0.528 / 0.839; 4: 0.377 / 0.494 / 0.892; 5: 0.370 / 0.461 / 0.894; 6: 0.383 / 0.514 / 0.914; 7: 0.382 / 0.500 / 0.925; 8: 0.396 / 0.550 / 0.928; 9: 0.372 / 0.486 / 0.919; 10: 0.373 / 0.489 / 0.936; 11: 0.386 / 0.536 / 0.936; 12: 0.379 / 0.486 / 0.939; 13: 0.370 / 0.458 / 0.961; 14: 0.378 / 0.528 / 0.964; 15: 0.365 / 0.456 / 0.964
- 24h: 1: 0.378 / 0.522 / 0.885; 2: 0.369 / 0.503 / 0.895; 3: 0.368 / 0.506 / 0.893; 4: 0.362 / 0.491 / 0.905; 5: 0.365 / 0.482 / 0.917; 6: 0.366 / 0.499 / 0.915; 7: 0.367 / 0.494 / 0.922; 8: 0.368 / 0.498 / 0.921; 9: 0.365 / 0.487 / 0.918; 10: 0.366 / 0.494 / 0.915; 11: 0.365 / 0.510 / 0.922; 12: 0.365 / 0.504 / 0.922; 13: 0.363 / 0.505 / 0.918; 14: 0.365 / 0.507 / 0.915; 15: 0.365 / 0.504 / 0.912
- 7d: 1: 0.377 / 0.531 / 0.892; 2: 0.365 / 0.502 / 0.921; 3: 0.364 / 0.500 / 0.900; 4: 0.360 / 0.492 / 0.903; 5: 0.364 / 0.499 / 0.913; 6: 0.362 / 0.494 / 0.927; 7: 0.361 / 0.503 / 0.908; 8: 0.362 / 0.504 / 0.908; 9: 0.361 / 0.502 / 0.927; 10: 0.362 / 0.505 / 0.903; 11: 0.360 / 0.499 / 0.909; 12: 0.361 / 0.507 / 0.900; 13: 0.360 / 0.502 / 0.902; 14: 0.359 / 0.496 / 0.916; 15: 0.360 / 0.495 / 0.917
- 30d: 1: 0.382 / 0.533 / 0.895; 2: 0.368 / 0.496 / 0.899; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.504 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.502 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.094 (body 0.063, range 0.125); 'price stays where it was' would score 0.093; colour right 0.550; typical miss of the close 13.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.128 (body 0.083, range 0.172); 'price stays where it was' would score 0.118; colour right 0.536; typical miss of the close 13.5 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.115 (body 0.075, range 0.154); 'price stays where it was' would score 0.127; colour right 0.494; typical miss of the close 13.9 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.135; colour right 0.499; typical miss of the close 13.7 bp; chain ended on the right side 0.498 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.7; 2: 0.195 / 8.7; 3: 0.162 / 10.9; 4: 0.127 / 11.8; 5: 0.115 / 12.4; 6: 0.120 / 14.0; 7: 0.104 / 14.6; 8: 0.099 / 16.1; 9: 0.090 / 16.6; 10: 0.079 / 18.1; 11: 0.080 / 17.9; 12: 0.076 / 18.6; 13: 0.072 / 18.9; 14: 0.067 / 19.8; 15: 0.062 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 203944, probability skill vs chance 0.2401, widened contest next: False
  - now: threshold 0.846, hit rate recent 0.9131 / long run 0.936
    - 6h: 13 calls (53 a day), hit rate 0.846, chance 0.293, naive rule 0.466, lift 2.89x
    - 24h: 61 calls (61 a day), hit rate 0.902, chance 0.289, naive rule 0.498, lift 3.12x
    - 7d: 407 calls (58 a day), hit rate 0.931, chance 0.316, naive rule 0.550, lift 2.95x
    - 30d: 1930 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.525, lift 3.08x
  - next: threshold 0.5646, hit rate recent 0.5877 / long run 0.6174
    - 6h: 33 calls (134 a day), hit rate 0.606, chance 0.293, lift 2.07x
    - 24h: 128 calls (128 a day), hit rate 0.578, chance 0.289, lift 2.00x
    - 7d: 777 calls (111 a day), hit rate 0.624, chance 0.316, lift 1.98x
    - 30d: 3240 calls (108 a day), hit rate 0.615, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.609; 0.50: 398, 0.664; 0.55: 346, 0.716; 0.60: 298, 0.760; 0.65: 246, 0.799; 0.70: 193, 0.839; 0.75: 146, 0.875; 0.80: 99, 0.913; 0.85: 46, 0.947; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 509, 0.483; 0.40: 414, 0.522; 0.45: 331, 0.555; 0.50: 240, 0.575; 0.55: 117, 0.611; 0.60: 27, 0.626; 0.65: 3, 0.695
- **K=5**: model 1797552000, labels learned 203942, probability skill vs chance 0.2262, widened contest next: True
  - now: threshold 0.6976, hit rate recent 0.7971 / long run 0.8288
    - 6h: 16 calls (65 a day), hit rate 0.812, chance 0.183, naive rule 0.384, lift 4.45x
    - 24h: 56 calls (56 a day), hit rate 0.786, chance 0.194, naive rule 0.418, lift 4.04x
    - 7d: 402 calls (57 a day), hit rate 0.828, chance 0.206, naive rule 0.472, lift 4.03x
    - 30d: 1714 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.439, lift 4.27x
  - next: threshold 0.4592, hit rate recent 0.4525 / long run 0.4695
    - 6h: 28 calls (114 a day), hit rate 0.500, chance 0.183, lift 2.74x
    - 24h: 166 calls (167 a day), hit rate 0.398, chance 0.194, lift 2.05x
    - 7d: 940 calls (134 a day), hit rate 0.480, chance 0.206, lift 2.33x
    - 30d: 2626 calls (88 a day), hit rate 0.480, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.437; 0.35: 379, 0.475; 0.40: 313, 0.536; 0.45: 252, 0.596; 0.50: 194, 0.649; 0.55: 147, 0.701; 0.60: 115, 0.740; 0.65: 85, 0.780; 0.70: 56, 0.833; 0.75: 24, 0.860; 0.80: 2, 0.915
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 350, 0.401; 0.35: 264, 0.436; 0.40: 170, 0.470; 0.45: 74, 0.498; 0.50: 20, 0.539; 0.55: 4, 0.459; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 203939, probability skill vs chance 0.2137, widened contest next: False
  - now: threshold 0.5666, hit rate recent 0.7165 / long run 0.7321
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.113, naive rule 0.328, lift 5.91x
    - 24h: 48 calls (48 a day), hit rate 0.646, chance 0.109, naive rule 0.319, lift 5.90x
    - 7d: 319 calls (46 a day), hit rate 0.768, chance 0.136, naive rule 0.415, lift 5.66x
    - 30d: 1594 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.376, lift 5.68x
  - next: threshold 0.3781, hit rate recent 0.4077 / long run 0.4145
    - 6h: 13 calls (53 a day), hit rate 0.462, chance 0.113, lift 4.09x
    - 24h: 60 calls (60 a day), hit rate 0.383, chance 0.109, lift 3.50x
    - 7d: 373 calls (53 a day), hit rate 0.440, chance 0.136, lift 3.24x
    - 30d: 2076 calls (69 a day), hit rate 0.404, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.414; 0.35: 226, 0.469; 0.40: 168, 0.533; 0.45: 123, 0.588; 0.50: 91, 0.632; 0.55: 69, 0.677; 0.60: 48, 0.730; 0.65: 28, 0.768; 0.70: 11, 0.786; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 174, 0.361; 0.35: 96, 0.396; 0.40: 35, 0.414; 0.45: 10, 0.477; 0.50: 2, 0.532
- **K=13**: model 1796515200, labels learned 203934, probability skill vs chance 0.2025, widened contest next: True
  - now: threshold 0.4444, hit rate recent 0.5969 / long run 0.5988
    - 6h: 15 calls (63 a day), hit rate 0.600, chance 0.061, naive rule 0.226, lift 9.86x
    - 24h: 52 calls (53 a day), hit rate 0.538, chance 0.073, naive rule 0.281, lift 7.41x
    - 7d: 331 calls (47 a day), hit rate 0.613, chance 0.090, naive rule 0.376, lift 6.78x
    - 30d: 1520 calls (51 a day), hit rate 0.591, chance 0.083, naive rule 0.328, lift 7.16x
  - next: threshold 0.3098, hit rate recent 0.2822 / long run 0.3228
    - 6h: 20 calls (83 a day), hit rate 0.200, chance 0.061, lift 3.29x
    - 24h: 61 calls (62 a day), hit rate 0.246, chance 0.073, lift 3.39x
    - 7d: 351 calls (50 a day), hit rate 0.339, chance 0.090, lift 3.75x
    - 30d: 1690 calls (56 a day), hit rate 0.319, chance 0.083, lift 3.86x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.404; 0.35: 115, 0.469; 0.40: 81, 0.526; 0.45: 59, 0.568; 0.50: 42, 0.606; 0.55: 26, 0.644; 0.60: 12, 0.661; 0.65: 3, 0.671
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.313; 0.35: 22, 0.352; 0.40: 5, 0.374; 0.45: 1, 0.407

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 17.278 | 1.50% | 0.917 | 0.517 | 0.252 | 0.400 | 0.108 |
| 6h | 21.706 | 0.43% | 0.889 | 0.506 | 0.251 | 0.492 | 0.285 |
| 24h | 21.139 | 1.45% | 0.905 | 0.499 | 0.250 | 0.499 | 0.433 |
| 7d | 22.510 | 2.99% | 0.902 | 0.500 | 0.250 | 0.513 | 0.508 |
| 30d | 24.601 | 3.75% | 0.900 | 0.500 | 0.250 | 0.514 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 17.541 | 17.451 | 17.404 | 17.298 | 17.471 | 17.477 | 17.299 | 17.204 | 17.268 | 17.278 |
| 6h | 21.800 | 21.755 | 21.842 | 21.611 | 22.275 | 21.999 | 21.689 | 21.680 | 21.656 | 21.706 |
| 24h | 21.450 | 21.325 | 21.270 | 21.163 | 21.732 | 21.404 | 21.155 | 21.085 | 21.106 | 21.139 |
| 7d | 23.204 | 22.800 | 22.790 | 22.550 | 23.241 | 22.865 | 22.506 | 22.415 | 22.470 | 22.510 |
| 30d | 25.560 | 24.877 | 24.835 | 24.634 | 25.242 | 25.116 | 24.584 | 24.533 | 24.556 | 24.601 |

## Next candle

- candle starting 2026-12-22 19:10 UTC, last close 1470.55
- P(up) 0.5226, return quantiles (bp): {'05': -11.237, '10': -8.28, '25': -3.991, '40': -1.055, '50': 0.3, '60': 2.107, '75': 4.425, '90': 7.886, '95': 10.511}
- changepoint probability 0.067, regime age 80.6 min
- agent weights: empirical 0.053, ewma 0.092, garch 0.100, har 0.207, bocpd 0.011, hmm 0.051, online_qr 0.215, lgbm 0.271

## Learning log

- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- HMM volatility states (sd, bp per minute): [5.34, 11.77, 52.74], current probabilities: [0.879, 0.119, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-22 19:20 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.507, 'l_abs': 0.747, 'l_hi': 0.775, 'l_lo': 0.687, 'b05': 0.798, 'b25': 0.721, 'b75': 0.767, 'b95': 0.765}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [2.089, 2.273, 2.028, 2.056, 2.168, 2.255, 2.32, 2.619, 2.553, 2.793, 2.982, 2.814, 3.045, 3.222]}
- calibration offsets (in sigma): {'05': 0.0145, '10': -0.001, '25': 0.0225, '40': 0.056, '50': 0.025, '60': 0.074, '75': 0.0275, '90': -0.029, '95': -0.0645}
