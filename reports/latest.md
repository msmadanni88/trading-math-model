# ETH-USD 60s candle generator - report

- generated: 2026-12-16 14:59 UTC
- last closed candle: 2026-12-16 14:59 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.487 (671) [0.466, 0.511] | 0.505 (2877) [0.491, 0.519] | 0.511 (10070) [0.502, 0.521] | 0.511 (7098) [0.501, 0.522] | 0.610 (59) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.534 (755) | 0.546 (5467) [0.539, 0.555] | 0.546 (23478) [0.540, 0.552] | 0.530 (82451) [0.526, 0.535] | 0.544 (58213) [0.541, 0.548] | 0.569 (520) | 0.500 | flat +0.015 (noise 0.010) |
| colour_confident | 0.626 (83) | 0.592 (969) [0.562, 0.629] | 0.573 (4641) [0.562, 0.585] | 0.581 (10792) [0.574, 0.590] | 0.581 (10792) [0.574, 0.590] | 0.640 (75) | 0.500 | flat +0.038 (noise 0.027) |
| colour_next | 0.536 (1436) | 0.529 (10041) [0.523, 0.535] | 0.532 (43041) [0.528, 0.536] | 0.522 (150218) [0.519, 0.525] | 0.531 (105869) [0.528, 0.533] | 0.539 (896) | 0.500 | flat +0.002 (noise 0.007) |
| colour_path | 0.510 (20104) | 0.503 (140574) [0.500, 0.506] | 0.503 (602574) [0.501, 0.504] | 0.501 (2103052) [0.501, 0.502] | 0.502 (1482166) [0.501, 0.503] | 0.502 (12544) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.630 (27) | 0.628 (285) [0.592, 0.671] | 0.597 (1288) [0.572, 0.621] | 0.614 (2886) [0.599, 0.628] | 0.614 (2886) [0.599, 0.628] | 0.545 (22) | 0.500 | flat +0.023 (noise 0.048) |
| reversal_k13_next | 0.375 (48) | 0.317 (366) [0.287, 0.349] | 0.314 (1810) [0.296, 0.333] | 0.316 (6732) [0.307, 0.324] | 0.323 (4627) [0.313, 0.334] | 0.357 (28) | 0.078 | flat +0.034 (noise 0.032) |
| reversal_k13_now | 0.718 (39) | 0.623 (347) [0.585, 0.658] | 0.578 (1556) [0.555, 0.602] | 0.576 (5411) [0.565, 0.588] | 0.575 (3939) [0.561, 0.588] | 0.594 (32) | 0.078 | up +0.105 (noise 0.037) |
| reversal_k3_next | 0.655 (113) | 0.605 (741) [0.583, 0.627] | 0.609 (3254) [0.596, 0.623] | 0.596 (9518) [0.589, 0.604] | 0.600 (7078) [0.591, 0.608] | 0.594 (64) | 0.295 | flat -0.007 (noise 0.025) |
| reversal_k3_now | 0.918 (61) | 0.946 (502) [0.926, 0.964] | 0.937 (1908) [0.927, 0.946] | 0.935 (6212) [0.930, 0.940] | 0.933 (4449) [0.927, 0.939] | 0.919 (37) | 0.295 | flat +0.026 (noise 0.016) |
| reversal_k5_next | 0.557 (113) | 0.475 (613) [0.441, 0.507] | 0.482 (2052) [0.463, 0.501] | 0.485 (7768) [0.476, 0.495] | 0.482 (5778) [0.471, 0.494] | 0.545 (55) | 0.188 | flat +0.002 (noise 0.031) |
| reversal_k5_now | 0.920 (50) | 0.850 (432) [0.812, 0.883] | 0.822 (1728) [0.805, 0.838] | 0.819 (5787) [0.810, 0.828] | 0.812 (4176) [0.802, 0.823] | 0.900 (30) | 0.188 | flat +0.045 (noise 0.033) |
| reversal_k8_next | 0.447 (103) | 0.388 (578) [0.356, 0.418] | 0.399 (2281) [0.381, 0.417] | 0.398 (8098) [0.389, 0.406] | 0.399 (5992) [0.389, 0.409] | 0.462 (39) | 0.122 | flat +0.011 (noise 0.030) |
| reversal_k8_now | 0.774 (53) | 0.714 (378) [0.684, 0.743] | 0.697 (1691) [0.680, 0.715] | 0.697 (5597) [0.687, 0.708] | 0.691 (4010) [0.679, 0.703] | 0.852 (27) | 0.122 | flat +0.005 (noise 0.033) |
| overall | 0.515 (22216) | 0.508 (155243) [0.505, 0.511] | 0.507 (664772) [0.506, 0.508] | 0.505 (2318463) [0.504, 0.506] | 0.506 (1635182) [0.505, 0.507] | 0.508 (13811) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0768, 0.1133] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5295, 'levels': [{'threshold': 0.0768, 'calls_per_day': 142.1, 'win_rate': 0.5962}, {'threshold': 0.1133, 'calls_per_day': 35.7, 'win_rate': 0.6096}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43043, 'rate': 0.532}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15180 | 0.378 | 0.531 (15097) | 0.567 (2103) | 0.771 (2608) |
| volatility: normal | 15179 | 0.385 | 0.532 (15131) | 0.583 (1605) | 0.774 (2369) |
| volatility: wild | 15180 | 0.391 | 0.534 (15145) | 0.563 (1215) | 0.757 (2247) |
| session: Asia 00-08 | 15360 | 0.383 | 0.527 (15306) | 0.560 (1740) | 0.777 (2340) |
| session: Europe 08-13 | 9600 | 0.383 | 0.537 (9561) | 0.593 (1065) | 0.772 (1537) |
| session: US 13-21 | 14999 | 0.390 | 0.536 (14950) | 0.588 (1459) | 0.749 (2463) |
| session: late 21-24 | 5580 | 0.377 | 0.528 (5556) | 0.528 (659) | 0.787 (884) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.379 | 0.403 | 0.308 | 0.308 | 0.550 | 0.290 | 0.468 | 1.267 |
| 6h | 360 | 0.391 | 0.385 | 0.298 | 0.331 | 0.542 | 0.279 | 0.502 | 1.113 |
| 24h | 1440 | 0.385 | 0.381 | 0.300 | 0.339 | 0.523 | 0.261 | 0.508 | 1.142 |
| 7d | 10080 | 0.385 | 0.380 | 0.298 | 0.337 | 0.531 | 0.264 | 0.506 | 1.255 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.334 | 0.532 | 0.266 | 0.502 | 1.212 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.379 / 0.550 / 0.883; 2: 0.392 / 0.583 / 1.000; 3: 0.353 / 0.483 / 0.950; 4: 0.373 / 0.550 / 0.750; 5: 0.309 / 0.300 / 1.000; 6: 0.347 / 0.467 / 1.000; 7: 0.326 / 0.417 / 0.883; 8: 0.352 / 0.533 / 0.867; 9: 0.329 / 0.467 / 1.000; 10: 0.381 / 0.650 / 0.667; 11: 0.327 / 0.500 / 0.817; 12: 0.320 / 0.467 / 0.500; 13: 0.320 / 0.500 / 0.783; 14: 0.347 / 0.567 / 1.000; 15: 0.333 / 0.533 / 1.000
- 6h: 1: 0.391 / 0.542 / 0.908; 2: 0.388 / 0.522 / 1.000; 3: 0.370 / 0.483 / 0.983; 4: 0.366 / 0.489 / 0.806; 5: 0.350 / 0.406 / 1.000; 6: 0.360 / 0.456 / 1.000; 7: 0.359 / 0.458 / 0.958; 8: 0.368 / 0.514 / 0.944; 9: 0.366 / 0.519 / 1.000; 10: 0.376 / 0.539 / 0.714; 11: 0.347 / 0.467 / 0.942; 12: 0.367 / 0.514 / 0.564; 13: 0.368 / 0.517 / 0.925; 14: 0.360 / 0.483 / 1.000; 15: 0.369 / 0.531 / 1.000
- 24h: 1: 0.385 / 0.523 / 0.901; 2: 0.383 / 0.524 / 1.000; 3: 0.373 / 0.495 / 0.912; 4: 0.373 / 0.497 / 0.908; 5: 0.372 / 0.483 / 0.790; 6: 0.376 / 0.499 / 0.640; 7: 0.372 / 0.505 / 0.988; 8: 0.373 / 0.503 / 0.984; 9: 0.373 / 0.500 / 0.638; 10: 0.381 / 0.538 / 0.871; 11: 0.372 / 0.517 / 0.984; 12: 0.376 / 0.513 / 0.777; 13: 0.375 / 0.501 / 0.903; 14: 0.372 / 0.491 / 0.772; 15: 0.372 / 0.499 / 0.756
- 7d: 1: 0.385 / 0.531 / 0.899; 2: 0.374 / 0.505 / 0.888; 3: 0.374 / 0.502 / 0.901; 4: 0.372 / 0.500 / 0.895; 5: 0.372 / 0.497 / 0.879; 6: 0.374 / 0.502 / 0.850; 7: 0.373 / 0.506 / 0.905; 8: 0.371 / 0.503 / 0.904; 9: 0.372 / 0.511 / 0.855; 10: 0.372 / 0.507 / 0.891; 11: 0.372 / 0.511 / 0.909; 12: 0.369 / 0.500 / 0.891; 13: 0.370 / 0.503 / 0.910; 14: 0.367 / 0.494 / 0.883; 15: 0.371 / 0.505 / 0.879
- 30d: 1: 0.384 / 0.532 / 0.897; 2: 0.370 / 0.495 / 0.898; 3: 0.372 / 0.507 / 0.901; 4: 0.370 / 0.500 / 0.899; 5: 0.371 / 0.503 / 0.895; 6: 0.368 / 0.498 / 0.889; 7: 0.369 / 0.504 / 0.901; 8: 0.369 / 0.506 / 0.901; 9: 0.368 / 0.503 / 0.889; 10: 0.368 / 0.506 / 0.898; 11: 0.368 / 0.507 / 0.901; 12: 0.367 / 0.503 / 0.896; 13: 0.367 / 0.503 / 0.901; 14: 0.366 / 0.502 / 0.894; 15: 0.366 / 0.501 / 0.894

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.149 (body 0.104, range 0.194); 'price stays where it was' would score 0.129; colour right 0.517; typical miss of the close 17.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.112 (body 0.072, range 0.152); 'price stays where it was' would score 0.114; colour right 0.492; typical miss of the close 19.3 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.122 (body 0.078, range 0.166); 'price stays where it was' would score 0.131; colour right 0.512; typical miss of the close 16.6 bp; chain ended on the right side 0.542 of 96 chains; n=1440
- 7d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 12.8 bp; chain ended on the right side 0.503 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.136; colour right 0.504; typical miss of the close 14.4 bp; chain ended on the right side 0.505 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.8; 2: 0.199 / 8.8; 3: 0.163 / 11.0; 4: 0.133 / 11.8; 5: 0.119 / 12.6; 6: 0.121 / 14.3; 7: 0.113 / 14.6; 8: 0.099 / 16.7; 9: 0.089 / 17.1; 10: 0.080 / 18.1; 11: 0.084 / 18.2; 12: 0.079 / 18.7; 13: 0.074 / 19.0; 14: 0.071 / 19.9; 15: 0.064 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 195053, probability skill vs chance 0.2379, widened contest next: False
  - now: threshold 0.848, hit rate recent 0.9359 / long run 0.9385
    - 6h: 14 calls (57 a day), hit rate 1.000, chance 0.301, naive rule 0.507, lift 3.32x
    - 24h: 60 calls (60 a day), hit rate 0.917, chance 0.297, naive rule 0.486, lift 3.09x
    - 7d: 492 calls (70 a day), hit rate 0.951, chance 0.301, naive rule 0.512, lift 3.16x
    - 30d: 1910 calls (64 a day), hit rate 0.936, chance 0.299, naive rule 0.515, lift 3.13x
  - next: threshold 0.5679, hit rate recent 0.602 / long run 0.6091
    - 6h: 22 calls (89 a day), hit rate 0.545, chance 0.301, lift 1.81x
    - 24h: 100 calls (100 a day), hit rate 0.600, chance 0.297, lift 2.02x
    - 7d: 728 calls (104 a day), hit rate 0.607, chance 0.301, lift 2.02x
    - 30d: 3274 calls (109 a day), hit rate 0.609, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.510; 0.35: 532, 0.535; 0.40: 504, 0.559; 0.45: 452, 0.606; 0.50: 395, 0.662; 0.55: 346, 0.713; 0.60: 296, 0.760; 0.65: 244, 0.796; 0.70: 193, 0.832; 0.75: 147, 0.871; 0.80: 99, 0.907; 0.85: 42, 0.953; 0.90: 1, 0.935
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 593, 0.439; 0.35: 497, 0.480; 0.40: 400, 0.518; 0.45: 317, 0.550; 0.50: 224, 0.574; 0.55: 104, 0.602; 0.60: 21, 0.612; 0.65: 2, 0.690
- **K=5**: model 1797033600, labels learned 195051, probability skill vs chance 0.2332, widened contest next: False
  - now: threshold 0.7028, hit rate recent 0.9035 / long run 0.837
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.184, naive rule 0.403, lift 5.43x
    - 24h: 46 calls (46 a day), hit rate 0.913, chance 0.188, naive rule 0.400, lift 4.86x
    - 7d: 417 calls (60 a day), hit rate 0.866, chance 0.191, naive rule 0.426, lift 4.54x
    - 30d: 1722 calls (57 a day), hit rate 0.825, chance 0.191, naive rule 0.428, lift 4.31x
  - next: threshold 0.4416, hit rate recent 0.536 / long run 0.4927
    - 6h: 15 calls (61 a day), hit rate 0.600, chance 0.184, lift 3.26x
    - 24h: 97 calls (97 a day), hit rate 0.526, chance 0.188, lift 2.80x
    - 7d: 615 calls (88 a day), hit rate 0.493, chance 0.191, lift 2.58x
    - 30d: 2063 calls (69 a day), hit rate 0.482, chance 0.191, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.431; 0.35: 378, 0.471; 0.40: 310, 0.536; 0.45: 249, 0.599; 0.50: 192, 0.652; 0.55: 148, 0.697; 0.60: 116, 0.738; 0.65: 88, 0.777; 0.70: 56, 0.830; 0.75: 24, 0.862; 0.80: 2, 0.906
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 338, 0.400; 0.35: 255, 0.431; 0.40: 163, 0.462; 0.45: 68, 0.488; 0.50: 16, 0.529; 0.55: 3, 0.495; 0.60: 0, 0.400
- **K=8**: model 1797379200, labels learned 195048, probability skill vs chance 0.2248, widened contest next: False
  - now: threshold 0.593, hit rate recent 0.7914 / long run 0.7149
    - 6h: 11 calls (45 a day), hit rate 0.909, chance 0.143, naive rule 0.405, lift 6.36x
    - 24h: 43 calls (43 a day), hit rate 0.814, chance 0.125, naive rule 0.345, lift 6.50x
    - 7d: 370 calls (53 a day), hit rate 0.735, chance 0.125, naive rule 0.364, lift 5.90x
    - 30d: 1686 calls (56 a day), hit rate 0.700, chance 0.124, naive rule 0.362, lift 5.64x
  - next: threshold 0.3758, hit rate recent 0.449 / long run 0.4001
    - 6h: 9 calls (37 a day), hit rate 0.556, chance 0.143, lift 3.89x
    - 24h: 80 calls (81 a day), hit rate 0.438, chance 0.125, lift 3.50x
    - 7d: 561 calls (80 a day), hit rate 0.399, chance 0.125, lift 3.21x
    - 30d: 2277 calls (76 a day), hit rate 0.400, chance 0.124, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 227, 0.467; 0.40: 172, 0.529; 0.45: 125, 0.583; 0.50: 92, 0.629; 0.55: 72, 0.669; 0.60: 49, 0.719; 0.65: 29, 0.765; 0.70: 12, 0.781; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 171, 0.362; 0.35: 97, 0.394; 0.40: 39, 0.413; 0.45: 11, 0.485; 0.50: 2, 0.557; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 195043, probability skill vs chance 0.1972, widened contest next: False
  - now: threshold 0.4838, hit rate recent 0.6273 / long run 0.5887
    - 6h: 12 calls (50 a day), hit rate 0.667, chance 0.070, naive rule 0.311, lift 9.58x
    - 24h: 43 calls (43 a day), hit rate 0.628, chance 0.075, naive rule 0.271, lift 8.40x
    - 7d: 345 calls (49 a day), hit rate 0.641, chance 0.081, naive rule 0.315, lift 7.88x
    - 30d: 1567 calls (52 a day), hit rate 0.579, chance 0.080, naive rule 0.309, lift 7.22x
  - next: threshold 0.3211, hit rate recent 0.3421 / long run 0.3122
    - 6h: 7 calls (29 a day), hit rate 0.571, chance 0.070, lift 8.21x
    - 24h: 43 calls (43 a day), hit rate 0.349, chance 0.075, lift 4.67x
    - 7d: 352 calls (50 a day), hit rate 0.332, chance 0.081, lift 4.09x
    - 30d: 1796 calls (60 a day), hit rate 0.316, chance 0.080, lift 3.94x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.401; 0.35: 116, 0.463; 0.40: 81, 0.520; 0.45: 59, 0.563; 0.50: 41, 0.597; 0.55: 26, 0.634; 0.60: 11, 0.633; 0.65: 2, 0.545
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 65, 0.316; 0.35: 22, 0.369; 0.40: 4, 0.371; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 47.325 | 9.85% | 0.883 | 0.433 | 0.240 | 0.650 | 0.466 |
| 6h | 27.180 | 3.10% | 0.911 | 0.508 | 0.249 | 0.542 | 0.550 |
| 24h | 24.801 | 2.34% | 0.905 | 0.497 | 0.249 | 0.523 | 0.536 |
| 7d | 20.778 | 2.62% | 0.901 | 0.500 | 0.250 | 0.515 | 0.574 |
| 30d | 24.974 | 3.96% | 0.900 | 0.500 | 0.250 | 0.512 | 0.706 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 52.499 | 47.968 | 48.899 | 47.414 | 50.024 | 49.768 | 47.659 | 47.990 | 47.751 | 47.325 |
| 6h | 28.049 | 27.580 | 27.510 | 27.175 | 28.022 | 27.586 | 27.165 | 27.140 | 27.156 | 27.180 |
| 24h | 25.396 | 25.025 | 25.027 | 24.832 | 25.324 | 25.208 | 24.779 | 24.744 | 24.762 | 24.801 |
| 7d | 21.337 | 20.966 | 20.960 | 20.788 | 21.268 | 21.145 | 20.765 | 20.727 | 20.733 | 20.778 |
| 30d | 26.004 | 25.241 | 25.186 | 25.004 | 25.566 | 25.476 | 24.956 | 24.918 | 24.931 | 24.974 |

## Next candle

- candle starting 2026-12-16 14:59 UTC, last close 1335.53
- P(up) 0.4562, return quantiles (bp): {'05': -24.735, '10': -18.005, '25': -10.138, '40': -5.562, '50': -1.557, '60': 2.068, '75': 7.768, '90': 16.599, '95': 22.315}
- changepoint probability 0.0526, regime age 37.0 min
- agent weights: empirical 0.006, ewma 0.061, garch 0.055, har 0.253, bocpd 0.009, hmm 0.025, online_qr 0.290, lgbm 0.301

## Learning log

- 2026-12-14 12:00 UTC: {"garch": {"alpha": 0.0603, "beta": 0.901}, "hmm": {"sd_bp": [3.95, 7.53, 19.62], "stay": [0.969, 0.95, 0.788]}}
- 2026-12-15 00:00 UTC: {"garch": {"alpha": 0.1078, "beta": 0.8262}, "hmm": {"sd_bp": [3.93, 7.71, 24.86], "stay": [0.968, 0.951, 0.696]}, "lgbm": {"challenger_loss": 0.24869, "champion_loss": 0.24874, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47622, "challengers": 1, "chance_loss": 0.60491, "widened": false, "champion_loss": 0.4732, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3765, "challengers": 1, "chance_loss": 0.49053, "widened": false, "champion_loss": 0.37405, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27939, "challengers": 1, "chance_loss": 0.37135, "widened": false, "champion_loss": 0.27842, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20679, "challengers": 1, "chance_loss": 0.27843, "widened": false, "champion_loss": 0.20634, "promoted": false}}
- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- HMM volatility states (sd, bp per minute): [3.89, 8.01, 26.66], current probabilities: [0.004, 0.921, 0.075]
- live generator: {'versions': 60, 'latest_effective': '2026-12-16 15:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.418, 'l_abs': 0.695, 'l_hi': 0.737, 'l_lo': 0.695, 'b05': 0.803, 'b25': 0.688, 'b75': 0.734, 'b95': 0.751}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [13.471, 1.33, 5.213, 164.798, 59747.327, 1.548, 1.625, 62731.079, 19.713, 2.437, 133.814, 3.0, 748.094, 1331.452]}
- calibration offsets (in sigma): {'05': -0.001, '10': -0.032, '25': -0.085, '40': -0.138, '50': -0.1, '60': -0.092, '75': -0.055, '90': -0.058, '95': -0.039}
