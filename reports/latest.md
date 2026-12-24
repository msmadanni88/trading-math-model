# ETH-USD 60s candle generator - report

- generated: 2026-12-24 09:31 UTC
- last closed candle: 2026-12-24 09:31 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: reversal_k5_now 0.818 in the last 7 days, -0.057 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.469 (96) | 0.489 (664) [0.475, 0.504] | 0.495 (2869) [0.484, 0.508] | 0.510 (10830) [0.502, 0.519] | 0.510 (7858) [0.500, 0.520] | 0.395 (38) | 0.500 | flat -0.011 (noise 0.027) |
| colour_clear | 0.517 (735) | 0.540 (5121) [0.530, 0.550] | 0.544 (23079) [0.539, 0.550] | 0.531 (88393) [0.527, 0.535] | 0.544 (64155) [0.541, 0.547] | 0.516 (318) | 0.500 | flat -0.008 (noise 0.010) |
| colour_confident | 0.658 (149) | 0.609 (952) [0.591, 0.630] | 0.581 (4152) [0.568, 0.594] | 0.584 (11867) [0.576, 0.592] | 0.584 (11867) [0.576, 0.592] | 0.590 (61) | 0.500 | flat +0.012 (noise 0.023) |
| colour_next | 0.534 (1435) | 0.533 (9908) [0.527, 0.538] | 0.532 (42904) [0.528, 0.536] | 0.523 (161560) [0.520, 0.526] | 0.531 (117211) [0.528, 0.533] | 0.527 (569) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.502 (20090) | 0.500 (138635) [0.497, 0.503] | 0.502 (600579) [0.501, 0.503] | 0.501 (2261763) [0.501, 0.502] | 0.502 (1640877) [0.501, 0.502] | 0.496 (7966) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.538 (26) | 0.584 (197) [0.548, 0.616] | 0.587 (1064) [0.561, 0.614] | 0.611 (3120) [0.597, 0.624] | 0.611 (3120) [0.597, 0.624] | 0.500 (4) | 0.500 | flat -0.039 (noise 0.045) |
| reversal_k13_next | 0.408 (49) | 0.351 (362) [0.303, 0.400] | 0.319 (1691) [0.300, 0.339] | 0.317 (7136) [0.309, 0.326] | 0.325 (5031) [0.316, 0.335] | 0.500 (14) | 0.079 | flat +0.023 (noise 0.035) |
| reversal_k13_now | 0.614 (57) | 0.609 (345) [0.565, 0.652] | 0.593 (1529) [0.568, 0.618] | 0.578 (5805) [0.568, 0.589] | 0.577 (4333) [0.565, 0.591] | 0.518 (27) | 0.079 | flat -0.026 (noise 0.037) |
| reversal_k3_next | 0.660 (106) | 0.627 (778) [0.605, 0.652] | 0.620 (3184) [0.608, 0.632] | 0.599 (10395) [0.592, 0.606] | 0.603 (7955) [0.594, 0.611] | 0.694 (36) | 0.297 | flat +0.013 (noise 0.025) |
| reversal_k3_now | 0.950 (60) | 0.932 (396) [0.911, 0.952] | 0.935 (1933) [0.926, 0.945] | 0.935 (6677) [0.930, 0.940] | 0.933 (4914) [0.927, 0.938] | 0.933 (30) | 0.296 | flat -0.022 (noise 0.016) |
| reversal_k5_next | 0.477 (111) | 0.474 (953) [0.451, 0.499] | 0.481 (2677) [0.467, 0.498] | 0.485 (8808) [0.476, 0.494] | 0.482 (6818) [0.471, 0.493] | 0.667 (27) | 0.189 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.833 (60) | 0.818 (406) [0.790, 0.847] | 0.829 (1711) [0.812, 0.845] | 0.820 (6245) [0.811, 0.828] | 0.814 (4634) [0.804, 0.824] | 0.913 (23) | 0.189 | down -0.057 (noise 0.025) |
| reversal_k8_next | 0.407 (59) | 0.443 (366) [0.416, 0.474] | 0.405 (2055) [0.388, 0.425] | 0.400 (8520) [0.391, 0.409] | 0.401 (6414) [0.392, 0.412] | 0.412 (17) | 0.122 | flat +0.043 (noise 0.033) |
| reversal_k8_now | 0.709 (55) | 0.749 (326) [0.690, 0.809] | 0.722 (1585) [0.701, 0.744] | 0.701 (5970) [0.690, 0.712] | 0.696 (4383) [0.684, 0.709] | 0.552 (29) | 0.123 | flat +0.013 (noise 0.039) |
| overall | 0.507 (22178) | 0.505 (153139) [0.502, 0.507] | 0.506 (662717) [0.505, 0.508] | 0.505 (2493709) [0.504, 0.506] | 0.506 (1810428) [0.505, 0.507] | 0.501 (8776) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07411, 0.1083] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5315, 'levels': [{'threshold': 0.07411, 'calls_per_day': 144.1, 'win_rate': 0.5975}, {'threshold': 0.1083, 'calls_per_day': 34.8, 'win_rate': 0.5806}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5314}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15068 | 0.374 | 0.532 (14866) | 0.570 (1856) | 0.773 (2599) |
| volatility: normal | 15067 | 0.383 | 0.531 (15012) | 0.601 (1431) | 0.790 (2352) |
| volatility: wild | 15067 | 0.390 | 0.534 (15027) | 0.571 (1139) | 0.773 (2128) |
| session: Asia 00-08 | 15360 | 0.381 | 0.529 (15297) | 0.579 (1549) | 0.781 (2379) |
| session: Europe 08-13 | 9391 | 0.384 | 0.538 (9351) | 0.592 (986) | 0.775 (1535) |
| session: US 13-21 | 14871 | 0.386 | 0.537 (14696) | 0.594 (1352) | 0.771 (2342) |
| session: late 21-24 | 5580 | 0.376 | 0.520 (5561) | 0.527 (539) | 0.797 (823) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.378 | 0.390 | 0.325 | 0.325 | 0.533 | 0.266 | 0.489 | 1.228 |
| 6h | 360 | 0.368 | 0.371 | 0.293 | 0.330 | 0.508 | 0.259 | 0.478 | 1.158 |
| 24h | 1440 | 0.379 | 0.373 | 0.292 | 0.320 | 0.547 | 0.264 | 0.495 | 1.265 |
| 7d | 10080 | 0.375 | 0.371 | 0.294 | 0.328 | 0.531 | 0.262 | 0.487 | 1.229 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.531 | 0.265 | 0.499 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.378 / 0.533 / 0.900; 2: 0.349 / 0.417 / 0.917; 3: 0.361 / 0.483 / 0.900; 4: 0.384 / 0.517 / 0.883; 5: 0.373 / 0.533 / 0.850; 6: 0.379 / 0.533 / 0.900; 7: 0.403 / 0.650 / 0.900; 8: 0.373 / 0.517 / 0.933; 9: 0.380 / 0.517 / 0.967; 10: 0.337 / 0.433 / 0.950; 11: 0.355 / 0.450 / 0.950; 12: 0.367 / 0.450 / 0.933; 13: 0.358 / 0.500 / 0.917; 14: 0.342 / 0.383 / 0.917; 15: 0.371 / 0.483 / 0.967
- 6h: 1: 0.368 / 0.508 / 0.892; 2: 0.361 / 0.500 / 0.889; 3: 0.363 / 0.517 / 0.881; 4: 0.368 / 0.519 / 0.839; 5: 0.362 / 0.494 / 0.819; 6: 0.370 / 0.533 / 0.858; 7: 0.372 / 0.544 / 0.844; 8: 0.354 / 0.481 / 0.858; 9: 0.366 / 0.539 / 0.875; 10: 0.343 / 0.458 / 0.844; 11: 0.350 / 0.481 / 0.892; 12: 0.348 / 0.461 / 0.850; 13: 0.354 / 0.519 / 0.797; 14: 0.351 / 0.456 / 0.789; 15: 0.360 / 0.497 / 0.819
- 24h: 1: 0.379 / 0.547 / 0.898; 2: 0.361 / 0.477 / 0.897; 3: 0.367 / 0.514 / 0.898; 4: 0.366 / 0.512 / 0.887; 5: 0.370 / 0.530 / 0.881; 6: 0.366 / 0.512 / 0.886; 7: 0.368 / 0.516 / 0.880; 8: 0.356 / 0.482 / 0.885; 9: 0.369 / 0.512 / 0.885; 10: 0.356 / 0.487 / 0.879; 11: 0.358 / 0.495 / 0.883; 12: 0.354 / 0.477 / 0.876; 13: 0.357 / 0.502 / 0.872; 14: 0.364 / 0.498 / 0.870; 15: 0.358 / 0.488 / 0.874
- 7d: 1: 0.375 / 0.531 / 0.891; 2: 0.359 / 0.491 / 0.900; 3: 0.363 / 0.506 / 0.900; 4: 0.358 / 0.495 / 0.899; 5: 0.362 / 0.506 / 0.908; 6: 0.360 / 0.498 / 0.938; 7: 0.360 / 0.505 / 0.898; 8: 0.357 / 0.496 / 0.898; 9: 0.360 / 0.506 / 0.938; 10: 0.357 / 0.497 / 0.898; 11: 0.357 / 0.497 / 0.898; 12: 0.357 / 0.501 / 0.906; 13: 0.357 / 0.500 / 0.897; 14: 0.358 / 0.501 / 0.912; 15: 0.357 / 0.494 / 0.916
- 30d: 1: 0.382 / 0.531 / 0.896; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.500 / 0.900; 5: 0.369 / 0.502 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.900; 8: 0.366 / 0.503 / 0.900; 9: 0.367 / 0.506 / 0.900; 10: 0.365 / 0.502 / 0.900; 11: 0.365 / 0.504 / 0.900; 12: 0.364 / 0.502 / 0.900; 13: 0.365 / 0.504 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.150 (body 0.093, range 0.206); 'price stays where it was' would score 0.146; colour right 0.517; typical miss of the close 11.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.108 (body 0.064, range 0.151); 'price stays where it was' would score 0.108; colour right 0.525; typical miss of the close 11.8 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.116 (body 0.073, range 0.158); 'price stays where it was' would score 0.133; colour right 0.507; typical miss of the close 12.0 bp; chain ended on the right side 0.417 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.163); 'price stays where it was' would score 0.134; colour right 0.499; typical miss of the close 13.2 bp; chain ended on the right side 0.483 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.370 / 7.8; 2: 0.193 / 8.6; 3: 0.164 / 10.8; 4: 0.127 / 11.6; 5: 0.115 / 12.3; 6: 0.121 / 13.8; 7: 0.104 / 14.5; 8: 0.100 / 16.1; 9: 0.090 / 16.5; 10: 0.078 / 18.0; 11: 0.078 / 18.1; 12: 0.075 / 18.7; 13: 0.071 / 19.0; 14: 0.066 / 19.7; 15: 0.063 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 206245, probability skill vs chance 0.2388, widened contest next: False
  - now: threshold 0.8266, hit rate recent 0.9364 / long run 0.9365
    - 6h: 20 calls (81 a day), hit rate 0.950, chance 0.321, naive rule 0.591, lift 2.96x
    - 24h: 71 calls (71 a day), hit rate 0.930, chance 0.307, naive rule 0.549, lift 3.02x
    - 7d: 406 calls (58 a day), hit rate 0.936, chance 0.313, naive rule 0.551, lift 2.99x
    - 30d: 1937 calls (65 a day), hit rate 0.935, chance 0.303, naive rule 0.524, lift 3.09x
  - next: threshold 0.5646, hit rate recent 0.6846 / long run 0.6298
    - 6h: 21 calls (85 a day), hit rate 0.714, chance 0.321, lift 2.22x
    - 24h: 101 calls (101 a day), hit rate 0.683, chance 0.307, lift 2.22x
    - 7d: 783 calls (112 a day), hit rate 0.632, chance 0.313, lift 2.02x
    - 30d: 3149 calls (105 a day), hit rate 0.622, chance 0.303, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 537, 0.540; 0.40: 510, 0.562; 0.45: 459, 0.608; 0.50: 398, 0.662; 0.55: 347, 0.715; 0.60: 299, 0.761; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 146, 0.876; 0.80: 99, 0.915; 0.85: 48, 0.945; 0.90: 2, 0.940
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 606, 0.440; 0.35: 511, 0.482; 0.40: 418, 0.520; 0.45: 334, 0.555; 0.50: 244, 0.577; 0.55: 122, 0.615; 0.60: 28, 0.630; 0.65: 4, 0.694
- **K=5**: model 1797552000, labels learned 206243, probability skill vs chance 0.226, widened contest next: False
  - now: threshold 0.6984, hit rate recent 0.8589 / long run 0.8328
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.207, naive rule 0.514, lift 4.49x
    - 24h: 61 calls (61 a day), hit rate 0.869, chance 0.212, naive rule 0.498, lift 4.09x
    - 7d: 407 calls (58 a day), hit rate 0.823, chance 0.207, naive rule 0.478, lift 3.98x
    - 30d: 1705 calls (57 a day), hit rate 0.830, chance 0.194, naive rule 0.440, lift 4.27x
  - next: threshold 0.4649, hit rate recent 0.5425 / long run 0.4812
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.207, lift 3.52x
    - 24h: 96 calls (96 a day), hit rate 0.531, chance 0.212, lift 2.50x
    - 7d: 936 calls (134 a day), hit rate 0.483, chance 0.207, lift 2.33x
    - 30d: 2660 calls (89 a day), hit rate 0.483, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.438; 0.35: 379, 0.476; 0.40: 313, 0.537; 0.45: 252, 0.596; 0.50: 195, 0.650; 0.55: 147, 0.705; 0.60: 114, 0.745; 0.65: 85, 0.782; 0.70: 55, 0.835; 0.75: 24, 0.865; 0.80: 1, 0.952
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 352, 0.400; 0.35: 266, 0.438; 0.40: 172, 0.471; 0.45: 77, 0.499; 0.50: 20, 0.540; 0.55: 4, 0.469; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 206240, probability skill vs chance 0.207, widened contest next: True
  - now: threshold 0.5659, hit rate recent 0.6573 / long run 0.7196
    - 6h: 19 calls (78 a day), hit rate 0.632, chance 0.116, naive rule 0.339, lift 5.46x
    - 24h: 65 calls (65 a day), hit rate 0.646, chance 0.124, naive rule 0.390, lift 5.22x
    - 7d: 340 calls (49 a day), hit rate 0.729, chance 0.134, naive rule 0.416, lift 5.43x
    - 30d: 1588 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.376, lift 5.67x
  - next: threshold 0.3779, hit rate recent 0.4163 / long run 0.416
    - 6h: 9 calls (37 a day), hit rate 0.333, chance 0.116, lift 2.88x
    - 24h: 50 calls (50 a day), hit rate 0.420, chance 0.124, lift 3.39x
    - 7d: 363 calls (52 a day), hit rate 0.444, chance 0.134, lift 3.30x
    - 30d: 2046 calls (68 a day), hit rate 0.403, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.415; 0.35: 226, 0.470; 0.40: 168, 0.534; 0.45: 122, 0.590; 0.50: 91, 0.633; 0.55: 69, 0.679; 0.60: 48, 0.729; 0.65: 28, 0.762; 0.70: 11, 0.787; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.361; 0.35: 97, 0.393; 0.40: 35, 0.410; 0.45: 9, 0.464; 0.50: 2, 0.545
- **K=13**: model 1796515200, labels learned 206235, probability skill vs chance 0.1987, widened contest next: False
  - now: threshold 0.4428, hit rate recent 0.5739 / long run 0.5935
    - 6h: 19 calls (79 a day), hit rate 0.579, chance 0.087, naive rule 0.351, lift 6.66x
    - 24h: 64 calls (65 a day), hit rate 0.547, chance 0.078, naive rule 0.352, lift 7.02x
    - 7d: 356 calls (51 a day), hit rate 0.598, chance 0.090, naive rule 0.383, lift 6.63x
    - 30d: 1535 calls (51 a day), hit rate 0.590, chance 0.083, naive rule 0.329, lift 7.15x
  - next: threshold 0.3134, hit rate recent 0.3886 / long run 0.3327
    - 6h: 7 calls (29 a day), hit rate 0.429, chance 0.087, lift 4.93x
    - 24h: 43 calls (43 a day), hit rate 0.442, chance 0.078, lift 5.67x
    - 7d: 358 calls (51 a day), hit rate 0.355, chance 0.090, lift 3.93x
    - 30d: 1689 calls (56 a day), hit rate 0.319, chance 0.083, lift 3.86x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.403; 0.35: 114, 0.470; 0.40: 81, 0.524; 0.45: 59, 0.568; 0.50: 42, 0.606; 0.55: 26, 0.642; 0.60: 12, 0.661; 0.65: 3, 0.671; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.347; 0.40: 5, 0.375; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 19.423 | 1.77% | 0.900 | 0.467 | 0.248 | 0.550 | 0.309 |
| 6h | 16.843 | 0.93% | 0.903 | 0.469 | 0.251 | 0.506 | 0.355 |
| 24h | 18.425 | 2.64% | 0.901 | 0.497 | 0.250 | 0.520 | 0.439 |
| 7d | 22.186 | 3.27% | 0.900 | 0.500 | 0.250 | 0.515 | 0.512 |
| 30d | 24.475 | 3.73% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.774 | 19.602 | 19.586 | 19.559 | 19.764 | 19.870 | 19.339 | 19.501 | 19.456 | 19.423 |
| 6h | 17.002 | 16.931 | 17.038 | 16.947 | 17.168 | 17.137 | 16.902 | 16.907 | 16.865 | 16.843 |
| 24h | 18.925 | 18.525 | 18.669 | 18.475 | 18.966 | 18.717 | 18.433 | 18.373 | 18.402 | 18.425 |
| 7d | 22.936 | 22.451 | 22.476 | 22.233 | 22.906 | 22.527 | 22.188 | 22.094 | 22.147 | 22.186 |
| 30d | 25.424 | 24.745 | 24.724 | 24.514 | 25.119 | 24.989 | 24.461 | 24.411 | 24.432 | 24.475 |

## Next candle

- candle starting 2026-12-24 09:31 UTC, last close 1570.92
- P(up) 0.4924, return quantiles (bp): {'05': -8.886, '10': -7.142, '25': -3.695, '40': -1.681, '50': -0.148, '60': 1.822, '75': 4.512, '90': 9.265, '95': 11.849}
- changepoint probability 0.0519, regime age 206.4 min
- agent weights: empirical 0.049, ewma 0.158, garch 0.089, har 0.163, bocpd 0.023, hmm 0.053, online_qr 0.209, lgbm 0.257

## Learning log

- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.34, 11.28, 40.69], current probabilities: [0.863, 0.134, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-24 09:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.375, 'l_abs': 0.673, 'l_hi': 0.739, 'l_lo': 0.684, 'b05': 0.771, 'b25': 0.737, 'b75': 0.644, 'b95': 0.749}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.4, 1.6], [1.4, 1.6], [1.3, 1.5], [1.3, 1.5], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.5], [1.4, 1.5], [1.4, 1.6], [1.3, 1.6]], 'cone_width': [1.576, 1.895, 2.732, 3.383, 3.04, 3.636, 3.455, 3.458, 4.372, 3.838, 4.714, 6.376, 6.9, 6.098]}
- calibration offsets (in sigma): {'05': 0.155, '10': 0.1, '25': 0.075, '40': 0.02, '50': 0.01, '60': 0.07, '75': 0.085, '90': 0.11, '95': 0.035}
