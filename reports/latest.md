# ETH-USD 60s candle generator - report

- generated: 2026-11-28 18:44 UTC
- last closed candle: 2026-11-28 18:44 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.487 (671) [0.469, 0.507] | 0.507 (2878) [0.492, 0.522] | 0.514 (8344) [0.504, 0.524] | 0.515 (5372) [0.502, 0.529] | 0.595 (74) | 0.500 | flat -0.051 (noise 0.027) |
| colour_clear | 0.578 (770) | 0.559 (5422) [0.547, 0.573] | 0.545 (23728) [0.538, 0.552] | 0.528 (68471) [0.523, 0.533] | 0.546 (44233) [0.541, 0.550] | 0.528 (614) | 0.500 | flat +0.008 (noise 0.011) |
| colour_confident | 0.542 (155) | 0.568 (1411) [0.553, 0.582] | 0.566 (4515) [0.557, 0.576] | 0.583 (8417) [0.574, 0.592] | 0.583 (8417) [0.574, 0.592] | 0.581 (155) | 0.500 | flat +0.012 (noise 0.020) |
| colour_next | 0.553 (1435) | 0.541 (10040) [0.531, 0.550] | 0.533 (42909) [0.529, 0.538] | 0.520 (124392) [0.517, 0.524] | 0.531 (80043) [0.528, 0.535] | 0.511 (1120) | 0.500 | flat +0.005 (noise 0.007) |
| colour_path | 0.506 (20090) | 0.500 (140560) [0.498, 0.503] | 0.502 (600726) [0.501, 0.503] | 0.501 (1741488) [0.500, 0.502] | 0.501 (1120602) [0.500, 0.502] | 0.502 (15680) | 0.500 | flat -0.003 (noise 0.002) |
| colour_strong | 0.500 (44) | 0.545 (437) [0.496, 0.585] | 0.591 (1191) [0.567, 0.614] | 0.610 (2264) [0.592, 0.626] | 0.610 (2264) [0.592, 0.626] | 0.550 (40) | 0.500 | flat -0.067 (noise 0.037) |
| reversal_k13_next | 0.245 (53) | 0.352 (366) [0.303, 0.407] | 0.333 (1824) [0.316, 0.353] | 0.317 (5671) [0.307, 0.326] | 0.327 (3566) [0.316, 0.338] | 0.452 (31) | 0.078 | flat +0.042 (noise 0.039) |
| reversal_k13_now | 0.491 (59) | 0.599 (357) [0.544, 0.656] | 0.579 (1591) [0.557, 0.602] | 0.575 (4486) [0.563, 0.587] | 0.572 (3014) [0.557, 0.588] | 0.696 (46) | 0.078 | flat +0.023 (noise 0.048) |
| reversal_k3_next | 0.653 (98) | 0.609 (984) [0.583, 0.633] | 0.603 (2715) [0.590, 0.617] | 0.591 (7712) [0.583, 0.598] | 0.592 (5272) [0.582, 0.602] | 0.671 (76) | 0.295 | flat +0.031 (noise 0.027) |
| reversal_k3_now | 0.933 (60) | 0.934 (407) [0.922, 0.946] | 0.929 (1735) [0.922, 0.937] | 0.935 (4992) [0.930, 0.940] | 0.931 (3229) [0.925, 0.938] | 0.942 (52) | 0.294 | flat -0.004 (noise 0.018) |
| reversal_k5_next | 0.400 (55) | 0.503 (382) [0.454, 0.560] | 0.506 (1702) [0.485, 0.529] | 0.486 (6385) [0.475, 0.497] | 0.482 (4395) [0.469, 0.496] | 0.583 (48) | 0.187 | flat +0.026 (noise 0.051) |
| reversal_k5_now | 0.769 (52) | 0.817 (427) [0.789, 0.847] | 0.794 (1789) [0.777, 0.810] | 0.817 (4795) [0.807, 0.826] | 0.806 (3184) [0.795, 0.817] | 0.875 (40) | 0.188 | flat +0.023 (noise 0.027) |
| reversal_k8_next | 0.348 (66) | 0.419 (527) [0.368, 0.471] | 0.418 (2143) [0.401, 0.438] | 0.398 (6761) [0.388, 0.408] | 0.399 (4655) [0.387, 0.411] | 0.524 (42) | 0.121 | flat +0.022 (noise 0.038) |
| reversal_k8_now | 0.576 (59) | 0.675 (409) [0.634, 0.714] | 0.680 (1668) [0.662, 0.698] | 0.694 (4627) [0.681, 0.706] | 0.683 (3040) [0.668, 0.697] | 0.787 (47) | 0.122 | flat -0.001 (noise 0.035) |
| overall | 0.510 (22123) | 0.506 (155130) [0.504, 0.507] | 0.506 (661680) [0.505, 0.507] | 0.504 (1919653) [0.504, 0.505] | 0.505 (1236372) [0.504, 0.506] | 0.507 (17256) | - | flat -0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08875, 0.1277] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5399, 'levels': [{'threshold': 0.08875, 'calls_per_day': 147.6, 'win_rate': 0.5622}, {'threshold': 0.1277, 'calls_per_day': 37.3, 'win_rate': 0.5382}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42910, 'rate': 0.5329}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15255 | 0.355 | 0.536 (15039) | 0.553 (2029) | 0.751 (2648) |
| volatility: normal | 15254 | 0.380 | 0.528 (15200) | 0.566 (1556) | 0.752 (2415) |
| volatility: wild | 15255 | 0.392 | 0.534 (15221) | 0.591 (1205) | 0.757 (2169) |
| session: Asia 00-08 | 15360 | 0.374 | 0.533 (15257) | 0.557 (1692) | 0.749 (2319) |
| session: Europe 08-13 | 9600 | 0.370 | 0.532 (9523) | 0.580 (1152) | 0.777 (1525) |
| session: US 13-21 | 15224 | 0.383 | 0.536 (15134) | 0.592 (1366) | 0.741 (2493) |
| session: late 21-24 | 5580 | 0.372 | 0.524 (5546) | 0.512 (580) | 0.760 (895) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.343 | 0.360 | 0.238 | 0.238 | 0.407 | 0.203 | 0.482 | 1.369 |
| 6h | 360 | 0.364 | 0.365 | 0.290 | 0.335 | 0.471 | 0.242 | 0.486 | 1.177 |
| 24h | 1440 | 0.373 | 0.363 | 0.283 | 0.316 | 0.524 | 0.260 | 0.486 | 1.275 |
| 7d | 10080 | 0.384 | 0.375 | 0.288 | 0.323 | 0.540 | 0.271 | 0.498 | 1.207 |
| 30d | 43200 | 0.376 | 0.369 | 0.288 | 0.320 | 0.533 | 0.267 | 0.485 | 1.263 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.343 / 0.407 / 0.933; 2: 0.356 / 0.492 / 0.967; 3: 0.347 / 0.441 / 0.950; 4: 0.360 / 0.610 / 0.933; 5: 0.355 / 0.492 / 0.917; 6: 0.359 / 0.542 / 0.900; 7: 0.357 / 0.508 / 0.833; 8: 0.349 / 0.492 / 0.867; 9: 0.363 / 0.593 / 0.817; 10: 0.349 / 0.424 / 0.767; 11: 0.355 / 0.508 / 0.800; 12: 0.328 / 0.339 / 0.783; 13: 0.353 / 0.542 / 0.767; 14: 0.363 / 0.627 / 0.817; 15: 0.357 / 0.475 / 0.783
- 6h: 1: 0.364 / 0.471 / 0.906; 2: 0.361 / 0.493 / 0.972; 3: 0.372 / 0.538 / 0.900; 4: 0.361 / 0.513 / 0.953; 5: 0.366 / 0.474 / 0.903; 6: 0.361 / 0.513 / 0.886; 7: 0.367 / 0.513 / 0.819; 8: 0.359 / 0.529 / 0.806; 9: 0.368 / 0.538 / 0.775; 10: 0.365 / 0.507 / 0.736; 11: 0.364 / 0.518 / 0.756; 12: 0.350 / 0.460 / 0.758; 13: 0.353 / 0.487 / 0.731; 14: 0.359 / 0.526 / 0.808; 15: 0.364 / 0.501 / 0.778
- 24h: 1: 0.373 / 0.524 / 0.895; 2: 0.356 / 0.493 / 0.912; 3: 0.367 / 0.531 / 0.917; 4: 0.357 / 0.507 / 0.912; 5: 0.365 / 0.514 / 0.921; 6: 0.357 / 0.506 / 0.921; 7: 0.359 / 0.519 / 0.913; 8: 0.353 / 0.499 / 0.910; 9: 0.362 / 0.531 / 0.910; 10: 0.353 / 0.496 / 0.900; 11: 0.356 / 0.503 / 0.905; 12: 0.348 / 0.476 / 0.908; 13: 0.355 / 0.494 / 0.894; 14: 0.353 / 0.489 / 0.920; 15: 0.352 / 0.487 / 0.909
- 7d: 1: 0.384 / 0.540 / 0.897; 2: 0.365 / 0.485 / 0.901; 3: 0.370 / 0.512 / 0.900; 4: 0.366 / 0.499 / 0.900; 5: 0.367 / 0.500 / 0.899; 6: 0.364 / 0.495 / 0.898; 7: 0.367 / 0.510 / 0.896; 8: 0.365 / 0.508 / 0.896; 9: 0.363 / 0.497 / 0.895; 10: 0.363 / 0.504 / 0.894; 11: 0.363 / 0.500 / 0.895; 12: 0.363 / 0.501 / 0.895; 13: 0.361 / 0.492 / 0.894; 14: 0.361 / 0.498 / 0.897; 15: 0.361 / 0.501 / 0.896
- 30d: 1: 0.376 / 0.533 / 0.898; 2: 0.362 / 0.490 / 0.900; 3: 0.366 / 0.512 / 0.900; 4: 0.362 / 0.498 / 0.900; 5: 0.363 / 0.505 / 0.900; 6: 0.360 / 0.501 / 0.900; 7: 0.362 / 0.503 / 0.900; 8: 0.361 / 0.507 / 0.900; 9: 0.360 / 0.501 / 0.900; 10: 0.360 / 0.504 / 0.899; 11: 0.360 / 0.505 / 0.900; 12: 0.360 / 0.503 / 0.900; 13: 0.359 / 0.499 / 0.899; 14: 0.358 / 0.501 / 0.900; 15: 0.358 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.111 (body 0.069, range 0.152); 'price stays where it was' would score 0.086; colour right 0.559; typical miss of the close 7.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.116 (body 0.077, range 0.154); 'price stays where it was' would score 0.127; colour right 0.468; typical miss of the close 9.6 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.117 (body 0.077, range 0.157); 'price stays where it was' would score 0.134; colour right 0.499; typical miss of the close 8.5 bp; chain ended on the right side 0.573 of 96 chains; n=1440
- 7d: match 0.133 (body 0.087, range 0.180); 'price stays where it was' would score 0.144; colour right 0.492; typical miss of the close 11.3 bp; chain ended on the right side 0.504 of 671 chains; n=10080
- 30d: match 0.127 (body 0.085, range 0.170); 'price stays where it was' would score 0.132; colour right 0.503; typical miss of the close 11.0 bp; chain ended on the right side 0.510 of 2878 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 6.0; 2: 0.205 / 6.8; 3: 0.169 / 8.7; 4: 0.136 / 9.1; 5: 0.124 / 9.9; 6: 0.120 / 10.8; 7: 0.118 / 11.0; 8: 0.105 / 12.1; 9: 0.093 / 13.0; 10: 0.089 / 13.2; 11: 0.086 / 13.7; 12: 0.083 / 14.1; 13: 0.077 / 14.8; 14: 0.069 / 15.1; 15: 0.068 / 15.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 169358, probability skill vs chance 0.2419, widened contest next: False
  - now: threshold 0.8308, hit rate recent 0.9354 / long run 0.9321
    - 6h: 17 calls (69 a day), hit rate 0.941, chance 0.277, naive rule 0.498, lift 3.39x
    - 24h: 67 calls (67 a day), hit rate 0.940, chance 0.300, naive rule 0.531, lift 3.14x
    - 7d: 425 calls (61 a day), hit rate 0.936, chance 0.306, naive rule 0.529, lift 3.06x
    - 30d: 1740 calls (58 a day), hit rate 0.928, chance 0.296, naive rule 0.508, lift 3.13x
  - next: threshold 0.5513, hit rate recent 0.6446 / long run 0.6129
    - 6h: 21 calls (85 a day), hit rate 0.619, chance 0.277, lift 2.23x
    - 24h: 91 calls (91 a day), hit rate 0.648, chance 0.300, lift 2.16x
    - 7d: 936 calls (134 a day), hit rate 0.611, chance 0.306, lift 2.00x
    - 30d: 2684 calls (89 a day), hit rate 0.607, chance 0.296, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.506; 0.35: 530, 0.531; 0.40: 484, 0.572; 0.45: 423, 0.633; 0.50: 371, 0.681; 0.55: 324, 0.726; 0.60: 274, 0.770; 0.65: 229, 0.800; 0.70: 180, 0.831; 0.75: 144, 0.868; 0.80: 95, 0.900; 0.85: 41, 0.942; 0.90: 3, 0.942
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.437; 0.35: 486, 0.473; 0.40: 381, 0.515; 0.45: 289, 0.549; 0.50: 186, 0.577; 0.55: 78, 0.596; 0.60: 9, 0.646; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 169356, probability skill vs chance 0.2347, widened contest next: False
  - now: threshold 0.7053, hit rate recent 0.828 / long run 0.8081
    - 6h: 14 calls (57 a day), hit rate 0.857, chance 0.197, naive rule 0.474, lift 4.35x
    - 24h: 51 calls (51 a day), hit rate 0.804, chance 0.204, naive rule 0.474, lift 3.93x
    - 7d: 428 calls (61 a day), hit rate 0.829, chance 0.197, naive rule 0.446, lift 4.21x
    - 30d: 1775 calls (59 a day), hit rate 0.794, chance 0.190, naive rule 0.420, lift 4.19x
  - next: threshold 0.4458, hit rate recent 0.5193 / long run 0.4976
    - 6h: 13 calls (53 a day), hit rate 0.615, chance 0.197, lift 3.13x
    - 24h: 60 calls (60 a day), hit rate 0.550, chance 0.204, lift 2.69x
    - 7d: 408 calls (58 a day), hit rate 0.502, chance 0.197, lift 2.55x
    - 30d: 1715 calls (57 a day), hit rate 0.508, chance 0.190, lift 2.68x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.429; 0.35: 365, 0.477; 0.40: 296, 0.545; 0.45: 239, 0.605; 0.50: 186, 0.654; 0.55: 149, 0.686; 0.60: 116, 0.730; 0.65: 86, 0.765; 0.70: 55, 0.804; 0.75: 27, 0.841; 0.80: 5, 0.844
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 327, 0.399; 0.35: 243, 0.439; 0.40: 155, 0.464; 0.45: 62, 0.506; 0.50: 9, 0.565; 0.55: 0, 0.562
- **K=8**: model 1794960000, labels learned 169353, probability skill vs chance 0.2138, widened contest next: False
  - now: threshold 0.5926, hit rate recent 0.7076 / long run 0.6844
    - 6h: 17 calls (70 a day), hit rate 0.706, chance 0.129, naive rule 0.439, lift 5.49x
    - 24h: 60 calls (60 a day), hit rate 0.733, chance 0.134, naive rule 0.425, lift 5.46x
    - 7d: 418 calls (60 a day), hit rate 0.691, chance 0.127, naive rule 0.373, lift 5.45x
    - 30d: 1673 calls (56 a day), hit rate 0.681, chance 0.124, naive rule 0.354, lift 5.49x
  - next: threshold 0.3641, hit rate recent 0.4539 / long run 0.4146
    - 6h: 15 calls (62 a day), hit rate 0.600, chance 0.129, lift 4.67x
    - 24h: 55 calls (55 a day), hit rate 0.491, chance 0.134, lift 3.66x
    - 7d: 514 calls (74 a day), hit rate 0.418, chance 0.127, lift 3.30x
    - 30d: 2106 calls (70 a day), hit rate 0.421, chance 0.124, lift 3.40x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 261, 0.426; 0.35: 206, 0.486; 0.40: 161, 0.536; 0.45: 122, 0.576; 0.50: 88, 0.632; 0.55: 65, 0.669; 0.60: 44, 0.711; 0.65: 26, 0.772; 0.70: 9, 0.811; 0.75: 1, 0.742
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.378; 0.35: 85, 0.408; 0.40: 31, 0.440; 0.45: 8, 0.469; 0.50: 1, 0.605; 0.55: 0, 0.200
- **K=13**: model 1795478400, labels learned 169348, probability skill vs chance 0.1972, widened contest next: False
  - now: threshold 0.4599, hit rate recent 0.6226 / long run 0.5895
    - 6h: 13 calls (54 a day), hit rate 0.692, chance 0.078, naive rule 0.368, lift 8.85x
    - 24h: 61 calls (62 a day), hit rate 0.623, chance 0.085, naive rule 0.353, lift 7.34x
    - 7d: 365 calls (52 a day), hit rate 0.611, chance 0.084, naive rule 0.333, lift 7.32x
    - 30d: 1583 calls (53 a day), hit rate 0.586, chance 0.081, naive rule 0.304, lift 7.26x
  - next: threshold 0.293, hit rate recent 0.3394 / long run 0.3347
    - 6h: 8 calls (33 a day), hit rate 0.375, chance 0.078, lift 4.79x
    - 24h: 41 calls (41 a day), hit rate 0.390, chance 0.085, lift 4.60x
    - 7d: 359 calls (51 a day), hit rate 0.354, chance 0.084, lift 4.24x
    - 30d: 1818 calls (61 a day), hit rate 0.337, chance 0.081, lift 4.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 144, 0.425; 0.35: 107, 0.473; 0.40: 73, 0.537; 0.45: 52, 0.586; 0.50: 36, 0.620; 0.55: 22, 0.646; 0.60: 10, 0.664; 0.65: 2, 0.537
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 55, 0.340; 0.35: 15, 0.375; 0.40: 2, 0.426

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 11.683 | 1.08% | 0.933 | 0.550 | 0.251 | 0.475 | 0.268 |
| 6h | 13.974 | 0.65% | 0.903 | 0.500 | 0.250 | 0.521 | 0.125 |
| 24h | 12.684 | 3.96% | 0.903 | 0.503 | 0.250 | 0.513 | 0.265 |
| 7d | 20.900 | 4.67% | 0.899 | 0.499 | 0.250 | 0.513 | 0.646 |
| 30d | 20.256 | 4.94% | 0.900 | 0.500 | 0.250 | 0.507 | 0.702 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.810 | 11.922 | 11.808 | 11.968 | 12.170 | 12.182 | 11.591 | 11.672 | 11.695 | 11.683 |
| 6h | 14.066 | 14.063 | 14.000 | 14.313 | 14.340 | 14.133 | 13.902 | 13.892 | 13.939 | 13.974 |
| 24h | 13.207 | 12.793 | 12.769 | 12.772 | 13.031 | 12.986 | 12.641 | 12.630 | 12.662 | 12.684 |
| 7d | 21.924 | 21.111 | 21.029 | 20.931 | 21.425 | 21.243 | 20.857 | 20.832 | 20.859 | 20.900 |
| 30d | 21.309 | 20.451 | 20.399 | 20.313 | 20.692 | 20.608 | 20.235 | 20.208 | 20.222 | 20.256 |

## Next candle

- candle starting 2026-11-28 18:44 UTC, last close 1647.41
- P(up) 0.4823, return quantiles (bp): {'05': -5.86, '10': -3.868, '25': -1.973, '40': -0.964, '50': -0.145, '60': 0.692, '75': 1.901, '90': 4.127, '95': 5.669}
- changepoint probability 0.0596, regime age 43.9 min
- agent weights: empirical 0.021, ewma 0.084, garch 0.124, har 0.044, bocpd 0.015, hmm 0.035, online_qr 0.331, lgbm 0.347

## Learning log

- 2026-11-26 12:00 UTC: {"garch": {"alpha": 0.0874, "beta": 0.8951}, "hmm": {"sd_bp": [5.1, 9.79, 29.67], "stay": [0.964, 0.952, 0.897]}}
- 2026-11-27 00:00 UTC: {"garch": {"alpha": 0.086, "beta": 0.8972}, "hmm": {"sd_bp": [4.98, 9.67, 29.65], "stay": [0.967, 0.957, 0.909]}, "lgbm": {"challenger_loss": 0.24936, "champion_loss": 0.2495, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48669, "challengers": 1, "chance_loss": 0.61724, "widened": false, "champion_loss": 0.48438, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37811, "challengers": 1, "chance_loss": 0.49376, "widened": false, "champion_loss": 0.37659, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27446, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.27383, "promoted": false}, "reversal_k13": {"challenger_loss": 0.21177, "challengers": 1, "chance_loss": 0.29738, "widened": false, "champion_loss": 0.21069, "promoted": false}}
- 2026-11-27 12:00 UTC: {"garch": {"alpha": 0.0974, "beta": 0.8821}, "hmm": {"sd_bp": [5.02, 9.65, 29.47], "stay": [0.968, 0.955, 0.908]}}
- 2026-11-28 00:00 UTC: {"garch": {"alpha": 0.0767, "beta": 0.9088}, "hmm": {"sd_bp": [4.93, 9.34, 24.25], "stay": [0.971, 0.955, 0.925]}, "lgbm": {"challenger_loss": 0.24844, "champion_loss": 0.24848, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49387, "challengers": 1, "chance_loss": 0.6223, "widened": false, "champion_loss": 0.49186, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38744, "challengers": 3, "chance_loss": 0.50214, "widened": true, "champion_loss": 0.38761, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28933, "challengers": 3, "chance_loss": 0.38088, "widened": true, "champion_loss": 0.2893, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20501, "challengers": 3, "chance_loss": 0.27801, "widened": true, "champion_loss": 0.20422, "promoted": false}}
- 2026-11-28 12:00 UTC: {"garch": {"alpha": 0.0757, "beta": 0.9125}, "hmm": {"sd_bp": [4.51, 9.04, 24.22], "stay": [0.972, 0.954, 0.927]}}
- HMM volatility states (sd, bp per minute): [4.51, 9.04, 24.22], current probabilities: [0.945, 0.053, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-11-28 18:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.454, 'l_abs': 0.688, 'l_hi': 0.75, 'l_lo': 0.721, 'b05': 0.709, 'b25': 0.613, 'b75': 0.64, 'b95': 0.701}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.139, 1.778, 1.684, 2.044, 2.382, 3.923, 4.834, 5.91, 7.18, 6.43, 6.465, 8.236, 5.74, 6.848]}
- calibration offsets (in sigma): {'05': 0.0215, '10': 0.093, '25': 0.0675, '40': 0.022, '50': 0.015, '60': 0.018, '75': -0.0175, '90': -0.033, '95': -0.0815}
