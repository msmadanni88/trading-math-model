# ETH-USD 60s candle generator - report

- generated: 2026-12-24 02:48 UTC
- last closed candle: 2026-12-24 02:48 UTC (staleness 0.7 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: reversal_k5_now 0.818 in the last 7 days, -0.057 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.469 (96) | 0.489 (664) [0.475, 0.504] | 0.495 (2869) [0.484, 0.508] | 0.510 (10830) [0.502, 0.519] | 0.510 (7858) [0.500, 0.520] | 0.182 (11) | 0.500 | flat -0.011 (noise 0.027) |
| colour_clear | 0.517 (735) | 0.540 (5121) [0.530, 0.550] | 0.544 (23079) [0.539, 0.550] | 0.531 (88393) [0.527, 0.535] | 0.544 (64155) [0.541, 0.547] | 0.461 (89) | 0.500 | flat -0.008 (noise 0.010) |
| colour_confident | 0.658 (149) | 0.609 (952) [0.591, 0.630] | 0.581 (4152) [0.568, 0.594] | 0.584 (11867) [0.576, 0.592] | 0.584 (11867) [0.576, 0.592] | 0.650 (20) | 0.500 | flat +0.012 (noise 0.023) |
| colour_next | 0.534 (1435) | 0.533 (9908) [0.527, 0.538] | 0.532 (42904) [0.528, 0.536] | 0.523 (161560) [0.520, 0.526] | 0.531 (117211) [0.528, 0.533] | 0.554 (166) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.502 (20090) | 0.500 (138635) [0.497, 0.503] | 0.502 (600579) [0.501, 0.503] | 0.501 (2261763) [0.501, 0.502] | 0.502 (1640877) [0.501, 0.502] | 0.488 (2324) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.538 (26) | 0.584 (197) [0.548, 0.616] | 0.587 (1064) [0.561, 0.614] | 0.611 (3120) [0.597, 0.624] | 0.611 (3120) [0.597, 0.624] | 0.000 (1) | 0.500 | flat -0.039 (noise 0.045) |
| reversal_k13_next | 0.408 (49) | 0.351 (362) [0.303, 0.400] | 0.319 (1691) [0.300, 0.339] | 0.317 (7136) [0.309, 0.326] | 0.325 (5031) [0.316, 0.335] | 0.600 (5) | 0.079 | flat +0.023 (noise 0.035) |
| reversal_k13_now | 0.614 (57) | 0.609 (345) [0.565, 0.652] | 0.593 (1529) [0.568, 0.618] | 0.578 (5805) [0.568, 0.589] | 0.577 (4333) [0.565, 0.591] | 0.333 (6) | 0.079 | flat -0.026 (noise 0.037) |
| reversal_k3_next | 0.660 (106) | 0.627 (778) [0.605, 0.652] | 0.620 (3184) [0.608, 0.632] | 0.599 (10395) [0.592, 0.606] | 0.603 (7955) [0.594, 0.611] | 0.583 (12) | 0.297 | flat +0.013 (noise 0.025) |
| reversal_k3_now | 0.950 (60) | 0.932 (396) [0.911, 0.952] | 0.935 (1933) [0.926, 0.945] | 0.935 (6677) [0.930, 0.940] | 0.933 (4914) [0.927, 0.938] | 0.857 (7) | 0.296 | flat -0.022 (noise 0.016) |
| reversal_k5_next | 0.477 (111) | 0.474 (953) [0.451, 0.499] | 0.481 (2677) [0.467, 0.498] | 0.485 (8808) [0.476, 0.494] | 0.482 (6818) [0.471, 0.493] | 0.571 (14) | 0.189 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.833 (60) | 0.818 (406) [0.790, 0.847] | 0.829 (1711) [0.812, 0.845] | 0.820 (6245) [0.811, 0.828] | 0.814 (4634) [0.804, 0.824] | 0.857 (7) | 0.189 | down -0.057 (noise 0.025) |
| reversal_k8_next | 0.407 (59) | 0.443 (366) [0.416, 0.474] | 0.405 (2055) [0.388, 0.425] | 0.400 (8520) [0.391, 0.409] | 0.401 (6414) [0.392, 0.412] | 0.500 (8) | 0.122 | flat +0.043 (noise 0.033) |
| reversal_k8_now | 0.709 (55) | 0.749 (326) [0.690, 0.809] | 0.722 (1585) [0.701, 0.744] | 0.701 (5970) [0.690, 0.712] | 0.696 (4383) [0.684, 0.709] | 0.444 (9) | 0.123 | flat +0.013 (noise 0.039) |
| overall | 0.507 (22178) | 0.505 (153139) [0.502, 0.507] | 0.506 (662717) [0.505, 0.508] | 0.505 (2493709) [0.504, 0.506] | 0.506 (1810428) [0.505, 0.507] | 0.494 (2569) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07407, 0.1088] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5317, 'levels': [{'threshold': 0.07407, 'calls_per_day': 144.7, 'win_rate': 0.5951}, {'threshold': 0.1088, 'calls_per_day': 35.8, 'win_rate': 0.5804}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5317}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14933 | 0.375 | 0.533 (14731) | 0.573 (1838) | 0.776 (2576) |
| volatility: normal | 14934 | 0.383 | 0.531 (14878) | 0.599 (1413) | 0.786 (2335) |
| volatility: wild | 14932 | 0.390 | 0.534 (14893) | 0.570 (1134) | 0.774 (2088) |
| session: Asia 00-08 | 15048 | 0.381 | 0.530 (14985) | 0.580 (1515) | 0.783 (2313) |
| session: Europe 08-13 | 9300 | 0.384 | 0.538 (9260) | 0.591 (979) | 0.774 (1521) |
| session: US 13-21 | 14871 | 0.386 | 0.537 (14696) | 0.594 (1352) | 0.771 (2342) |
| session: late 21-24 | 5580 | 0.376 | 0.520 (5561) | 0.527 (539) | 0.797 (823) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.353 | 0.350 | 0.302 | 0.302 | 0.542 | 0.218 | 0.488 | 1.252 |
| 6h | 360 | 0.366 | 0.363 | 0.292 | 0.313 | 0.539 | 0.244 | 0.488 | 1.230 |
| 24h | 1440 | 0.379 | 0.374 | 0.291 | 0.321 | 0.542 | 0.261 | 0.497 | 1.289 |
| 7d | 10080 | 0.375 | 0.371 | 0.294 | 0.327 | 0.532 | 0.263 | 0.488 | 1.228 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.532 | 0.265 | 0.499 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.353 / 0.542 / 0.867; 2: 0.383 / 0.492 / 0.917; 3: 0.362 / 0.576 / 0.983; 4: 0.371 / 0.475 / 0.983; 5: 0.373 / 0.576 / 0.983; 6: 0.349 / 0.492 / 1.000; 7: 0.358 / 0.525 / 1.000; 8: 0.363 / 0.475 / 1.000; 9: 0.374 / 0.576 / 1.000; 10: 0.349 / 0.458 / 1.000; 11: 0.343 / 0.424 / 1.000; 12: 0.354 / 0.458 / 1.000; 13: 0.371 / 0.525 / 1.000; 14: 0.362 / 0.441 / 1.000; 15: 0.309 / 0.288 / 1.000
- 6h: 1: 0.366 / 0.539 / 0.889; 2: 0.358 / 0.466 / 0.900; 3: 0.351 / 0.492 / 0.914; 4: 0.369 / 0.531 / 0.931; 5: 0.371 / 0.547 / 0.964; 6: 0.357 / 0.503 / 0.989; 7: 0.364 / 0.517 / 0.992; 8: 0.356 / 0.494 / 0.983; 9: 0.368 / 0.536 / 0.981; 10: 0.353 / 0.508 / 0.983; 11: 0.343 / 0.472 / 0.983; 12: 0.351 / 0.480 / 0.981; 13: 0.350 / 0.489 / 0.961; 14: 0.356 / 0.472 / 0.967; 15: 0.342 / 0.433 / 0.969
- 24h: 1: 0.379 / 0.542 / 0.901; 2: 0.361 / 0.470 / 0.897; 3: 0.369 / 0.516 / 0.901; 4: 0.364 / 0.505 / 0.906; 5: 0.373 / 0.546 / 0.905; 6: 0.368 / 0.514 / 0.903; 7: 0.366 / 0.503 / 0.905; 8: 0.355 / 0.475 / 0.908; 9: 0.369 / 0.505 / 0.906; 10: 0.360 / 0.495 / 0.911; 11: 0.363 / 0.501 / 0.906; 12: 0.361 / 0.498 / 0.910; 13: 0.363 / 0.504 / 0.924; 14: 0.372 / 0.520 / 0.923; 15: 0.359 / 0.481 / 0.920
- 7d: 1: 0.375 / 0.532 / 0.891; 2: 0.360 / 0.494 / 0.904; 3: 0.363 / 0.503 / 0.901; 4: 0.358 / 0.492 / 0.901; 5: 0.363 / 0.506 / 0.915; 6: 0.360 / 0.497 / 0.943; 7: 0.360 / 0.505 / 0.902; 8: 0.359 / 0.499 / 0.902; 9: 0.360 / 0.504 / 0.942; 10: 0.358 / 0.500 / 0.903; 11: 0.357 / 0.496 / 0.901; 12: 0.358 / 0.503 / 0.912; 13: 0.358 / 0.501 / 0.903; 14: 0.359 / 0.502 / 0.920; 15: 0.357 / 0.494 / 0.922
- 30d: 1: 0.382 / 0.532 / 0.896; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.901; 5: 0.369 / 0.502 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.900; 8: 0.366 / 0.503 / 0.900; 9: 0.367 / 0.505 / 0.900; 10: 0.366 / 0.503 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.503 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.128 (body 0.093, range 0.163); 'price stays where it was' would score 0.129; colour right 0.542; typical miss of the close 10.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.091 (body 0.050, range 0.131); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 15.7 bp; chain ended on the right side 0.208 of 24 chains; n=360
- 24h: match 0.121 (body 0.079, range 0.163); 'price stays where it was' would score 0.136; colour right 0.496; typical miss of the close 12.5 bp; chain ended on the right side 0.427 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.163); 'price stays where it was' would score 0.136; colour right 0.497; typical miss of the close 13.2 bp; chain ended on the right side 0.483 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.370 / 7.8; 2: 0.194 / 8.6; 3: 0.165 / 10.9; 4: 0.127 / 11.7; 5: 0.115 / 12.4; 6: 0.121 / 13.9; 7: 0.104 / 14.5; 8: 0.100 / 16.1; 9: 0.090 / 16.5; 10: 0.079 / 18.0; 11: 0.079 / 18.1; 12: 0.076 / 18.7; 13: 0.072 / 19.0; 14: 0.066 / 19.8; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 205842, probability skill vs chance 0.2403, widened contest next: False
  - now: threshold 0.8446, hit rate recent 0.9278 / long run 0.9358
    - 6h: 17 calls (69 a day), hit rate 0.941, chance 0.283, naive rule 0.490, lift 3.32x
    - 24h: 61 calls (61 a day), hit rate 0.934, chance 0.298, naive rule 0.522, lift 3.14x
    - 7d: 398 calls (57 a day), hit rate 0.932, chance 0.313, naive rule 0.550, lift 2.98x
    - 30d: 1934 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.524, lift 3.08x
  - next: threshold 0.5646, hit rate recent 0.6514 / long run 0.6249
    - 6h: 23 calls (93 a day), hit rate 0.696, chance 0.283, lift 2.46x
    - 24h: 108 calls (108 a day), hit rate 0.667, chance 0.298, lift 2.24x
    - 7d: 787 calls (112 a day), hit rate 0.628, chance 0.313, lift 2.00x
    - 30d: 3179 calls (106 a day), hit rate 0.621, chance 0.303, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 537, 0.540; 0.40: 510, 0.562; 0.45: 459, 0.608; 0.50: 398, 0.662; 0.55: 347, 0.715; 0.60: 298, 0.761; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 146, 0.877; 0.80: 99, 0.914; 0.85: 47, 0.946; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 606, 0.440; 0.35: 511, 0.482; 0.40: 417, 0.521; 0.45: 334, 0.555; 0.50: 243, 0.577; 0.55: 121, 0.614; 0.60: 28, 0.630; 0.65: 4, 0.701
- **K=5**: model 1797552000, labels learned 205840, probability skill vs chance 0.2285, widened contest next: False
  - now: threshold 0.6984, hit rate recent 0.8335 / long run 0.8299
    - 6h: 15 calls (61 a day), hit rate 0.933, chance 0.204, naive rule 0.457, lift 4.58x
    - 24h: 60 calls (60 a day), hit rate 0.817, chance 0.202, naive rule 0.459, lift 4.04x
    - 7d: 407 calls (58 a day), hit rate 0.823, chance 0.207, naive rule 0.477, lift 3.98x
    - 30d: 1711 calls (57 a day), hit rate 0.829, chance 0.194, naive rule 0.439, lift 4.27x
  - next: threshold 0.462, hit rate recent 0.4893 / long run 0.4749
    - 6h: 23 calls (94 a day), hit rate 0.565, chance 0.204, lift 2.77x
    - 24h: 112 calls (113 a day), hit rate 0.500, chance 0.202, lift 2.47x
    - 7d: 957 calls (137 a day), hit rate 0.479, chance 0.207, lift 2.31x
    - 30d: 2677 calls (89 a day), hit rate 0.482, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.437; 0.35: 379, 0.475; 0.40: 313, 0.536; 0.45: 252, 0.597; 0.50: 194, 0.650; 0.55: 147, 0.705; 0.60: 114, 0.745; 0.65: 85, 0.782; 0.70: 56, 0.834; 0.75: 24, 0.862; 0.80: 1, 0.930
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 352, 0.400; 0.35: 266, 0.438; 0.40: 172, 0.471; 0.45: 77, 0.499; 0.50: 20, 0.540; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 205837, probability skill vs chance 0.2104, widened contest next: True
  - now: threshold 0.565, hit rate recent 0.6745 / long run 0.7236
    - 6h: 17 calls (70 a day), hit rate 0.588, chance 0.136, naive rule 0.397, lift 4.33x
    - 24h: 56 calls (56 a day), hit rate 0.661, chance 0.125, naive rule 0.387, lift 5.29x
    - 7d: 332 calls (47 a day), hit rate 0.741, chance 0.134, naive rule 0.417, lift 5.51x
    - 30d: 1585 calls (53 a day), hit rate 0.722, chance 0.127, naive rule 0.377, lift 5.70x
  - next: threshold 0.3778, hit rate recent 0.4277 / long run 0.4173
    - 6h: 16 calls (66 a day), hit rate 0.500, chance 0.136, lift 3.68x
    - 24h: 59 calls (59 a day), hit rate 0.424, chance 0.125, lift 3.39x
    - 7d: 370 calls (53 a day), hit rate 0.446, chance 0.134, lift 3.32x
    - 30d: 2057 calls (69 a day), hit rate 0.405, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.415; 0.35: 226, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.634; 0.55: 69, 0.681; 0.60: 48, 0.731; 0.65: 28, 0.765; 0.70: 11, 0.787; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.361; 0.35: 97, 0.395; 0.40: 35, 0.414; 0.45: 9, 0.469; 0.50: 2, 0.545
- **K=13**: model 1796515200, labels learned 205832, probability skill vs chance 0.2012, widened contest next: False
  - now: threshold 0.4429, hit rate recent 0.5682 / long run 0.5942
    - 6h: 13 calls (54 a day), hit rate 0.462, chance 0.064, naive rule 0.289, lift 7.24x
    - 24h: 56 calls (57 a day), hit rate 0.571, chance 0.078, naive rule 0.350, lift 7.37x
    - 7d: 345 calls (49 a day), hit rate 0.606, chance 0.090, naive rule 0.384, lift 6.72x
    - 30d: 1530 calls (51 a day), hit rate 0.593, chance 0.082, naive rule 0.329, lift 7.19x
  - next: threshold 0.311, hit rate recent 0.3786 / long run 0.331
    - 6h: 12 calls (50 a day), hit rate 0.583, chance 0.064, lift 9.15x
    - 24h: 50 calls (51 a day), hit rate 0.440, chance 0.078, lift 5.67x
    - 7d: 364 calls (52 a day), hit rate 0.357, chance 0.090, lift 3.96x
    - 30d: 1692 calls (56 a day), hit rate 0.321, chance 0.082, lift 3.89x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.404; 0.35: 114, 0.471; 0.40: 81, 0.525; 0.45: 59, 0.571; 0.50: 42, 0.607; 0.55: 26, 0.644; 0.60: 12, 0.665; 0.65: 3, 0.679; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.317; 0.35: 22, 0.352; 0.40: 5, 0.378; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.580 | -0.35% | 0.867 | 0.533 | 0.247 | 0.542 | -0.000 |
| 6h | 18.802 | 0.34% | 0.881 | 0.503 | 0.249 | 0.520 | 0.313 |
| 24h | 18.705 | 3.28% | 0.904 | 0.502 | 0.249 | 0.533 | 0.432 |
| 7d | 22.196 | 3.35% | 0.900 | 0.500 | 0.250 | 0.515 | 0.513 |
| 30d | 24.529 | 3.73% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.523 | 16.603 | 16.500 | 16.810 | 16.684 | 16.580 | 16.566 | 16.414 | 16.514 | 16.580 |
| 6h | 18.866 | 18.916 | 18.849 | 18.815 | 19.457 | 18.967 | 18.812 | 18.698 | 18.738 | 18.802 |
| 24h | 19.340 | 18.798 | 18.933 | 18.740 | 19.276 | 18.983 | 18.716 | 18.631 | 18.677 | 18.705 |
| 7d | 22.965 | 22.464 | 22.493 | 22.241 | 22.919 | 22.536 | 22.196 | 22.101 | 22.157 | 22.196 |
| 30d | 25.479 | 24.798 | 24.776 | 24.567 | 25.171 | 25.043 | 24.515 | 24.463 | 24.485 | 24.529 |

## Next candle

- candle starting 2026-12-24 02:48 UTC, last close 1532.77
- P(up) 0.4823, return quantiles (bp): {'05': -8.821, '10': -6.814, '25': -3.528, '40': -1.442, '50': -0.244, '60': 1.164, '75': 3.245, '90': 7.263, '95': 10.285}
- changepoint probability 0.0474, regime age 88.3 min
- agent weights: empirical 0.018, ewma 0.127, garch 0.077, har 0.172, bocpd 0.010, hmm 0.052, online_qr 0.197, lgbm 0.346

## Learning log

- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.34, 11.28, 40.69], current probabilities: [0.831, 0.159, 0.009]
- live generator: {'versions': 60, 'latest_effective': '2026-12-24 03:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.385, 'l_abs': 0.687, 'l_hi': 0.75, 'l_lo': 0.671, 'b05': 0.779, 'b25': 0.73, 'b75': 0.666, 'b95': 0.751}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.6], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.6]], 'cone_width': [1.463, 1.76, 1.843, 1.983, 2.406, 2.656, 2.789, 3.148, 3.194, 3.939, 3.584, 3.249, 3.379, 3.647]}
- calibration offsets (in sigma): {'05': 0.1035, '10': 0.057, '25': 0.0975, '40': 0.068, '50': 0.035, '60': 0.042, '75': 0.0025, '90': 0.013, '95': 0.0165}
