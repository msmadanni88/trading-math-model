# ETH-USD 60s candle generator - report

- generated: 2026-12-14 10:57 UTC
- last closed candle: 2026-12-14 10:57 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.490 (671) [0.467, 0.513] | 0.507 (2877) [0.492, 0.521] | 0.512 (9878) [0.503, 0.521] | 0.512 (6906) [0.501, 0.523] | 0.302 (43) | 0.500 | flat -0.008 (noise 0.027) |
| colour_clear | 0.547 (760) | 0.545 (5468) [0.537, 0.554] | 0.547 (23486) [0.541, 0.553] | 0.530 (80878) [0.525, 0.534] | 0.544 (56640) [0.541, 0.548] | 0.513 (382) | 0.500 | flat +0.011 (noise 0.009) |
| colour_confident | 0.676 (145) | 0.595 (974) [0.563, 0.630] | 0.570 (4662) [0.557, 0.582] | 0.582 (10559) [0.574, 0.590] | 0.582 (10559) [0.574, 0.590] | 0.543 (92) | 0.500 | flat +0.045 (noise 0.024) |
| colour_next | 0.549 (1429) | 0.532 (10040) [0.522, 0.543] | 0.533 (43046) [0.529, 0.537] | 0.522 (147348) [0.518, 0.525] | 0.531 (102999) [0.528, 0.534] | 0.493 (655) | 0.500 | flat +0.007 (noise 0.007) |
| colour_path | 0.511 (20006) | 0.502 (140560) [0.499, 0.505] | 0.503 (602644) [0.501, 0.504] | 0.501 (2062872) [0.501, 0.502] | 0.502 (1441986) [0.501, 0.503] | 0.499 (9170) | 0.500 | flat -0.002 (noise 0.002) |
| colour_strong | 0.761 (46) | 0.619 (265) [0.576, 0.670] | 0.595 (1282) [0.572, 0.619] | 0.613 (2821) [0.598, 0.628] | 0.613 (2821) [0.598, 0.628] | 0.522 (23) | 0.500 | flat -0.013 (noise 0.045) |
| reversal_k13_next | 0.344 (32) | 0.301 (405) [0.273, 0.333] | 0.318 (1818) [0.299, 0.338] | 0.316 (6630) [0.307, 0.324] | 0.323 (4525) [0.313, 0.334] | 0.259 (27) | 0.078 | flat +0.009 (noise 0.031) |
| reversal_k13_now | 0.636 (55) | 0.584 (344) [0.536, 0.627] | 0.581 (1562) [0.555, 0.608] | 0.575 (5320) [0.564, 0.587] | 0.573 (3848) [0.560, 0.587] | 0.556 (27) | 0.078 | flat +0.040 (noise 0.037) |
| reversal_k3_next | 0.596 (99) | 0.605 (774) [0.585, 0.623] | 0.610 (3090) [0.596, 0.626] | 0.596 (9292) [0.588, 0.604] | 0.599 (6852) [0.590, 0.609] | 0.580 (50) | 0.295 | flat -0.029 (noise 0.026) |
| reversal_k3_now | 0.952 (62) | 0.932 (531) [0.914, 0.948] | 0.935 (1889) [0.926, 0.944] | 0.935 (6091) [0.930, 0.940] | 0.932 (4328) [0.926, 0.938] | 1.000 (29) | 0.295 | flat -0.001 (noise 0.016) |
| reversal_k5_next | 0.519 (77) | 0.464 (524) [0.434, 0.499] | 0.483 (1940) [0.463, 0.506] | 0.485 (7546) [0.475, 0.495] | 0.481 (5556) [0.470, 0.494] | 0.418 (55) | 0.188 | flat -0.022 (noise 0.032) |
| reversal_k5_now | 0.841 (63) | 0.808 (448) [0.769, 0.843] | 0.814 (1762) [0.799, 0.830] | 0.818 (5693) [0.809, 0.826] | 0.810 (4082) [0.800, 0.820] | 0.870 (23) | 0.188 | flat -0.018 (noise 0.029) |
| reversal_k8_next | 0.400 (65) | 0.379 (530) [0.346, 0.416] | 0.400 (2204) [0.381, 0.421] | 0.398 (7897) [0.389, 0.406] | 0.398 (5791) [0.388, 0.409] | 0.302 (43) | 0.122 | flat -0.009 (noise 0.031) |
| reversal_k8_now | 0.724 (58) | 0.687 (377) [0.661, 0.711] | 0.692 (1694) [0.673, 0.710] | 0.696 (5496) [0.685, 0.707] | 0.689 (3909) [0.677, 0.701] | 0.750 (24) | 0.122 | flat -0.025 (noise 0.033) |
| overall | 0.516 (22042) | 0.506 (155204) [0.504, 0.509] | 0.507 (664526) [0.506, 0.508] | 0.505 (2274063) [0.504, 0.505] | 0.506 (1590782) [0.505, 0.507] | 0.499 (10146) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07862, 0.1132] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5304, 'levels': [{'threshold': 0.07862, 'calls_per_day': 146.4, 'win_rate': 0.5967}, {'threshold': 0.1132, 'calls_per_day': 36.6, 'win_rate': 0.6187}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43044, 'rate': 0.5321}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15099 | 0.377 | 0.531 (15016) | 0.566 (2047) | 0.769 (2578) |
| volatility: normal | 15099 | 0.385 | 0.535 (15053) | 0.582 (1592) | 0.763 (2398) |
| volatility: wild | 15099 | 0.391 | 0.531 (15066) | 0.557 (1187) | 0.755 (2279) |
| session: Asia 00-08 | 15360 | 0.382 | 0.527 (15309) | 0.558 (1708) | 0.772 (2379) |
| session: Europe 08-13 | 9477 | 0.382 | 0.535 (9437) | 0.588 (1037) | 0.769 (1527) |
| session: US 13-21 | 14880 | 0.391 | 0.537 (14831) | 0.588 (1423) | 0.744 (2457) |
| session: late 21-24 | 5580 | 0.377 | 0.527 (5558) | 0.526 (658) | 0.780 (892) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.397 | 0.384 | 0.321 | 0.321 | 0.458 | 0.277 | 0.516 | 1.203 |
| 6h | 360 | 0.372 | 0.381 | 0.315 | 0.353 | 0.500 | 0.253 | 0.491 | 1.177 |
| 24h | 1440 | 0.374 | 0.368 | 0.293 | 0.332 | 0.523 | 0.258 | 0.490 | 1.228 |
| 7d | 10080 | 0.384 | 0.381 | 0.298 | 0.337 | 0.528 | 0.262 | 0.506 | 1.245 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.333 | 0.532 | 0.267 | 0.502 | 1.211 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.397 / 0.458 / 0.883; 2: 0.389 / 0.508 / 0.983; 3: 0.391 / 0.475 / 1.000; 4: 0.381 / 0.475 / 0.550; 5: 0.401 / 0.576 / 1.000; 6: 0.414 / 0.576 / 1.000; 7: 0.414 / 0.559 / 0.450; 8: 0.391 / 0.492 / 0.433; 9: 0.382 / 0.542 / 1.000; 10: 0.362 / 0.407 / 0.517; 11: 0.380 / 0.525 / 0.400; 12: 0.403 / 0.542 / 1.000; 13: 0.405 / 0.542 / 0.817; 14: 0.356 / 0.373 / 1.000; 15: 0.343 / 0.356 / 1.000
- 6h: 1: 0.372 / 0.500 / 0.869; 2: 0.370 / 0.514 / 0.986; 3: 0.364 / 0.469 / 1.000; 4: 0.368 / 0.497 / 0.533; 5: 0.363 / 0.475 / 1.000; 6: 0.365 / 0.486 / 1.000; 7: 0.381 / 0.528 / 0.444; 8: 0.366 / 0.508 / 0.461; 9: 0.363 / 0.486 / 1.000; 10: 0.368 / 0.506 / 0.539; 11: 0.361 / 0.475 / 0.431; 12: 0.369 / 0.500 / 1.000; 13: 0.374 / 0.525 / 0.714; 14: 0.363 / 0.489 / 0.908; 15: 0.367 / 0.500 / 0.911
- 24h: 1: 0.374 / 0.523 / 0.890; 2: 0.367 / 0.520 / 0.991; 3: 0.362 / 0.481 / 0.899; 4: 0.366 / 0.503 / 0.751; 5: 0.363 / 0.490 / 0.842; 6: 0.363 / 0.487 / 0.885; 7: 0.368 / 0.513 / 0.728; 8: 0.365 / 0.516 / 0.728; 9: 0.362 / 0.510 / 1.000; 10: 0.366 / 0.511 / 0.756; 11: 0.363 / 0.501 / 0.731; 12: 0.362 / 0.504 / 0.910; 13: 0.362 / 0.506 / 0.822; 14: 0.360 / 0.490 / 0.899; 15: 0.360 / 0.491 / 0.955
- 7d: 1: 0.384 / 0.528 / 0.896; 2: 0.372 / 0.500 / 0.903; 3: 0.374 / 0.504 / 0.900; 4: 0.371 / 0.500 / 0.877; 5: 0.372 / 0.500 / 0.890; 6: 0.373 / 0.506 / 0.898; 7: 0.372 / 0.505 / 0.874; 8: 0.370 / 0.499 / 0.875; 9: 0.370 / 0.507 / 0.901; 10: 0.370 / 0.501 / 0.879; 11: 0.371 / 0.508 / 0.873; 12: 0.368 / 0.495 / 0.906; 13: 0.369 / 0.501 / 0.890; 14: 0.367 / 0.497 / 0.900; 15: 0.370 / 0.508 / 0.903
- 30d: 1: 0.384 / 0.532 / 0.898; 2: 0.370 / 0.494 / 0.901; 3: 0.373 / 0.509 / 0.900; 4: 0.369 / 0.499 / 0.895; 5: 0.371 / 0.503 / 0.898; 6: 0.368 / 0.500 / 0.899; 7: 0.369 / 0.504 / 0.894; 8: 0.369 / 0.506 / 0.894; 9: 0.367 / 0.502 / 0.899; 10: 0.368 / 0.506 / 0.895; 11: 0.368 / 0.506 / 0.893; 12: 0.367 / 0.502 / 0.900; 13: 0.366 / 0.502 / 0.897; 14: 0.366 / 0.502 / 0.899; 15: 0.366 / 0.501 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.118 (body 0.073, range 0.164); 'price stays where it was' would score 0.104; colour right 0.407; typical miss of the close 10.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.119 (body 0.071, range 0.166); 'price stays where it was' would score 0.116; colour right 0.455; typical miss of the close 11.4 bp; chain ended on the right side 0.333 of 24 chains; n=360
- 24h: match 0.118 (body 0.076, range 0.160); 'price stays where it was' would score 0.115; colour right 0.488; typical miss of the close 11.1 bp; chain ended on the right side 0.438 of 96 chains; n=1440
- 7d: match 0.126 (body 0.081, range 0.171); 'price stays where it was' would score 0.139; colour right 0.502; typical miss of the close 12.7 bp; chain ended on the right side 0.483 of 671 chains; n=10080
- 30d: match 0.125 (body 0.080, range 0.169); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.8; 2: 0.201 / 8.8; 3: 0.164 / 11.1; 4: 0.134 / 11.8; 5: 0.121 / 12.5; 6: 0.121 / 14.4; 7: 0.113 / 14.7; 8: 0.101 / 16.7; 9: 0.089 / 17.2; 10: 0.082 / 18.3; 11: 0.082 / 18.5; 12: 0.081 / 19.1; 13: 0.075 / 19.1; 14: 0.071 / 20.1; 15: 0.065 / 20.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 191931, probability skill vs chance 0.2423, widened contest next: False
  - now: threshold 0.8448, hit rate recent 0.971 / long run 0.939
    - 6h: 19 calls (77 a day), hit rate 1.000, chance 0.275, naive rule 0.493, lift 3.64x
    - 24h: 68 calls (68 a day), hit rate 0.985, chance 0.288, naive rule 0.521, lift 3.42x
    - 7d: 526 calls (75 a day), hit rate 0.933, chance 0.300, naive rule 0.512, lift 3.11x
    - 30d: 1892 calls (63 a day), hit rate 0.936, chance 0.298, naive rule 0.516, lift 3.14x
  - next: threshold 0.5644, hit rate recent 0.6043 / long run 0.6073
    - 6h: 29 calls (118 a day), hit rate 0.621, chance 0.275, lift 2.26x
    - 24h: 104 calls (104 a day), hit rate 0.644, chance 0.288, lift 2.24x
    - 7d: 755 calls (108 a day), hit rate 0.596, chance 0.300, lift 1.99x
    - 30d: 3127 calls (104 a day), hit rate 0.609, chance 0.298, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 532, 0.535; 0.40: 501, 0.561; 0.45: 449, 0.609; 0.50: 393, 0.663; 0.55: 343, 0.714; 0.60: 294, 0.761; 0.65: 242, 0.795; 0.70: 191, 0.830; 0.75: 146, 0.869; 0.80: 99, 0.907; 0.85: 40, 0.953; 0.90: 1, 0.886
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 589, 0.440; 0.35: 494, 0.480; 0.40: 394, 0.520; 0.45: 309, 0.553; 0.50: 216, 0.578; 0.55: 97, 0.603; 0.60: 19, 0.617; 0.65: 2, 0.710
- **K=5**: model 1797033600, labels learned 191929, probability skill vs chance 0.2215, widened contest next: False
  - now: threshold 0.7023, hit rate recent 0.8586 / long run 0.8218
    - 6h: 13 calls (53 a day), hit rate 0.769, chance 0.174, naive rule 0.377, lift 4.42x
    - 24h: 58 calls (58 a day), hit rate 0.862, chance 0.198, naive rule 0.452, lift 4.35x
    - 7d: 454 calls (65 a day), hit rate 0.811, chance 0.189, naive rule 0.420, lift 4.29x
    - 30d: 1756 calls (59 a day), hit rate 0.817, chance 0.191, naive rule 0.429, lift 4.27x
  - next: threshold 0.4397, hit rate recent 0.4499 / long run 0.4711
    - 6h: 26 calls (106 a day), hit rate 0.385, chance 0.174, lift 2.21x
    - 24h: 87 calls (87 a day), hit rate 0.483, chance 0.198, lift 2.44x
    - 7d: 550 calls (79 a day), hit rate 0.453, chance 0.189, lift 2.40x
    - 30d: 1974 calls (66 a day), hit rate 0.480, chance 0.191, lift 2.51x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.432; 0.35: 378, 0.472; 0.40: 308, 0.537; 0.45: 247, 0.598; 0.50: 191, 0.650; 0.55: 148, 0.691; 0.60: 117, 0.731; 0.65: 89, 0.771; 0.70: 56, 0.823; 0.75: 24, 0.856; 0.80: 2, 0.902
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 334, 0.402; 0.35: 252, 0.430; 0.40: 161, 0.460; 0.45: 66, 0.487; 0.50: 15, 0.540; 0.55: 2, 0.474
- **K=8**: model 1796601600, labels learned 191926, probability skill vs chance 0.1991, widened contest next: True
  - now: threshold 0.5942, hit rate recent 0.7409 / long run 0.6992
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.116, naive rule 0.328, lift 6.48x
    - 24h: 58 calls (58 a day), hit rate 0.776, chance 0.121, naive rule 0.365, lift 6.41x
    - 7d: 378 calls (54 a day), hit rate 0.685, chance 0.122, naive rule 0.355, lift 5.61x
    - 30d: 1696 calls (57 a day), hit rate 0.692, chance 0.124, naive rule 0.361, lift 5.58x
  - next: threshold 0.3528, hit rate recent 0.3382 / long run 0.38
    - 6h: 17 calls (70 a day), hit rate 0.294, chance 0.116, lift 2.54x
    - 24h: 72 calls (73 a day), hit rate 0.361, chance 0.121, lift 2.98x
    - 7d: 533 calls (76 a day), hit rate 0.362, chance 0.122, lift 2.97x
    - 30d: 2226 calls (74 a day), hit rate 0.397, chance 0.124, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.409; 0.35: 225, 0.465; 0.40: 171, 0.526; 0.45: 124, 0.578; 0.50: 92, 0.623; 0.55: 71, 0.663; 0.60: 49, 0.712; 0.65: 28, 0.758; 0.70: 11, 0.772; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 167, 0.361; 0.35: 95, 0.394; 0.40: 40, 0.415; 0.45: 11, 0.497; 0.50: 2, 0.583; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 191921, probability skill vs chance 0.1827, widened contest next: False
  - now: threshold 0.484, hit rate recent 0.6108 / long run 0.579
    - 6h: 15 calls (63 a day), hit rate 0.600, chance 0.083, naive rule 0.313, lift 7.26x
    - 24h: 60 calls (61 a day), hit rate 0.600, chance 0.081, naive rule 0.329, lift 7.37x
    - 7d: 352 calls (50 a day), hit rate 0.585, chance 0.078, naive rule 0.300, lift 7.46x
    - 30d: 1569 calls (52 a day), hit rate 0.578, chance 0.080, naive rule 0.309, lift 7.24x
  - next: threshold 0.3212, hit rate recent 0.298 / long run 0.3067
    - 6h: 15 calls (63 a day), hit rate 0.200, chance 0.083, lift 2.42x
    - 24h: 42 calls (42 a day), hit rate 0.333, chance 0.081, lift 4.09x
    - 7d: 397 calls (57 a day), hit rate 0.297, chance 0.078, lift 3.79x
    - 30d: 1828 calls (61 a day), hit rate 0.315, chance 0.080, lift 3.94x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.399; 0.35: 115, 0.459; 0.40: 80, 0.518; 0.45: 58, 0.563; 0.50: 40, 0.597; 0.55: 25, 0.634; 0.60: 10, 0.636; 0.65: 2, 0.540
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 21, 0.367; 0.40: 4, 0.378; 0.45: 0, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.313 | -0.33% | 0.933 | 0.567 | 0.253 | 0.508 | 0.274 |
| 6h | 17.006 | 0.60% | 0.878 | 0.525 | 0.249 | 0.528 | 0.357 |
| 24h | 16.224 | 1.95% | 0.885 | 0.501 | 0.250 | 0.501 | 0.456 |
| 7d | 20.833 | 2.68% | 0.898 | 0.500 | 0.250 | 0.520 | 0.603 |
| 30d | 25.351 | 4.15% | 0.900 | 0.500 | 0.250 | 0.512 | 0.712 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.264 | 15.347 | 15.407 | 15.236 | 15.464 | 15.415 | 15.317 | 15.246 | 15.229 | 15.313 |
| 6h | 17.110 | 17.165 | 17.311 | 17.017 | 17.271 | 17.194 | 17.131 | 17.081 | 17.054 | 17.006 |
| 24h | 16.547 | 16.375 | 16.488 | 16.247 | 16.600 | 16.459 | 16.236 | 16.198 | 16.206 | 16.224 |
| 7d | 21.407 | 21.020 | 21.021 | 20.863 | 21.315 | 21.288 | 20.828 | 20.785 | 20.799 | 20.833 |
| 30d | 26.450 | 25.613 | 25.563 | 25.380 | 25.949 | 25.855 | 25.335 | 25.295 | 25.309 | 25.351 |

## Next candle

- candle starting 2026-12-14 10:57 UTC, last close 1453.6
- P(up) 0.4636, return quantiles (bp): {'05': -10.64, '10': -7.604, '25': -3.927, '40': -2.026, '50': -0.598, '60': 1.069, '75': 3.577, '90': 7.662, '95': 10.445}
- changepoint probability 0.0498, regime age 218.3 min
- agent weights: empirical 0.040, ewma 0.095, garch 0.033, har 0.288, bocpd 0.025, hmm 0.052, online_qr 0.180, lgbm 0.287

## Learning log

- 2026-12-12 00:00 UTC: {"garch": {"alpha": 0.0853, "beta": 0.8708}, "hmm": {"sd_bp": [6.5, 12.79, 35.95], "stay": [0.966, 0.894, 0.679]}, "lgbm": {"challenger_loss": 0.25136, "champion_loss": 0.25135, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48706, "challengers": 1, "chance_loss": 0.60819, "widened": false, "champion_loss": 0.48382, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37204, "challengers": 3, "chance_loss": 0.47932, "widened": true, "champion_loss": 0.37226, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2778, "challengers": 1, "chance_loss": 0.371, "widened": false, "champion_loss": 0.27568, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19793, "challengers": 1, "chance_loss": 0.27164, "widened": false, "champion_loss": 0.19636, "promoted": false}}
- 2026-12-12 12:00 UTC: {"garch": {"alpha": 0.0863, "beta": 0.8842}, "hmm": {"sd_bp": [5.81, 11.93, 34.33], "stay": [0.963, 0.903, 0.688]}}
- 2026-12-13 00:00 UTC: {"garch": {"alpha": 0.0847, "beta": 0.8968}, "hmm": {"sd_bp": [4.93, 10.43, 32.08], "stay": [0.96, 0.92, 0.722]}, "lgbm": {"challenger_loss": 0.25014, "champion_loss": 0.25015, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48939, "challengers": 1, "chance_loss": 0.61268, "widened": false, "champion_loss": 0.48578, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38019, "challengers": 1, "chance_loss": 0.48776, "widened": false, "champion_loss": 0.37767, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28587, "challengers": 1, "chance_loss": 0.37372, "widened": false, "champion_loss": 0.28469, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20915, "challengers": 1, "chance_loss": 0.28395, "widened": false, "champion_loss": 0.20869, "promoted": false}}
- 2026-12-13 12:00 UTC: {"garch": {"alpha": 0.0741, "beta": 0.9}, "hmm": {"sd_bp": [4.26, 9.16, 26.79], "stay": [0.963, 0.941, 0.81]}}
- 2026-12-14 00:00 UTC: {"garch": {"alpha": 0.0723, "beta": 0.8909}, "hmm": {"sd_bp": [4.02, 8.03, 21.09], "stay": [0.971, 0.952, 0.814]}, "lgbm": {"challenger_loss": 0.24494, "champion_loss": 0.2449, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49094, "challengers": 1, "chance_loss": 0.62108, "widened": false, "champion_loss": 0.48727, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39432, "challengers": 1, "chance_loss": 0.50783, "widened": false, "champion_loss": 0.39083, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28947, "challengers": 1, "chance_loss": 0.38187, "widened": false, "champion_loss": 0.28779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.21293, "challengers": 1, "chance_loss": 0.28884, "widened": false, "champion_loss": 0.21107, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.02, 8.03, 21.09], current probabilities: [0.751, 0.242, 0.007]
- live generator: {'versions': 60, 'latest_effective': '2026-12-14 11:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.441, 'l_abs': 0.685, 'l_hi': 0.701, 'l_lo': 0.657, 'b05': 0.767, 'b25': 0.702, 'b75': 0.635, 'b95': 0.727}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.3, 1.6], [1.3, 1.5], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [0.775, 1.953, 173.321, 13.856, 3.904, 483.453, 423.995, 5.993, 209.619, 648.685, 3.066, 38.958, 4.489, 4.845]}
- calibration offsets (in sigma): {'05': -0.042, '10': -0.034, '25': -0.06, '40': -0.156, '50': -0.15, '60': -0.094, '75': -0.08, '90': -0.016, '95': 0.022}
