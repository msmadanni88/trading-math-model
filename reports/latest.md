# ETH-USD 60s candle generator - report

- generated: 2026-12-05 18:32 UTC
- last closed candle: 2026-12-05 18:32 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.535 in the last 7 days, -0.024 against the 7 before
- WIN RATE FALLING: colour_next 0.525 in the last 7 days, -0.015 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.604 (96) | 0.514 (671) [0.479, 0.553] | 0.518 (2877) [0.503, 0.533] | 0.514 (9015) [0.504, 0.524] | 0.515 (6043) [0.503, 0.527] | 0.568 (74) | 0.500 | flat +0.027 (noise 0.027) |
| colour_clear | 0.518 (759) | 0.535 (5447) [0.527, 0.544] | 0.547 (23711) [0.541, 0.554] | 0.529 (73918) [0.524, 0.534] | 0.544 (49680) [0.540, 0.548] | 0.529 (582) | 0.500 | down -0.024 (noise 0.009) |
| colour_confident | 0.458 (72) | 0.560 (1019) [0.534, 0.581] | 0.563 (4633) [0.553, 0.573] | 0.580 (9436) [0.572, 0.589] | 0.580 (9436) [0.572, 0.589] | 0.574 (54) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.516 (1436) | 0.525 (10043) [0.521, 0.530] | 0.533 (42974) [0.529, 0.537] | 0.521 (134435) [0.518, 0.524] | 0.531 (90086) [0.528, 0.534] | 0.533 (1111) | 0.500 | down -0.015 (noise 0.007) |
| colour_path | 0.510 (20104) | 0.505 (140602) [0.503, 0.507] | 0.502 (601636) [0.501, 0.504] | 0.501 (1882090) [0.501, 0.502] | 0.502 (1261204) [0.501, 0.503] | 0.506 (15554) | 0.500 | up +0.004 (noise 0.002) |
| colour_strong | 0.450 (20) | 0.624 (271) [0.583, 0.651] | 0.592 (1264) [0.567, 0.614] | 0.611 (2535) [0.595, 0.626] | 0.611 (2535) [0.595, 0.626] | 0.800 (5) | 0.500 | up +0.079 (noise 0.038) |
| reversal_k13_next | 0.302 (43) | 0.330 (439) [0.291, 0.369] | 0.329 (1914) [0.311, 0.347] | 0.318 (6110) [0.308, 0.327] | 0.327 (4005) [0.317, 0.338] | 0.289 (45) | 0.078 | flat -0.022 (noise 0.039) |
| reversal_k13_now | 0.518 (54) | 0.577 (369) [0.520, 0.627] | 0.580 (1547) [0.555, 0.604] | 0.575 (4855) [0.563, 0.587] | 0.573 (3383) [0.558, 0.588] | 0.574 (54) | 0.078 | flat -0.022 (noise 0.048) |
| reversal_k3_next | 0.705 (95) | 0.657 (581) [0.621, 0.690] | 0.617 (2553) [0.600, 0.634] | 0.595 (8293) [0.587, 0.604] | 0.599 (5853) [0.589, 0.609] | 0.610 (77) | 0.295 | flat +0.049 (noise 0.025) |
| reversal_k3_now | 0.944 (71) | 0.940 (399) [0.909, 0.966] | 0.932 (1721) [0.923, 0.941] | 0.935 (5391) [0.930, 0.940] | 0.932 (3628) [0.926, 0.939] | 0.940 (67) | 0.294 | flat +0.006 (noise 0.018) |
| reversal_k5_next | 0.447 (76) | 0.488 (543) [0.453, 0.532] | 0.495 (1869) [0.473, 0.516] | 0.486 (6928) [0.476, 0.497] | 0.483 (4938) [0.469, 0.495] | 0.581 (31) | 0.187 | flat -0.015 (noise 0.040) |
| reversal_k5_now | 0.768 (56) | 0.824 (329) [0.793, 0.856] | 0.796 (1708) [0.777, 0.814] | 0.817 (5124) [0.808, 0.826] | 0.808 (3513) [0.797, 0.818] | 0.889 (54) | 0.188 | flat +0.006 (noise 0.028) |
| reversal_k8_next | 0.377 (69) | 0.415 (477) [0.381, 0.455] | 0.413 (2132) [0.394, 0.432] | 0.399 (7238) [0.390, 0.409] | 0.401 (5132) [0.390, 0.412] | 0.418 (55) | 0.122 | flat -0.004 (noise 0.038) |
| reversal_k8_now | 0.717 (60) | 0.730 (382) [0.690, 0.771] | 0.688 (1681) [0.668, 0.707] | 0.696 (5009) [0.685, 0.708] | 0.688 (3422) [0.675, 0.702] | 0.674 (46) | 0.122 | flat +0.056 (noise 0.035) |
| overall | 0.513 (22160) | 0.508 (154835) [0.506, 0.511] | 0.507 (662612) [0.506, 0.508] | 0.505 (2074488) [0.504, 0.505] | 0.506 (1391207) [0.505, 0.507] | 0.511 (17168) | - | flat +0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08832, 0.1285] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.527, 'levels': [{'threshold': 0.08832, 'calls_per_day': 140.5, 'win_rate': 0.5583}, {'threshold': 0.1285, 'calls_per_day': 34.7, 'win_rate': 0.6393}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42976, 'rate': 0.5334}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15251 | 0.367 | 0.533 (15099) | 0.568 (2024) | 0.745 (2522) |
| volatility: normal | 15250 | 0.384 | 0.531 (15202) | 0.557 (1613) | 0.767 (2383) |
| volatility: wild | 15251 | 0.390 | 0.532 (15219) | 0.564 (1158) | 0.750 (2171) |
| session: Asia 00-08 | 15360 | 0.378 | 0.528 (15273) | 0.548 (1731) | 0.758 (2322) |
| session: Europe 08-13 | 9600 | 0.375 | 0.533 (9538) | 0.583 (1091) | 0.777 (1517) |
| session: US 13-21 | 15212 | 0.388 | 0.536 (15152) | 0.592 (1359) | 0.737 (2356) |
| session: late 21-24 | 5580 | 0.377 | 0.530 (5557) | 0.508 (614) | 0.747 (881) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.399 | 0.368 | 0.275 | 0.275 | 0.508 | 0.284 | 0.515 | 1.266 |
| 6h | 360 | 0.404 | 0.390 | 0.316 | 0.356 | 0.549 | 0.289 | 0.520 | 1.121 |
| 24h | 1440 | 0.386 | 0.382 | 0.309 | 0.334 | 0.520 | 0.263 | 0.509 | 1.280 |
| 7d | 10080 | 0.380 | 0.379 | 0.300 | 0.332 | 0.528 | 0.262 | 0.499 | 1.198 |
| 30d | 43200 | 0.381 | 0.374 | 0.294 | 0.327 | 0.533 | 0.268 | 0.494 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.399 / 0.508 / 0.917; 2: 0.395 / 0.576 / 0.900; 3: 0.391 / 0.492 / 1.000; 4: 0.398 / 0.508 / 1.000; 5: 0.400 / 0.508 / 1.000; 6: 0.384 / 0.508 / 0.867; 7: 0.380 / 0.475 / 0.950; 8: 0.404 / 0.508 / 1.000; 9: 0.391 / 0.475 / 1.000; 10: 0.374 / 0.424 / 1.000; 11: 0.377 / 0.458 / 0.883; 12: 0.406 / 0.525 / 1.000; 13: 0.414 / 0.576 / 1.000; 14: 0.399 / 0.508 / 1.000; 15: 0.393 / 0.475 / 1.000
- 6h: 1: 0.404 / 0.549 / 0.897; 2: 0.391 / 0.529 / 0.894; 3: 0.394 / 0.521 / 1.000; 4: 0.390 / 0.499 / 1.000; 5: 0.384 / 0.493 / 1.000; 6: 0.396 / 0.549 / 0.864; 7: 0.388 / 0.496 / 0.892; 8: 0.391 / 0.513 / 1.000; 9: 0.389 / 0.513 / 1.000; 10: 0.378 / 0.468 / 0.992; 11: 0.387 / 0.529 / 0.881; 12: 0.393 / 0.504 / 1.000; 13: 0.393 / 0.524 / 1.000; 14: 0.385 / 0.476 / 1.000; 15: 0.392 / 0.524 / 1.000
- 24h: 1: 0.386 / 0.520 / 0.902; 2: 0.377 / 0.500 / 0.892; 3: 0.379 / 0.521 / 1.000; 4: 0.381 / 0.522 / 1.000; 5: 0.374 / 0.501 / 1.000; 6: 0.374 / 0.502 / 0.874; 7: 0.371 / 0.481 / 0.931; 8: 0.372 / 0.501 / 1.000; 9: 0.373 / 0.507 / 1.000; 10: 0.367 / 0.490 / 0.994; 11: 0.373 / 0.509 / 0.940; 12: 0.374 / 0.518 / 1.000; 13: 0.372 / 0.518 / 1.000; 14: 0.370 / 0.500 / 1.000; 15: 0.370 / 0.509 / 1.000
- 7d: 1: 0.380 / 0.528 / 0.896; 2: 0.367 / 0.496 / 0.899; 3: 0.371 / 0.512 / 0.889; 4: 0.368 / 0.506 / 0.887; 5: 0.368 / 0.504 / 0.887; 6: 0.363 / 0.492 / 0.897; 7: 0.364 / 0.497 / 0.900; 8: 0.365 / 0.507 / 0.885; 9: 0.366 / 0.508 / 0.875; 10: 0.365 / 0.508 / 0.903; 11: 0.366 / 0.511 / 0.900; 12: 0.363 / 0.509 / 0.873; 13: 0.365 / 0.512 / 0.878; 14: 0.365 / 0.514 / 0.877; 15: 0.362 / 0.497 / 0.875
- 30d: 1: 0.381 / 0.533 / 0.898; 2: 0.366 / 0.490 / 0.900; 3: 0.370 / 0.512 / 0.897; 4: 0.366 / 0.498 / 0.897; 5: 0.367 / 0.504 / 0.897; 6: 0.364 / 0.497 / 0.900; 7: 0.365 / 0.502 / 0.900; 8: 0.366 / 0.507 / 0.896; 9: 0.364 / 0.501 / 0.894; 10: 0.365 / 0.507 / 0.900; 11: 0.365 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.894; 13: 0.363 / 0.501 / 0.895; 14: 0.363 / 0.504 / 0.895; 15: 0.362 / 0.499 / 0.894

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.178 (body 0.127, range 0.229); 'price stays where it was' would score 0.084; colour right 0.525; typical miss of the close 26.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.146 (body 0.100, range 0.191); 'price stays where it was' would score 0.143; colour right 0.546; typical miss of the close 51.7 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.131 (body 0.086, range 0.176); 'price stays where it was' would score 0.125; colour right 0.511; typical miss of the close 38.5 bp; chain ended on the right side 0.573 of 96 chains; n=1440
- 7d: match 0.112 (body 0.071, range 0.154); 'price stays where it was' would score 0.130; colour right 0.507; typical miss of the close 17.9 bp; chain ended on the right side 0.511 of 671 chains; n=10080
- 30d: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 13.0 bp; chain ended on the right side 0.519 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 6.8; 2: 0.204 / 7.8; 3: 0.167 / 9.9; 4: 0.135 / 10.6; 5: 0.119 / 11.6; 6: 0.117 / 12.7; 7: 0.112 / 13.3; 8: 0.102 / 14.3; 9: 0.089 / 15.0; 10: 0.086 / 15.6; 11: 0.085 / 16.5; 12: 0.081 / 16.9; 13: 0.075 / 17.7; 14: 0.067 / 17.7; 15: 0.066 / 17.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 179426, probability skill vs chance 0.248, widened contest next: False
  - now: threshold 0.8163, hit rate recent 0.932 / long run 0.9346
    - 6h: 25 calls (101 a day), hit rate 0.920, chance 0.304, naive rule 0.517, lift 3.02x
    - 24h: 86 calls (86 a day), hit rate 0.942, chance 0.291, naive rule 0.506, lift 3.23x
    - 7d: 415 calls (59 a day), hit rate 0.940, chance 0.295, naive rule 0.514, lift 3.19x
    - 30d: 1744 calls (58 a day), hit rate 0.933, chance 0.297, naive rule 0.512, lift 3.15x
  - next: threshold 0.5496, hit rate recent 0.6249 / long run 0.6337
    - 6h: 20 calls (81 a day), hit rate 0.600, chance 0.304, lift 1.97x
    - 24h: 102 calls (102 a day), hit rate 0.647, chance 0.291, lift 2.22x
    - 7d: 583 calls (83 a day), hit rate 0.650, chance 0.295, lift 2.21x
    - 30d: 2580 calls (86 a day), hit rate 0.614, chance 0.297, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.508; 0.35: 531, 0.532; 0.40: 491, 0.567; 0.45: 433, 0.623; 0.50: 380, 0.673; 0.55: 333, 0.719; 0.60: 283, 0.765; 0.65: 235, 0.798; 0.70: 184, 0.830; 0.75: 145, 0.867; 0.80: 96, 0.905; 0.85: 39, 0.946; 0.90: 2, 0.934
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 582, 0.440; 0.35: 487, 0.479; 0.40: 381, 0.521; 0.45: 291, 0.555; 0.50: 192, 0.581; 0.55: 78, 0.610; 0.60: 9, 0.665; 0.65: 0, 0.643
- **K=5**: model 1795824000, labels learned 179424, probability skill vs chance 0.2198, widened contest next: False
  - now: threshold 0.6837, hit rate recent 0.8402 / long run 0.8162
    - 6h: 22 calls (90 a day), hit rate 0.818, chance 0.153, naive rule 0.348, lift 5.35x
    - 24h: 66 calls (66 a day), hit rate 0.909, chance 0.183, naive rule 0.414, lift 4.97x
    - 7d: 344 calls (49 a day), hit rate 0.826, chance 0.187, naive rule 0.420, lift 4.42x
    - 30d: 1724 calls (57 a day), hit rate 0.798, chance 0.190, naive rule 0.422, lift 4.20x
  - next: threshold 0.4539, hit rate recent 0.5111 / long run 0.4892
    - 6h: 7 calls (29 a day), hit rate 0.429, chance 0.153, lift 2.80x
    - 24h: 41 calls (41 a day), hit rate 0.585, chance 0.183, lift 3.20x
    - 7d: 527 calls (75 a day), hit rate 0.484, chance 0.187, lift 2.59x
    - 30d: 1852 calls (62 a day), hit rate 0.494, chance 0.190, lift 2.60x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 372, 0.472; 0.40: 302, 0.539; 0.45: 242, 0.601; 0.50: 189, 0.647; 0.55: 149, 0.683; 0.60: 116, 0.728; 0.65: 86, 0.765; 0.70: 55, 0.808; 0.75: 26, 0.837; 0.80: 3, 0.856
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 246, 0.434; 0.40: 158, 0.461; 0.45: 62, 0.497; 0.50: 10, 0.579; 0.55: 1, 0.545
- **K=8**: model 1796342400, labels learned 179421, probability skill vs chance 0.2031, widened contest next: False
  - now: threshold 0.592, hit rate recent 0.7052 / long run 0.6987
    - 6h: 14 calls (58 a day), hit rate 0.714, chance 0.107, naive rule 0.304, lift 6.67x
    - 24h: 59 calls (59 a day), hit rate 0.746, chance 0.114, naive rule 0.325, lift 6.54x
    - 7d: 381 calls (54 a day), hit rate 0.717, chance 0.123, naive rule 0.360, lift 5.84x
    - 30d: 1693 calls (56 a day), hit rate 0.686, chance 0.124, naive rule 0.357, lift 5.53x
  - next: threshold 0.3748, hit rate recent 0.3891 / long run 0.4076
    - 6h: 15 calls (62 a day), hit rate 0.267, chance 0.107, lift 2.49x
    - 24h: 69 calls (69 a day), hit rate 0.406, chance 0.114, lift 3.56x
    - 7d: 490 calls (70 a day), hit rate 0.406, chance 0.123, lift 3.31x
    - 30d: 2137 calls (71 a day), hit rate 0.411, chance 0.124, lift 3.31x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 270, 0.417; 0.35: 214, 0.475; 0.40: 166, 0.527; 0.45: 122, 0.575; 0.50: 90, 0.624; 0.55: 69, 0.665; 0.60: 46, 0.713; 0.65: 26, 0.763; 0.70: 9, 0.792; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 158, 0.370; 0.35: 90, 0.401; 0.40: 37, 0.435; 0.45: 9, 0.491; 0.50: 2, 0.617; 0.55: 0, 0.333
- **K=13**: model 1796342400, labels learned 179416, probability skill vs chance 0.1821, widened contest next: True
  - now: threshold 0.4551, hit rate recent 0.5375 / long run 0.574
    - 6h: 19 calls (79 a day), hit rate 0.474, chance 0.058, naive rule 0.206, lift 8.17x
    - 24h: 70 calls (71 a day), hit rate 0.557, chance 0.072, naive rule 0.259, lift 7.78x
    - 7d: 377 calls (54 a day), hit rate 0.562, chance 0.078, naive rule 0.304, lift 7.24x
    - 30d: 1558 calls (52 a day), hit rate 0.580, chance 0.080, naive rule 0.308, lift 7.23x
  - next: threshold 0.3004, hit rate recent 0.2916 / long run 0.3232
    - 6h: 17 calls (71 a day), hit rate 0.235, chance 0.058, lift 4.06x
    - 24h: 56 calls (57 a day), hit rate 0.268, chance 0.072, lift 3.74x
    - 7d: 453 calls (65 a day), hit rate 0.318, chance 0.078, lift 4.09x
    - 30d: 1909 calls (64 a day), hit rate 0.327, chance 0.080, lift 4.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 152, 0.411; 0.35: 110, 0.465; 0.40: 76, 0.522; 0.45: 54, 0.577; 0.50: 38, 0.608; 0.55: 23, 0.642; 0.60: 10, 0.652; 0.65: 1, 0.524
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.338; 0.35: 17, 0.390; 0.40: 2, 0.444

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 60.917 | -0.61% | 0.933 | 0.500 | 0.253 | 0.407 | 0.250 |
| 6h | 84.388 | 4.25% | 0.897 | 0.475 | 0.251 | 0.476 | 0.560 |
| 24h | 69.455 | 6.58% | 0.907 | 0.491 | 0.250 | 0.493 | 0.674 |
| 7d | 31.109 | 4.84% | 0.900 | 0.499 | 0.250 | 0.518 | 0.756 |
| 30d | 23.744 | 4.78% | 0.900 | 0.500 | 0.250 | 0.510 | 0.729 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 60.550 | 61.447 | 62.173 | 60.683 | 63.347 | 65.178 | 60.641 | 61.273 | 60.808 | 60.917 |
| 6h | 88.130 | 85.053 | 85.361 | 84.399 | 85.883 | 88.391 | 83.974 | 84.236 | 84.160 | 84.388 |
| 24h | 74.345 | 70.460 | 70.031 | 69.480 | 70.805 | 72.645 | 69.389 | 69.275 | 69.281 | 69.455 |
| 7d | 32.690 | 31.538 | 31.413 | 31.136 | 31.838 | 31.939 | 31.098 | 31.058 | 31.054 | 31.109 |
| 30d | 24.936 | 23.999 | 23.931 | 23.796 | 24.280 | 24.197 | 23.722 | 23.689 | 23.702 | 23.744 |

## Next candle

- candle starting 2026-12-05 18:32 UTC, last close 1328.02
- P(up) 0.5183, return quantiles (bp): {'05': -41.382, '10': -30.827, '25': -14.64, '40': -5.231, '50': 1.144, '60': 7.082, '75': 15.924, '90': 27.058, '95': 37.156}
- changepoint probability 0.0416, regime age 49.1 min
- agent weights: empirical 0.003, ewma 0.043, garch 0.051, har 0.265, bocpd 0.015, hmm 0.003, online_qr 0.326, lgbm 0.293

## Learning log

- 2026-12-03 12:00 UTC: {"garch": {"alpha": 0.1159, "beta": 0.8071}, "hmm": {"sd_bp": [5.09, 9.02, 25.37], "stay": [0.97, 0.923, 0.786]}}
- 2026-12-04 00:00 UTC: {"garch": {"alpha": 0.0933, "beta": 0.8909}, "hmm": {"sd_bp": [5.38, 10.42, 28.03], "stay": [0.978, 0.937, 0.869]}, "lgbm": {"challenger_loss": 0.25247, "champion_loss": 0.25255, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4761, "challengers": 3, "chance_loss": 0.60256, "widened": true, "champion_loss": 0.47657, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36268, "challengers": 3, "chance_loss": 0.47699, "widened": true, "champion_loss": 0.36221, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27451, "challengers": 3, "chance_loss": 0.37305, "widened": true, "champion_loss": 0.27458, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19518, "challengers": 3, "chance_loss": 0.26813, "widened": true, "champion_loss": 0.19562, "promoted": true}}
- 2026-12-04 12:00 UTC: {"garch": {"alpha": 0.0916, "beta": 0.8982}, "hmm": {"sd_bp": [5.52, 11.23, 29.35], "stay": [0.982, 0.95, 0.862]}}
- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- HMM volatility states (sd, bp per minute): [5.66, 14.01, 54.38], current probabilities: [0.002, 0.92, 0.078]
- live generator: {'versions': 60, 'latest_effective': '2026-12-05 18:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.292, 'l_abs': 0.801, 'l_hi': 0.807, 'l_lo': 0.775, 'b05': 0.835, 'b25': 0.802, 'b75': 0.751, 'b95': 0.789}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.6], [1.2, 1.6], [1.3, 1.5], [1.2, 1.5], [1.2, 1.6], [1.2, 1.5], [1.3, 1.6], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.514, 18.162, 23.223, 29.926, 4.104, 3.939, 101.466, 880.608, 3.439, 5.959, 1408.743, 660.155, 621.123, 1083.579]}
- calibration offsets (in sigma): {'05': 0.0255, '10': -0.029, '25': -0.0125, '40': -0.016, '50': 0.015, '60': 0.036, '75': 0.0125, '90': -0.101, '95': -0.0855}
