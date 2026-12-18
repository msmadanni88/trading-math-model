# ETH-USD 60s candle generator - report

- generated: 2026-12-18 23:32 UTC
- last closed candle: 2026-12-18 23:32 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.491 (672) [0.475, 0.507] | 0.502 (2877) [0.489, 0.515] | 0.511 (10262) [0.503, 0.520] | 0.511 (7290) [0.501, 0.522] | 0.532 (94) | 0.500 | flat -0.019 (noise 0.027) |
| colour_clear | 0.560 (750) | 0.545 (5495) [0.541, 0.551] | 0.548 (23428) [0.542, 0.554] | 0.531 (84022) [0.526, 0.535] | 0.544 (59784) [0.541, 0.548] | 0.552 (750) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.599 (167) | 0.590 (1036) [0.566, 0.619] | 0.577 (4504) [0.566, 0.588] | 0.582 (11082) [0.574, 0.590] | 0.582 (11082) [0.574, 0.590] | 0.579 (159) | 0.500 | flat +0.012 (noise 0.028) |
| colour_next | 0.543 (1432) | 0.532 (10038) [0.526, 0.538] | 0.533 (43039) [0.529, 0.537] | 0.522 (153084) [0.519, 0.525] | 0.531 (108735) [0.528, 0.534] | 0.542 (1405) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.498 (20048) | 0.503 (140532) [0.500, 0.506] | 0.502 (602546) [0.501, 0.504] | 0.501 (2143176) [0.501, 0.502] | 0.502 (1522290) [0.501, 0.503] | 0.491 (19670) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.577 (52) | 0.622 (315) [0.588, 0.668] | 0.597 (1252) [0.573, 0.621] | 0.612 (2975) [0.597, 0.626] | 0.612 (2975) [0.597, 0.626] | 0.518 (27) | 0.500 | flat +0.043 (noise 0.049) |
| reversal_k13_next | 0.304 (56) | 0.313 (339) [0.292, 0.337] | 0.319 (1761) [0.301, 0.339] | 0.316 (6830) [0.307, 0.324] | 0.323 (4725) [0.313, 0.333] | 0.439 (66) | 0.078 | flat +0.027 (noise 0.033) |
| reversal_k13_now | 0.585 (41) | 0.628 (344) [0.602, 0.654] | 0.584 (1544) [0.562, 0.608] | 0.576 (5501) [0.565, 0.588] | 0.575 (4029) [0.562, 0.589] | 0.565 (46) | 0.078 | up +0.094 (noise 0.037) |
| reversal_k3_next | 0.609 (92) | 0.609 (685) [0.590, 0.628] | 0.612 (3282) [0.600, 0.627] | 0.597 (9709) [0.590, 0.604] | 0.600 (7269) [0.592, 0.609] | 0.587 (109) | 0.295 | flat -0.006 (noise 0.025) |
| reversal_k3_now | 0.880 (50) | 0.946 (460) [0.926, 0.964] | 0.935 (1933) [0.925, 0.944] | 0.935 (6331) [0.930, 0.940] | 0.933 (4568) [0.927, 0.938] | 0.935 (62) | 0.295 | flat +0.020 (noise 0.015) |
| reversal_k5_next | 0.447 (103) | 0.487 (643) [0.456, 0.520] | 0.486 (2111) [0.469, 0.506] | 0.485 (7958) [0.476, 0.495] | 0.483 (5968) [0.471, 0.494] | 0.521 (117) | 0.188 | flat +0.016 (noise 0.030) |
| reversal_k5_now | 0.780 (50) | 0.867 (391) [0.840, 0.894] | 0.827 (1708) [0.810, 0.844] | 0.820 (5889) [0.811, 0.829] | 0.813 (4278) [0.803, 0.823] | 0.759 (58) | 0.188 | up +0.067 (noise 0.030) |
| reversal_k8_next | 0.424 (59) | 0.395 (529) [0.368, 0.420] | 0.403 (2240) [0.385, 0.421] | 0.398 (8213) [0.390, 0.407] | 0.399 (6107) [0.390, 0.409] | 0.537 (54) | 0.122 | flat +0.013 (noise 0.030) |
| reversal_k8_now | 0.737 (38) | 0.737 (357) [0.706, 0.766] | 0.706 (1659) [0.690, 0.724] | 0.699 (5682) [0.687, 0.709] | 0.693 (4095) [0.681, 0.705] | 0.691 (42) | 0.122 | flat +0.043 (noise 0.033) |
| overall | 0.503 (22065) | 0.507 (154990) [0.504, 0.511] | 0.507 (664700) [0.506, 0.508] | 0.505 (2362635) [0.504, 0.506] | 0.506 (1679354) [0.505, 0.507] | 0.497 (21723) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07856, 0.1163] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5343, 'levels': [{'threshold': 0.07856, 'calls_per_day': 146.2, 'win_rate': 0.5963}, {'threshold': 0.1163, 'calls_per_day': 36.4, 'win_rate': 0.6133}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43038, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15351 | 0.378 | 0.532 (15268) | 0.571 (2099) | 0.771 (2653) |
| volatility: normal | 15350 | 0.385 | 0.532 (15299) | 0.586 (1583) | 0.773 (2389) |
| volatility: wild | 15351 | 0.391 | 0.534 (15313) | 0.565 (1170) | 0.767 (2233) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.570 (1685) | 0.781 (2347) |
| session: Europe 08-13 | 9600 | 0.384 | 0.539 (9564) | 0.595 (1092) | 0.777 (1551) |
| session: US 13-21 | 15360 | 0.390 | 0.535 (15305) | 0.589 (1438) | 0.747 (2493) |
| session: late 21-24 | 5732 | 0.377 | 0.526 (5709) | 0.520 (637) | 0.796 (884) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.372 | 0.369 | 0.265 | 0.265 | 0.567 | 0.282 | 0.462 | 1.395 |
| 6h | 360 | 0.402 | 0.386 | 0.296 | 0.344 | 0.562 | 0.297 | 0.508 | 1.303 |
| 24h | 1440 | 0.392 | 0.385 | 0.297 | 0.335 | 0.542 | 0.279 | 0.505 | 1.181 |
| 7d | 10080 | 0.386 | 0.380 | 0.298 | 0.336 | 0.535 | 0.268 | 0.504 | 1.271 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.333 | 0.533 | 0.267 | 0.503 | 1.222 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.372 / 0.567 / 0.950; 2: 0.369 / 0.550 / 0.983; 3: 0.378 / 0.567 / 1.000; 4: 0.332 / 0.483 / 1.000; 5: 0.347 / 0.517 / 1.000; 6: 0.375 / 0.583 / 1.000; 7: 0.349 / 0.483 / 1.000; 8: 0.351 / 0.550 / 1.000; 9: 0.365 / 0.600 / 1.000; 10: 0.355 / 0.500 / 1.000; 11: 0.332 / 0.417 / 1.000; 12: 0.382 / 0.600 / 1.000; 13: 0.364 / 0.517 / 1.000; 14: 0.331 / 0.450 / 0.983; 15: 0.348 / 0.467 / 0.967
- 6h: 1: 0.402 / 0.562 / 0.922; 2: 0.371 / 0.478 / 0.958; 3: 0.384 / 0.531 / 0.939; 4: 0.385 / 0.553 / 0.978; 5: 0.375 / 0.506 / 0.986; 6: 0.365 / 0.492 / 1.000; 7: 0.364 / 0.475 / 0.981; 8: 0.361 / 0.478 / 0.978; 9: 0.374 / 0.520 / 1.000; 10: 0.379 / 0.528 / 0.969; 11: 0.367 / 0.469 / 0.969; 12: 0.371 / 0.522 / 0.967; 13: 0.381 / 0.528 / 0.964; 14: 0.371 / 0.486 / 0.944; 15: 0.374 / 0.511 / 0.936
- 24h: 1: 0.392 / 0.542 / 0.903; 2: 0.369 / 0.488 / 0.909; 3: 0.375 / 0.502 / 0.908; 4: 0.372 / 0.504 / 0.906; 5: 0.371 / 0.492 / 0.921; 6: 0.368 / 0.475 / 1.000; 7: 0.366 / 0.489 / 0.902; 8: 0.366 / 0.489 / 0.907; 9: 0.367 / 0.480 / 1.000; 10: 0.375 / 0.514 / 0.917; 11: 0.366 / 0.484 / 0.913; 12: 0.367 / 0.497 / 0.908; 13: 0.366 / 0.485 / 0.912; 14: 0.366 / 0.486 / 0.958; 15: 0.370 / 0.488 / 0.974
- 7d: 1: 0.386 / 0.535 / 0.900; 2: 0.374 / 0.508 / 0.899; 3: 0.373 / 0.499 / 0.918; 4: 0.371 / 0.499 / 0.922; 5: 0.372 / 0.498 / 0.915; 6: 0.371 / 0.494 / 0.900; 7: 0.370 / 0.499 / 0.909; 8: 0.370 / 0.503 / 0.921; 9: 0.370 / 0.504 / 0.888; 10: 0.372 / 0.509 / 0.921; 11: 0.369 / 0.505 / 0.906; 12: 0.370 / 0.503 / 0.915; 13: 0.370 / 0.504 / 0.910; 14: 0.366 / 0.490 / 0.919; 15: 0.369 / 0.496 / 0.899
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.505 / 0.900; 4: 0.370 / 0.500 / 0.900; 5: 0.371 / 0.502 / 0.900; 6: 0.368 / 0.497 / 0.896; 7: 0.369 / 0.502 / 0.900; 8: 0.368 / 0.504 / 0.900; 9: 0.368 / 0.504 / 0.897; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.506 / 0.900; 12: 0.367 / 0.502 / 0.900; 13: 0.367 / 0.502 / 0.900; 14: 0.366 / 0.500 / 0.901; 15: 0.366 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.105 (body 0.058, range 0.152); 'price stays where it was' would score 0.184; colour right 0.467; typical miss of the close 19.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.116 (body 0.077, range 0.156); 'price stays where it was' would score 0.142; colour right 0.531; typical miss of the close 19.8 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.125 (body 0.080, range 0.171); 'price stays where it was' would score 0.140; colour right 0.498; typical miss of the close 15.8 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.124 (body 0.079, range 0.168); 'price stays where it was' would score 0.134; colour right 0.499; typical miss of the close 12.9 bp; chain ended on the right side 0.501 of 672 chains; n=10080
- 30d: match 0.124 (body 0.079, range 0.168); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.6 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.9; 2: 0.198 / 8.8; 3: 0.165 / 11.2; 4: 0.130 / 12.0; 5: 0.119 / 12.8; 6: 0.120 / 14.4; 7: 0.111 / 14.8; 8: 0.101 / 16.6; 9: 0.090 / 17.2; 10: 0.080 / 18.3; 11: 0.083 / 18.3; 12: 0.079 / 19.1; 13: 0.075 / 19.2; 14: 0.071 / 19.8; 15: 0.065 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 198446, probability skill vs chance 0.2405, widened contest next: False
  - now: threshold 0.8491, hit rate recent 0.9326 / long run 0.9355
    - 6h: 17 calls (69 a day), hit rate 0.941, chance 0.290, naive rule 0.510, lift 3.24x
    - 24h: 63 calls (63 a day), hit rate 0.937, chance 0.298, naive rule 0.523, lift 3.14x
    - 7d: 445 calls (64 a day), hit rate 0.942, chance 0.302, naive rule 0.518, lift 3.12x
    - 30d: 1938 calls (65 a day), hit rate 0.933, chance 0.300, naive rule 0.517, lift 3.11x
  - next: threshold 0.566, hit rate recent 0.6212 / long run 0.6102
    - 6h: 21 calls (85 a day), hit rate 0.667, chance 0.290, lift 2.30x
    - 24h: 111 calls (111 a day), hit rate 0.577, chance 0.298, lift 1.94x
    - 7d: 692 calls (99 a day), hit rate 0.608, chance 0.302, lift 2.01x
    - 30d: 3331 calls (111 a day), hit rate 0.612, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 561, 0.513; 0.35: 533, 0.537; 0.40: 505, 0.560; 0.45: 454, 0.607; 0.50: 397, 0.662; 0.55: 347, 0.713; 0.60: 298, 0.759; 0.65: 245, 0.796; 0.70: 193, 0.833; 0.75: 147, 0.872; 0.80: 100, 0.906; 0.85: 44, 0.947; 0.90: 1, 0.923
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 597, 0.438; 0.35: 500, 0.481; 0.40: 405, 0.518; 0.45: 320, 0.551; 0.50: 229, 0.577; 0.55: 108, 0.609; 0.60: 24, 0.615; 0.65: 3, 0.667
- **K=5**: model 1797552000, labels learned 198444, probability skill vs chance 0.226, widened contest next: True
  - now: threshold 0.6986, hit rate recent 0.7906 / long run 0.8278
    - 6h: 16 calls (65 a day), hit rate 0.750, chance 0.188, naive rule 0.465, lift 3.98x
    - 24h: 59 calls (59 a day), hit rate 0.746, chance 0.184, naive rule 0.436, lift 4.06x
    - 7d: 388 calls (55 a day), hit rate 0.856, chance 0.193, naive rule 0.438, lift 4.43x
    - 30d: 1709 calls (57 a day), hit rate 0.826, chance 0.191, naive rule 0.430, lift 4.32x
  - next: threshold 0.4521, hit rate recent 0.5356 / long run 0.4925
    - 6h: 23 calls (94 a day), hit rate 0.696, chance 0.188, lift 3.69x
    - 24h: 119 calls (120 a day), hit rate 0.513, chance 0.184, lift 2.79x
    - 7d: 679 calls (97 a day), hit rate 0.501, chance 0.193, lift 2.59x
    - 30d: 2174 calls (72 a day), hit rate 0.489, chance 0.191, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.432; 0.35: 379, 0.470; 0.40: 311, 0.534; 0.45: 250, 0.598; 0.50: 193, 0.652; 0.55: 148, 0.700; 0.60: 116, 0.740; 0.65: 87, 0.778; 0.70: 56, 0.831; 0.75: 24, 0.864; 0.80: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 342, 0.398; 0.35: 258, 0.433; 0.40: 164, 0.468; 0.45: 69, 0.499; 0.50: 18, 0.544; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 198441, probability skill vs chance 0.2129, widened contest next: False
  - now: threshold 0.5857, hit rate recent 0.7149 / long run 0.7154
    - 6h: 11 calls (45 a day), hit rate 0.455, chance 0.121, naive rule 0.385, lift 3.74x
    - 24h: 42 calls (42 a day), hit rate 0.690, chance 0.121, naive rule 0.370, lift 5.69x
    - 7d: 350 calls (50 a day), hit rate 0.746, chance 0.126, naive rule 0.371, lift 5.93x
    - 30d: 1637 calls (55 a day), hit rate 0.707, chance 0.124, naive rule 0.364, lift 5.68x
  - next: threshold 0.3722, hit rate recent 0.498 / long run 0.4116
    - 6h: 12 calls (49 a day), hit rate 0.667, chance 0.121, lift 5.49x
    - 24h: 57 calls (57 a day), hit rate 0.526, chance 0.121, lift 4.34x
    - 7d: 504 calls (72 a day), hit rate 0.421, chance 0.126, lift 3.34x
    - 30d: 2209 calls (74 a day), hit rate 0.407, chance 0.124, lift 3.27x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.410; 0.35: 226, 0.466; 0.40: 171, 0.530; 0.45: 124, 0.585; 0.50: 92, 0.632; 0.55: 71, 0.671; 0.60: 49, 0.721; 0.65: 29, 0.760; 0.70: 12, 0.777; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 173, 0.363; 0.35: 96, 0.397; 0.40: 38, 0.421; 0.45: 10, 0.487; 0.50: 2, 0.537; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 198436, probability skill vs chance 0.2078, widened contest next: False
  - now: threshold 0.4817, hit rate recent 0.5756 / long run 0.5867
    - 6h: 11 calls (46 a day), hit rate 0.364, chance 0.093, naive rule 0.389, lift 3.92x
    - 24h: 47 calls (47 a day), hit rate 0.553, chance 0.086, naive rule 0.338, lift 6.44x
    - 7d: 339 calls (49 a day), hit rate 0.617, chance 0.084, naive rule 0.328, lift 7.37x
    - 30d: 1532 calls (51 a day), hit rate 0.585, chance 0.081, naive rule 0.312, lift 7.26x
  - next: threshold 0.3175, hit rate recent 0.4209 / long run 0.3245
    - 6h: 15 calls (63 a day), hit rate 0.600, chance 0.093, lift 6.47x
    - 24h: 68 calls (69 a day), hit rate 0.426, chance 0.086, lift 4.96x
    - 7d: 343 calls (49 a day), hit rate 0.338, chance 0.084, lift 4.05x
    - 30d: 1742 calls (58 a day), hit rate 0.324, chance 0.081, lift 4.02x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.401; 0.35: 116, 0.465; 0.40: 80, 0.526; 0.45: 59, 0.564; 0.50: 41, 0.598; 0.55: 26, 0.637; 0.60: 11, 0.636; 0.65: 2, 0.587
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.319; 0.35: 22, 0.368; 0.40: 5, 0.389; 0.45: 1, 0.389

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 29.213 | 3.05% | 0.917 | 0.467 | 0.247 | 0.533 | 0.498 |
| 6h | 27.258 | 2.00% | 0.919 | 0.517 | 0.250 | 0.508 | 0.425 |
| 24h | 27.347 | 3.33% | 0.899 | 0.498 | 0.250 | 0.516 | 0.553 |
| 7d | 21.165 | 2.73% | 0.900 | 0.500 | 0.250 | 0.516 | 0.573 |
| 30d | 25.296 | 3.92% | 0.900 | 0.500 | 0.250 | 0.515 | 0.700 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 30.132 | 30.043 | 29.813 | 29.421 | 30.510 | 29.971 | 28.880 | 28.937 | 29.118 | 29.213 |
| 6h | 27.813 | 27.424 | 27.507 | 27.294 | 28.240 | 27.565 | 27.289 | 27.143 | 27.191 | 27.258 |
| 24h | 28.289 | 27.562 | 27.553 | 27.349 | 28.123 | 27.701 | 27.332 | 27.239 | 27.271 | 27.347 |
| 7d | 21.759 | 21.390 | 21.388 | 21.192 | 21.742 | 21.597 | 21.167 | 21.109 | 21.126 | 21.165 |
| 30d | 26.328 | 25.570 | 25.518 | 25.327 | 25.913 | 25.811 | 25.285 | 25.239 | 25.253 | 25.296 |

## Next candle

- candle starting 2026-12-18 23:32 UTC, last close 1515.0
- P(up) 0.5421, return quantiles (bp): {'05': -13.218, '10': -9.724, '25': -4.494, '40': -0.824, '50': 0.56, '60': 2.897, '75': 6.043, '90': 11.575, '95': 14.816}
- changepoint probability 0.0555, regime age 34.4 min
- agent weights: empirical 0.004, ewma 0.075, garch 0.081, har 0.206, bocpd 0.005, hmm 0.043, online_qr 0.199, lgbm 0.386

## Learning log

- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- HMM volatility states (sd, bp per minute): [5.6, 9.53, 26.86], current probabilities: [0.377, 0.609, 0.014]
- live generator: {'versions': 60, 'latest_effective': '2026-12-18 23:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.475, 'l_abs': 0.781, 'l_hi': 0.795, 'l_lo': 0.767, 'b05': 0.803, 'b25': 0.741, 'b75': 0.735, 'b95': 0.787}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.215, 1.432, 1.561, 1.971, 67.483, 2.748, 2.509, 70.853, 2.448, 2.787, 3.708, 3.43, 2.805, 3.216]}
- calibration offsets (in sigma): {'05': 0.0455, '10': 0.011, '25': 0.0275, '40': 0.054, '50': 0.005, '60': 0.026, '75': 0.0325, '90': 0.049, '95': -0.0055}
