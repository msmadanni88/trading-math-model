# ETH-USD 60s candle generator - report

- generated: 2026-12-03 19:58 UTC
- last closed candle: 2026-12-03 19:58 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.507 (670) [0.485, 0.535] | 0.512 (2877) [0.497, 0.527] | 0.514 (8823) [0.504, 0.523] | 0.515 (5851) [0.503, 0.527] | 0.418 (79) | 0.500 | flat +0.006 (noise 0.027) |
| colour_clear | 0.531 (808) | 0.555 (5461) [0.541, 0.570] | 0.546 (23761) [0.539, 0.553] | 0.529 (72366) [0.524, 0.534] | 0.545 (48128) [0.541, 0.549] | 0.524 (689) | 0.500 | flat +0.004 (noise 0.011) |
| colour_confident | 0.565 (161) | 0.569 (1138) [0.556, 0.583] | 0.568 (4609) [0.557, 0.577] | 0.582 (9209) [0.574, 0.591] | 0.582 (9209) [0.574, 0.591] | 0.545 (134) | 0.500 | flat -0.006 (noise 0.020) |
| colour_next | 0.518 (1431) | 0.537 (10037) [0.528, 0.546] | 0.533 (42973) [0.528, 0.537] | 0.521 (131563) [0.517, 0.524] | 0.531 (87214) [0.528, 0.534] | 0.513 (1194) | 0.500 | flat +0.002 (noise 0.007) |
| colour_path | 0.507 (20034) | 0.503 (140518) [0.499, 0.505] | 0.502 (601622) [0.501, 0.503] | 0.501 (1841882) [0.501, 0.502] | 0.502 (1220996) [0.501, 0.502] | 0.501 (16716) | 0.500 | flat +0.001 (noise 0.002) |
| colour_strong | 0.622 (37) | 0.590 (310) [0.535, 0.642] | 0.592 (1246) [0.567, 0.614] | 0.613 (2476) [0.596, 0.628] | 0.613 (2476) [0.596, 0.628] | 0.690 (29) | 0.500 | flat +0.014 (noise 0.042) |
| reversal_k13_next | 0.347 (72) | 0.327 (419) [0.282, 0.369] | 0.334 (1903) [0.315, 0.351] | 0.318 (5989) [0.309, 0.328] | 0.328 (3884) [0.318, 0.339] | 0.265 (68) | 0.078 | flat -0.030 (noise 0.039) |
| reversal_k13_now | 0.625 (48) | 0.596 (369) [0.560, 0.632] | 0.590 (1547) [0.569, 0.611] | 0.578 (4745) [0.566, 0.590] | 0.577 (3273) [0.561, 0.592] | 0.333 (48) | 0.078 | flat -0.015 (noise 0.039) |
| reversal_k3_next | 0.571 (77) | 0.647 (627) [0.617, 0.678] | 0.612 (2479) [0.595, 0.629] | 0.594 (8115) [0.586, 0.602] | 0.597 (5675) [0.587, 0.608] | 0.589 (73) | 0.295 | up +0.056 (noise 0.025) |
| reversal_k3_now | 0.961 (51) | 0.954 (392) [0.939, 0.971] | 0.933 (1705) [0.926, 0.941] | 0.936 (5272) [0.931, 0.941] | 0.933 (3509) [0.927, 0.940] | 0.829 (41) | 0.294 | flat +0.032 (noise 0.017) |
| reversal_k5_next | 0.471 (85) | 0.498 (514) [0.463, 0.539] | 0.500 (1830) [0.479, 0.520] | 0.487 (6775) [0.477, 0.498] | 0.484 (4785) [0.472, 0.498] | 0.400 (65) | 0.187 | flat -0.012 (noise 0.042) |
| reversal_k5_now | 0.857 (49) | 0.845 (348) [0.814, 0.875] | 0.797 (1709) [0.779, 0.816] | 0.818 (5026) [0.809, 0.827] | 0.809 (3415) [0.798, 0.820] | 0.750 (36) | 0.188 | flat +0.029 (noise 0.027) |
| reversal_k8_next | 0.389 (72) | 0.425 (470) [0.394, 0.461] | 0.417 (2102) [0.399, 0.436] | 0.400 (7093) [0.391, 0.410] | 0.402 (4987) [0.391, 0.414] | 0.349 (63) | 0.122 | flat +0.006 (noise 0.035) |
| reversal_k8_now | 0.848 (46) | 0.720 (385) [0.669, 0.772] | 0.688 (1661) [0.668, 0.707] | 0.697 (4894) [0.685, 0.708] | 0.688 (3307) [0.674, 0.703] | 0.646 (48) | 0.122 | flat +0.031 (noise 0.034) |
| overall | 0.509 (22061) | 0.507 (154749) [0.505, 0.510] | 0.507 (662408) [0.505, 0.508] | 0.505 (2030177) [0.504, 0.505] | 0.506 (1346896) [0.505, 0.506] | 0.501 (18431) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09147, 0.1321] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.531, 'levels': [{'threshold': 0.09147, 'calls_per_day': 144.4, 'win_rate': 0.5645}, {'threshold': 0.1321, 'calls_per_day': 36.3, 'win_rate': 0.6039}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42972, 'rate': 0.5322}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15280 | 0.366 | 0.535 (15129) | 0.565 (1943) | 0.740 (2512) |
| volatility: normal | 15279 | 0.381 | 0.527 (15228) | 0.555 (1622) | 0.761 (2383) |
| volatility: wild | 15279 | 0.392 | 0.535 (15244) | 0.585 (1266) | 0.755 (2128) |
| session: Asia 00-08 | 15360 | 0.378 | 0.530 (15270) | 0.554 (1745) | 0.750 (2288) |
| session: Europe 08-13 | 9600 | 0.374 | 0.533 (9537) | 0.586 (1110) | 0.780 (1504) |
| session: US 13-21 | 15298 | 0.386 | 0.534 (15238) | 0.593 (1359) | 0.740 (2341) |
| session: late 21-24 | 5580 | 0.375 | 0.530 (5556) | 0.512 (617) | 0.738 (890) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.383 | 0.366 | 0.258 | 0.258 | 0.500 | 0.262 | 0.503 | 1.052 |
| 6h | 360 | 0.394 | 0.384 | 0.317 | 0.355 | 0.525 | 0.264 | 0.524 | 1.217 |
| 24h | 1440 | 0.391 | 0.390 | 0.310 | 0.337 | 0.518 | 0.265 | 0.517 | 1.567 |
| 7d | 10080 | 0.379 | 0.374 | 0.294 | 0.327 | 0.530 | 0.266 | 0.493 | 1.159 |
| 30d | 43200 | 0.380 | 0.373 | 0.293 | 0.326 | 0.532 | 0.268 | 0.492 | 1.232 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.383 / 0.500 / 0.883; 2: 0.360 / 0.467 / 1.000; 3: 0.365 / 0.483 / 1.000; 4: 0.361 / 0.450 / 1.000; 5: 0.405 / 0.600 / 1.000; 6: 0.383 / 0.550 / 1.000; 7: 0.403 / 0.600 / 1.000; 8: 0.395 / 0.533 / 1.000; 9: 0.372 / 0.517 / 0.500; 10: 0.377 / 0.533 / 0.800; 11: 0.384 / 0.533 / 1.000; 12: 0.371 / 0.517 / 1.000; 13: 0.385 / 0.583 / 1.000; 14: 0.384 / 0.583 / 1.000; 15: 0.374 / 0.517 / 1.000
- 6h: 1: 0.394 / 0.525 / 0.903; 2: 0.390 / 0.514 / 1.000; 3: 0.386 / 0.517 / 1.000; 4: 0.388 / 0.514 / 1.000; 5: 0.391 / 0.522 / 1.000; 6: 0.384 / 0.508 / 1.000; 7: 0.389 / 0.514 / 1.000; 8: 0.390 / 0.494 / 1.000; 9: 0.394 / 0.522 / 0.508; 10: 0.396 / 0.525 / 0.736; 11: 0.385 / 0.494 / 0.936; 12: 0.383 / 0.506 / 1.000; 13: 0.400 / 0.536 / 0.989; 14: 0.386 / 0.514 / 0.992; 15: 0.381 / 0.497 / 0.997
- 24h: 1: 0.391 / 0.518 / 0.894; 2: 0.380 / 0.496 / 1.000; 3: 0.381 / 0.505 / 1.000; 4: 0.378 / 0.500 / 1.000; 5: 0.377 / 0.490 / 1.000; 6: 0.371 / 0.487 / 1.000; 7: 0.370 / 0.482 / 1.000; 8: 0.374 / 0.484 / 1.000; 9: 0.377 / 0.528 / 0.499; 10: 0.378 / 0.521 / 0.702; 11: 0.377 / 0.515 / 0.922; 12: 0.369 / 0.483 / 0.994; 13: 0.378 / 0.511 / 0.972; 14: 0.376 / 0.517 / 0.974; 15: 0.374 / 0.491 / 0.987
- 7d: 1: 0.379 / 0.530 / 0.896; 2: 0.363 / 0.491 / 0.888; 3: 0.368 / 0.513 / 0.860; 4: 0.364 / 0.503 / 0.859; 5: 0.365 / 0.503 / 0.859; 6: 0.360 / 0.495 / 0.890; 7: 0.363 / 0.508 / 0.895; 8: 0.362 / 0.508 / 0.907; 9: 0.363 / 0.509 / 0.845; 10: 0.362 / 0.506 / 0.874; 11: 0.362 / 0.507 / 0.902; 12: 0.358 / 0.500 / 0.910; 13: 0.361 / 0.507 / 0.908; 14: 0.361 / 0.510 / 0.908; 15: 0.358 / 0.495 / 0.908
- 30d: 1: 0.380 / 0.532 / 0.898; 2: 0.365 / 0.490 / 0.898; 3: 0.369 / 0.512 / 0.891; 4: 0.365 / 0.498 / 0.891; 5: 0.367 / 0.503 / 0.891; 6: 0.363 / 0.498 / 0.898; 7: 0.365 / 0.504 / 0.899; 8: 0.365 / 0.508 / 0.902; 9: 0.363 / 0.501 / 0.888; 10: 0.364 / 0.506 / 0.894; 11: 0.364 / 0.507 / 0.901; 12: 0.363 / 0.504 / 0.902; 13: 0.362 / 0.500 / 0.902; 14: 0.362 / 0.504 / 0.902; 15: 0.361 / 0.498 / 0.902

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.145 (body 0.095, range 0.195); 'price stays where it was' would score 0.184; colour right 0.617; typical miss of the close 21.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.100 (body 0.056, range 0.144); 'price stays where it was' would score 0.155; colour right 0.533; typical miss of the close 45.0 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.089 (body 0.050, range 0.128); 'price stays where it was' would score 0.151; colour right 0.490; typical miss of the close 30.1 bp; chain ended on the right side 0.406 of 96 chains; n=1440
- 7d: match 0.115 (body 0.074, range 0.157); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 12.3 bp; chain ended on the right side 0.496 of 670 chains; n=10080
- 30d: match 0.126 (body 0.082, range 0.169); 'price stays where it was' would score 0.133; colour right 0.502; typical miss of the close 12.2 bp; chain ended on the right side 0.512 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 6.5; 2: 0.203 / 7.5; 3: 0.166 / 9.4; 4: 0.135 / 10.0; 5: 0.120 / 10.7; 6: 0.118 / 12.0; 7: 0.113 / 12.5; 8: 0.101 / 13.5; 9: 0.090 / 14.2; 10: 0.086 / 14.6; 11: 0.086 / 15.3; 12: 0.081 / 15.7; 13: 0.076 / 16.6; 14: 0.068 / 16.9; 15: 0.067 / 16.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 176632, probability skill vs chance 0.23, widened contest next: True
  - now: threshold 0.8277, hit rate recent 0.8962 / long run 0.9337
    - 6h: 9 calls (37 a day), hit rate 0.889, chance 0.262, naive rule 0.476, lift 3.39x
    - 24h: 48 calls (48 a day), hit rate 0.833, chance 0.286, naive rule 0.502, lift 2.92x
    - 7d: 394 calls (56 a day), hit rate 0.942, chance 0.297, naive rule 0.518, lift 3.17x
    - 30d: 1701 calls (57 a day), hit rate 0.932, chance 0.296, naive rule 0.511, lift 3.14x
  - next: threshold 0.5489, hit rate recent 0.5849 / long run 0.6237
    - 6h: 21 calls (85 a day), hit rate 0.571, chance 0.262, lift 2.18x
    - 24h: 85 calls (85 a day), hit rate 0.588, chance 0.286, lift 2.06x
    - 7d: 590 calls (84 a day), hit rate 0.644, chance 0.297, lift 2.17x
    - 30d: 2498 calls (83 a day), hit rate 0.613, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.532; 0.40: 489, 0.569; 0.45: 430, 0.626; 0.50: 377, 0.675; 0.55: 331, 0.720; 0.60: 281, 0.764; 0.65: 234, 0.795; 0.70: 183, 0.828; 0.75: 145, 0.865; 0.80: 95, 0.903; 0.85: 38, 0.945; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 580, 0.440; 0.35: 484, 0.478; 0.40: 380, 0.520; 0.45: 289, 0.554; 0.50: 189, 0.579; 0.55: 77, 0.607; 0.60: 9, 0.648; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 176630, probability skill vs chance 0.217, widened contest next: True
  - now: threshold 0.6892, hit rate recent 0.8031 / long run 0.8133
    - 6h: 7 calls (29 a day), hit rate 0.857, chance 0.163, naive rule 0.372, lift 5.26x
    - 24h: 44 calls (44 a day), hit rate 0.795, chance 0.173, naive rule 0.389, lift 4.59x
    - 7d: 333 calls (48 a day), hit rate 0.829, chance 0.191, naive rule 0.432, lift 4.33x
    - 30d: 1703 calls (57 a day), hit rate 0.797, chance 0.190, naive rule 0.421, lift 4.21x
  - next: threshold 0.4297, hit rate recent 0.4397 / long run 0.4888
    - 6h: 20 calls (82 a day), hit rate 0.450, chance 0.163, lift 2.76x
    - 24h: 74 calls (74 a day), hit rate 0.432, chance 0.173, lift 2.49x
    - 7d: 521 calls (74 a day), hit rate 0.484, chance 0.191, lift 2.53x
    - 30d: 1844 calls (61 a day), hit rate 0.498, chance 0.190, lift 2.63x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 369, 0.473; 0.40: 300, 0.540; 0.45: 241, 0.601; 0.50: 188, 0.648; 0.55: 149, 0.682; 0.60: 116, 0.728; 0.65: 86, 0.764; 0.70: 55, 0.808; 0.75: 26, 0.847; 0.80: 4, 0.867
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.399; 0.35: 246, 0.435; 0.40: 157, 0.463; 0.45: 63, 0.499; 0.50: 10, 0.570; 0.55: 1, 0.500
- **K=8**: model 1796083200, labels learned 176627, probability skill vs chance 0.2046, widened contest next: False
  - now: threshold 0.591, hit rate recent 0.7114 / long run 0.6985
    - 6h: 11 calls (45 a day), hit rate 0.636, chance 0.133, naive rule 0.374, lift 4.79x
    - 24h: 55 calls (55 a day), hit rate 0.691, chance 0.126, naive rule 0.355, lift 5.47x
    - 7d: 387 calls (55 a day), hit rate 0.716, chance 0.126, naive rule 0.373, lift 5.70x
    - 30d: 1666 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.357, lift 5.54x
  - next: threshold 0.365, hit rate recent 0.3906 / long run 0.4127
    - 6h: 20 calls (82 a day), hit rate 0.450, chance 0.133, lift 3.39x
    - 24h: 71 calls (71 a day), hit rate 0.394, chance 0.126, lift 3.12x
    - 7d: 468 calls (67 a day), hit rate 0.410, chance 0.126, lift 3.26x
    - 30d: 2108 calls (70 a day), hit rate 0.416, chance 0.124, lift 3.35x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 267, 0.420; 0.35: 212, 0.477; 0.40: 164, 0.529; 0.45: 121, 0.574; 0.50: 90, 0.627; 0.55: 67, 0.668; 0.60: 45, 0.717; 0.65: 26, 0.768; 0.70: 9, 0.816; 0.75: 1, 0.778
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 157, 0.373; 0.35: 88, 0.406; 0.40: 36, 0.433; 0.45: 9, 0.485; 0.50: 2, 0.638; 0.55: 0, 0.333
- **K=13**: model 1796083200, labels learned 176622, probability skill vs chance 0.1616, widened contest next: True
  - now: threshold 0.4776, hit rate recent 0.4721 / long run 0.5755
    - 6h: 9 calls (38 a day), hit rate 0.556, chance 0.074, naive rule 0.267, lift 7.52x
    - 24h: 56 calls (57 a day), hit rate 0.339, chance 0.064, naive rule 0.227, lift 5.28x
    - 7d: 375 calls (54 a day), hit rate 0.568, chance 0.079, naive rule 0.312, lift 7.20x
    - 30d: 1547 calls (52 a day), hit rate 0.580, chance 0.080, naive rule 0.306, lift 7.22x
  - next: threshold 0.2987, hit rate recent 0.2948 / long run 0.3265
    - 6h: 23 calls (96 a day), hit rate 0.348, chance 0.074, lift 4.71x
    - 24h: 76 calls (77 a day), hit rate 0.250, chance 0.064, lift 3.89x
    - 7d: 448 calls (64 a day), hit rate 0.321, chance 0.079, lift 4.08x
    - 30d: 1916 calls (64 a day), hit rate 0.328, chance 0.080, lift 4.09x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 150, 0.414; 0.35: 109, 0.463; 0.40: 75, 0.524; 0.45: 53, 0.576; 0.50: 37, 0.611; 0.55: 22, 0.648; 0.60: 10, 0.654; 0.65: 2, 0.529
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 59, 0.336; 0.35: 17, 0.378; 0.40: 2, 0.439

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 39.755 | 0.58% | 0.883 | 0.450 | 0.249 | 0.517 | -0.111 |
| 6h | 46.213 | 4.76% | 0.903 | 0.486 | 0.251 | 0.478 | 0.564 |
| 24h | 36.196 | 7.26% | 0.892 | 0.491 | 0.249 | 0.521 | 0.727 |
| 7d | 20.760 | 4.64% | 0.899 | 0.499 | 0.250 | 0.515 | 0.692 |
| 30d | 21.495 | 4.79% | 0.900 | 0.500 | 0.250 | 0.509 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 39.987 | 39.550 | 40.177 | 39.799 | 40.092 | 40.504 | 39.776 | 39.727 | 39.722 | 39.755 |
| 6h | 48.522 | 46.270 | 46.801 | 46.081 | 46.481 | 47.521 | 46.102 | 46.321 | 46.106 | 46.213 |
| 24h | 39.031 | 36.617 | 36.696 | 36.197 | 36.818 | 37.227 | 36.208 | 36.182 | 36.144 | 36.196 |
| 7d | 21.771 | 21.032 | 20.968 | 20.798 | 21.278 | 21.141 | 20.745 | 20.728 | 20.727 | 20.760 |
| 30d | 22.576 | 21.712 | 21.656 | 21.548 | 21.973 | 21.854 | 21.476 | 21.448 | 21.459 | 21.495 |

## Next candle

- candle starting 2026-12-03 19:58 UTC, last close 1568.14
- P(up) 0.4984, return quantiles (bp): {'05': -22.102, '10': -16.321, '25': -8.758, '40': -3.693, '50': -0.008, '60': 2.821, '75': 8.009, '90': 15.02, '95': 18.861}
- changepoint probability 0.043, regime age 111.1 min
- agent weights: empirical 0.003, ewma 0.051, garch 0.026, har 0.287, bocpd 0.018, hmm 0.004, online_qr 0.295, lgbm 0.317

## Learning log

- 2026-12-01 12:00 UTC: {"garch": {"alpha": 0.1345, "beta": 0.7929}, "hmm": {"sd_bp": [3.91, 7.66, 23.56], "stay": [0.967, 0.937, 0.778]}}
- 2026-12-02 00:00 UTC: {"garch": {"alpha": 0.1341, "beta": 0.7747}, "hmm": {"sd_bp": [3.93, 7.52, 22.54], "stay": [0.967, 0.934, 0.726]}, "lgbm": {"challenger_loss": 0.25228, "champion_loss": 0.25223, "promoted": false}, "reversal_k3": {"challenger_loss": 0.46914, "challengers": 1, "chance_loss": 0.60385, "widened": false, "champion_loss": 0.46524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36045, "challengers": 1, "chance_loss": 0.47728, "widened": false, "champion_loss": 0.35778, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26946, "challengers": 1, "chance_loss": 0.37003, "widened": false, "champion_loss": 0.2678, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20053, "challengers": 3, "chance_loss": 0.28708, "widened": true, "champion_loss": 0.19965, "promoted": false}}
- 2026-12-02 12:00 UTC: {"garch": {"alpha": 0.136, "beta": 0.7481}, "hmm": {"sd_bp": [4.1, 7.53, 22.82], "stay": [0.962, 0.933, 0.715]}}
- 2026-12-03 00:00 UTC: {"garch": {"alpha": 0.1222, "beta": 0.7671}, "hmm": {"sd_bp": [4.4, 7.81, 23.15], "stay": [0.966, 0.932, 0.712]}, "lgbm": {"challenger_loss": 0.25044, "champion_loss": 0.25051, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47566, "challengers": 1, "chance_loss": 0.60258, "widened": false, "champion_loss": 0.47273, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36658, "challengers": 1, "chance_loss": 0.48713, "widened": false, "champion_loss": 0.36544, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26924, "challengers": 1, "chance_loss": 0.3744, "widened": false, "champion_loss": 0.26827, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20043, "challengers": 1, "chance_loss": 0.28814, "widened": false, "champion_loss": 0.19917, "promoted": false}}
- 2026-12-03 12:00 UTC: {"garch": {"alpha": 0.1159, "beta": 0.8071}, "hmm": {"sd_bp": [5.09, 9.02, 25.37], "stay": [0.97, 0.923, 0.786]}}
- HMM volatility states (sd, bp per minute): [5.09, 9.02, 25.37], current probabilities: [0.042, 0.845, 0.113]
- live generator: {'versions': 60, 'latest_effective': '2026-12-03 20:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.273, 'l_abs': 0.753, 'l_hi': 0.773, 'l_lo': 0.705, 'b05': 0.778, 'b25': 0.728, 'b75': 0.621, 'b95': 0.704}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [17.507, 4852.776, 6205.226, 7996.178, 15.485, 5.691, 0.777, 181427.661, 628.473, 2.0, 0.496, 0.698, 0.697, 0.616]}
- calibration offsets (in sigma): {'05': -0.0315, '10': -0.043, '25': -0.0575, '40': -0.052, '50': 0.005, '60': -0.008, '75': 0.0075, '90': -0.017, '95': -0.0785}
