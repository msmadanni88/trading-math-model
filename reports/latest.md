# ETH-USD 60s candle generator - report

- generated: 2026-12-30 08:32 UTC
- last closed candle: 2026-12-30 08:32 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.542 (96) | 0.492 (670) [0.464, 0.519] | 0.494 (2869) [0.483, 0.505] | 0.509 (11404) [0.502, 0.518] | 0.509 (8432) [0.500, 0.518] | 0.559 (34) | 0.500 | flat -0.006 (noise 0.027) |
| colour_clear | 0.554 (805) | 0.543 (5353) [0.531, 0.553] | 0.541 (23060) [0.537, 0.546] | 0.532 (93011) [0.527, 0.536] | 0.544 (68773) [0.541, 0.547] | 0.520 (277) | 0.500 | flat -0.001 (noise 0.010) |
| colour_confident | 0.604 (240) | 0.601 (1504) [0.585, 0.617] | 0.588 (4474) [0.577, 0.600] | 0.585 (13222) [0.578, 0.592] | 0.585 (13222) [0.578, 0.592] | 0.624 (85) | 0.500 | flat +0.003 (noise 0.021) |
| colour_next | 0.551 (1433) | 0.538 (10032) [0.532, 0.543] | 0.531 (42897) [0.528, 0.535] | 0.523 (170157) [0.521, 0.526] | 0.531 (125808) [0.529, 0.534] | 0.511 (511) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.503 (20062) | 0.502 (140448) [0.499, 0.505] | 0.502 (600481) [0.500, 0.503] | 0.501 (2382121) [0.501, 0.502] | 0.502 (1761235) [0.501, 0.502] | 0.507 (7154) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.661 (65) | 0.651 (478) [0.626, 0.674] | 0.628 (1217) [0.609, 0.645] | 0.617 (3572) [0.604, 0.629] | 0.617 (3572) [0.604, 0.629] | 0.600 (35) | 0.500 | flat +0.069 (noise 0.041) |
| reversal_k13_next | 0.421 (76) | 0.375 (392) [0.340, 0.405] | 0.325 (1706) [0.305, 0.344] | 0.320 (7479) [0.311, 0.328] | 0.328 (5374) [0.318, 0.337] | 0.233 (30) | 0.079 | flat +0.034 (noise 0.035) |
| reversal_k13_now | 0.692 (52) | 0.568 (391) [0.530, 0.612] | 0.578 (1547) [0.555, 0.600] | 0.577 (6139) [0.567, 0.588] | 0.576 (4667) [0.564, 0.590] | 0.625 (16) | 0.079 | flat -0.037 (noise 0.037) |
| reversal_k3_next | 0.614 (70) | 0.657 (493) [0.639, 0.674] | 0.626 (2909) [0.612, 0.639] | 0.601 (10782) [0.594, 0.608] | 0.605 (8342) [0.597, 0.614] | 0.809 (21) | 0.297 | flat +0.033 (noise 0.028) |
| reversal_k3_now | 0.971 (69) | 0.947 (494) [0.942, 0.955] | 0.938 (2000) [0.928, 0.946] | 0.936 (7111) [0.932, 0.941] | 0.934 (5348) [0.929, 0.939] | 0.818 (11) | 0.297 | flat +0.017 (noise 0.016) |
| reversal_k5_next | 0.559 (102) | 0.522 (523) [0.484, 0.562] | 0.488 (2680) [0.471, 0.505] | 0.487 (9220) [0.478, 0.496] | 0.485 (7230) [0.474, 0.496] | 0.552 (29) | 0.189 | flat +0.043 (noise 0.029) |
| reversal_k5_now | 0.842 (57) | 0.836 (396) [0.819, 0.854] | 0.829 (1703) [0.812, 0.844] | 0.821 (6581) [0.813, 0.829] | 0.815 (4970) [0.806, 0.825] | 0.615 (13) | 0.190 | flat +0.009 (noise 0.027) |
| reversal_k8_next | 0.449 (69) | 0.430 (421) [0.399, 0.462] | 0.408 (1992) [0.391, 0.425] | 0.401 (8882) [0.393, 0.410] | 0.403 (6776) [0.394, 0.413] | 0.308 (26) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.746 (55) | 0.708 (401) [0.693, 0.722] | 0.720 (1583) [0.701, 0.738] | 0.701 (6316) [0.691, 0.712] | 0.697 (4729) [0.686, 0.709] | 0.625 (16) | 0.123 | flat -0.056 (noise 0.038) |
| overall | 0.509 (22141) | 0.507 (154661) [0.504, 0.510] | 0.506 (662367) [0.505, 0.508] | 0.505 (2626192) [0.504, 0.506] | 0.506 (1942911) [0.505, 0.507] | 0.508 (7861) | - | flat +0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08918, 0.1312] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5374, 'levels': [{'threshold': 0.08918, 'calls_per_day': 148.7, 'win_rate': 0.6272}, {'threshold': 0.1312, 'calls_per_day': 37.5, 'win_rate': 0.6364}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42895, 'rate': 0.5312}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15048 | 0.373 | 0.531 (14849) | 0.587 (2108) | 0.773 (2574) |
| volatility: normal | 15047 | 0.382 | 0.530 (14985) | 0.604 (1479) | 0.788 (2355) |
| volatility: wild | 15048 | 0.388 | 0.533 (15007) | 0.572 (1115) | 0.778 (2140) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.593 (1682) | 0.777 (2403) |
| session: Europe 08-13 | 9332 | 0.382 | 0.538 (9288) | 0.602 (991) | 0.768 (1490) |
| session: US 13-21 | 14871 | 0.384 | 0.537 (14687) | 0.596 (1417) | 0.792 (2351) |
| session: late 21-24 | 5580 | 0.374 | 0.515 (5566) | 0.538 (612) | 0.770 (825) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.417 | 0.377 | 0.291 | 0.291 | 0.583 | 0.357 | 0.478 | 0.980 |
| 6h | 360 | 0.378 | 0.366 | 0.290 | 0.305 | 0.517 | 0.259 | 0.497 | 1.283 |
| 24h | 1440 | 0.383 | 0.379 | 0.297 | 0.327 | 0.535 | 0.267 | 0.500 | 1.088 |
| 7d | 10080 | 0.378 | 0.371 | 0.284 | 0.316 | 0.538 | 0.267 | 0.490 | 1.228 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.215 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.417 / 0.583 / 0.933; 2: 0.361 / 0.433 / 0.950; 3: 0.408 / 0.583 / 0.917; 4: 0.358 / 0.450 / 0.917; 5: 0.408 / 0.600 / 0.917; 6: 0.354 / 0.500 / 0.900; 7: 0.400 / 0.583 / 0.950; 8: 0.402 / 0.600 / 1.000; 9: 0.335 / 0.400 / 0.883; 10: 0.418 / 0.617 / 1.000; 11: 0.342 / 0.400 / 0.983; 12: 0.322 / 0.367 / 0.950; 13: 0.356 / 0.417 / 0.950; 14: 0.363 / 0.500 / 0.950; 15: 0.327 / 0.400 / 0.950
- 6h: 1: 0.378 / 0.517 / 0.903; 2: 0.367 / 0.506 / 0.925; 3: 0.368 / 0.497 / 0.894; 4: 0.362 / 0.508 / 0.906; 5: 0.374 / 0.533 / 0.894; 6: 0.357 / 0.506 / 0.869; 7: 0.361 / 0.494 / 0.919; 8: 0.373 / 0.536 / 0.969; 9: 0.353 / 0.514 / 0.847; 10: 0.368 / 0.517 / 0.958; 11: 0.360 / 0.497 / 0.931; 12: 0.360 / 0.533 / 0.922; 13: 0.358 / 0.531 / 0.933; 14: 0.364 / 0.550 / 0.919; 15: 0.358 / 0.525 / 0.906
- 24h: 1: 0.383 / 0.535 / 0.901; 2: 0.367 / 0.474 / 0.910; 3: 0.376 / 0.517 / 0.902; 4: 0.368 / 0.486 / 0.903; 5: 0.373 / 0.506 / 0.899; 6: 0.369 / 0.505 / 0.895; 7: 0.370 / 0.497 / 0.896; 8: 0.371 / 0.514 / 0.903; 9: 0.371 / 0.512 / 0.888; 10: 0.368 / 0.498 / 0.903; 11: 0.366 / 0.491 / 0.902; 12: 0.370 / 0.525 / 0.901; 13: 0.374 / 0.527 / 0.901; 14: 0.377 / 0.547 / 0.899; 15: 0.365 / 0.503 / 0.896
- 7d: 1: 0.378 / 0.538 / 0.896; 2: 0.360 / 0.485 / 0.900; 3: 0.365 / 0.510 / 0.900; 4: 0.359 / 0.488 / 0.900; 5: 0.362 / 0.505 / 0.899; 6: 0.363 / 0.510 / 0.898; 7: 0.360 / 0.501 / 0.898; 8: 0.360 / 0.509 / 0.899; 9: 0.360 / 0.503 / 0.897; 10: 0.356 / 0.493 / 0.898; 11: 0.359 / 0.502 / 0.898; 12: 0.359 / 0.505 / 0.897; 13: 0.359 / 0.508 / 0.898; 14: 0.361 / 0.510 / 0.898; 15: 0.357 / 0.499 / 0.897
- 30d: 1: 0.381 / 0.531 / 0.894; 2: 0.368 / 0.497 / 0.900; 3: 0.369 / 0.504 / 0.900; 4: 0.366 / 0.496 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.367 / 0.500 / 0.900; 7: 0.365 / 0.501 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.507 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.504 / 0.900; 12: 0.365 / 0.504 / 0.900; 13: 0.365 / 0.506 / 0.900; 14: 0.364 / 0.504 / 0.899; 15: 0.364 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.188 (body 0.144, range 0.232); 'price stays where it was' would score 0.122; colour right 0.500; typical miss of the close 7.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.126 (body 0.089, range 0.163); 'price stays where it was' would score 0.111; colour right 0.511; typical miss of the close 13.4 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.142 (body 0.095, range 0.188); 'price stays where it was' would score 0.137; colour right 0.517; typical miss of the close 10.0 bp; chain ended on the right side 0.604 of 96 chains; n=1440
- 7d: match 0.123 (body 0.081, range 0.166); 'price stays where it was' would score 0.129; colour right 0.509; typical miss of the close 10.6 bp; chain ended on the right side 0.494 of 670 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.495 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.369 / 7.7; 2: 0.191 / 8.5; 3: 0.160 / 10.6; 4: 0.132 / 11.3; 5: 0.119 / 12.2; 6: 0.121 / 13.7; 7: 0.101 / 14.4; 8: 0.097 / 16.0; 9: 0.090 / 16.4; 10: 0.077 / 17.6; 11: 0.078 / 18.0; 12: 0.074 / 18.6; 13: 0.069 / 19.1; 14: 0.065 / 19.6; 15: 0.061 / 20.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 214826, probability skill vs chance 0.2355, widened contest next: False
  - now: threshold 0.8444, hit rate recent 0.9383 / long run 0.9402
    - 6h: 7 calls (28 a day), hit rate 0.857, chance 0.255, naive rule 0.426, lift 3.36x
    - 24h: 61 calls (61 a day), hit rate 0.951, chance 0.287, naive rule 0.482, lift 3.32x
    - 7d: 489 calls (70 a day), hit rate 0.943, chance 0.301, naive rule 0.528, lift 3.13x
    - 30d: 1990 calls (66 a day), hit rate 0.936, chance 0.302, naive rule 0.524, lift 3.10x
  - next: threshold 0.5914, hit rate recent 0.6716 / long run 0.6439
    - 6h: 17 calls (69 a day), hit rate 0.765, chance 0.255, lift 3.00x
    - 24h: 73 calls (73 a day), hit rate 0.644, chance 0.287, lift 2.25x
    - 7d: 481 calls (69 a day), hit rate 0.665, chance 0.301, lift 2.21x
    - 30d: 2905 calls (97 a day), hit rate 0.625, chance 0.302, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.515; 0.35: 536, 0.539; 0.40: 509, 0.561; 0.45: 459, 0.604; 0.50: 398, 0.659; 0.55: 344, 0.714; 0.60: 296, 0.761; 0.65: 246, 0.800; 0.70: 192, 0.840; 0.75: 143, 0.879; 0.80: 98, 0.916; 0.85: 51, 0.946; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 612, 0.437; 0.35: 518, 0.477; 0.40: 428, 0.514; 0.45: 346, 0.546; 0.50: 258, 0.570; 0.55: 136, 0.604; 0.60: 35, 0.636; 0.65: 5, 0.717
- **K=5**: model 1798416000, labels learned 214824, probability skill vs chance 0.2375, widened contest next: True
  - now: threshold 0.7005, hit rate recent 0.7864 / long run 0.8266
    - 6h: 9 calls (37 a day), hit rate 0.667, chance 0.167, naive rule 0.373, lift 3.99x
    - 24h: 53 calls (53 a day), hit rate 0.774, chance 0.181, naive rule 0.397, lift 4.26x
    - 7d: 390 calls (56 a day), hit rate 0.831, chance 0.193, naive rule 0.450, lift 4.30x
    - 30d: 1701 calls (57 a day), hit rate 0.827, chance 0.193, naive rule 0.439, lift 4.28x
  - next: threshold 0.4772, hit rate recent 0.575 / long run 0.5063
    - 6h: 22 calls (90 a day), hit rate 0.636, chance 0.167, lift 3.81x
    - 24h: 90 calls (90 a day), hit rate 0.578, chance 0.181, lift 3.18x
    - 7d: 513 calls (73 a day), hit rate 0.526, chance 0.193, lift 2.73x
    - 30d: 2675 calls (89 a day), hit rate 0.487, chance 0.193, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.438; 0.35: 378, 0.475; 0.40: 314, 0.532; 0.45: 253, 0.593; 0.50: 196, 0.648; 0.55: 147, 0.703; 0.60: 113, 0.744; 0.65: 84, 0.781; 0.70: 55, 0.831; 0.75: 25, 0.859; 0.80: 2, 0.978
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.398; 0.35: 271, 0.435; 0.40: 179, 0.466; 0.45: 85, 0.498; 0.50: 24, 0.552; 0.55: 4, 0.484; 0.60: 0, 0.500
- **K=8**: model 1798588800, labels learned 214821, probability skill vs chance 0.2166, widened contest next: False
  - now: threshold 0.5881, hit rate recent 0.7061 / long run 0.7176
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.120, naive rule 0.301, lift 6.06x
    - 24h: 54 calls (54 a day), hit rate 0.741, chance 0.135, naive rule 0.361, lift 5.47x
    - 7d: 401 calls (57 a day), hit rate 0.708, chance 0.126, naive rule 0.381, lift 5.61x
    - 30d: 1581 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.376, lift 5.68x
  - next: threshold 0.3797, hit rate recent 0.4174 / long run 0.4206
    - 6h: 21 calls (86 a day), hit rate 0.333, chance 0.120, lift 2.78x
    - 24h: 70 calls (70 a day), hit rate 0.414, chance 0.135, lift 3.06x
    - 7d: 421 calls (60 a day), hit rate 0.425, chance 0.126, lift 3.37x
    - 30d: 1996 calls (67 a day), hit rate 0.406, chance 0.127, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.414; 0.35: 225, 0.470; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.633; 0.55: 68, 0.680; 0.60: 47, 0.728; 0.65: 28, 0.757; 0.70: 11, 0.768; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.360; 0.35: 102, 0.392; 0.40: 35, 0.412; 0.45: 8, 0.451; 0.50: 1, 0.393
- **K=13**: model 1798416000, labels learned 214816, probability skill vs chance 0.1974, widened contest next: False
  - now: threshold 0.4772, hit rate recent 0.6432 / long run 0.5862
    - 6h: 12 calls (50 a day), hit rate 0.667, chance 0.070, naive rule 0.230, lift 9.58x
    - 24h: 51 calls (52 a day), hit rate 0.725, chance 0.086, naive rule 0.322, lift 8.41x
    - 7d: 390 calls (56 a day), hit rate 0.567, chance 0.079, naive rule 0.326, lift 7.21x
    - 30d: 1550 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.326, lift 7.06x
  - next: threshold 0.3029, hit rate recent 0.3468 / long run 0.3433
    - 6h: 23 calls (96 a day), hit rate 0.217, chance 0.070, lift 3.12x
    - 24h: 81 calls (82 a day), hit rate 0.383, chance 0.086, lift 4.43x
    - 7d: 403 calls (58 a day), hit rate 0.362, chance 0.079, lift 4.61x
    - 30d: 1715 calls (57 a day), hit rate 0.324, chance 0.082, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.396; 0.35: 114, 0.467; 0.40: 82, 0.517; 0.45: 60, 0.559; 0.50: 42, 0.592; 0.55: 27, 0.624; 0.60: 13, 0.635; 0.65: 3, 0.680; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 66, 0.318; 0.35: 22, 0.349; 0.40: 5, 0.349; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.267 | 0.38% | 0.950 | 0.400 | 0.250 | 0.517 | 0.161 |
| 6h | 19.322 | 1.28% | 0.903 | 0.506 | 0.251 | 0.472 | 0.477 |
| 24h | 17.627 | 2.00% | 0.907 | 0.496 | 0.251 | 0.508 | 0.541 |
| 7d | 17.231 | 2.55% | 0.899 | 0.499 | 0.250 | 0.511 | 0.499 |
| 30d | 24.021 | 3.43% | 0.899 | 0.500 | 0.250 | 0.514 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.328 | 16.349 | 16.373 | 16.512 | 16.733 | 16.539 | 16.245 | 16.167 | 16.289 | 16.267 |
| 6h | 19.573 | 19.519 | 19.318 | 19.291 | 19.865 | 19.464 | 19.255 | 19.390 | 19.275 | 19.322 |
| 24h | 17.986 | 17.749 | 17.653 | 17.637 | 17.940 | 17.782 | 17.600 | 17.632 | 17.596 | 17.627 |
| 7d | 17.681 | 17.384 | 17.383 | 17.257 | 17.679 | 17.499 | 17.213 | 17.192 | 17.200 | 17.231 |
| 30d | 24.873 | 24.276 | 24.265 | 24.053 | 24.638 | 24.523 | 24.008 | 23.958 | 23.978 | 24.021 |

## Next candle

- candle starting 2026-12-30 08:32 UTC, last close 1572.72
- P(up) 0.4884, return quantiles (bp): {'05': -8.709, '10': -6.405, '25': -3.42, '40': -1.507, '50': -0.174, '60': 1.348, '75': 3.836, '90': 7.227, '95': 9.598}
- changepoint probability 0.0638, regime age 110.5 min
- agent weights: empirical 0.030, ewma 0.073, garch 0.173, har 0.198, bocpd 0.016, hmm 0.074, online_qr 0.264, lgbm 0.174

## Learning log

- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.79, 6.91, 21.3], current probabilities: [0.533, 0.453, 0.014]
- live generator: {'versions': 60, 'latest_effective': '2026-12-30 08:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.632, 'l_abs': 0.594, 'l_hi': 0.777, 'l_lo': 0.714, 'b05': 0.767, 'b25': 0.626, 'b75': 0.693, 'b95': 0.762}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.5, 1.6], [1.4, 1.6]], 'cone_width': [1.367, 1.93, 2.103, 2.656, 3.353, 3.284, 3.12, 4.658, 3.718, 4.319, 4.799, 4.714, 5.31, 5.732]}
- calibration offsets (in sigma): {'05': 0.0455, '10': 0.051, '25': -0.0025, '40': -0.036, '50': -0.025, '60': 0.016, '75': 0.0625, '90': 0.069, '95': 0.0645}
