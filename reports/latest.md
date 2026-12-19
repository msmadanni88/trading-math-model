# ETH-USD 60s candle generator - report

- generated: 2026-12-19 14:35 UTC
- last closed candle: 2026-12-19 14:35 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.501 (672) [0.488, 0.515] | 0.501 (2877) [0.488, 0.514] | 0.511 (10358) [0.503, 0.521] | 0.511 (7386) [0.501, 0.522] | 0.431 (58) | 0.500 | flat +0.014 (noise 0.027) |
| colour_clear | 0.553 (757) | 0.548 (5436) [0.543, 0.552] | 0.547 (23383) [0.542, 0.552] | 0.531 (84779) [0.526, 0.535] | 0.545 (60541) [0.541, 0.548] | 0.545 (429) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.581 (160) | 0.596 (1067) [0.577, 0.622] | 0.575 (4483) [0.565, 0.587] | 0.582 (11242) [0.574, 0.590] | 0.582 (11242) [0.574, 0.590] | 0.623 (77) | 0.500 | flat +0.016 (noise 0.024) |
| colour_next | 0.544 (1433) | 0.536 (10033) [0.531, 0.541] | 0.533 (43039) [0.529, 0.537] | 0.522 (154517) [0.519, 0.525] | 0.531 (110168) [0.528, 0.534] | 0.533 (868) | 0.500 | flat +0.008 (noise 0.007) |
| colour_path | 0.491 (20062) | 0.501 (140462) [0.497, 0.505] | 0.502 (602546) [0.501, 0.503] | 0.501 (2163238) [0.501, 0.502] | 0.502 (1542352) [0.501, 0.502] | 0.500 (12152) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.518 (27) | 0.615 (309) [0.575, 0.662] | 0.592 (1223) [0.568, 0.616] | 0.611 (3002) [0.597, 0.625] | 0.611 (3002) [0.597, 0.625] | 0.632 (19) | 0.500 | flat +0.014 (noise 0.048) |
| reversal_k13_next | 0.439 (66) | 0.340 (341) [0.302, 0.381] | 0.324 (1740) [0.304, 0.344] | 0.317 (6896) [0.308, 0.325] | 0.324 (4791) [0.315, 0.335] | 0.371 (35) | 0.078 | flat +0.055 (noise 0.033) |
| reversal_k13_now | 0.575 (47) | 0.617 (339) [0.591, 0.645] | 0.585 (1532) [0.562, 0.607] | 0.576 (5548) [0.565, 0.587] | 0.575 (4076) [0.562, 0.589] | 0.600 (30) | 0.078 | flat +0.063 (noise 0.037) |
| reversal_k3_next | 0.577 (111) | 0.607 (692) [0.588, 0.627] | 0.611 (3331) [0.599, 0.626] | 0.597 (9820) [0.589, 0.604] | 0.600 (7380) [0.591, 0.609] | 0.672 (64) | 0.296 | flat +0.006 (noise 0.025) |
| reversal_k3_now | 0.935 (62) | 0.942 (445) [0.923, 0.960] | 0.933 (1938) [0.925, 0.943] | 0.935 (6393) [0.930, 0.940] | 0.933 (4630) [0.927, 0.938] | 0.969 (32) | 0.295 | flat +0.013 (noise 0.016) |
| reversal_k5_next | 0.517 (120) | 0.501 (680) [0.476, 0.526] | 0.489 (2176) [0.471, 0.509] | 0.486 (8078) [0.477, 0.496] | 0.483 (6088) [0.472, 0.495] | 0.525 (61) | 0.188 | flat +0.038 (noise 0.030) |
| reversal_k5_now | 0.763 (59) | 0.856 (388) [0.817, 0.891] | 0.826 (1710) [0.810, 0.843] | 0.819 (5948) [0.810, 0.828] | 0.812 (4337) [0.802, 0.823] | 0.881 (42) | 0.188 | flat +0.046 (noise 0.033) |
| reversal_k8_next | 0.527 (55) | 0.422 (502) [0.399, 0.452] | 0.406 (2208) [0.388, 0.426] | 0.399 (8268) [0.390, 0.408] | 0.400 (6162) [0.391, 0.410] | 0.533 (30) | 0.122 | flat +0.049 (noise 0.030) |
| reversal_k8_now | 0.698 (43) | 0.746 (350) [0.723, 0.769] | 0.707 (1637) [0.690, 0.724] | 0.699 (5725) [0.688, 0.709] | 0.693 (4138) [0.681, 0.705] | 0.786 (28) | 0.122 | flat +0.063 (noise 0.034) |
| overall | 0.497 (22154) | 0.506 (154904) [0.502, 0.510] | 0.506 (664734) [0.505, 0.508] | 0.505 (2384789) [0.504, 0.505] | 0.506 (1701508) [0.505, 0.506] | 0.505 (13400) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07831, 0.1165] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5345, 'levels': [{'threshold': 0.07831, 'calls_per_day': 143.0, 'win_rate': 0.5984}, {'threshold': 0.1165, 'calls_per_day': 35.8, 'win_rate': 0.6111}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43033, 'rate': 0.5332}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15172 | 0.379 | 0.534 (15088) | 0.574 (2083) | 0.774 (2649) |
| volatility: normal | 15171 | 0.385 | 0.531 (15117) | 0.588 (1515) | 0.775 (2352) |
| volatility: wild | 15172 | 0.391 | 0.534 (15135) | 0.571 (1143) | 0.772 (2186) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15298) | 0.574 (1654) | 0.785 (2349) |
| session: Europe 08-13 | 9600 | 0.385 | 0.540 (9562) | 0.600 (1077) | 0.781 (1552) |
| session: US 13-21 | 14975 | 0.390 | 0.536 (14922) | 0.590 (1406) | 0.750 (2430) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5558) | 0.520 (604) | 0.797 (856) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.385 | 0.387 | 0.278 | 0.278 | 0.550 | 0.250 | 0.520 | 1.160 |
| 6h | 360 | 0.389 | 0.374 | 0.275 | 0.311 | 0.542 | 0.274 | 0.503 | 1.111 |
| 24h | 1440 | 0.387 | 0.381 | 0.292 | 0.326 | 0.540 | 0.275 | 0.500 | 1.309 |
| 7d | 10080 | 0.387 | 0.381 | 0.299 | 0.335 | 0.536 | 0.269 | 0.505 | 1.266 |
| 30d | 43200 | 0.385 | 0.379 | 0.297 | 0.333 | 0.533 | 0.267 | 0.503 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.385 / 0.550 / 0.900; 2: 0.376 / 0.467 / 0.900; 3: 0.385 / 0.500 / 0.850; 4: 0.363 / 0.417 / 0.867; 5: 0.394 / 0.533 / 0.900; 6: 0.381 / 0.500 / 1.000; 7: 0.417 / 0.583 / 0.917; 8: 0.392 / 0.517 / 1.000; 9: 0.354 / 0.433 / 1.000; 10: 0.393 / 0.517 / 1.000; 11: 0.397 / 0.550 / 1.000; 12: 0.402 / 0.517 / 0.950; 13: 0.353 / 0.383 / 0.950; 14: 0.363 / 0.383 / 1.000; 15: 0.414 / 0.533 / 1.000
- 6h: 1: 0.389 / 0.542 / 0.908; 2: 0.366 / 0.483 / 0.908; 3: 0.372 / 0.503 / 0.897; 4: 0.357 / 0.492 / 0.922; 5: 0.368 / 0.500 / 0.914; 6: 0.377 / 0.539 / 1.000; 7: 0.372 / 0.508 / 0.906; 8: 0.374 / 0.522 / 0.956; 9: 0.358 / 0.500 / 1.000; 10: 0.352 / 0.453 / 0.964; 11: 0.368 / 0.506 / 0.967; 12: 0.368 / 0.514 / 0.936; 13: 0.363 / 0.508 / 0.950; 14: 0.350 / 0.444 / 0.983; 15: 0.378 / 0.528 / 0.972
- 24h: 1: 0.387 / 0.540 / 0.917; 2: 0.362 / 0.477 / 0.908; 3: 0.368 / 0.502 / 0.906; 4: 0.366 / 0.511 / 0.915; 5: 0.368 / 0.506 / 0.924; 6: 0.365 / 0.503 / 1.000; 7: 0.363 / 0.494 / 0.928; 8: 0.365 / 0.508 / 0.923; 9: 0.361 / 0.502 / 1.000; 10: 0.361 / 0.488 / 0.913; 11: 0.361 / 0.496 / 0.918; 12: 0.362 / 0.502 / 0.928; 13: 0.364 / 0.506 / 0.924; 14: 0.359 / 0.482 / 0.904; 15: 0.366 / 0.501 / 0.910
- 7d: 1: 0.387 / 0.536 / 0.902; 2: 0.375 / 0.507 / 0.913; 3: 0.373 / 0.497 / 0.909; 4: 0.371 / 0.501 / 0.912; 5: 0.373 / 0.501 / 0.906; 6: 0.372 / 0.497 / 0.900; 7: 0.370 / 0.499 / 0.901; 8: 0.370 / 0.504 / 0.913; 9: 0.370 / 0.503 / 0.890; 10: 0.371 / 0.505 / 0.911; 11: 0.369 / 0.503 / 0.901; 12: 0.370 / 0.503 / 0.908; 13: 0.370 / 0.504 / 0.903; 14: 0.367 / 0.490 / 0.909; 15: 0.370 / 0.495 / 0.913
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.370 / 0.497 / 0.900; 3: 0.372 / 0.505 / 0.900; 4: 0.369 / 0.500 / 0.900; 5: 0.371 / 0.502 / 0.900; 6: 0.368 / 0.498 / 0.898; 7: 0.368 / 0.502 / 0.900; 8: 0.368 / 0.504 / 0.900; 9: 0.368 / 0.504 / 0.899; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.505 / 0.901; 12: 0.367 / 0.502 / 0.900; 13: 0.366 / 0.502 / 0.900; 14: 0.365 / 0.499 / 0.900; 15: 0.366 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.192 (body 0.130, range 0.254); 'price stays where it was' would score 0.159; colour right 0.500; typical miss of the close 7.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.147 (body 0.100, range 0.195); 'price stays where it was' would score 0.158; colour right 0.497; typical miss of the close 9.7 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.131 (body 0.088, range 0.175); 'price stays where it was' would score 0.144; colour right 0.505; typical miss of the close 15.3 bp; chain ended on the right side 0.458 of 96 chains; n=1440
- 7d: match 0.125 (body 0.080, range 0.170); 'price stays where it was' would score 0.135; colour right 0.498; typical miss of the close 13.6 bp; chain ended on the right side 0.494 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.6 bp; chain ended on the right side 0.499 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.9; 2: 0.198 / 8.9; 3: 0.165 / 11.1; 4: 0.130 / 12.0; 5: 0.119 / 12.7; 6: 0.121 / 14.4; 7: 0.111 / 14.8; 8: 0.101 / 16.6; 9: 0.090 / 17.2; 10: 0.080 / 18.5; 11: 0.082 / 18.4; 12: 0.079 / 19.2; 13: 0.075 / 19.3; 14: 0.071 / 20.0; 15: 0.065 / 20.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 199349, probability skill vs chance 0.2493, widened contest next: False
  - now: threshold 0.8485, hit rate recent 0.9485 / long run 0.9372
    - 6h: 15 calls (61 a day), hit rate 1.000, chance 0.317, naive rule 0.543, lift 3.16x
    - 24h: 53 calls (53 a day), hit rate 0.962, chance 0.311, naive rule 0.563, lift 3.09x
    - 7d: 425 calls (61 a day), hit rate 0.944, chance 0.303, naive rule 0.524, lift 3.11x
    - 30d: 1929 calls (64 a day), hit rate 0.934, chance 0.300, naive rule 0.519, lift 3.11x
  - next: threshold 0.5652, hit rate recent 0.6299 / long run 0.6143
    - 6h: 38 calls (154 a day), hit rate 0.579, chance 0.317, lift 1.83x
    - 24h: 102 calls (102 a day), hit rate 0.676, chance 0.311, lift 2.17x
    - 7d: 710 calls (101 a day), hit rate 0.613, chance 0.303, lift 2.02x
    - 30d: 3354 calls (112 a day), hit rate 0.613, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 561, 0.513; 0.35: 533, 0.538; 0.40: 505, 0.561; 0.45: 453, 0.608; 0.50: 396, 0.664; 0.55: 347, 0.715; 0.60: 298, 0.760; 0.65: 245, 0.797; 0.70: 192, 0.835; 0.75: 146, 0.874; 0.80: 100, 0.908; 0.85: 44, 0.949; 0.90: 1, 0.927
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 599, 0.438; 0.35: 502, 0.481; 0.40: 406, 0.518; 0.45: 321, 0.552; 0.50: 230, 0.577; 0.55: 109, 0.612; 0.60: 24, 0.619; 0.65: 3, 0.679
- **K=5**: model 1797552000, labels learned 199347, probability skill vs chance 0.2375, widened contest next: False
  - now: threshold 0.6984, hit rate recent 0.841 / long run 0.8317
    - 6h: 18 calls (73 a day), hit rate 0.889, chance 0.207, naive rule 0.459, lift 4.30x
    - 24h: 62 calls (62 a day), hit rate 0.855, chance 0.202, naive rule 0.488, lift 4.22x
    - 7d: 386 calls (55 a day), hit rate 0.852, chance 0.194, naive rule 0.442, lift 4.40x
    - 30d: 1710 calls (57 a day), hit rate 0.827, chance 0.192, naive rule 0.432, lift 4.32x
  - next: threshold 0.4558, hit rate recent 0.521 / long run 0.4948
    - 6h: 27 calls (110 a day), hit rate 0.444, chance 0.207, lift 2.15x
    - 24h: 98 calls (98 a day), hit rate 0.551, chance 0.202, lift 2.72x
    - 7d: 692 calls (99 a day), hit rate 0.504, chance 0.194, lift 2.61x
    - 30d: 2207 calls (74 a day), hit rate 0.491, chance 0.192, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.433; 0.35: 378, 0.472; 0.40: 311, 0.535; 0.45: 250, 0.598; 0.50: 193, 0.653; 0.55: 148, 0.701; 0.60: 116, 0.741; 0.65: 87, 0.780; 0.70: 56, 0.831; 0.75: 24, 0.864; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 343, 0.399; 0.35: 258, 0.434; 0.40: 164, 0.469; 0.45: 70, 0.499; 0.50: 18, 0.544; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 199344, probability skill vs chance 0.2227, widened contest next: False
  - now: threshold 0.5818, hit rate recent 0.7442 / long run 0.7191
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.136, naive rule 0.371, lift 5.53x
    - 24h: 41 calls (41 a day), hit rate 0.707, chance 0.133, naive rule 0.427, lift 5.34x
    - 7d: 339 calls (48 a day), hit rate 0.755, chance 0.126, naive rule 0.376, lift 5.98x
    - 30d: 1623 calls (54 a day), hit rate 0.708, chance 0.125, naive rule 0.367, lift 5.67x
  - next: threshold 0.3785, hit rate recent 0.5018 / long run 0.4168
    - 6h: 18 calls (74 a day), hit rate 0.444, chance 0.136, lift 3.27x
    - 24h: 49 calls (49 a day), hit rate 0.531, chance 0.133, lift 4.00x
    - 7d: 489 calls (70 a day), hit rate 0.429, chance 0.126, lift 3.40x
    - 30d: 2193 calls (73 a day), hit rate 0.407, chance 0.125, lift 3.26x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.411; 0.35: 226, 0.468; 0.40: 170, 0.531; 0.45: 123, 0.585; 0.50: 91, 0.633; 0.55: 70, 0.670; 0.60: 49, 0.722; 0.65: 29, 0.762; 0.70: 12, 0.780; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 173, 0.364; 0.35: 95, 0.397; 0.40: 37, 0.422; 0.45: 10, 0.489; 0.50: 2, 0.537; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 199339, probability skill vs chance 0.2118, widened contest next: False
  - now: threshold 0.4792, hit rate recent 0.5845 / long run 0.5879
    - 6h: 14 calls (58 a day), hit rate 0.571, chance 0.078, naive rule 0.329, lift 7.30x
    - 24h: 45 calls (45 a day), hit rate 0.578, chance 0.087, naive rule 0.390, lift 6.64x
    - 7d: 334 calls (48 a day), hit rate 0.611, chance 0.083, naive rule 0.328, lift 7.37x
    - 30d: 1523 calls (51 a day), hit rate 0.585, chance 0.081, naive rule 0.315, lift 7.25x
  - next: threshold 0.319, hit rate recent 0.3971 / long run 0.3272
    - 6h: 17 calls (71 a day), hit rate 0.353, chance 0.078, lift 4.51x
    - 24h: 57 calls (58 a day), hit rate 0.439, chance 0.087, lift 5.04x
    - 7d: 344 calls (49 a day), hit rate 0.349, chance 0.083, lift 4.21x
    - 30d: 1729 calls (58 a day), hit rate 0.325, chance 0.081, lift 4.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.401; 0.35: 116, 0.466; 0.40: 80, 0.527; 0.45: 58, 0.564; 0.50: 41, 0.597; 0.55: 26, 0.640; 0.60: 12, 0.644; 0.65: 2, 0.634
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.320; 0.35: 22, 0.367; 0.40: 5, 0.392; 0.45: 1, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.422 | 6.13% | 0.900 | 0.450 | 0.251 | 0.500 | 0.050 |
| 6h | 17.128 | 6.69% | 0.914 | 0.467 | 0.252 | 0.494 | 0.348 |
| 24h | 26.709 | 4.49% | 0.915 | 0.506 | 0.250 | 0.512 | 0.518 |
| 7d | 22.047 | 2.74% | 0.901 | 0.500 | 0.250 | 0.515 | 0.546 |
| 30d | 25.405 | 3.96% | 0.900 | 0.500 | 0.250 | 0.515 | 0.697 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.430 | 15.410 | 15.886 | 15.415 | 15.925 | 15.973 | 15.463 | 15.385 | 15.448 | 15.422 |
| 6h | 18.356 | 17.483 | 17.489 | 17.062 | 17.855 | 17.453 | 17.122 | 17.064 | 17.099 | 17.128 |
| 24h | 27.965 | 27.108 | 27.073 | 26.808 | 27.833 | 27.068 | 26.801 | 26.634 | 26.682 | 26.709 |
| 7d | 22.669 | 22.305 | 22.282 | 22.083 | 22.681 | 22.413 | 22.057 | 21.990 | 22.010 | 22.047 |
| 30d | 26.453 | 25.688 | 25.634 | 25.439 | 26.039 | 25.921 | 25.396 | 25.347 | 25.363 | 25.405 |

## Next candle

- candle starting 2026-12-19 14:35 UTC, last close 1560.55
- P(up) 0.5228, return quantiles (bp): {'05': -7.174, '10': -5.385, '25': -3.012, '40': -0.874, '50': 0.251, '60': 1.134, '75': 2.713, '90': 4.821, '95': 6.848}
- changepoint probability 0.0297, regime age 80.1 min
- agent weights: empirical 0.004, ewma 0.048, garch 0.049, har 0.220, bocpd 0.007, hmm 0.062, online_qr 0.226, lgbm 0.385

## Learning log

- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- HMM volatility states (sd, bp per minute): [6.28, 12.27, 39.22], current probabilities: [0.966, 0.033, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-19 14:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.418, 'l_abs': 0.767, 'l_hi': 0.802, 'l_lo': 0.753, 'b05': 0.801, 'b25': 0.706, 'b75': 0.793, 'b95': 0.79}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.2, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.361, 1.638, 1.857, 1.999, 11.088, 2.282, 2.302, 11.642, 2.972, 2.715, 2.676, 2.682, 3.475, 3.463]}
- calibration offsets (in sigma): {'05': 0.107, '10': 0.094, '25': 0.005, '40': 0.026, '50': 0.03, '60': -0.006, '75': -0.035, '90': -0.154, '95': -0.117}
