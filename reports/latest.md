# ETH-USD 60s candle generator - report

- generated: 2026-12-30 22:22 UTC
- last closed candle: 2026-12-30 22:22 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.542 (96) | 0.492 (670) [0.464, 0.519] | 0.494 (2869) [0.483, 0.505] | 0.509 (11404) [0.502, 0.518] | 0.509 (8432) [0.500, 0.518] | 0.528 (89) | 0.500 | flat -0.006 (noise 0.027) |
| colour_clear | 0.554 (805) | 0.543 (5353) [0.531, 0.553] | 0.541 (23060) [0.537, 0.546] | 0.532 (93011) [0.527, 0.536] | 0.544 (68773) [0.541, 0.547] | 0.537 (739) | 0.500 | flat -0.001 (noise 0.010) |
| colour_confident | 0.604 (240) | 0.601 (1504) [0.585, 0.617] | 0.588 (4474) [0.577, 0.600] | 0.585 (13222) [0.578, 0.592] | 0.585 (13222) [0.578, 0.592] | 0.644 (202) | 0.500 | flat +0.003 (noise 0.021) |
| colour_next | 0.551 (1433) | 0.538 (10032) [0.532, 0.543] | 0.531 (42897) [0.528, 0.535] | 0.523 (170157) [0.521, 0.526] | 0.531 (125808) [0.529, 0.534] | 0.526 (1339) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.503 (20062) | 0.502 (140448) [0.499, 0.505] | 0.502 (600481) [0.500, 0.503] | 0.501 (2382121) [0.501, 0.502] | 0.502 (1761235) [0.501, 0.502] | 0.505 (18746) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.661 (65) | 0.651 (478) [0.626, 0.674] | 0.628 (1217) [0.609, 0.645] | 0.617 (3572) [0.604, 0.629] | 0.617 (3572) [0.604, 0.629] | 0.657 (67) | 0.500 | flat +0.069 (noise 0.041) |
| reversal_k13_next | 0.421 (76) | 0.375 (392) [0.340, 0.405] | 0.325 (1706) [0.305, 0.344] | 0.320 (7479) [0.311, 0.328] | 0.328 (5374) [0.318, 0.337] | 0.325 (77) | 0.079 | flat +0.034 (noise 0.035) |
| reversal_k13_now | 0.692 (52) | 0.568 (391) [0.530, 0.612] | 0.578 (1547) [0.555, 0.600] | 0.577 (6139) [0.567, 0.588] | 0.576 (4667) [0.564, 0.590] | 0.592 (49) | 0.079 | flat -0.037 (noise 0.037) |
| reversal_k3_next | 0.614 (70) | 0.657 (493) [0.639, 0.674] | 0.626 (2909) [0.612, 0.639] | 0.601 (10782) [0.594, 0.608] | 0.605 (8342) [0.597, 0.614] | 0.714 (56) | 0.297 | flat +0.033 (noise 0.028) |
| reversal_k3_now | 0.971 (69) | 0.947 (494) [0.942, 0.955] | 0.938 (2000) [0.928, 0.946] | 0.936 (7111) [0.932, 0.941] | 0.934 (5348) [0.929, 0.939] | 0.915 (47) | 0.297 | flat +0.017 (noise 0.016) |
| reversal_k5_next | 0.559 (102) | 0.522 (523) [0.484, 0.562] | 0.488 (2680) [0.471, 0.505] | 0.487 (9220) [0.478, 0.496] | 0.485 (7230) [0.474, 0.496] | 0.567 (60) | 0.189 | flat +0.043 (noise 0.029) |
| reversal_k5_now | 0.842 (57) | 0.836 (396) [0.819, 0.854] | 0.829 (1703) [0.812, 0.844] | 0.821 (6581) [0.813, 0.829] | 0.815 (4970) [0.806, 0.825] | 0.795 (44) | 0.190 | flat +0.009 (noise 0.027) |
| reversal_k8_next | 0.449 (69) | 0.430 (421) [0.399, 0.462] | 0.408 (1992) [0.391, 0.425] | 0.401 (8882) [0.393, 0.410] | 0.403 (6776) [0.394, 0.413] | 0.426 (68) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.746 (55) | 0.708 (401) [0.693, 0.722] | 0.720 (1583) [0.701, 0.738] | 0.701 (6316) [0.691, 0.712] | 0.697 (4729) [0.686, 0.709] | 0.688 (48) | 0.123 | flat -0.056 (noise 0.038) |
| overall | 0.509 (22141) | 0.507 (154661) [0.504, 0.510] | 0.506 (662367) [0.505, 0.508] | 0.505 (2626192) [0.504, 0.506] | 0.506 (1942911) [0.505, 0.507] | 0.508 (20623) | - | flat +0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09097, 0.1337] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.538, 'levels': [{'threshold': 0.09097, 'calls_per_day': 147.2, 'win_rate': 0.6348}, {'threshold': 0.1337, 'calls_per_day': 37.8, 'win_rate': 0.6654}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42896, 'rate': 0.5312}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15325 | 0.373 | 0.532 (15127) | 0.590 (2157) | 0.772 (2605) |
| volatility: normal | 15324 | 0.382 | 0.530 (15261) | 0.604 (1526) | 0.787 (2414) |
| volatility: wild | 15324 | 0.388 | 0.532 (15281) | 0.573 (1136) | 0.779 (2182) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.593 (1682) | 0.777 (2403) |
| session: Europe 08-13 | 9600 | 0.382 | 0.539 (9555) | 0.607 (1035) | 0.770 (1513) |
| session: US 13-21 | 15351 | 0.384 | 0.536 (15166) | 0.599 (1470) | 0.792 (2439) |
| session: late 21-24 | 5662 | 0.374 | 0.516 (5648) | 0.538 (632) | 0.766 (846) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.378 | 0.368 | 0.346 | 0.346 | 0.467 | 0.260 | 0.496 | 1.001 |
| 6h | 360 | 0.402 | 0.402 | 0.326 | 0.356 | 0.514 | 0.282 | 0.521 | 1.178 |
| 24h | 1440 | 0.384 | 0.375 | 0.304 | 0.327 | 0.528 | 0.269 | 0.499 | 1.187 |
| 7d | 10080 | 0.378 | 0.371 | 0.286 | 0.317 | 0.536 | 0.267 | 0.490 | 1.220 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.330 | 0.531 | 0.264 | 0.498 | 1.219 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.378 / 0.467 / 0.817; 2: 0.364 / 0.550 / 0.783; 3: 0.365 / 0.500 / 0.683; 4: 0.353 / 0.450 / 0.650; 5: 0.374 / 0.550 / 0.617; 6: 0.336 / 0.417 / 0.567; 7: 0.401 / 0.650 / 0.550; 8: 0.374 / 0.583 / 0.600; 9: 0.348 / 0.483 / 0.517; 10: 0.371 / 0.600 / 0.633; 11: 0.322 / 0.433 / 0.517; 12: 0.345 / 0.517 / 0.500; 13: 0.354 / 0.500 / 0.450; 14: 0.351 / 0.533 / 0.517; 15: 0.369 / 0.517 / 0.483
- 6h: 1: 0.402 / 0.514 / 0.919; 2: 0.388 / 0.511 / 0.936; 3: 0.402 / 0.547 / 0.842; 4: 0.391 / 0.500 / 0.872; 5: 0.383 / 0.475 / 0.844; 6: 0.393 / 0.483 / 0.825; 7: 0.389 / 0.517 / 0.842; 8: 0.392 / 0.525 / 0.897; 9: 0.380 / 0.461 / 0.839; 10: 0.391 / 0.547 / 0.906; 11: 0.387 / 0.486 / 0.831; 12: 0.391 / 0.525 / 0.817; 13: 0.372 / 0.456 / 0.808; 14: 0.391 / 0.508 / 0.825; 15: 0.390 / 0.489 / 0.819
- 24h: 1: 0.384 / 0.528 / 0.898; 2: 0.374 / 0.518 / 0.919; 3: 0.376 / 0.516 / 0.894; 4: 0.371 / 0.512 / 0.908; 5: 0.370 / 0.508 / 0.905; 6: 0.365 / 0.490 / 0.892; 7: 0.368 / 0.500 / 0.916; 8: 0.367 / 0.509 / 0.894; 9: 0.359 / 0.482 / 0.886; 10: 0.366 / 0.503 / 0.892; 11: 0.366 / 0.499 / 0.881; 12: 0.366 / 0.511 / 0.876; 13: 0.361 / 0.500 / 0.872; 14: 0.366 / 0.510 / 0.874; 15: 0.366 / 0.510 / 0.872
- 7d: 1: 0.378 / 0.536 / 0.896; 2: 0.361 / 0.489 / 0.901; 3: 0.366 / 0.510 / 0.900; 4: 0.360 / 0.489 / 0.900; 5: 0.362 / 0.501 / 0.900; 6: 0.363 / 0.508 / 0.900; 7: 0.360 / 0.499 / 0.901; 8: 0.361 / 0.513 / 0.902; 9: 0.359 / 0.502 / 0.901; 10: 0.357 / 0.495 / 0.902; 11: 0.360 / 0.501 / 0.901; 12: 0.361 / 0.508 / 0.900; 13: 0.359 / 0.507 / 0.899; 14: 0.360 / 0.508 / 0.900; 15: 0.357 / 0.497 / 0.900
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.368 / 0.497 / 0.901; 3: 0.369 / 0.504 / 0.900; 4: 0.366 / 0.497 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.367 / 0.500 / 0.899; 7: 0.365 / 0.501 / 0.899; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.506 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.505 / 0.899; 12: 0.365 / 0.504 / 0.899; 13: 0.365 / 0.505 / 0.899; 14: 0.364 / 0.504 / 0.899; 15: 0.364 / 0.499 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.099 (body 0.061, range 0.136); 'price stays where it was' would score 0.125; colour right 0.467; typical miss of the close 25.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.142 (body 0.093, range 0.191); 'price stays where it was' would score 0.141; colour right 0.514; typical miss of the close 13.0 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.135 (body 0.091, range 0.180); 'price stays where it was' would score 0.134; colour right 0.512; typical miss of the close 11.6 bp; chain ended on the right side 0.542 of 96 chains; n=1440
- 7d: match 0.124 (body 0.082, range 0.166); 'price stays where it was' would score 0.128; colour right 0.510; typical miss of the close 10.7 bp; chain ended on the right side 0.499 of 670 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.505; typical miss of the close 14.1 bp; chain ended on the right side 0.495 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.191 / 8.4; 3: 0.160 / 10.4; 4: 0.134 / 11.2; 5: 0.120 / 12.2; 6: 0.121 / 13.6; 7: 0.101 / 14.3; 8: 0.098 / 15.9; 9: 0.090 / 16.4; 10: 0.077 / 17.6; 11: 0.078 / 17.9; 12: 0.075 / 18.5; 13: 0.069 / 18.9; 14: 0.066 / 19.5; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 215656, probability skill vs chance 0.2335, widened contest next: False
  - now: threshold 0.8442, hit rate recent 0.9396 / long run 0.9404
    - 6h: 18 calls (73 a day), hit rate 0.944, chance 0.315, naive rule 0.511, lift 2.99x
    - 24h: 51 calls (51 a day), hit rate 0.922, chance 0.288, naive rule 0.486, lift 3.20x
    - 7d: 486 calls (69 a day), hit rate 0.944, chance 0.301, naive rule 0.526, lift 3.13x
    - 30d: 1989 calls (66 a day), hit rate 0.937, chance 0.303, naive rule 0.524, lift 3.10x
  - next: threshold 0.5919, hit rate recent 0.669 / long run 0.6447
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.315, lift 2.31x
    - 24h: 59 calls (59 a day), hit rate 0.712, chance 0.288, lift 2.47x
    - 7d: 448 calls (64 a day), hit rate 0.665, chance 0.301, lift 2.21x
    - 30d: 2884 calls (96 a day), hit rate 0.626, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.514; 0.35: 537, 0.539; 0.40: 510, 0.561; 0.45: 459, 0.603; 0.50: 398, 0.658; 0.55: 344, 0.714; 0.60: 296, 0.761; 0.65: 246, 0.800; 0.70: 191, 0.839; 0.75: 142, 0.879; 0.80: 98, 0.918; 0.85: 51, 0.946; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 612, 0.437; 0.35: 519, 0.477; 0.40: 429, 0.513; 0.45: 347, 0.546; 0.50: 258, 0.569; 0.55: 138, 0.604; 0.60: 36, 0.635; 0.65: 5, 0.717
- **K=5**: model 1798416000, labels learned 215654, probability skill vs chance 0.2347, widened contest next: False
  - now: threshold 0.6999, hit rate recent 0.8228 / long run 0.8289
    - 6h: 16 calls (65 a day), hit rate 0.938, chance 0.159, naive rule 0.353, lift 5.91x
    - 24h: 48 calls (48 a day), hit rate 0.812, chance 0.175, naive rule 0.398, lift 4.65x
    - 7d: 382 calls (55 a day), hit rate 0.832, chance 0.190, naive rule 0.443, lift 4.38x
    - 30d: 1701 calls (57 a day), hit rate 0.828, chance 0.193, naive rule 0.439, lift 4.29x
  - next: threshold 0.4707, hit rate recent 0.5663 / long run 0.5099
    - 6h: 10 calls (41 a day), hit rate 0.400, chance 0.159, lift 2.52x
    - 24h: 67 calls (67 a day), hit rate 0.582, chance 0.175, lift 3.33x
    - 7d: 476 calls (68 a day), hit rate 0.536, chance 0.190, lift 2.82x
    - 30d: 2662 calls (89 a day), hit rate 0.490, chance 0.193, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.438; 0.35: 377, 0.474; 0.40: 314, 0.532; 0.45: 252, 0.594; 0.50: 195, 0.650; 0.55: 145, 0.705; 0.60: 113, 0.746; 0.65: 83, 0.785; 0.70: 55, 0.832; 0.75: 24, 0.860; 0.80: 2, 0.961
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.398; 0.35: 271, 0.435; 0.40: 180, 0.467; 0.45: 86, 0.501; 0.50: 24, 0.553; 0.55: 4, 0.484; 0.60: 0, 0.571
- **K=8**: model 1798588800, labels learned 215651, probability skill vs chance 0.2196, widened contest next: False
  - now: threshold 0.5886, hit rate recent 0.7054 / long run 0.7176
    - 6h: 18 calls (74 a day), hit rate 0.667, chance 0.103, naive rule 0.285, lift 6.48x
    - 24h: 51 calls (51 a day), hit rate 0.706, chance 0.124, naive rule 0.347, lift 5.69x
    - 7d: 396 calls (57 a day), hit rate 0.707, chance 0.126, naive rule 0.377, lift 5.62x
    - 30d: 1579 calls (53 a day), hit rate 0.721, chance 0.127, naive rule 0.376, lift 5.69x
  - next: threshold 0.38, hit rate recent 0.4517 / long run 0.4259
    - 6h: 18 calls (74 a day), hit rate 0.389, chance 0.103, lift 3.78x
    - 24h: 72 calls (73 a day), hit rate 0.431, chance 0.124, lift 3.47x
    - 7d: 434 calls (62 a day), hit rate 0.431, chance 0.126, lift 3.42x
    - 30d: 1993 calls (66 a day), hit rate 0.409, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.415; 0.35: 224, 0.471; 0.40: 166, 0.537; 0.45: 121, 0.592; 0.50: 90, 0.634; 0.55: 67, 0.683; 0.60: 47, 0.731; 0.65: 28, 0.757; 0.70: 11, 0.766; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.360; 0.35: 102, 0.395; 0.40: 35, 0.418; 0.45: 8, 0.453; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 215646, probability skill vs chance 0.1966, widened contest next: False
  - now: threshold 0.4768, hit rate recent 0.6043 / long run 0.5856
    - 6h: 16 calls (67 a day), hit rate 0.438, chance 0.057, naive rule 0.210, lift 7.74x
    - 24h: 52 calls (53 a day), hit rate 0.615, chance 0.074, naive rule 0.287, lift 8.31x
    - 7d: 386 calls (55 a day), hit rate 0.562, chance 0.078, naive rule 0.319, lift 7.21x
    - 30d: 1547 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.326, lift 7.07x
  - next: threshold 0.3089, hit rate recent 0.3567 / long run 0.3461
    - 6h: 18 calls (75 a day), hit rate 0.222, chance 0.057, lift 3.93x
    - 24h: 79 calls (80 a day), hit rate 0.329, chance 0.074, lift 4.45x
    - 7d: 423 calls (61 a day), hit rate 0.362, chance 0.078, lift 4.64x
    - 30d: 1720 calls (57 a day), hit rate 0.328, chance 0.082, lift 4.02x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.397; 0.35: 113, 0.468; 0.40: 81, 0.518; 0.45: 60, 0.559; 0.50: 42, 0.593; 0.55: 27, 0.624; 0.60: 13, 0.635; 0.65: 3, 0.673; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.320; 0.35: 22, 0.352; 0.40: 5, 0.358; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 31.819 | 3.03% | 0.817 | 0.467 | 0.256 | 0.383 | 0.409 |
| 6h | 20.221 | 1.40% | 0.914 | 0.483 | 0.251 | 0.500 | 0.453 |
| 24h | 18.646 | 1.98% | 0.903 | 0.495 | 0.251 | 0.494 | 0.518 |
| 7d | 17.238 | 2.39% | 0.900 | 0.499 | 0.250 | 0.508 | 0.502 |
| 30d | 23.961 | 3.41% | 0.900 | 0.500 | 0.250 | 0.513 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 32.812 | 31.994 | 31.915 | 31.516 | 32.764 | 32.173 | 31.902 | 31.989 | 31.770 | 31.819 |
| 6h | 20.508 | 20.280 | 20.245 | 20.352 | 20.570 | 20.348 | 20.238 | 20.246 | 20.205 | 20.221 |
| 24h | 19.023 | 18.769 | 18.685 | 18.666 | 19.084 | 18.798 | 18.616 | 18.665 | 18.612 | 18.646 |
| 7d | 17.660 | 17.390 | 17.370 | 17.266 | 17.673 | 17.496 | 17.220 | 17.204 | 17.207 | 17.238 |
| 30d | 24.808 | 24.213 | 24.201 | 23.993 | 24.579 | 24.459 | 23.948 | 23.898 | 23.917 | 23.961 |

## Next candle

- candle starting 2026-12-30 22:22 UTC, last close 1587.46
- P(up) 0.4944, return quantiles (bp): {'05': -17.875, '10': -13.501, '25': -8.155, '40': -3.783, '50': -0.157, '60': 2.847, '75': 7.92, '90': 16.28, '95': 22.388}
- changepoint probability 0.3513, regime age 10.7 min
- agent weights: empirical 0.012, ewma 0.115, garch 0.156, har 0.164, bocpd 0.013, hmm 0.064, online_qr 0.265, lgbm 0.212

## Learning log

- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- HMM volatility states (sd, bp per minute): [3.82, 6.8, 19.82], current probabilities: [0.225, 0.758, 0.017]
- live generator: {'versions': 60, 'latest_effective': '2026-12-30 22:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.518, 'l_abs': 0.621, 'l_hi': 0.772, 'l_lo': 0.722, 'b05': 0.769, 'b25': 0.648, 'b75': 0.688, 'b95': 0.779}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.34, 2.31, 2.568, 3.117, 3.706, 3.629, 3.183, 4.131, 3.573, 4.968, 5.746, 6.237, 5.752, 6.335]}
- calibration offsets (in sigma): {'05': 0.0805, '10': 0.081, '25': -0.0175, '40': -0.016, '50': 0.035, '60': 0.056, '75': 0.0675, '90': 0.049, '95': 0.0395}
