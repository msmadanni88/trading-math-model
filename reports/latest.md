# ETH-USD 60s candle generator - report

- generated: 2026-12-18 15:28 UTC
- last closed candle: 2026-12-18 15:28 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.491 (672) [0.475, 0.507] | 0.502 (2877) [0.489, 0.515] | 0.511 (10262) [0.503, 0.520] | 0.511 (7290) [0.501, 0.522] | 0.525 (61) | 0.500 | flat -0.019 (noise 0.027) |
| colour_clear | 0.560 (750) | 0.545 (5495) [0.541, 0.551] | 0.548 (23428) [0.542, 0.554] | 0.531 (84022) [0.526, 0.535] | 0.544 (59784) [0.541, 0.548] | 0.539 (512) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.599 (167) | 0.590 (1036) [0.566, 0.619] | 0.577 (4504) [0.566, 0.588] | 0.582 (11082) [0.574, 0.590] | 0.582 (11082) [0.574, 0.590] | 0.617 (115) | 0.500 | flat +0.012 (noise 0.028) |
| colour_next | 0.543 (1432) | 0.532 (10038) [0.526, 0.538] | 0.533 (43039) [0.529, 0.537] | 0.522 (153084) [0.519, 0.525] | 0.531 (108735) [0.528, 0.534] | 0.539 (925) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.498 (20048) | 0.503 (140532) [0.500, 0.506] | 0.502 (602546) [0.501, 0.504] | 0.501 (2143176) [0.501, 0.502] | 0.502 (1522290) [0.501, 0.503] | 0.488 (12950) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.577 (52) | 0.622 (315) [0.588, 0.668] | 0.597 (1252) [0.573, 0.621] | 0.612 (2975) [0.597, 0.626] | 0.612 (2975) [0.597, 0.626] | 0.579 (19) | 0.500 | flat +0.043 (noise 0.049) |
| reversal_k13_next | 0.304 (56) | 0.313 (339) [0.292, 0.337] | 0.319 (1761) [0.301, 0.339] | 0.316 (6830) [0.307, 0.324] | 0.323 (4725) [0.313, 0.333] | 0.400 (45) | 0.078 | flat +0.027 (noise 0.033) |
| reversal_k13_now | 0.585 (41) | 0.628 (344) [0.602, 0.654] | 0.584 (1544) [0.562, 0.608] | 0.576 (5501) [0.565, 0.588] | 0.575 (4029) [0.562, 0.589] | 0.606 (33) | 0.078 | up +0.094 (noise 0.037) |
| reversal_k3_next | 0.609 (92) | 0.609 (685) [0.590, 0.628] | 0.612 (3282) [0.600, 0.627] | 0.597 (9709) [0.590, 0.604] | 0.600 (7269) [0.592, 0.609] | 0.532 (79) | 0.295 | flat -0.006 (noise 0.025) |
| reversal_k3_now | 0.880 (50) | 0.946 (460) [0.926, 0.964] | 0.935 (1933) [0.925, 0.944] | 0.935 (6331) [0.930, 0.940] | 0.933 (4568) [0.927, 0.938] | 0.929 (42) | 0.295 | flat +0.020 (noise 0.015) |
| reversal_k5_next | 0.447 (103) | 0.487 (643) [0.456, 0.520] | 0.486 (2111) [0.469, 0.506] | 0.485 (7958) [0.476, 0.495] | 0.483 (5968) [0.471, 0.494] | 0.477 (86) | 0.188 | flat +0.016 (noise 0.030) |
| reversal_k5_now | 0.780 (50) | 0.867 (391) [0.840, 0.894] | 0.827 (1708) [0.810, 0.844] | 0.820 (5889) [0.811, 0.829] | 0.813 (4278) [0.803, 0.823] | 0.744 (39) | 0.188 | up +0.067 (noise 0.030) |
| reversal_k8_next | 0.424 (59) | 0.395 (529) [0.368, 0.420] | 0.403 (2240) [0.385, 0.421] | 0.398 (8213) [0.390, 0.407] | 0.399 (6107) [0.390, 0.409] | 0.513 (39) | 0.122 | flat +0.013 (noise 0.030) |
| reversal_k8_now | 0.737 (38) | 0.737 (357) [0.706, 0.766] | 0.706 (1659) [0.690, 0.724] | 0.699 (5682) [0.687, 0.709] | 0.693 (4095) [0.681, 0.705] | 0.767 (30) | 0.122 | flat +0.043 (noise 0.033) |
| overall | 0.503 (22065) | 0.507 (154990) [0.504, 0.511] | 0.507 (664700) [0.506, 0.508] | 0.505 (2362635) [0.504, 0.506] | 0.506 (1679354) [0.505, 0.507] | 0.494 (14329) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.078, 0.1161] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5338, 'levels': [{'threshold': 0.078, 'calls_per_day': 146.0, 'win_rate': 0.6033}, {'threshold': 0.1161, 'calls_per_day': 36.4, 'win_rate': 0.6094}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43041, 'rate': 0.5327}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15190 | 0.378 | 0.532 (15107) | 0.571 (2083) | 0.773 (2605) |
| volatility: normal | 15189 | 0.384 | 0.531 (15140) | 0.586 (1570) | 0.775 (2371) |
| volatility: wild | 15189 | 0.391 | 0.534 (15153) | 0.570 (1155) | 0.763 (2235) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.570 (1685) | 0.781 (2347) |
| session: Europe 08-13 | 9600 | 0.384 | 0.539 (9564) | 0.595 (1092) | 0.777 (1551) |
| session: US 13-21 | 15028 | 0.390 | 0.535 (14977) | 0.590 (1407) | 0.748 (2460) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5557) | 0.524 (624) | 0.797 (853) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.377 | 0.374 | 0.293 | 0.293 | 0.517 | 0.273 | 0.481 | 1.041 |
| 6h | 360 | 0.386 | 0.388 | 0.300 | 0.342 | 0.515 | 0.267 | 0.505 | 1.104 |
| 24h | 1440 | 0.386 | 0.382 | 0.291 | 0.326 | 0.534 | 0.272 | 0.500 | 1.207 |
| 7d | 10080 | 0.385 | 0.380 | 0.298 | 0.336 | 0.534 | 0.267 | 0.504 | 1.260 |
| 30d | 43200 | 0.385 | 0.379 | 0.297 | 0.333 | 0.533 | 0.267 | 0.503 | 1.221 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.377 / 0.517 / 0.867; 2: 0.348 / 0.517 / 0.767; 3: 0.364 / 0.500 / 0.850; 4: 0.339 / 0.567 / 0.767; 5: 0.368 / 0.500 / 0.717; 6: 0.335 / 0.467 / 1.000; 7: 0.327 / 0.483 / 0.633; 8: 0.346 / 0.650 / 0.617; 9: 0.322 / 0.450 / 1.000; 10: 0.304 / 0.367 / 0.650; 11: 0.342 / 0.583 / 0.600; 12: 0.310 / 0.417 / 0.600; 13: 0.333 / 0.583 / 0.600; 14: 0.321 / 0.483 / 0.667; 15: 0.303 / 0.400 / 0.867
- 6h: 1: 0.386 / 0.515 / 0.892; 2: 0.369 / 0.499 / 0.847; 3: 0.374 / 0.501 / 0.875; 4: 0.370 / 0.524 / 0.806; 5: 0.377 / 0.507 / 0.764; 6: 0.365 / 0.465 / 1.000; 7: 0.359 / 0.479 / 0.750; 8: 0.362 / 0.507 / 0.769; 9: 0.365 / 0.474 / 1.000; 10: 0.364 / 0.479 / 0.792; 11: 0.367 / 0.501 / 0.778; 12: 0.366 / 0.496 / 0.739; 13: 0.357 / 0.485 / 0.772; 14: 0.366 / 0.496 / 0.897; 15: 0.372 / 0.487 / 0.969
- 24h: 1: 0.386 / 0.534 / 0.901; 2: 0.372 / 0.510 / 0.890; 3: 0.369 / 0.485 / 0.894; 4: 0.368 / 0.494 / 0.885; 5: 0.367 / 0.484 / 0.923; 6: 0.369 / 0.484 / 1.000; 7: 0.367 / 0.498 / 0.885; 8: 0.365 / 0.486 / 0.894; 9: 0.365 / 0.479 / 1.000; 10: 0.373 / 0.509 / 0.898; 11: 0.366 / 0.493 / 0.901; 12: 0.365 / 0.486 / 0.908; 13: 0.365 / 0.496 / 0.898; 14: 0.365 / 0.490 / 0.974; 15: 0.369 / 0.491 / 0.992
- 7d: 1: 0.385 / 0.534 / 0.899; 2: 0.375 / 0.510 / 0.899; 3: 0.372 / 0.498 / 0.921; 4: 0.370 / 0.497 / 0.923; 5: 0.372 / 0.498 / 0.916; 6: 0.371 / 0.494 / 0.900; 7: 0.370 / 0.500 / 0.910; 8: 0.370 / 0.503 / 0.922; 9: 0.370 / 0.503 / 0.888; 10: 0.372 / 0.507 / 0.922; 11: 0.370 / 0.507 / 0.899; 12: 0.370 / 0.502 / 0.916; 13: 0.370 / 0.503 / 0.912; 14: 0.366 / 0.490 / 0.921; 15: 0.370 / 0.499 / 0.902
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.505 / 0.900; 4: 0.369 / 0.499 / 0.900; 5: 0.371 / 0.503 / 0.900; 6: 0.368 / 0.497 / 0.895; 7: 0.369 / 0.503 / 0.900; 8: 0.368 / 0.505 / 0.900; 9: 0.368 / 0.504 / 0.896; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.506 / 0.900; 12: 0.367 / 0.502 / 0.900; 13: 0.367 / 0.503 / 0.900; 14: 0.366 / 0.500 / 0.901; 15: 0.366 / 0.500 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.094 (body 0.051, range 0.136); 'price stays where it was' would score 0.095; colour right 0.467; typical miss of the close 41.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.130 (body 0.075, range 0.184); 'price stays where it was' would score 0.160; colour right 0.507; typical miss of the close 14.5 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.136 (body 0.089, range 0.183); 'price stays where it was' would score 0.143; colour right 0.482; typical miss of the close 13.6 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.124 (body 0.079, range 0.168); 'price stays where it was' would score 0.135; colour right 0.499; typical miss of the close 12.8 bp; chain ended on the right side 0.493 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.169); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.501 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.9; 2: 0.198 / 8.8; 3: 0.164 / 11.3; 4: 0.130 / 12.0; 5: 0.119 / 12.7; 6: 0.121 / 14.4; 7: 0.110 / 14.8; 8: 0.100 / 16.6; 9: 0.090 / 17.1; 10: 0.081 / 18.1; 11: 0.084 / 18.2; 12: 0.080 / 19.0; 13: 0.075 / 19.1; 14: 0.071 / 19.8; 15: 0.066 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 197962, probability skill vs chance 0.2334, widened contest next: True
  - now: threshold 0.8489, hit rate recent 0.9245 / long run 0.935
    - 6h: 17 calls (69 a day), hit rate 0.941, chance 0.301, naive rule 0.537, lift 3.12x
    - 24h: 58 calls (58 a day), hit rate 0.931, chance 0.291, naive rule 0.494, lift 3.20x
    - 7d: 452 calls (65 a day), hit rate 0.945, chance 0.300, naive rule 0.514, lift 3.14x
    - 30d: 1935 calls (65 a day), hit rate 0.933, chance 0.300, naive rule 0.517, lift 3.11x
  - next: threshold 0.5661, hit rate recent 0.5474 / long run 0.6039
    - 6h: 33 calls (134 a day), hit rate 0.515, chance 0.301, lift 1.71x
    - 24h: 114 calls (114 a day), hit rate 0.535, chance 0.291, lift 1.84x
    - 7d: 691 calls (99 a day), hit rate 0.614, chance 0.300, lift 2.04x
    - 30d: 3313 calls (110 a day), hit rate 0.610, chance 0.300, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 561, 0.512; 0.35: 533, 0.536; 0.40: 505, 0.560; 0.45: 454, 0.606; 0.50: 397, 0.661; 0.55: 348, 0.713; 0.60: 299, 0.759; 0.65: 246, 0.795; 0.70: 194, 0.833; 0.75: 147, 0.872; 0.80: 100, 0.906; 0.85: 43, 0.948; 0.90: 1, 0.921
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 597, 0.439; 0.35: 500, 0.481; 0.40: 404, 0.517; 0.45: 320, 0.550; 0.50: 228, 0.575; 0.55: 108, 0.607; 0.60: 23, 0.612; 0.65: 3, 0.667
- **K=5**: model 1797552000, labels learned 197960, probability skill vs chance 0.2175, widened contest next: True
  - now: threshold 0.6988, hit rate recent 0.7902 / long run 0.829
    - 6h: 16 calls (65 a day), hit rate 0.625, chance 0.167, naive rule 0.373, lift 3.74x
    - 24h: 57 calls (57 a day), hit rate 0.737, chance 0.184, naive rule 0.410, lift 4.01x
    - 7d: 389 calls (56 a day), hit rate 0.861, chance 0.192, naive rule 0.431, lift 4.49x
    - 30d: 1706 calls (57 a day), hit rate 0.826, chance 0.191, naive rule 0.429, lift 4.32x
  - next: threshold 0.4505, hit rate recent 0.4563 / long run 0.4843
    - 6h: 30 calls (122 a day), hit rate 0.433, chance 0.167, lift 2.59x
    - 24h: 121 calls (122 a day), hit rate 0.455, chance 0.184, lift 2.47x
    - 7d: 671 calls (96 a day), hit rate 0.499, chance 0.192, lift 2.60x
    - 30d: 2155 calls (72 a day), hit rate 0.487, chance 0.191, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.432; 0.35: 379, 0.470; 0.40: 311, 0.534; 0.45: 250, 0.597; 0.50: 193, 0.652; 0.55: 148, 0.699; 0.60: 116, 0.739; 0.65: 87, 0.779; 0.70: 56, 0.831; 0.75: 24, 0.865; 0.80: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 341, 0.399; 0.35: 257, 0.433; 0.40: 164, 0.467; 0.45: 69, 0.495; 0.50: 18, 0.536; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 197957, probability skill vs chance 0.2086, widened contest next: False
  - now: threshold 0.587, hit rate recent 0.7622 / long run 0.7198
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.113, naive rule 0.350, lift 5.91x
    - 24h: 41 calls (41 a day), hit rate 0.732, chance 0.123, naive rule 0.344, lift 5.95x
    - 7d: 356 calls (51 a day), hit rate 0.756, chance 0.126, naive rule 0.367, lift 6.01x
    - 30d: 1645 calls (55 a day), hit rate 0.708, chance 0.125, naive rule 0.364, lift 5.68x
  - next: threshold 0.373, hit rate recent 0.4668 / long run 0.4068
    - 6h: 16 calls (66 a day), hit rate 0.562, chance 0.113, lift 4.98x
    - 24h: 63 calls (63 a day), hit rate 0.476, chance 0.123, lift 3.87x
    - 7d: 521 calls (75 a day), hit rate 0.420, chance 0.126, lift 3.34x
    - 30d: 2223 calls (74 a day), hit rate 0.405, chance 0.125, lift 3.25x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.409; 0.35: 227, 0.465; 0.40: 172, 0.529; 0.45: 124, 0.583; 0.50: 92, 0.632; 0.55: 71, 0.671; 0.60: 49, 0.722; 0.65: 29, 0.761; 0.70: 12, 0.777; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 173, 0.362; 0.35: 96, 0.395; 0.40: 38, 0.418; 0.45: 11, 0.489; 0.50: 2, 0.536; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 197952, probability skill vs chance 0.1951, widened contest next: False
  - now: threshold 0.4823, hit rate recent 0.6033 / long run 0.5894
    - 6h: 15 calls (63 a day), hit rate 0.533, chance 0.084, naive rule 0.348, lift 6.34x
    - 24h: 48 calls (49 a day), hit rate 0.562, chance 0.084, naive rule 0.304, lift 6.74x
    - 7d: 344 calls (49 a day), hit rate 0.634, chance 0.083, naive rule 0.323, lift 7.63x
    - 30d: 1540 calls (51 a day), hit rate 0.584, chance 0.080, naive rule 0.312, lift 7.26x
  - next: threshold 0.3168, hit rate recent 0.3704 / long run 0.3174
    - 6h: 15 calls (63 a day), hit rate 0.600, chance 0.084, lift 7.14x
    - 24h: 69 calls (70 a day), hit rate 0.348, chance 0.084, lift 4.17x
    - 7d: 340 calls (49 a day), hit rate 0.335, chance 0.083, lift 4.04x
    - 30d: 1749 calls (58 a day), hit rate 0.319, chance 0.080, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.400; 0.35: 116, 0.464; 0.40: 81, 0.523; 0.45: 59, 0.562; 0.50: 41, 0.598; 0.55: 26, 0.636; 0.60: 11, 0.638; 0.65: 2, 0.590
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.316; 0.35: 22, 0.367; 0.40: 5, 0.387; 0.45: 1, 0.389

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 64.422 | 8.63% | 0.850 | 0.417 | 0.250 | 0.517 | 0.274 |
| 6h | 29.214 | 4.53% | 0.889 | 0.461 | 0.250 | 0.515 | 0.593 |
| 24h | 24.993 | 2.74% | 0.899 | 0.496 | 0.250 | 0.514 | 0.561 |
| 7d | 20.603 | 2.67% | 0.899 | 0.500 | 0.250 | 0.516 | 0.571 |
| 30d | 25.227 | 3.91% | 0.900 | 0.500 | 0.250 | 0.515 | 0.701 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 70.507 | 64.544 | 64.625 | 64.371 | 68.394 | 65.905 | 65.392 | 65.051 | 64.496 | 64.422 |
| 6h | 30.599 | 29.519 | 29.373 | 29.199 | 30.411 | 29.623 | 29.318 | 29.230 | 29.174 | 29.214 |
| 24h | 25.696 | 25.252 | 25.143 | 24.992 | 25.631 | 25.261 | 25.029 | 24.946 | 24.940 | 24.993 |
| 7d | 21.168 | 20.817 | 20.817 | 20.626 | 21.148 | 21.026 | 20.604 | 20.553 | 20.567 | 20.603 |
| 30d | 26.254 | 25.500 | 25.446 | 25.259 | 25.841 | 25.739 | 25.215 | 25.171 | 25.184 | 25.227 |

## Next candle

- candle starting 2026-12-18 15:28 UTC, last close 1476.95
- P(up) 0.5065, return quantiles (bp): {'05': -24.665, '10': -19.479, '25': -11.116, '40': -3.709, '50': 0.262, '60': 3.863, '75': 10.638, '90': 22.797, '95': 30.056}
- changepoint probability 0.1019, regime age 35.5 min
- agent weights: empirical 0.004, ewma 0.087, garch 0.116, har 0.286, bocpd 0.005, hmm 0.046, online_qr 0.187, lgbm 0.269

## Learning log

- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- HMM volatility states (sd, bp per minute): [5.6, 9.53, 26.86], current probabilities: [0.226, 0.741, 0.033]
- live generator: {'versions': 60, 'latest_effective': '2026-12-18 15:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.381, 'l_abs': 0.751, 'l_hi': 0.775, 'l_lo': 0.753, 'b05': 0.774, 'b25': 0.674, 'b75': 0.671, 'b95': 0.748}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.901, 2.029, 3.232, 4.512, 177.661, 6.29, 5.628, 186.534, 5.172, 5.772, 7.527, 6.824, 4.662, 4.933]}
- calibration offsets (in sigma): {'05': 0.0235, '10': -0.023, '25': -0.0225, '40': 0.038, '50': 0.055, '60': 0.042, '75': 0.0525, '90': 0.083, '95': 0.0265}
