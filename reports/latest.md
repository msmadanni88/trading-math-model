# ETH-USD 60s candle generator - report

- generated: 2026-12-30 16:28 UTC
- last closed candle: 2026-12-30 16:28 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.542 (96) | 0.492 (670) [0.464, 0.519] | 0.494 (2869) [0.483, 0.505] | 0.509 (11404) [0.502, 0.518] | 0.509 (8432) [0.500, 0.518] | 0.538 (65) | 0.500 | flat -0.006 (noise 0.027) |
| colour_clear | 0.554 (805) | 0.543 (5353) [0.531, 0.553] | 0.541 (23060) [0.537, 0.546] | 0.532 (93011) [0.527, 0.536] | 0.544 (68773) [0.541, 0.547] | 0.541 (521) | 0.500 | flat -0.001 (noise 0.010) |
| colour_confident | 0.604 (240) | 0.601 (1504) [0.585, 0.617] | 0.588 (4474) [0.577, 0.600] | 0.585 (13222) [0.578, 0.592] | 0.585 (13222) [0.578, 0.592] | 0.660 (153) | 0.500 | flat +0.003 (noise 0.021) |
| colour_next | 0.551 (1433) | 0.538 (10032) [0.532, 0.543] | 0.531 (42897) [0.528, 0.535] | 0.523 (170157) [0.521, 0.526] | 0.531 (125808) [0.529, 0.534] | 0.530 (985) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.503 (20062) | 0.502 (140448) [0.499, 0.505] | 0.502 (600481) [0.500, 0.503] | 0.501 (2382121) [0.501, 0.502] | 0.502 (1761235) [0.501, 0.502] | 0.505 (13790) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.661 (65) | 0.651 (478) [0.626, 0.674] | 0.628 (1217) [0.609, 0.645] | 0.617 (3572) [0.604, 0.629] | 0.617 (3572) [0.604, 0.629] | 0.706 (51) | 0.500 | flat +0.069 (noise 0.041) |
| reversal_k13_next | 0.421 (76) | 0.375 (392) [0.340, 0.405] | 0.325 (1706) [0.305, 0.344] | 0.320 (7479) [0.311, 0.328] | 0.328 (5374) [0.318, 0.337] | 0.345 (58) | 0.079 | flat +0.034 (noise 0.035) |
| reversal_k13_now | 0.692 (52) | 0.568 (391) [0.530, 0.612] | 0.578 (1547) [0.555, 0.600] | 0.577 (6139) [0.567, 0.588] | 0.576 (4667) [0.564, 0.590] | 0.656 (32) | 0.079 | flat -0.037 (noise 0.037) |
| reversal_k3_next | 0.614 (70) | 0.657 (493) [0.639, 0.674] | 0.626 (2909) [0.612, 0.639] | 0.601 (10782) [0.594, 0.608] | 0.605 (8342) [0.597, 0.614] | 0.711 (45) | 0.297 | flat +0.033 (noise 0.028) |
| reversal_k3_now | 0.971 (69) | 0.947 (494) [0.942, 0.955] | 0.938 (2000) [0.928, 0.946] | 0.936 (7111) [0.932, 0.941] | 0.934 (5348) [0.929, 0.939] | 0.897 (29) | 0.297 | flat +0.017 (noise 0.016) |
| reversal_k5_next | 0.559 (102) | 0.522 (523) [0.484, 0.562] | 0.488 (2680) [0.471, 0.505] | 0.487 (9220) [0.478, 0.496] | 0.485 (7230) [0.474, 0.496] | 0.600 (50) | 0.189 | flat +0.043 (noise 0.029) |
| reversal_k5_now | 0.842 (57) | 0.836 (396) [0.819, 0.854] | 0.829 (1703) [0.812, 0.844] | 0.821 (6581) [0.813, 0.829] | 0.815 (4970) [0.806, 0.825] | 0.714 (28) | 0.190 | flat +0.009 (noise 0.027) |
| reversal_k8_next | 0.449 (69) | 0.430 (421) [0.399, 0.462] | 0.408 (1992) [0.391, 0.425] | 0.401 (8882) [0.393, 0.410] | 0.403 (6776) [0.394, 0.413] | 0.440 (50) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.746 (55) | 0.708 (401) [0.693, 0.722] | 0.720 (1583) [0.701, 0.738] | 0.701 (6316) [0.691, 0.712] | 0.697 (4729) [0.686, 0.709] | 0.700 (30) | 0.123 | flat -0.056 (noise 0.038) |
| overall | 0.509 (22141) | 0.507 (154661) [0.504, 0.510] | 0.506 (662367) [0.505, 0.508] | 0.505 (2626192) [0.504, 0.506] | 0.506 (1942911) [0.505, 0.507] | 0.509 (15162) | - | flat +0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0902, 0.1327] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5378, 'levels': [{'threshold': 0.0902, 'calls_per_day': 149.2, 'win_rate': 0.6292}, {'threshold': 0.1327, 'calls_per_day': 38.4, 'win_rate': 0.663}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42896, 'rate': 0.5311}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15207 | 0.373 | 0.531 (15009) | 0.590 (2137) | 0.774 (2584) |
| volatility: normal | 15207 | 0.382 | 0.531 (15144) | 0.604 (1505) | 0.787 (2377) |
| volatility: wild | 15205 | 0.388 | 0.532 (15162) | 0.573 (1128) | 0.778 (2171) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.593 (1682) | 0.777 (2403) |
| session: Europe 08-13 | 9600 | 0.382 | 0.539 (9555) | 0.607 (1035) | 0.770 (1513) |
| session: US 13-21 | 15079 | 0.384 | 0.537 (14894) | 0.598 (1441) | 0.791 (2391) |
| session: late 21-24 | 5580 | 0.374 | 0.515 (5566) | 0.538 (612) | 0.770 (825) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.382 | 0.397 | 0.324 | 0.324 | 0.441 | 0.258 | 0.505 | 1.109 |
| 6h | 360 | 0.391 | 0.365 | 0.296 | 0.327 | 0.571 | 0.293 | 0.490 | 1.162 |
| 24h | 1440 | 0.383 | 0.371 | 0.299 | 0.329 | 0.536 | 0.269 | 0.497 | 1.150 |
| 7d | 10080 | 0.378 | 0.370 | 0.285 | 0.316 | 0.538 | 0.267 | 0.489 | 1.223 |
| 30d | 43200 | 0.381 | 0.376 | 0.295 | 0.330 | 0.531 | 0.264 | 0.498 | 1.218 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.382 / 0.441 / 0.933; 2: 0.416 / 0.576 / 0.933; 3: 0.408 / 0.475 / 0.933; 4: 0.377 / 0.508 / 0.933; 5: 0.387 / 0.475 / 0.950; 6: 0.372 / 0.458 / 0.983; 7: 0.402 / 0.542 / 0.983; 8: 0.353 / 0.390 / 0.983; 9: 0.364 / 0.441 / 1.000; 10: 0.402 / 0.508 / 0.967; 11: 0.386 / 0.508 / 0.983; 12: 0.388 / 0.525 / 1.000; 13: 0.357 / 0.424 / 0.983; 14: 0.363 / 0.458 / 1.000; 15: 0.400 / 0.576 / 1.000
- 6h: 1: 0.391 / 0.571 / 0.889; 2: 0.366 / 0.513 / 0.875; 3: 0.371 / 0.515 / 0.911; 4: 0.364 / 0.524 / 0.883; 5: 0.362 / 0.510 / 0.911; 6: 0.356 / 0.490 / 0.939; 7: 0.361 / 0.499 / 0.919; 8: 0.358 / 0.526 / 0.883; 9: 0.349 / 0.499 / 0.950; 10: 0.353 / 0.479 / 0.881; 11: 0.362 / 0.535 / 0.922; 12: 0.361 / 0.521 / 0.928; 13: 0.349 / 0.501 / 0.925; 14: 0.346 / 0.482 / 0.933; 15: 0.349 / 0.487 / 0.939
- 24h: 1: 0.383 / 0.536 / 0.899; 2: 0.370 / 0.504 / 0.905; 3: 0.375 / 0.511 / 0.910; 4: 0.366 / 0.500 / 0.911; 5: 0.371 / 0.511 / 0.915; 6: 0.367 / 0.509 / 0.917; 7: 0.369 / 0.498 / 0.920; 8: 0.363 / 0.507 / 0.900; 9: 0.361 / 0.500 / 0.910; 10: 0.366 / 0.495 / 0.895; 11: 0.366 / 0.504 / 0.907; 12: 0.363 / 0.505 / 0.905; 13: 0.368 / 0.522 / 0.901; 14: 0.368 / 0.521 / 0.899; 15: 0.362 / 0.504 / 0.898
- 7d: 1: 0.378 / 0.538 / 0.895; 2: 0.360 / 0.487 / 0.900; 3: 0.365 / 0.510 / 0.902; 4: 0.359 / 0.489 / 0.901; 5: 0.362 / 0.504 / 0.903; 6: 0.363 / 0.510 / 0.904; 7: 0.360 / 0.501 / 0.904; 8: 0.360 / 0.511 / 0.903; 9: 0.359 / 0.504 / 0.904; 10: 0.356 / 0.492 / 0.903; 11: 0.359 / 0.503 / 0.905; 12: 0.360 / 0.507 / 0.905; 13: 0.358 / 0.508 / 0.904; 14: 0.360 / 0.508 / 0.904; 15: 0.357 / 0.498 / 0.904
- 30d: 1: 0.381 / 0.531 / 0.894; 2: 0.368 / 0.498 / 0.900; 3: 0.369 / 0.504 / 0.900; 4: 0.366 / 0.497 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.901; 7: 0.365 / 0.500 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.507 / 0.900; 10: 0.364 / 0.500 / 0.900; 11: 0.365 / 0.504 / 0.900; 12: 0.364 / 0.504 / 0.900; 13: 0.365 / 0.506 / 0.900; 14: 0.364 / 0.504 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.161 (body 0.116, range 0.206); 'price stays where it was' would score 0.139; colour right 0.441; typical miss of the close 13.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.128 (body 0.089, range 0.168); 'price stays where it was' would score 0.139; colour right 0.507; typical miss of the close 11.9 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.138 (body 0.094, range 0.183); 'price stays where it was' would score 0.143; colour right 0.521; typical miss of the close 10.6 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.124 (body 0.081, range 0.166); 'price stays where it was' would score 0.129; colour right 0.510; typical miss of the close 10.7 bp; chain ended on the right side 0.496 of 670 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.495 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.190 / 8.5; 3: 0.160 / 10.5; 4: 0.133 / 11.2; 5: 0.120 / 12.2; 6: 0.121 / 13.7; 7: 0.101 / 14.4; 8: 0.097 / 16.0; 9: 0.089 / 16.4; 10: 0.077 / 17.5; 11: 0.078 / 17.9; 12: 0.075 / 18.5; 13: 0.069 / 19.0; 14: 0.065 / 19.5; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 215302, probability skill vs chance 0.2383, widened contest next: False
  - now: threshold 0.844, hit rate recent 0.9393 / long run 0.9403
    - 6h: 15 calls (61 a day), hit rate 0.933, chance 0.304, naive rule 0.505, lift 3.07x
    - 24h: 56 calls (56 a day), hit rate 0.929, chance 0.287, naive rule 0.485, lift 3.24x
    - 7d: 489 calls (70 a day), hit rate 0.947, chance 0.301, naive rule 0.527, lift 3.15x
    - 30d: 1985 calls (66 a day), hit rate 0.936, chance 0.302, naive rule 0.524, lift 3.10x
  - next: threshold 0.5918, hit rate recent 0.6568 / long run 0.6431
    - 6h: 17 calls (69 a day), hit rate 0.588, chance 0.304, lift 1.93x
    - 24h: 64 calls (64 a day), hit rate 0.672, chance 0.287, lift 2.34x
    - 7d: 466 calls (67 a day), hit rate 0.665, chance 0.301, lift 2.21x
    - 30d: 2898 calls (97 a day), hit rate 0.625, chance 0.302, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.514; 0.35: 536, 0.539; 0.40: 509, 0.561; 0.45: 459, 0.603; 0.50: 398, 0.658; 0.55: 344, 0.714; 0.60: 296, 0.761; 0.65: 246, 0.800; 0.70: 191, 0.839; 0.75: 142, 0.879; 0.80: 98, 0.917; 0.85: 51, 0.946; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 612, 0.437; 0.35: 519, 0.477; 0.40: 429, 0.513; 0.45: 347, 0.546; 0.50: 258, 0.569; 0.55: 138, 0.604; 0.60: 36, 0.635; 0.65: 5, 0.717
- **K=5**: model 1798416000, labels learned 215300, probability skill vs chance 0.2414, widened contest next: True
  - now: threshold 0.7001, hit rate recent 0.7885 / long run 0.8259
    - 6h: 14 calls (57 a day), hit rate 0.786, chance 0.191, naive rule 0.442, lift 4.11x
    - 24h: 49 calls (49 a day), hit rate 0.735, chance 0.181, naive rule 0.413, lift 4.05x
    - 7d: 387 calls (55 a day), hit rate 0.832, chance 0.192, naive rule 0.448, lift 4.34x
    - 30d: 1697 calls (57 a day), hit rate 0.827, chance 0.193, naive rule 0.439, lift 4.28x
  - next: threshold 0.479, hit rate recent 0.5982 / long run 0.5118
    - 6h: 14 calls (57 a day), hit rate 0.571, chance 0.191, lift 2.99x
    - 24h: 77 calls (77 a day), hit rate 0.623, chance 0.181, lift 3.44x
    - 7d: 493 calls (70 a day), hit rate 0.535, chance 0.192, lift 2.79x
    - 30d: 2673 calls (89 a day), hit rate 0.489, chance 0.193, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.438; 0.35: 377, 0.475; 0.40: 314, 0.532; 0.45: 252, 0.594; 0.50: 195, 0.649; 0.55: 146, 0.704; 0.60: 113, 0.746; 0.65: 83, 0.783; 0.70: 54, 0.831; 0.75: 24, 0.860; 0.80: 2, 0.957
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 359, 0.399; 0.35: 271, 0.434; 0.40: 179, 0.467; 0.45: 86, 0.500; 0.50: 24, 0.554; 0.55: 4, 0.484; 0.60: 0, 0.571
- **K=8**: model 1798588800, labels learned 215297, probability skill vs chance 0.2299, widened contest next: False
  - now: threshold 0.5886, hit rate recent 0.7219 / long run 0.7191
    - 6h: 13 calls (53 a day), hit rate 0.769, chance 0.130, naive rule 0.393, lift 5.92x
    - 24h: 51 calls (51 a day), hit rate 0.706, chance 0.133, naive rule 0.372, lift 5.33x
    - 7d: 396 calls (57 a day), hit rate 0.712, chance 0.127, naive rule 0.383, lift 5.60x
    - 30d: 1578 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.376, lift 5.68x
  - next: threshold 0.38, hit rate recent 0.4716 / long run 0.427
    - 6h: 17 calls (70 a day), hit rate 0.529, chance 0.130, lift 4.07x
    - 24h: 68 calls (68 a day), hit rate 0.456, chance 0.133, lift 3.44x
    - 7d: 430 calls (61 a day), hit rate 0.435, chance 0.127, lift 3.42x
    - 30d: 1994 calls (66 a day), hit rate 0.408, chance 0.127, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 224, 0.471; 0.40: 167, 0.536; 0.45: 122, 0.591; 0.50: 90, 0.634; 0.55: 67, 0.682; 0.60: 47, 0.730; 0.65: 28, 0.757; 0.70: 11, 0.766; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.361; 0.35: 102, 0.394; 0.40: 35, 0.414; 0.45: 8, 0.455; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 215292, probability skill vs chance 0.2129, widened contest next: False
  - now: threshold 0.4772, hit rate recent 0.6513 / long run 0.5889
    - 6h: 15 calls (63 a day), hit rate 0.667, chance 0.080, naive rule 0.360, lift 8.36x
    - 24h: 49 calls (50 a day), hit rate 0.673, chance 0.080, naive rule 0.317, lift 8.38x
    - 7d: 388 calls (56 a day), hit rate 0.572, chance 0.079, naive rule 0.327, lift 7.26x
    - 30d: 1544 calls (51 a day), hit rate 0.579, chance 0.082, naive rule 0.327, lift 7.08x
  - next: threshold 0.3038, hit rate recent 0.388 / long run 0.3488
    - 6h: 17 calls (71 a day), hit rate 0.412, chance 0.080, lift 5.17x
    - 24h: 79 calls (80 a day), hit rate 0.354, chance 0.080, lift 4.41x
    - 7d: 416 calls (60 a day), hit rate 0.373, chance 0.079, lift 4.73x
    - 30d: 1724 calls (57 a day), hit rate 0.327, chance 0.082, lift 3.99x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.397; 0.35: 113, 0.469; 0.40: 82, 0.519; 0.45: 60, 0.561; 0.50: 42, 0.595; 0.55: 27, 0.626; 0.60: 13, 0.636; 0.65: 3, 0.680; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.320; 0.35: 22, 0.354; 0.40: 5, 0.362; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 26.664 | 6.44% | 0.933 | 0.417 | 0.250 | 0.508 | 0.460 |
| 6h | 21.296 | 3.53% | 0.903 | 0.483 | 0.250 | 0.496 | 0.519 |
| 24h | 17.730 | 2.06% | 0.908 | 0.508 | 0.250 | 0.497 | 0.512 |
| 7d | 17.166 | 2.48% | 0.899 | 0.499 | 0.250 | 0.509 | 0.499 |
| 30d | 23.972 | 3.41% | 0.900 | 0.500 | 0.250 | 0.513 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 28.499 | 26.719 | 26.877 | 26.499 | 27.001 | 27.372 | 26.706 | 26.548 | 26.569 | 26.664 |
| 6h | 22.075 | 21.472 | 21.452 | 21.254 | 21.915 | 21.591 | 21.218 | 21.269 | 21.241 | 21.296 |
| 24h | 18.102 | 17.851 | 17.778 | 17.720 | 18.119 | 17.875 | 17.683 | 17.739 | 17.690 | 17.730 |
| 7d | 17.602 | 17.320 | 17.303 | 17.191 | 17.606 | 17.427 | 17.146 | 17.128 | 17.134 | 17.166 |
| 30d | 24.819 | 24.225 | 24.213 | 24.002 | 24.589 | 24.471 | 23.959 | 23.909 | 23.928 | 23.972 |

## Next candle

- candle starting 2026-12-30 16:28 UTC, last close 1574.75
- P(up) 0.4674, return quantiles (bp): {'05': -13.75, '10': -10.568, '25': -5.682, '40': -2.927, '50': -0.829, '60': 1.754, '75': 5.762, '90': 11.204, '95': 15.315}
- changepoint probability 0.0376, regime age 93.9 min
- agent weights: empirical 0.005, ewma 0.072, garch 0.110, har 0.225, bocpd 0.008, hmm 0.041, online_qr 0.308, lgbm 0.230

## Learning log

- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- HMM volatility states (sd, bp per minute): [3.82, 6.8, 19.82], current probabilities: [0.021, 0.931, 0.048]
- live generator: {'versions': 60, 'latest_effective': '2026-12-30 16:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.536, 'l_abs': 0.6, 'l_hi': 0.765, 'l_lo': 0.713, 'b05': 0.764, 'b25': 0.611, 'b75': 0.681, 'b95': 0.771}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.5], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.717, 1.5, 2.077, 2.064, 2.134, 2.356, 3.082, 2.629, 3.674, 2.977, 3.116, 3.185, 3.312, 3.504]}
- calibration offsets (in sigma): {'05': 0.0435, '10': 0.017, '25': 0.0075, '40': -0.042, '50': -0.035, '60': 0.022, '75': 0.0525, '90': 0.023, '95': 0.0465}
