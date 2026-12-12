# ETH-USD 60s candle generator - report

- generated: 2026-12-12 18:55 UTC
- last closed candle: 2026-12-12 18:55 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: reversal_k3_next 0.601 in the last 7 days, -0.056 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.448 (96) | 0.487 (671) [0.466, 0.510] | 0.507 (2876) [0.493, 0.522] | 0.512 (9686) [0.503, 0.522] | 0.512 (6714) [0.501, 0.523] | 0.533 (75) | 0.500 | flat -0.027 (noise 0.027) |
| colour_clear | 0.537 (816) | 0.543 (5425) [0.535, 0.553] | 0.547 (23574) [0.541, 0.553] | 0.530 (79343) [0.525, 0.534] | 0.544 (55105) [0.540, 0.548] | 0.559 (621) | 0.500 | flat +0.008 (noise 0.010) |
| colour_confident | 0.527 (129) | 0.581 (739) [0.551, 0.614] | 0.565 (4425) [0.554, 0.576] | 0.580 (10175) [0.572, 0.589] | 0.580 (10175) [0.572, 0.589] | 0.579 (183) | 0.500 | flat +0.020 (noise 0.024) |
| colour_next | 0.518 (1438) | 0.528 (10049) [0.519, 0.539] | 0.532 (43051) [0.528, 0.536] | 0.521 (144484) [0.518, 0.525] | 0.531 (100135) [0.528, 0.533] | 0.541 (1132) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.503 (20132) | 0.501 (140686) [0.499, 0.503] | 0.502 (602714) [0.501, 0.503] | 0.501 (2022776) [0.501, 0.502] | 0.502 (1401890) [0.501, 0.502] | 0.506 (15848) | 0.500 | flat -0.004 (noise 0.002) |
| colour_strong | 0.606 (33) | 0.601 (158) [0.569, 0.648] | 0.586 (1180) [0.562, 0.608] | 0.611 (2693) [0.595, 0.625] | 0.611 (2693) [0.595, 0.625] | 0.655 (58) | 0.500 | flat -0.022 (noise 0.049) |
| reversal_k13_next | 0.297 (64) | 0.285 (445) [0.258, 0.318] | 0.317 (1859) [0.299, 0.337] | 0.316 (6555) [0.307, 0.325] | 0.323 (4450) [0.313, 0.334] | 0.278 (36) | 0.078 | flat -0.045 (noise 0.031) |
| reversal_k13_now | 0.654 (52) | 0.554 (354) [0.515, 0.595] | 0.575 (1551) [0.551, 0.599] | 0.574 (5209) [0.562, 0.585] | 0.571 (3737) [0.558, 0.586] | 0.622 (45) | 0.078 | flat -0.024 (noise 0.039) |
| reversal_k3_next | 0.587 (104) | 0.601 (835) [0.582, 0.621] | 0.611 (3026) [0.596, 0.627] | 0.596 (9128) [0.588, 0.603] | 0.599 (6688) [0.589, 0.609] | 0.635 (52) | 0.295 | down -0.056 (noise 0.026) |
| reversal_k3_now | 0.961 (77) | 0.928 (557) [0.912, 0.943] | 0.933 (1866) [0.924, 0.942] | 0.935 (5948) [0.930, 0.940] | 0.932 (4185) [0.926, 0.937] | 0.954 (65) | 0.295 | flat -0.012 (noise 0.019) |
| reversal_k5_next | 0.410 (83) | 0.464 (470) [0.432, 0.504] | 0.483 (1941) [0.462, 0.506] | 0.484 (7398) [0.475, 0.495] | 0.481 (5408) [0.469, 0.493] | 0.436 (55) | 0.187 | flat -0.024 (noise 0.032) |
| reversal_k5_now | 0.839 (62) | 0.810 (436) [0.770, 0.849] | 0.804 (1755) [0.788, 0.821] | 0.817 (5560) [0.808, 0.825] | 0.808 (3949) [0.798, 0.819] | 0.879 (58) | 0.188 | flat -0.014 (noise 0.030) |
| reversal_k8_next | 0.317 (82) | 0.373 (528) [0.339, 0.411] | 0.402 (2194) [0.382, 0.422] | 0.398 (7766) [0.389, 0.407] | 0.398 (5660) [0.388, 0.410] | 0.367 (49) | 0.122 | flat -0.042 (noise 0.031) |
| reversal_k8_now | 0.640 (50) | 0.683 (366) [0.658, 0.708] | 0.685 (1680) [0.666, 0.705] | 0.695 (5375) [0.685, 0.706] | 0.688 (3788) [0.676, 0.701] | 0.654 (52) | 0.122 | flat -0.047 (noise 0.033) |
| overall | 0.505 (22240) | 0.505 (155397) [0.504, 0.507] | 0.506 (664513) [0.506, 0.507] | 0.505 (2229885) [0.504, 0.505] | 0.506 (1546604) [0.505, 0.506] | 0.511 (17467) | - | flat -0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07638, 0.1087] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5281, 'levels': [{'threshold': 0.07638, 'calls_per_day': 148.2, 'win_rate': 0.5773}, {'threshold': 0.1087, 'calls_per_day': 37.7, 'win_rate': 0.6038}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43052, 'rate': 0.5323}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15259 | 0.377 | 0.529 (15185) | 0.560 (1956) | 0.756 (2610) |
| volatility: normal | 15259 | 0.385 | 0.534 (15211) | 0.578 (1542) | 0.762 (2398) |
| volatility: wild | 15257 | 0.391 | 0.532 (15226) | 0.556 (1177) | 0.755 (2298) |
| session: Asia 00-08 | 15360 | 0.381 | 0.526 (15312) | 0.553 (1646) | 0.764 (2391) |
| session: Europe 08-13 | 9600 | 0.381 | 0.534 (9560) | 0.586 (1025) | 0.768 (1550) |
| session: US 13-21 | 15235 | 0.391 | 0.536 (15190) | 0.585 (1388) | 0.743 (2464) |
| session: late 21-24 | 5580 | 0.378 | 0.530 (5560) | 0.516 (616) | 0.761 (901) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.424 | 0.387 | 0.298 | 0.298 | 0.695 | 0.345 | 0.504 | 1.223 |
| 6h | 360 | 0.393 | 0.385 | 0.312 | 0.362 | 0.534 | 0.266 | 0.519 | 1.126 |
| 24h | 1440 | 0.381 | 0.376 | 0.292 | 0.337 | 0.538 | 0.264 | 0.498 | 1.188 |
| 7d | 10080 | 0.386 | 0.382 | 0.299 | 0.339 | 0.529 | 0.264 | 0.507 | 1.244 |
| 30d | 43200 | 0.385 | 0.378 | 0.298 | 0.333 | 0.532 | 0.267 | 0.502 | 1.204 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.424 / 0.695 / 0.917; 2: 0.344 / 0.458 / 0.617; 3: 0.400 / 0.610 / 1.000; 4: 0.403 / 0.576 / 1.000; 5: 0.383 / 0.525 / 1.000; 6: 0.390 / 0.525 / 1.000; 7: 0.405 / 0.610 / 1.000; 8: 0.374 / 0.525 / 1.000; 9: 0.376 / 0.559 / 0.950; 10: 0.376 / 0.576 / 1.000; 11: 0.353 / 0.525 / 1.000; 12: 0.339 / 0.458 / 1.000; 13: 0.346 / 0.441 / 1.000; 14: 0.368 / 0.458 / 1.000; 15: 0.347 / 0.475 / 0.717
- 6h: 1: 0.393 / 0.534 / 0.900; 2: 0.375 / 0.492 / 0.642; 3: 0.391 / 0.522 / 1.000; 4: 0.387 / 0.539 / 1.000; 5: 0.385 / 0.528 / 1.000; 6: 0.390 / 0.522 / 1.000; 7: 0.385 / 0.500 / 1.000; 8: 0.379 / 0.508 / 1.000; 9: 0.383 / 0.536 / 0.969; 10: 0.381 / 0.528 / 1.000; 11: 0.377 / 0.522 / 1.000; 12: 0.358 / 0.439 / 1.000; 13: 0.366 / 0.447 / 1.000; 14: 0.374 / 0.475 / 1.000; 15: 0.373 / 0.500 / 0.683
- 24h: 1: 0.381 / 0.538 / 0.898; 2: 0.365 / 0.492 / 0.758; 3: 0.370 / 0.512 / 1.000; 4: 0.367 / 0.493 / 1.000; 5: 0.369 / 0.497 / 1.000; 6: 0.366 / 0.492 / 1.000; 7: 0.372 / 0.513 / 1.000; 8: 0.368 / 0.502 / 1.000; 9: 0.366 / 0.511 / 0.982; 10: 0.370 / 0.517 / 1.000; 11: 0.373 / 0.524 / 0.942; 12: 0.363 / 0.477 / 1.000; 13: 0.367 / 0.495 / 1.000; 14: 0.363 / 0.484 / 1.000; 15: 0.369 / 0.525 / 0.782
- 7d: 1: 0.386 / 0.529 / 0.896; 2: 0.372 / 0.494 / 0.881; 3: 0.374 / 0.503 / 0.906; 4: 0.370 / 0.494 / 0.903; 5: 0.373 / 0.500 / 0.909; 6: 0.373 / 0.505 / 0.898; 7: 0.373 / 0.506 / 0.904; 8: 0.370 / 0.498 / 0.908; 9: 0.371 / 0.506 / 0.933; 10: 0.370 / 0.500 / 0.892; 11: 0.372 / 0.509 / 0.905; 12: 0.369 / 0.494 / 0.926; 13: 0.370 / 0.500 / 0.927; 14: 0.369 / 0.498 / 0.919; 15: 0.371 / 0.507 / 0.910
- 30d: 1: 0.385 / 0.532 / 0.898; 2: 0.370 / 0.493 / 0.896; 3: 0.373 / 0.509 / 0.899; 4: 0.369 / 0.498 / 0.898; 5: 0.371 / 0.503 / 0.899; 6: 0.368 / 0.499 / 0.899; 7: 0.369 / 0.504 / 0.901; 8: 0.369 / 0.506 / 0.898; 9: 0.367 / 0.501 / 0.901; 10: 0.368 / 0.506 / 0.898; 11: 0.368 / 0.507 / 0.901; 12: 0.367 / 0.502 / 0.900; 13: 0.366 / 0.501 / 0.901; 14: 0.366 / 0.502 / 0.899; 15: 0.366 / 0.501 / 0.897

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.129 (body 0.080, range 0.179); 'price stays where it was' would score 0.219; colour right 0.424; typical miss of the close 7.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.134 (body 0.083, range 0.185); 'price stays where it was' would score 0.130; colour right 0.475; typical miss of the close 7.7 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.131 (body 0.089, range 0.173); 'price stays where it was' would score 0.142; colour right 0.505; typical miss of the close 8.3 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.507; typical miss of the close 15.6 bp; chain ended on the right side 0.484 of 671 chains; n=10080
- 30d: match 0.125 (body 0.080, range 0.169); 'price stays where it was' would score 0.136; colour right 0.504; typical miss of the close 14.8 bp; chain ended on the right side 0.508 of 2876 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.9; 2: 0.201 / 9.0; 3: 0.165 / 11.4; 4: 0.134 / 12.0; 5: 0.121 / 12.6; 6: 0.121 / 14.6; 7: 0.112 / 15.0; 8: 0.100 / 17.0; 9: 0.088 / 17.6; 10: 0.081 / 18.6; 11: 0.083 / 18.8; 12: 0.080 / 19.6; 13: 0.076 / 19.7; 14: 0.072 / 20.3; 15: 0.064 / 21.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 189529, probability skill vs chance 0.2353, widened contest next: False
  - now: threshold 0.8406, hit rate recent 0.9582 / long run 0.9342
    - 6h: 24 calls (97 a day), hit rate 1.000, chance 0.337, naive rule 0.587, lift 2.97x
    - 24h: 85 calls (85 a day), hit rate 0.965, chance 0.311, naive rule 0.535, lift 3.10x
    - 7d: 553 calls (79 a day), hit rate 0.929, chance 0.302, naive rule 0.516, lift 3.08x
    - 30d: 1882 calls (63 a day), hit rate 0.935, chance 0.297, naive rule 0.515, lift 3.14x
  - next: threshold 0.5719, hit rate recent 0.6544 / long run 0.6129
    - 6h: 9 calls (37 a day), hit rate 0.889, chance 0.337, lift 2.64x
    - 24h: 71 calls (71 a day), hit rate 0.690, chance 0.311, lift 2.22x
    - 7d: 809 calls (116 a day), hit rate 0.602, chance 0.302, lift 2.00x
    - 30d: 3029 calls (101 a day), hit rate 0.613, chance 0.297, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.510; 0.35: 531, 0.534; 0.40: 499, 0.561; 0.45: 446, 0.611; 0.50: 390, 0.665; 0.55: 340, 0.716; 0.60: 290, 0.763; 0.65: 240, 0.797; 0.70: 189, 0.829; 0.75: 145, 0.868; 0.80: 98, 0.908; 0.85: 40, 0.953; 0.90: 1, 0.905
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 587, 0.440; 0.35: 492, 0.481; 0.40: 391, 0.522; 0.45: 305, 0.554; 0.50: 210, 0.581; 0.55: 92, 0.609; 0.60: 17, 0.628; 0.65: 2, 0.717
- **K=5**: model 1797033600, labels learned 189527, probability skill vs chance 0.2199, widened contest next: True
  - now: threshold 0.6975, hit rate recent 0.8533 / long run 0.8154
    - 6h: 21 calls (86 a day), hit rate 0.810, chance 0.203, naive rule 0.483, lift 4.00x
    - 24h: 71 calls (71 a day), hit rate 0.887, chance 0.200, naive rule 0.453, lift 4.43x
    - 7d: 439 calls (63 a day), hit rate 0.809, chance 0.188, naive rule 0.420, lift 4.30x
    - 30d: 1772 calls (59 a day), hit rate 0.809, chance 0.190, naive rule 0.425, lift 4.26x
  - next: threshold 0.4394, hit rate recent 0.421 / long run 0.4657
    - 6h: 11 calls (45 a day), hit rate 0.182, chance 0.203, lift 0.90x
    - 24h: 69 calls (69 a day), hit rate 0.464, chance 0.200, lift 2.32x
    - 7d: 493 calls (70 a day), hit rate 0.454, chance 0.188, lift 2.42x
    - 30d: 1942 calls (65 a day), hit rate 0.484, chance 0.190, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.430; 0.35: 376, 0.470; 0.40: 306, 0.536; 0.45: 246, 0.598; 0.50: 190, 0.648; 0.55: 148, 0.688; 0.60: 116, 0.730; 0.65: 89, 0.769; 0.70: 57, 0.816; 0.75: 24, 0.854; 0.80: 2, 0.917
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 333, 0.402; 0.35: 252, 0.430; 0.40: 160, 0.460; 0.45: 65, 0.487; 0.50: 13, 0.550; 0.55: 2, 0.500
- **K=8**: model 1796601600, labels learned 189524, probability skill vs chance 0.1992, widened contest next: True
  - now: threshold 0.5912, hit rate recent 0.6501 / long run 0.6884
    - 6h: 19 calls (78 a day), hit rate 0.526, chance 0.116, naive rule 0.355, lift 4.55x
    - 24h: 62 calls (62 a day), hit rate 0.694, chance 0.130, naive rule 0.383, lift 5.35x
    - 7d: 371 calls (53 a day), hit rate 0.679, chance 0.122, naive rule 0.353, lift 5.56x
    - 30d: 1699 calls (57 a day), hit rate 0.686, chance 0.124, naive rule 0.360, lift 5.54x
  - next: threshold 0.3595, hit rate recent 0.3446 / long run 0.3834
    - 6h: 9 calls (37 a day), hit rate 0.111, chance 0.116, lift 0.96x
    - 24h: 66 calls (66 a day), hit rate 0.394, chance 0.130, lift 3.04x
    - 7d: 519 calls (74 a day), hit rate 0.370, chance 0.122, lift 3.03x
    - 30d: 2189 calls (73 a day), hit rate 0.401, chance 0.124, lift 3.24x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 277, 0.411; 0.35: 224, 0.467; 0.40: 170, 0.526; 0.45: 123, 0.578; 0.50: 92, 0.624; 0.55: 71, 0.661; 0.60: 48, 0.708; 0.65: 28, 0.754; 0.70: 10, 0.773; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 165, 0.365; 0.35: 94, 0.396; 0.40: 39, 0.422; 0.45: 11, 0.498; 0.50: 2, 0.576; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 189519, probability skill vs chance 0.1906, widened contest next: False
  - now: threshold 0.4803, hit rate recent 0.6215 / long run 0.5718
    - 6h: 17 calls (71 a day), hit rate 0.529, chance 0.086, naive rule 0.368, lift 6.19x
    - 24h: 56 calls (57 a day), hit rate 0.679, chance 0.092, naive rule 0.382, lift 7.38x
    - 7d: 345 calls (49 a day), hit rate 0.559, chance 0.078, naive rule 0.296, lift 7.13x
    - 30d: 1565 calls (52 a day), hit rate 0.576, chance 0.080, naive rule 0.309, lift 7.20x
  - next: threshold 0.3217, hit rate recent 0.2939 / long run 0.3056
    - 6h: 7 calls (29 a day), hit rate 0.143, chance 0.086, lift 1.67x
    - 24h: 46 calls (46 a day), hit rate 0.326, chance 0.092, lift 3.55x
    - 7d: 436 calls (62 a day), hit rate 0.284, chance 0.078, lift 3.63x
    - 30d: 1842 calls (61 a day), hit rate 0.317, chance 0.080, lift 3.96x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.402; 0.35: 114, 0.462; 0.40: 79, 0.518; 0.45: 57, 0.564; 0.50: 40, 0.592; 0.55: 24, 0.632; 0.60: 10, 0.650; 0.65: 2, 0.575
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.317; 0.35: 21, 0.372; 0.40: 4, 0.398; 0.45: 0, 0.385

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 13.830 | 1.90% | 0.900 | 0.467 | 0.246 | 0.627 | 0.222 |
| 6h | 12.842 | 1.62% | 0.908 | 0.472 | 0.249 | 0.514 | 0.310 |
| 24h | 12.787 | 4.43% | 0.903 | 0.499 | 0.249 | 0.523 | 0.346 |
| 7d | 25.163 | 2.95% | 0.900 | 0.500 | 0.250 | 0.516 | 0.569 |
| 30d | 25.776 | 4.20% | 0.900 | 0.500 | 0.250 | 0.511 | 0.708 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 14.098 | 14.051 | 14.042 | 13.943 | 14.476 | 14.444 | 13.823 | 13.708 | 13.828 | 13.830 |
| 6h | 13.053 | 13.006 | 12.967 | 12.885 | 13.223 | 13.423 | 12.823 | 12.775 | 12.820 | 12.842 |
| 24h | 13.381 | 12.912 | 13.026 | 12.827 | 13.158 | 13.598 | 12.765 | 12.717 | 12.772 | 12.787 |
| 7d | 25.929 | 25.351 | 25.387 | 25.206 | 25.783 | 25.730 | 25.148 | 25.098 | 25.121 | 25.163 |
| 30d | 26.907 | 26.037 | 25.980 | 25.806 | 26.373 | 26.272 | 25.760 | 25.720 | 25.733 | 25.776 |

## Next candle

- candle starting 2026-12-12 18:55 UTC, last close 1458.37
- P(up) 0.5289, return quantiles (bp): {'05': -7.172, '10': -5.425, '25': -2.89, '40': -0.86, '50': 0.341, '60': 1.343, '75': 2.554, '90': 5.429, '95': 6.828}
- changepoint probability 0.0399, regime age 80.6 min
- agent weights: empirical 0.012, ewma 0.085, garch 0.055, har 0.180, bocpd 0.018, hmm 0.003, online_qr 0.265, lgbm 0.381

## Learning log

- 2026-12-10 12:00 UTC: {"garch": {"alpha": 0.0812, "beta": 0.874}, "hmm": {"sd_bp": [6.89, 14.49, 44.9], "stay": [0.956, 0.898, 0.529]}}
- 2026-12-11 00:00 UTC: {"garch": {"alpha": 0.0778, "beta": 0.874}, "hmm": {"sd_bp": [6.77, 13.75, 39.9], "stay": [0.958, 0.899, 0.591]}, "lgbm": {"challenger_loss": 0.2469, "champion_loss": 0.24705, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48632, "challengers": 1, "chance_loss": 0.61292, "widened": false, "champion_loss": 0.48372, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37372, "challengers": 3, "chance_loss": 0.48222, "widened": true, "champion_loss": 0.37389, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2752, "challengers": 1, "chance_loss": 0.37169, "widened": false, "champion_loss": 0.27399, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19271, "challengers": 1, "chance_loss": 0.26445, "widened": false, "champion_loss": 0.19102, "promoted": false}}
- 2026-12-11 12:00 UTC: {"garch": {"alpha": 0.0804, "beta": 0.8737}, "hmm": {"sd_bp": [6.71, 13.34, 36.71], "stay": [0.961, 0.891, 0.664]}}
- 2026-12-12 00:00 UTC: {"garch": {"alpha": 0.0853, "beta": 0.8708}, "hmm": {"sd_bp": [6.5, 12.79, 35.95], "stay": [0.966, 0.894, 0.679]}, "lgbm": {"challenger_loss": 0.25136, "champion_loss": 0.25135, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48706, "challengers": 1, "chance_loss": 0.60819, "widened": false, "champion_loss": 0.48382, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37204, "challengers": 3, "chance_loss": 0.47932, "widened": true, "champion_loss": 0.37226, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2778, "challengers": 1, "chance_loss": 0.371, "widened": false, "champion_loss": 0.27568, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19793, "challengers": 1, "chance_loss": 0.27164, "widened": false, "champion_loss": 0.19636, "promoted": false}}
- 2026-12-12 12:00 UTC: {"garch": {"alpha": 0.0863, "beta": 0.8842}, "hmm": {"sd_bp": [5.81, 11.93, 34.33], "stay": [0.963, 0.903, 0.688]}}
- HMM volatility states (sd, bp per minute): [5.81, 11.93, 34.33], current probabilities: [0.943, 0.055, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-12 19:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.28, 'l_abs': 0.68, 'l_hi': 0.73, 'l_lo': 0.654, 'b05': 0.726, 'b25': 0.664, 'b75': 0.647, 'b95': 0.723}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.4, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5]], 'cone_width': [67.261, 5.437, 12.925, 4.361, 6.462, 1.795, 18.425, 1.035, 16.933, 2.094, 7.275, 2.736, 12.498, 140.054]}
- calibration offsets (in sigma): {'05': 0.047, '10': -0.026, '25': -0.065, '40': -0.014, '50': 0.01, '60': -0.006, '75': -0.055, '90': -0.014, '95': -0.057}
