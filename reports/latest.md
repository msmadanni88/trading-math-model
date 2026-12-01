# ETH-USD 60s candle generator - report

- generated: 2026-12-01 23:44 UTC
- last closed candle: 2026-12-01 23:44 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.498 (670) [0.471, 0.532] | 0.512 (2877) [0.496, 0.527] | 0.514 (8631) [0.504, 0.525] | 0.516 (5659) [0.503, 0.529] | 0.500 (94) | 0.500 | flat -0.027 (noise 0.027) |
| colour_clear | 0.532 (819) | 0.556 (5456) [0.544, 0.571] | 0.545 (23721) [0.538, 0.552] | 0.529 (70770) [0.523, 0.534] | 0.545 (46532) [0.541, 0.549] | 0.557 (782) | 0.500 | flat +0.006 (noise 0.012) |
| colour_confident | 0.556 (189) | 0.565 (1222) [0.549, 0.581] | 0.566 (4654) [0.556, 0.576] | 0.583 (8937) [0.574, 0.591] | 0.583 (8937) [0.574, 0.591] | 0.586 (111) | 0.500 | flat -0.012 (noise 0.020) |
| colour_next | 0.530 (1437) | 0.538 (10041) [0.530, 0.547] | 0.533 (42949) [0.528, 0.537] | 0.521 (128697) [0.517, 0.524] | 0.531 (84348) [0.528, 0.534] | 0.534 (1419) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.501 (20118) | 0.502 (140574) [0.499, 0.504] | 0.502 (601286) [0.501, 0.503] | 0.501 (1801758) [0.500, 0.502] | 0.501 (1180872) [0.501, 0.502] | 0.501 (19866) | 0.500 | flat -0.001 (noise 0.002) |
| colour_strong | 0.685 (54) | 0.552 (353) [0.497, 0.611] | 0.594 (1252) [0.570, 0.614] | 0.613 (2409) [0.596, 0.628] | 0.613 (2409) [0.596, 0.628] | 0.600 (30) | 0.500 | flat -0.070 (noise 0.039) |
| reversal_k13_next | 0.227 (66) | 0.325 (394) [0.276, 0.378] | 0.334 (1835) [0.315, 0.353] | 0.317 (5839) [0.308, 0.327] | 0.327 (3734) [0.316, 0.339] | 0.364 (77) | 0.078 | flat -0.007 (noise 0.041) |
| reversal_k13_now | 0.588 (51) | 0.627 (367) [0.576, 0.678] | 0.584 (1562) [0.563, 0.608] | 0.577 (4643) [0.566, 0.589] | 0.576 (3171) [0.560, 0.592] | 0.585 (53) | 0.078 | up +0.078 (noise 0.038) |
| reversal_k3_next | 0.670 (88) | 0.623 (750) [0.599, 0.649] | 0.611 (2570) [0.596, 0.627] | 0.593 (7961) [0.585, 0.601] | 0.595 (5521) [0.586, 0.605] | 0.737 (76) | 0.295 | flat +0.030 (noise 0.024) |
| reversal_k3_now | 0.934 (61) | 0.937 (428) [0.920, 0.957] | 0.928 (1731) [0.921, 0.936] | 0.935 (5172) [0.930, 0.941] | 0.932 (3409) [0.926, 0.939] | 0.980 (49) | 0.294 | flat -0.001 (noise 0.017) |
| reversal_k5_next | 0.452 (84) | 0.485 (493) [0.456, 0.515] | 0.501 (1794) [0.480, 0.523] | 0.486 (6624) [0.476, 0.496] | 0.482 (4634) [0.469, 0.496] | 0.615 (65) | 0.187 | flat +0.008 (noise 0.045) |
| reversal_k5_now | 0.833 (48) | 0.837 (392) [0.808, 0.869] | 0.798 (1746) [0.779, 0.816] | 0.818 (4926) [0.809, 0.828] | 0.809 (3315) [0.798, 0.820] | 0.784 (51) | 0.188 | flat +0.023 (noise 0.027) |
| reversal_k8_next | 0.380 (71) | 0.413 (496) [0.367, 0.462] | 0.418 (2060) [0.399, 0.439] | 0.399 (6961) [0.390, 0.409] | 0.401 (4855) [0.389, 0.412] | 0.508 (59) | 0.122 | flat +0.003 (noise 0.035) |
| reversal_k8_now | 0.636 (55) | 0.710 (403) [0.663, 0.753] | 0.681 (1669) [0.663, 0.699] | 0.695 (4788) [0.683, 0.706] | 0.685 (3201) [0.671, 0.699] | 0.733 (60) | 0.122 | flat +0.043 (noise 0.032) |
| overall | 0.504 (22175) | 0.507 (155008) [0.505, 0.509] | 0.506 (662079) [0.505, 0.507] | 0.505 (1986000) [0.504, 0.505] | 0.505 (1302719) [0.505, 0.506] | 0.507 (21869) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09049, 0.1305] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5397, 'levels': [{'threshold': 0.09049, 'calls_per_day': 143.9, 'win_rate': 0.5658}, {'threshold': 0.1305, 'calls_per_day': 36.1, 'win_rate': 0.5787}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42975, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15355 | 0.357 | 0.538 (15146) | 0.558 (2072) | 0.746 (2623) |
| volatility: normal | 15354 | 0.381 | 0.526 (15300) | 0.567 (1611) | 0.761 (2417) |
| volatility: wild | 15355 | 0.391 | 0.537 (15319) | 0.583 (1266) | 0.756 (2140) |
| session: Asia 00-08 | 15360 | 0.375 | 0.533 (15264) | 0.556 (1756) | 0.761 (2282) |
| session: Europe 08-13 | 9600 | 0.370 | 0.534 (9524) | 0.591 (1151) | 0.780 (1543) |
| session: US 13-21 | 15360 | 0.383 | 0.536 (15266) | 0.590 (1398) | 0.738 (2434) |
| session: late 21-24 | 5744 | 0.372 | 0.526 (5711) | 0.508 (644) | 0.737 (921) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.377 | 0.374 | 0.277 | 0.277 | 0.500 | 0.253 | 0.501 | 1.175 |
| 6h | 360 | 0.375 | 0.380 | 0.295 | 0.322 | 0.489 | 0.244 | 0.507 | 1.014 |
| 24h | 1440 | 0.376 | 0.369 | 0.292 | 0.326 | 0.534 | 0.266 | 0.485 | 1.090 |
| 7d | 10080 | 0.381 | 0.373 | 0.292 | 0.326 | 0.539 | 0.270 | 0.492 | 1.211 |
| 30d | 43200 | 0.379 | 0.373 | 0.291 | 0.325 | 0.533 | 0.268 | 0.491 | 1.236 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.377 / 0.500 / 0.917; 2: 0.378 / 0.483 / 1.000; 3: 0.355 / 0.400 / 1.000; 4: 0.388 / 0.550 / 1.000; 5: 0.396 / 0.567 / 1.000; 6: 0.374 / 0.500 / 0.567; 7: 0.353 / 0.433 / 0.650; 8: 0.329 / 0.367 / 0.800; 9: 0.360 / 0.533 / 0.883; 10: 0.344 / 0.417 / 0.867; 11: 0.322 / 0.433 / 0.833; 12: 0.360 / 0.567 / 0.767; 13: 0.343 / 0.533 / 0.717; 14: 0.350 / 0.533 / 0.733; 15: 0.333 / 0.483 / 0.683
- 6h: 1: 0.375 / 0.489 / 0.867; 2: 0.376 / 0.500 / 0.997; 3: 0.366 / 0.469 / 0.989; 4: 0.385 / 0.517 / 0.989; 5: 0.382 / 0.511 / 0.986; 6: 0.358 / 0.444 / 0.500; 7: 0.367 / 0.511 / 0.569; 8: 0.359 / 0.489 / 0.694; 9: 0.370 / 0.492 / 0.831; 10: 0.375 / 0.508 / 0.806; 11: 0.360 / 0.500 / 0.764; 12: 0.364 / 0.497 / 0.725; 13: 0.356 / 0.483 / 0.725; 14: 0.374 / 0.539 / 0.725; 15: 0.365 / 0.492 / 0.714
- 24h: 1: 0.376 / 0.534 / 0.876; 2: 0.370 / 0.517 / 0.948; 3: 0.357 / 0.473 / 0.951; 4: 0.372 / 0.527 / 0.956; 5: 0.370 / 0.516 / 0.960; 6: 0.350 / 0.464 / 0.640; 7: 0.353 / 0.497 / 0.678; 8: 0.355 / 0.501 / 0.752; 9: 0.365 / 0.513 / 0.858; 10: 0.359 / 0.495 / 0.836; 11: 0.355 / 0.499 / 0.808; 12: 0.355 / 0.516 / 0.780; 13: 0.353 / 0.491 / 0.790; 14: 0.360 / 0.521 / 0.790; 15: 0.354 / 0.486 / 0.783
- 7d: 1: 0.381 / 0.539 / 0.898; 2: 0.362 / 0.489 / 0.902; 3: 0.367 / 0.514 / 0.906; 4: 0.364 / 0.503 / 0.909; 5: 0.365 / 0.506 / 0.906; 6: 0.359 / 0.491 / 0.864; 7: 0.363 / 0.511 / 0.870; 8: 0.362 / 0.512 / 0.882; 9: 0.360 / 0.500 / 0.893; 10: 0.359 / 0.499 / 0.894; 11: 0.359 / 0.502 / 0.886; 12: 0.358 / 0.503 / 0.883; 13: 0.358 / 0.501 / 0.886; 14: 0.358 / 0.502 / 0.889; 15: 0.357 / 0.498 / 0.886
- 30d: 1: 0.379 / 0.533 / 0.898; 2: 0.365 / 0.490 / 0.901; 3: 0.369 / 0.513 / 0.902; 4: 0.364 / 0.497 / 0.902; 5: 0.366 / 0.504 / 0.902; 6: 0.363 / 0.499 / 0.892; 7: 0.364 / 0.505 / 0.893; 8: 0.364 / 0.508 / 0.896; 9: 0.362 / 0.500 / 0.899; 10: 0.363 / 0.504 / 0.898; 11: 0.363 / 0.506 / 0.898; 12: 0.362 / 0.504 / 0.897; 13: 0.361 / 0.498 / 0.897; 14: 0.361 / 0.503 / 0.897; 15: 0.360 / 0.499 / 0.897

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.125 (body 0.082, range 0.168); 'price stays where it was' would score 0.166; colour right 0.483; typical miss of the close 16.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.115 (body 0.073, range 0.158); 'price stays where it was' would score 0.137; colour right 0.506; typical miss of the close 11.5 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.122 (body 0.079, range 0.165); 'price stays where it was' would score 0.130; colour right 0.512; typical miss of the close 12.4 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.125 (body 0.082, range 0.168); 'price stays where it was' would score 0.139; colour right 0.498; typical miss of the close 11.2 bp; chain ended on the right side 0.503 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.171); 'price stays where it was' would score 0.133; colour right 0.502; typical miss of the close 11.7 bp; chain ended on the right side 0.513 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 6.3; 2: 0.206 / 7.2; 3: 0.170 / 9.0; 4: 0.137 / 9.7; 5: 0.123 / 10.3; 6: 0.122 / 11.5; 7: 0.116 / 11.7; 8: 0.103 / 13.0; 9: 0.090 / 13.8; 10: 0.088 / 14.2; 11: 0.087 / 14.7; 12: 0.082 / 15.1; 13: 0.078 / 15.7; 14: 0.069 / 16.1; 15: 0.068 / 16.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 173978, probability skill vs chance 0.2495, widened contest next: False
  - now: threshold 0.8296, hit rate recent 0.9612 / long run 0.9394
    - 6h: 10 calls (41 a day), hit rate 1.000, chance 0.294, naive rule 0.493, lift 3.40x
    - 24h: 50 calls (50 a day), hit rate 0.980, chance 0.286, naive rule 0.500, lift 3.43x
    - 7d: 406 calls (58 a day), hit rate 0.948, chance 0.302, naive rule 0.526, lift 3.14x
    - 30d: 1713 calls (57 a day), hit rate 0.931, chance 0.296, naive rule 0.509, lift 3.15x
  - next: threshold 0.5523, hit rate recent 0.7107 / long run 0.6373
    - 6h: 15 calls (61 a day), hit rate 0.800, chance 0.294, lift 2.72x
    - 24h: 77 calls (77 a day), hit rate 0.740, chance 0.286, lift 2.59x
    - 7d: 681 calls (97 a day), hit rate 0.645, chance 0.302, lift 2.13x
    - 30d: 2514 calls (84 a day), hit rate 0.615, chance 0.296, lift 2.08x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.507; 0.35: 530, 0.531; 0.40: 488, 0.569; 0.45: 428, 0.628; 0.50: 375, 0.677; 0.55: 329, 0.721; 0.60: 279, 0.764; 0.65: 232, 0.796; 0.70: 183, 0.829; 0.75: 145, 0.865; 0.80: 95, 0.899; 0.85: 39, 0.943; 0.90: 2, 0.943
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 580, 0.439; 0.35: 485, 0.476; 0.40: 380, 0.519; 0.45: 289, 0.554; 0.50: 188, 0.581; 0.55: 76, 0.608; 0.60: 9, 0.651; 0.65: 0, 0.571
- **K=5**: model 1795824000, labels learned 173976, probability skill vs chance 0.2316, widened contest next: False
  - now: threshold 0.6998, hit rate recent 0.7997 / long run 0.8136
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.195, naive rule 0.416, lift 3.41x
    - 24h: 52 calls (52 a day), hit rate 0.788, chance 0.189, naive rule 0.420, lift 4.17x
    - 7d: 373 calls (53 a day), hit rate 0.831, chance 0.195, naive rule 0.443, lift 4.27x
    - 30d: 1726 calls (58 a day), hit rate 0.796, chance 0.190, naive rule 0.420, lift 4.20x
  - next: threshold 0.44, hit rate recent 0.5407 / long run 0.5025
    - 6h: 20 calls (82 a day), hit rate 0.500, chance 0.195, lift 2.56x
    - 24h: 65 calls (65 a day), hit rate 0.615, chance 0.189, lift 3.25x
    - 7d: 484 calls (69 a day), hit rate 0.496, chance 0.195, lift 2.55x
    - 30d: 1799 calls (60 a day), hit rate 0.503, chance 0.190, lift 2.65x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 368, 0.475; 0.40: 298, 0.542; 0.45: 240, 0.602; 0.50: 188, 0.651; 0.55: 149, 0.683; 0.60: 117, 0.729; 0.65: 87, 0.763; 0.70: 55, 0.807; 0.75: 26, 0.843; 0.80: 4, 0.850
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.398; 0.35: 245, 0.436; 0.40: 157, 0.466; 0.45: 62, 0.502; 0.50: 10, 0.579; 0.55: 1, 0.579
- **K=8**: model 1796083200, labels learned 173973, probability skill vs chance 0.2189, widened contest next: False
  - now: threshold 0.5965, hit rate recent 0.6981 / long run 0.6911
    - 6h: 15 calls (62 a day), hit rate 0.667, chance 0.130, naive rule 0.364, lift 5.13x
    - 24h: 60 calls (60 a day), hit rate 0.733, chance 0.127, naive rule 0.360, lift 5.76x
    - 7d: 395 calls (56 a day), hit rate 0.704, chance 0.126, naive rule 0.378, lift 5.58x
    - 30d: 1667 calls (56 a day), hit rate 0.681, chance 0.124, naive rule 0.356, lift 5.49x
  - next: threshold 0.3732, hit rate recent 0.4478 / long run 0.422
    - 6h: 14 calls (58 a day), hit rate 0.357, chance 0.130, lift 2.75x
    - 24h: 59 calls (59 a day), hit rate 0.508, chance 0.127, lift 4.00x
    - 7d: 480 calls (69 a day), hit rate 0.408, chance 0.126, lift 3.24x
    - 30d: 2069 calls (69 a day), hit rate 0.419, chance 0.124, lift 3.38x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 265, 0.422; 0.35: 210, 0.480; 0.40: 163, 0.531; 0.45: 122, 0.575; 0.50: 90, 0.628; 0.55: 67, 0.667; 0.60: 45, 0.710; 0.65: 26, 0.766; 0.70: 9, 0.819; 0.75: 1, 0.818
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.377; 0.35: 86, 0.407; 0.40: 34, 0.439; 0.45: 8, 0.484; 0.50: 2, 0.638; 0.55: 0, 0.333
- **K=13**: model 1796083200, labels learned 173968, probability skill vs chance 0.2028, widened contest next: True
  - now: threshold 0.4687, hit rate recent 0.578 / long run 0.5924
    - 6h: 15 calls (63 a day), hit rate 0.467, chance 0.070, naive rule 0.232, lift 6.71x
    - 24h: 53 calls (54 a day), hit rate 0.585, chance 0.087, naive rule 0.322, lift 6.69x
    - 7d: 365 calls (52 a day), hit rate 0.605, chance 0.082, naive rule 0.332, lift 7.37x
    - 30d: 1549 calls (52 a day), hit rate 0.584, chance 0.081, naive rule 0.307, lift 7.24x
  - next: threshold 0.299, hit rate recent 0.3013 / long run 0.3329
    - 6h: 19 calls (79 a day), hit rate 0.105, chance 0.070, lift 1.51x
    - 24h: 77 calls (78 a day), hit rate 0.364, chance 0.087, lift 4.16x
    - 7d: 420 calls (60 a day), hit rate 0.319, chance 0.082, lift 3.88x
    - 30d: 1877 calls (63 a day), hit rate 0.335, chance 0.081, lift 4.15x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 147, 0.420; 0.35: 108, 0.467; 0.40: 75, 0.529; 0.45: 52, 0.584; 0.50: 36, 0.616; 0.55: 22, 0.652; 0.60: 10, 0.668; 0.65: 2, 0.551
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 57, 0.341; 0.35: 16, 0.388; 0.40: 2, 0.460

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 22.790 | 0.22% | 0.950 | 0.467 | 0.252 | 0.500 | 0.715 |
| 6h | 17.682 | 2.77% | 0.908 | 0.492 | 0.250 | 0.522 | 0.558 |
| 24h | 20.898 | 2.84% | 0.899 | 0.504 | 0.250 | 0.517 | 0.569 |
| 7d | 19.471 | 4.21% | 0.900 | 0.499 | 0.250 | 0.516 | 0.602 |
| 30d | 20.747 | 4.65% | 0.900 | 0.500 | 0.250 | 0.509 | 0.676 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 22.840 | 23.149 | 22.639 | 22.613 | 24.767 | 23.012 | 22.896 | 22.628 | 22.643 | 22.790 |
| 6h | 18.186 | 17.787 | 17.695 | 17.752 | 18.159 | 17.766 | 17.713 | 17.647 | 17.648 | 17.682 |
| 24h | 21.509 | 21.147 | 21.045 | 20.884 | 21.453 | 21.171 | 20.865 | 20.816 | 20.840 | 20.898 |
| 7d | 20.327 | 19.716 | 19.646 | 19.514 | 20.021 | 19.795 | 19.447 | 19.426 | 19.437 | 19.471 |
| 30d | 21.759 | 20.950 | 20.896 | 20.804 | 21.212 | 21.085 | 20.728 | 20.700 | 20.712 | 20.747 |

## Next candle

- candle starting 2026-12-01 23:44 UTC, last close 1658.9
- P(up) 0.477, return quantiles (bp): {'05': -11.505, '10': -9.06, '25': -4.597, '40': -1.603, '50': -0.391, '60': 1.347, '75': 4.341, '90': 8.261, '95': 11.362}
- changepoint probability 0.0554, regime age 41.2 min
- agent weights: empirical 0.007, ewma 0.058, garch 0.107, har 0.202, bocpd 0.010, hmm 0.061, online_qr 0.240, lgbm 0.315

## Learning log

- 2026-11-29 12:00 UTC: {"garch": {"alpha": 0.1042, "beta": 0.8643}, "hmm": {"sd_bp": [3.99, 8.4, 24.78], "stay": [0.97, 0.936, 0.909]}}
- 2026-11-30 00:00 UTC: {"garch": {"alpha": 0.1526, "beta": 0.7609}, "hmm": {"sd_bp": [3.91, 7.89, 27.16], "stay": [0.965, 0.928, 0.809]}, "lgbm": {"challenger_loss": 0.24261, "champion_loss": 0.24275, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47607, "challengers": 1, "chance_loss": 0.61091, "widened": false, "champion_loss": 0.47342, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38395, "challengers": 1, "chance_loss": 0.49955, "widened": false, "champion_loss": 0.38223, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2845, "challengers": 1, "chance_loss": 0.38428, "widened": false, "champion_loss": 0.28407, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19657, "challengers": 1, "chance_loss": 0.27631, "widened": false, "champion_loss": 0.19634, "promoted": false}}
- 2026-11-30 12:00 UTC: {"garch": {"alpha": 0.1385, "beta": 0.7806}, "hmm": {"sd_bp": [3.91, 7.87, 26.45], "stay": [0.964, 0.926, 0.789]}}
- 2026-12-01 00:00 UTC: {"garch": {"alpha": 0.1423, "beta": 0.7835}, "hmm": {"sd_bp": [3.88, 7.7, 24.53], "stay": [0.965, 0.935, 0.789]}, "lgbm": {"challenger_loss": 0.24473, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47443, "challengers": 1, "chance_loss": 0.61279, "widened": false, "champion_loss": 0.4717, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37313, "challengers": 3, "chance_loss": 0.48511, "widened": true, "champion_loss": 0.37254, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27104, "challengers": 3, "chance_loss": 0.36929, "widened": true, "champion_loss": 0.27176, "promoted": true}, "reversal_k13": {"challenger_loss": 0.18874, "challengers": 3, "chance_loss": 0.26824, "widened": true, "champion_loss": 0.18874, "promoted": true}}
- 2026-12-01 12:00 UTC: {"garch": {"alpha": 0.1345, "beta": 0.7929}, "hmm": {"sd_bp": [3.91, 7.66, 23.56], "stay": [0.967, 0.937, 0.778]}}
- HMM volatility states (sd, bp per minute): [3.91, 7.66, 23.56], current probabilities: [0.171, 0.805, 0.024]
- live generator: {'versions': 60, 'latest_effective': '2026-12-01 23:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.667, 'l_abs': 0.761, 'l_hi': 0.802, 'l_lo': 0.784, 'b05': 0.773, 'b25': 0.751, 'b75': 0.6, 'b95': 0.698}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.5], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6]], 'cone_width': [0.779, 0.484, 0.561, 0.591, 3004.54, 1104.287, 153.81, 9.176, 17.31, 36.633, 81.978, 60.854, 64.556, 81.779]}
- calibration offsets (in sigma): {'05': 0.0315, '10': -0.037, '25': -0.0325, '40': -0.018, '50': -0.065, '60': -0.062, '75': -0.0075, '90': -0.043, '95': -0.0215}
