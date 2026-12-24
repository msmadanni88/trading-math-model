# ETH-USD 60s candle generator - report

- generated: 2026-12-24 16:49 UTC
- last closed candle: 2026-12-24 16:49 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: reversal_k5_now 0.818 in the last 7 days, -0.057 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.469 (96) | 0.489 (664) [0.475, 0.504] | 0.495 (2869) [0.484, 0.508] | 0.510 (10830) [0.502, 0.519] | 0.510 (7858) [0.500, 0.520] | 0.418 (67) | 0.500 | flat -0.011 (noise 0.027) |
| colour_clear | 0.517 (735) | 0.540 (5121) [0.530, 0.550] | 0.544 (23079) [0.539, 0.550] | 0.531 (88393) [0.527, 0.535] | 0.544 (64155) [0.541, 0.547] | 0.524 (552) | 0.500 | flat -0.008 (noise 0.010) |
| colour_confident | 0.658 (149) | 0.609 (952) [0.591, 0.630] | 0.581 (4152) [0.568, 0.594] | 0.584 (11867) [0.576, 0.592] | 0.584 (11867) [0.576, 0.592] | 0.541 (109) | 0.500 | flat +0.012 (noise 0.023) |
| colour_next | 0.534 (1435) | 0.533 (9908) [0.527, 0.538] | 0.532 (42904) [0.528, 0.536] | 0.523 (161560) [0.520, 0.526] | 0.531 (117211) [0.528, 0.533] | 0.527 (1007) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.502 (20090) | 0.500 (138635) [0.497, 0.503] | 0.502 (600579) [0.501, 0.503] | 0.501 (2261763) [0.501, 0.502] | 0.502 (1640877) [0.501, 0.502] | 0.501 (14098) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.538 (26) | 0.584 (197) [0.548, 0.616] | 0.587 (1064) [0.561, 0.614] | 0.611 (3120) [0.597, 0.624] | 0.611 (3120) [0.597, 0.624] | 0.769 (13) | 0.500 | flat -0.039 (noise 0.045) |
| reversal_k13_next | 0.408 (49) | 0.351 (362) [0.303, 0.400] | 0.319 (1691) [0.300, 0.339] | 0.317 (7136) [0.309, 0.326] | 0.325 (5031) [0.316, 0.335] | 0.444 (36) | 0.079 | flat +0.023 (noise 0.035) |
| reversal_k13_now | 0.614 (57) | 0.609 (345) [0.565, 0.652] | 0.593 (1529) [0.568, 0.618] | 0.578 (5805) [0.568, 0.589] | 0.577 (4333) [0.565, 0.591] | 0.578 (45) | 0.079 | flat -0.026 (noise 0.037) |
| reversal_k3_next | 0.660 (106) | 0.627 (778) [0.605, 0.652] | 0.620 (3184) [0.608, 0.632] | 0.599 (10395) [0.592, 0.606] | 0.603 (7955) [0.594, 0.611] | 0.677 (65) | 0.297 | flat +0.013 (noise 0.025) |
| reversal_k3_now | 0.950 (60) | 0.932 (396) [0.911, 0.952] | 0.935 (1933) [0.926, 0.945] | 0.935 (6677) [0.930, 0.940] | 0.933 (4914) [0.927, 0.938] | 0.960 (50) | 0.296 | flat -0.022 (noise 0.016) |
| reversal_k5_next | 0.477 (111) | 0.474 (953) [0.451, 0.499] | 0.481 (2677) [0.467, 0.498] | 0.485 (8808) [0.476, 0.494] | 0.482 (6818) [0.471, 0.493] | 0.659 (44) | 0.189 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.833 (60) | 0.818 (406) [0.790, 0.847] | 0.829 (1711) [0.812, 0.845] | 0.820 (6245) [0.811, 0.828] | 0.814 (4634) [0.804, 0.824] | 0.927 (41) | 0.189 | down -0.057 (noise 0.025) |
| reversal_k8_next | 0.407 (59) | 0.443 (366) [0.416, 0.474] | 0.405 (2055) [0.388, 0.425] | 0.400 (8520) [0.391, 0.409] | 0.401 (6414) [0.392, 0.412] | 0.500 (34) | 0.122 | flat +0.043 (noise 0.033) |
| reversal_k8_now | 0.709 (55) | 0.749 (326) [0.690, 0.809] | 0.722 (1585) [0.701, 0.744] | 0.701 (5970) [0.690, 0.712] | 0.696 (4383) [0.684, 0.709] | 0.674 (43) | 0.123 | flat +0.013 (noise 0.039) |
| overall | 0.507 (22178) | 0.505 (153139) [0.502, 0.507] | 0.506 (662717) [0.505, 0.508] | 0.505 (2493709) [0.504, 0.506] | 0.506 (1810428) [0.505, 0.507] | 0.506 (15530) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07399, 0.1076] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5316, 'levels': [{'threshold': 0.07399, 'calls_per_day': 142.6, 'win_rate': 0.597}, {'threshold': 0.1076, 'calls_per_day': 35.3, 'win_rate': 0.5857}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5315}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15214 | 0.375 | 0.533 (15012) | 0.571 (1862) | 0.773 (2623) |
| volatility: normal | 15213 | 0.383 | 0.530 (15158) | 0.598 (1453) | 0.793 (2377) |
| volatility: wild | 15213 | 0.390 | 0.534 (15173) | 0.568 (1159) | 0.772 (2149) |
| session: Asia 00-08 | 15360 | 0.381 | 0.529 (15297) | 0.579 (1549) | 0.781 (2379) |
| session: Europe 08-13 | 9600 | 0.383 | 0.539 (9560) | 0.592 (999) | 0.778 (1560) |
| session: US 13-21 | 15100 | 0.385 | 0.536 (14925) | 0.591 (1387) | 0.772 (2387) |
| session: late 21-24 | 5580 | 0.376 | 0.520 (5561) | 0.527 (539) | 0.797 (823) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.374 | 0.386 | 0.317 | 0.317 | 0.500 | 0.250 | 0.498 | 1.695 |
| 6h | 360 | 0.371 | 0.371 | 0.301 | 0.333 | 0.508 | 0.250 | 0.492 | 1.261 |
| 24h | 1440 | 0.375 | 0.371 | 0.296 | 0.323 | 0.534 | 0.259 | 0.491 | 1.250 |
| 7d | 10080 | 0.374 | 0.370 | 0.294 | 0.327 | 0.530 | 0.261 | 0.487 | 1.230 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.532 | 0.265 | 0.499 | 1.225 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.374 / 0.500 / 0.883; 2: 0.358 / 0.517 / 0.950; 3: 0.382 / 0.567 / 0.950; 4: 0.394 / 0.533 / 0.983; 5: 0.336 / 0.417 / 1.000; 6: 0.392 / 0.517 / 1.000; 7: 0.377 / 0.450 / 1.000; 8: 0.350 / 0.417 / 1.000; 9: 0.346 / 0.383 / 1.000; 10: 0.358 / 0.517 / 1.000; 11: 0.364 / 0.450 / 0.983; 12: 0.381 / 0.583 / 1.000; 13: 0.384 / 0.550 / 1.000; 14: 0.371 / 0.517 / 1.000; 15: 0.348 / 0.500 / 1.000
- 6h: 1: 0.371 / 0.508 / 0.867; 2: 0.359 / 0.483 / 0.889; 3: 0.362 / 0.500 / 0.883; 4: 0.360 / 0.514 / 0.931; 5: 0.354 / 0.494 / 0.947; 6: 0.358 / 0.525 / 0.917; 7: 0.357 / 0.489 / 0.931; 8: 0.355 / 0.492 / 0.906; 9: 0.354 / 0.483 / 0.900; 10: 0.353 / 0.472 / 0.939; 11: 0.356 / 0.486 / 0.900; 12: 0.374 / 0.575 / 0.944; 13: 0.355 / 0.503 / 0.981; 14: 0.362 / 0.539 / 0.994; 15: 0.357 / 0.522 / 0.972
- 24h: 1: 0.375 / 0.534 / 0.893; 2: 0.360 / 0.471 / 0.902; 3: 0.365 / 0.513 / 0.903; 4: 0.366 / 0.512 / 0.908; 5: 0.366 / 0.521 / 0.916; 6: 0.367 / 0.525 / 0.923; 7: 0.369 / 0.523 / 0.924; 8: 0.358 / 0.490 / 0.922; 9: 0.364 / 0.514 / 0.924; 10: 0.352 / 0.473 / 0.928; 11: 0.356 / 0.496 / 0.929; 12: 0.360 / 0.505 / 0.933; 13: 0.354 / 0.498 / 0.926; 14: 0.362 / 0.501 / 0.931; 15: 0.358 / 0.496 / 0.931
- 7d: 1: 0.374 / 0.530 / 0.890; 2: 0.358 / 0.490 / 0.899; 3: 0.362 / 0.506 / 0.899; 4: 0.358 / 0.496 / 0.900; 5: 0.361 / 0.505 / 0.906; 6: 0.360 / 0.500 / 0.935; 7: 0.360 / 0.507 / 0.902; 8: 0.357 / 0.497 / 0.902; 9: 0.359 / 0.505 / 0.934; 10: 0.357 / 0.497 / 0.902; 11: 0.357 / 0.497 / 0.902; 12: 0.357 / 0.504 / 0.905; 13: 0.356 / 0.499 / 0.903; 14: 0.358 / 0.504 / 0.912; 15: 0.357 / 0.497 / 0.915
- 30d: 1: 0.382 / 0.532 / 0.896; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.901; 4: 0.367 / 0.499 / 0.900; 5: 0.368 / 0.502 / 0.901; 6: 0.366 / 0.498 / 0.901; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.503 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.365 / 0.501 / 0.902; 11: 0.365 / 0.505 / 0.900; 12: 0.364 / 0.503 / 0.901; 13: 0.365 / 0.504 / 0.901; 14: 0.364 / 0.501 / 0.902; 15: 0.364 / 0.499 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.102 (body 0.062, range 0.142); 'price stays where it was' would score 0.150; colour right 0.483; typical miss of the close 18.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.104 (body 0.066, range 0.142); 'price stays where it was' would score 0.116; colour right 0.553; typical miss of the close 17.3 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.112 (body 0.071, range 0.152); 'price stays where it was' would score 0.124; colour right 0.517; typical miss of the close 13.6 bp; chain ended on the right side 0.406 of 96 chains; n=1440
- 7d: match 0.121 (body 0.080, range 0.162); 'price stays where it was' would score 0.134; colour right 0.500; typical miss of the close 13.1 bp; chain ended on the right side 0.485 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.135; colour right 0.503; typical miss of the close 14.3 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.369 / 7.8; 2: 0.192 / 8.7; 3: 0.163 / 10.9; 4: 0.127 / 11.6; 5: 0.115 / 12.3; 6: 0.121 / 13.8; 7: 0.104 / 14.4; 8: 0.100 / 16.1; 9: 0.090 / 16.4; 10: 0.078 / 18.0; 11: 0.078 / 17.9; 12: 0.074 / 18.5; 13: 0.071 / 18.9; 14: 0.065 / 19.6; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 206683, probability skill vs chance 0.2372, widened contest next: False
  - now: threshold 0.8184, hit rate recent 0.9545 / long run 0.9386
    - 6h: 16 calls (65 a day), hit rate 1.000, chance 0.296, naive rule 0.527, lift 3.38x
    - 24h: 76 calls (76 a day), hit rate 0.974, chance 0.306, naive rule 0.546, lift 3.19x
    - 7d: 411 calls (59 a day), hit rate 0.942, chance 0.313, naive rule 0.550, lift 3.01x
    - 30d: 1931 calls (64 a day), hit rate 0.937, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5772, hit rate recent 0.6715 / long run 0.631
    - 6h: 23 calls (93 a day), hit rate 0.652, chance 0.296, lift 2.20x
    - 24h: 97 calls (97 a day), hit rate 0.680, chance 0.306, lift 2.23x
    - 7d: 780 calls (111 a day), hit rate 0.629, chance 0.313, lift 2.01x
    - 30d: 3134 calls (104 a day), hit rate 0.623, chance 0.303, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.540; 0.40: 509, 0.563; 0.45: 458, 0.608; 0.50: 398, 0.664; 0.55: 346, 0.717; 0.60: 298, 0.762; 0.65: 246, 0.801; 0.70: 193, 0.840; 0.75: 145, 0.877; 0.80: 99, 0.917; 0.85: 48, 0.946; 0.90: 2, 0.940
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 606, 0.440; 0.35: 512, 0.482; 0.40: 418, 0.520; 0.45: 335, 0.555; 0.50: 245, 0.577; 0.55: 122, 0.614; 0.60: 29, 0.631; 0.65: 4, 0.697
- **K=5**: model 1797552000, labels learned 206681, probability skill vs chance 0.2332, widened contest next: False
  - now: threshold 0.6991, hit rate recent 0.8799 / long run 0.8361
    - 6h: 15 calls (61 a day), hit rate 0.933, chance 0.174, naive rule 0.447, lift 5.36x
    - 24h: 63 calls (63 a day), hit rate 0.921, chance 0.201, naive rule 0.487, lift 4.59x
    - 7d: 414 calls (59 a day), hit rate 0.829, chance 0.206, naive rule 0.478, lift 4.02x
    - 30d: 1702 calls (57 a day), hit rate 0.832, chance 0.194, naive rule 0.441, lift 4.28x
  - next: threshold 0.4661, hit rate recent 0.5694 / long run 0.4858
    - 6h: 15 calls (61 a day), hit rate 0.667, chance 0.174, lift 3.83x
    - 24h: 73 calls (73 a day), hit rate 0.575, chance 0.201, lift 2.87x
    - 7d: 925 calls (132 a day), hit rate 0.482, chance 0.206, lift 2.34x
    - 30d: 2656 calls (89 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.438; 0.35: 378, 0.477; 0.40: 313, 0.538; 0.45: 252, 0.598; 0.50: 194, 0.651; 0.55: 146, 0.706; 0.60: 114, 0.746; 0.65: 85, 0.784; 0.70: 55, 0.837; 0.75: 24, 0.865; 0.80: 1, 0.952
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 353, 0.400; 0.35: 267, 0.439; 0.40: 172, 0.473; 0.45: 77, 0.500; 0.50: 20, 0.544; 0.55: 4, 0.469; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 206678, probability skill vs chance 0.2164, widened contest next: False
  - now: threshold 0.5666, hit rate recent 0.7133 / long run 0.7244
    - 6h: 14 calls (58 a day), hit rate 0.929, chance 0.136, naive rule 0.416, lift 6.84x
    - 24h: 62 calls (62 a day), hit rate 0.726, chance 0.133, naive rule 0.412, lift 5.48x
    - 7d: 342 calls (49 a day), hit rate 0.737, chance 0.135, naive rule 0.419, lift 5.45x
    - 30d: 1579 calls (53 a day), hit rate 0.722, chance 0.127, naive rule 0.377, lift 5.69x
  - next: threshold 0.378, hit rate recent 0.46 / long run 0.4209
    - 6h: 15 calls (62 a day), hit rate 0.600, chance 0.136, lift 4.42x
    - 24h: 52 calls (52 a day), hit rate 0.481, chance 0.133, lift 3.63x
    - 7d: 363 calls (52 a day), hit rate 0.449, chance 0.135, lift 3.32x
    - 30d: 2040 calls (68 a day), hit rate 0.404, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.416; 0.35: 225, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.591; 0.50: 91, 0.635; 0.55: 69, 0.681; 0.60: 48, 0.730; 0.65: 28, 0.762; 0.70: 11, 0.784; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.361; 0.35: 97, 0.393; 0.40: 35, 0.413; 0.45: 9, 0.471; 0.50: 1, 0.535
- **K=13**: model 1796515200, labels learned 206673, probability skill vs chance 0.2078, widened contest next: False
  - now: threshold 0.4438, hit rate recent 0.5953 / long run 0.5956
    - 6h: 16 calls (67 a day), hit rate 0.625, chance 0.083, naive rule 0.353, lift 7.57x
    - 24h: 66 calls (67 a day), hit rate 0.606, chance 0.080, naive rule 0.364, lift 7.61x
    - 7d: 363 calls (52 a day), hit rate 0.603, chance 0.091, naive rule 0.388, lift 6.65x
    - 30d: 1538 calls (51 a day), hit rate 0.589, chance 0.082, naive rule 0.329, lift 7.15x
  - next: threshold 0.3142, hit rate recent 0.4043 / long run 0.3355
    - 6h: 16 calls (67 a day), hit rate 0.500, chance 0.083, lift 6.05x
    - 24h: 51 calls (52 a day), hit rate 0.471, chance 0.080, lift 5.91x
    - 7d: 364 calls (52 a day), hit rate 0.360, chance 0.091, lift 3.97x
    - 30d: 1694 calls (56 a day), hit rate 0.320, chance 0.082, lift 3.88x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.404; 0.35: 114, 0.472; 0.40: 81, 0.523; 0.45: 59, 0.568; 0.50: 42, 0.605; 0.55: 27, 0.639; 0.60: 12, 0.658; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.316; 0.35: 22, 0.349; 0.40: 5, 0.379; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 31.092 | 4.76% | 0.867 | 0.517 | 0.249 | 0.533 | 0.151 |
| 6h | 27.872 | 5.36% | 0.869 | 0.494 | 0.250 | 0.528 | 0.609 |
| 24h | 19.816 | 3.02% | 0.895 | 0.497 | 0.250 | 0.513 | 0.565 |
| 7d | 22.103 | 3.40% | 0.900 | 0.500 | 0.250 | 0.513 | 0.516 |
| 30d | 24.435 | 3.74% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 32.648 | 31.672 | 31.753 | 31.043 | 32.596 | 31.525 | 30.870 | 31.030 | 30.952 | 31.092 |
| 6h | 29.451 | 28.176 | 28.543 | 27.702 | 28.772 | 28.409 | 27.736 | 27.782 | 27.781 | 27.872 |
| 24h | 20.432 | 19.960 | 20.103 | 19.820 | 20.417 | 20.110 | 19.789 | 19.763 | 19.777 | 19.816 |
| 7d | 22.880 | 22.362 | 22.421 | 22.137 | 22.826 | 22.455 | 22.090 | 22.011 | 22.062 | 22.103 |
| 30d | 25.385 | 24.705 | 24.688 | 24.470 | 25.078 | 24.949 | 24.421 | 24.371 | 24.392 | 24.435 |

## Next candle

- candle starting 2026-12-24 16:49 UTC, last close 1583.45
- P(up) 0.5123, return quantiles (bp): {'05': -12.427, '10': -9.38, '25': -4.975, '40': -1.705, '50': 0.228, '60': 2.393, '75': 5.468, '90': 12.083, '95': 15.767}
- changepoint probability 0.0832, regime age 23.5 min
- agent weights: empirical 0.003, ewma 0.057, garch 0.014, har 0.317, bocpd 0.005, hmm 0.019, online_qr 0.315, lgbm 0.271

## Learning log

- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- HMM volatility states (sd, bp per minute): [5.41, 11.49, 40.75], current probabilities: [0.621, 0.372, 0.006]
- live generator: {'versions': 60, 'latest_effective': '2026-12-24 17:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.394, 'l_abs': 0.704, 'l_hi': 0.767, 'l_lo': 0.72, 'b05': 0.767, 'b25': 0.748, 'b75': 0.656, 'b95': 0.773}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.4, 1.5], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.614, 1.98, 2.032, 2.277, 2.499, 2.599, 2.956, 3.079, 2.884, 3.487, 2.988, 3.116, 2.991, 3.165]}
- calibration offsets (in sigma): {'05': 0.074, '10': 0.028, '25': 0.02, '40': 0.032, '50': 0.04, '60': 0.058, '75': 0.03, '90': 0.082, '95': 0.056}
