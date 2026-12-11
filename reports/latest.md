# ETH-USD 60s candle generator - report

- generated: 2026-12-11 10:24 UTC
- last closed candle: 2026-12-11 10:24 UTC (staleness 1.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.552 (96) | 0.510 (671) [0.479, 0.543] | 0.511 (2876) [0.497, 0.525] | 0.513 (9590) [0.503, 0.522] | 0.513 (6618) [0.502, 0.525] | 0.537 (41) | 0.500 | flat +0.013 (noise 0.027) |
| colour_clear | 0.574 (805) | 0.540 (5368) [0.530, 0.552] | 0.546 (23600) [0.540, 0.553] | 0.530 (78527) [0.525, 0.534] | 0.544 (54289) [0.540, 0.548] | 0.556 (356) | 0.500 | flat -0.003 (noise 0.010) |
| colour_confident | 0.680 (97) | 0.578 (682) [0.538, 0.614] | 0.566 (4363) [0.554, 0.577] | 0.581 (10046) [0.573, 0.589] | 0.581 (10046) [0.573, 0.589] | 0.565 (46) | 0.500 | flat +0.013 (noise 0.026) |
| colour_next | 0.526 (1436) | 0.528 (10047) [0.518, 0.539] | 0.532 (43052) [0.528, 0.537] | 0.521 (143046) [0.518, 0.524] | 0.531 (98697) [0.528, 0.534] | 0.525 (623) | 0.500 | flat -0.003 (noise 0.007) |
| colour_path | 0.499 (20104) | 0.502 (140658) [0.500, 0.505] | 0.502 (602728) [0.501, 0.504] | 0.501 (2002644) [0.501, 0.502] | 0.502 (1381758) [0.501, 0.503] | 0.506 (8722) | 0.500 | flat -0.002 (noise 0.002) |
| colour_strong | 0.524 (21) | 0.579 (145) [0.531, 0.638] | 0.584 (1152) [0.560, 0.608] | 0.611 (2660) [0.595, 0.625] | 0.611 (2660) [0.595, 0.625] | 0.800 (10) | 0.500 | flat -0.038 (noise 0.050) |
| reversal_k13_next | 0.385 (65) | 0.285 (424) [0.257, 0.321] | 0.319 (1867) [0.301, 0.339] | 0.316 (6491) [0.307, 0.324] | 0.323 (4386) [0.313, 0.335] | 0.226 (31) | 0.078 | flat -0.037 (noise 0.031) |
| reversal_k13_now | 0.643 (42) | 0.534 (356) [0.504, 0.566] | 0.572 (1551) [0.548, 0.598] | 0.573 (5157) [0.561, 0.585] | 0.570 (3685) [0.556, 0.585] | 0.667 (18) | 0.078 | flat -0.038 (noise 0.038) |
| reversal_k3_next | 0.638 (141) | 0.615 (826) [0.588, 0.642] | 0.613 (2971) [0.599, 0.629] | 0.596 (9024) [0.588, 0.604] | 0.599 (6584) [0.590, 0.609] | 0.468 (47) | 0.295 | flat -0.034 (noise 0.026) |
| reversal_k3_now | 0.955 (89) | 0.926 (551) [0.911, 0.939] | 0.932 (1846) [0.923, 0.940] | 0.934 (5871) [0.929, 0.939] | 0.931 (4108) [0.925, 0.937] | 0.941 (34) | 0.295 | flat -0.013 (noise 0.020) |
| reversal_k5_next | 0.469 (81) | 0.471 (463) [0.440, 0.511] | 0.484 (1915) [0.462, 0.506] | 0.485 (7315) [0.475, 0.495] | 0.482 (5325) [0.470, 0.495] | 0.342 (41) | 0.187 | flat -0.014 (noise 0.033) |
| reversal_k5_now | 0.853 (75) | 0.800 (430) [0.761, 0.841] | 0.797 (1762) [0.779, 0.815] | 0.816 (5498) [0.808, 0.825] | 0.808 (3887) [0.797, 0.818] | 0.958 (24) | 0.188 | flat -0.025 (noise 0.030) |
| reversal_k8_next | 0.447 (76) | 0.383 (515) [0.350, 0.417] | 0.406 (2182) [0.386, 0.425] | 0.399 (7684) [0.390, 0.407] | 0.399 (5578) [0.389, 0.411] | 0.259 (27) | 0.122 | flat -0.029 (noise 0.031) |
| reversal_k8_now | 0.732 (56) | 0.694 (376) [0.668, 0.717] | 0.686 (1686) [0.667, 0.705] | 0.696 (5325) [0.685, 0.707] | 0.688 (3738) [0.676, 0.701] | 0.722 (18) | 0.122 | flat -0.015 (noise 0.035) |
| overall | 0.505 (22261) | 0.506 (155317) [0.504, 0.509] | 0.507 (664436) [0.506, 0.508] | 0.505 (2207645) [0.504, 0.505] | 0.506 (1524364) [0.505, 0.506] | 0.508 (9626) | - | flat -0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07589, 0.1078] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.53, 'levels': [{'threshold': 0.07589, 'calls_per_day': 141.0, 'win_rate': 0.5747}, {'threshold': 0.1078, 'calls_per_day': 34.8, 'win_rate': 0.5779}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43051, 'rate': 0.5322}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15088 | 0.377 | 0.529 (15012) | 0.559 (1842) | 0.749 (2564) |
| volatility: normal | 15088 | 0.384 | 0.533 (15041) | 0.577 (1509) | 0.766 (2342) |
| volatility: wild | 15088 | 0.391 | 0.532 (15056) | 0.554 (1146) | 0.759 (2270) |
| session: Asia 00-08 | 15360 | 0.382 | 0.526 (15309) | 0.546 (1630) | 0.760 (2395) |
| session: Europe 08-13 | 9444 | 0.382 | 0.536 (9403) | 0.589 (973) | 0.773 (1519) |
| session: US 13-21 | 14880 | 0.391 | 0.535 (14837) | 0.586 (1298) | 0.746 (2363) |
| session: late 21-24 | 5580 | 0.378 | 0.530 (5560) | 0.522 (596) | 0.754 (899) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.391 | 0.353 | 0.260 | 0.260 | 0.517 | 0.271 | 0.512 | 1.176 |
| 6h | 360 | 0.396 | 0.384 | 0.287 | 0.338 | 0.521 | 0.276 | 0.516 | 1.208 |
| 24h | 1440 | 0.394 | 0.387 | 0.301 | 0.345 | 0.530 | 0.271 | 0.516 | 1.133 |
| 7d | 10080 | 0.387 | 0.382 | 0.302 | 0.338 | 0.530 | 0.265 | 0.510 | 1.188 |
| 30d | 43200 | 0.385 | 0.378 | 0.298 | 0.332 | 0.532 | 0.268 | 0.501 | 1.204 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.391 / 0.517 / 0.883; 2: 0.357 / 0.517 / 0.917; 3: 0.347 / 0.467 / 0.600; 4: 0.373 / 0.567 / 0.483; 5: 0.363 / 0.417 / 0.617; 6: 0.363 / 0.617 / 0.600; 7: 0.356 / 0.533 / 1.000; 8: 0.366 / 0.550 / 0.500; 9: 0.361 / 0.417 / 1.000; 10: 0.360 / 0.467 / 0.450; 11: 0.355 / 0.417 / 0.900; 12: 0.361 / 0.500 / 0.517; 13: 0.344 / 0.417 / 0.533; 14: 0.369 / 0.483 / 0.450; 15: 0.340 / 0.433 / 0.733
- 6h: 1: 0.396 / 0.521 / 0.881; 2: 0.371 / 0.485 / 0.892; 3: 0.383 / 0.521 / 0.550; 4: 0.375 / 0.501 / 0.536; 5: 0.367 / 0.446 / 0.619; 6: 0.389 / 0.554 / 0.578; 7: 0.386 / 0.535 / 1.000; 8: 0.378 / 0.482 / 0.511; 9: 0.385 / 0.538 / 1.000; 10: 0.371 / 0.468 / 0.503; 11: 0.397 / 0.565 / 0.906; 12: 0.366 / 0.460 / 0.558; 13: 0.373 / 0.493 / 0.633; 14: 0.376 / 0.504 / 0.531; 15: 0.383 / 0.524 / 0.781
- 24h: 1: 0.394 / 0.530 / 0.896; 2: 0.376 / 0.484 / 0.936; 3: 0.382 / 0.500 / 0.740; 4: 0.374 / 0.491 / 0.704; 5: 0.378 / 0.495 / 0.738; 6: 0.382 / 0.509 / 0.728; 7: 0.386 / 0.530 / 0.822; 8: 0.377 / 0.489 / 0.694; 9: 0.383 / 0.516 / 0.856; 10: 0.374 / 0.477 / 0.718; 11: 0.387 / 0.529 / 0.906; 12: 0.373 / 0.483 / 0.735; 13: 0.380 / 0.514 / 0.771; 14: 0.378 / 0.498 / 0.719; 15: 0.379 / 0.510 / 0.858
- 7d: 1: 0.387 / 0.530 / 0.897; 2: 0.374 / 0.497 / 0.903; 3: 0.376 / 0.506 / 0.906; 4: 0.372 / 0.500 / 0.903; 5: 0.374 / 0.502 / 0.909; 6: 0.372 / 0.503 / 0.876; 7: 0.372 / 0.501 / 0.880; 8: 0.371 / 0.499 / 0.908; 9: 0.373 / 0.506 / 0.936; 10: 0.369 / 0.497 / 0.891; 11: 0.372 / 0.508 / 0.914; 12: 0.370 / 0.501 / 0.925; 13: 0.371 / 0.506 / 0.926; 14: 0.370 / 0.502 / 0.919; 15: 0.372 / 0.505 / 0.941
- 30d: 1: 0.385 / 0.532 / 0.898; 2: 0.369 / 0.491 / 0.900; 3: 0.373 / 0.510 / 0.894; 4: 0.369 / 0.498 / 0.894; 5: 0.371 / 0.503 / 0.895; 6: 0.368 / 0.499 / 0.894; 7: 0.369 / 0.505 / 0.896; 8: 0.369 / 0.507 / 0.894; 9: 0.367 / 0.501 / 0.897; 10: 0.368 / 0.505 / 0.894; 11: 0.368 / 0.507 / 0.901; 12: 0.367 / 0.503 / 0.895; 13: 0.366 / 0.503 / 0.896; 14: 0.366 / 0.504 / 0.894; 15: 0.366 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.114 (body 0.074, range 0.154); 'price stays where it was' would score 0.105; colour right 0.550; typical miss of the close 16.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.136 (body 0.087, range 0.185); 'price stays where it was' would score 0.139; colour right 0.552; typical miss of the close 13.2 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.140 (body 0.089, range 0.191); 'price stays where it was' would score 0.148; colour right 0.524; typical miss of the close 13.4 bp; chain ended on the right side 0.552 of 96 chains; n=1440
- 7d: match 0.122 (body 0.078, range 0.166); 'price stays where it was' would score 0.132; colour right 0.510; typical miss of the close 19.9 bp; chain ended on the right side 0.499 of 671 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.136; colour right 0.505; typical miss of the close 14.8 bp; chain ended on the right side 0.510 of 2876 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 8.0; 2: 0.200 / 9.1; 3: 0.164 / 11.5; 4: 0.134 / 12.1; 5: 0.122 / 12.7; 6: 0.121 / 14.6; 7: 0.112 / 15.0; 8: 0.100 / 16.7; 9: 0.088 / 17.5; 10: 0.083 / 18.5; 11: 0.084 / 18.9; 12: 0.080 / 19.5; 13: 0.075 / 19.8; 14: 0.072 / 20.5; 15: 0.065 / 21.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 187578, probability skill vs chance 0.2295, widened contest next: True
  - now: threshold 0.8346, hit rate recent 0.9446 / long run 0.9286
    - 6h: 18 calls (73 a day), hit rate 0.944, chance 0.301, naive rule 0.509, lift 3.13x
    - 24h: 87 calls (87 a day), hit rate 0.954, chance 0.299, naive rule 0.500, lift 3.19x
    - 7d: 556 calls (79 a day), hit rate 0.926, chance 0.301, naive rule 0.517, lift 3.08x
    - 30d: 1849 calls (62 a day), hit rate 0.932, chance 0.297, naive rule 0.514, lift 3.14x
  - next: threshold 0.572, hit rate recent 0.5391 / long run 0.6031
    - 6h: 31 calls (126 a day), hit rate 0.484, chance 0.301, lift 1.61x
    - 24h: 131 calls (131 a day), hit rate 0.565, chance 0.299, lift 1.89x
    - 7d: 841 calls (120 a day), hit rate 0.605, chance 0.301, lift 2.01x
    - 30d: 3000 calls (100 a day), hit rate 0.612, chance 0.297, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.510; 0.35: 531, 0.534; 0.40: 497, 0.562; 0.45: 443, 0.614; 0.50: 387, 0.667; 0.55: 338, 0.717; 0.60: 288, 0.763; 0.65: 238, 0.797; 0.70: 187, 0.830; 0.75: 144, 0.867; 0.80: 96, 0.907; 0.85: 39, 0.949; 0.90: 1, 0.900
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 586, 0.441; 0.35: 492, 0.481; 0.40: 389, 0.521; 0.45: 302, 0.554; 0.50: 206, 0.581; 0.55: 89, 0.610; 0.60: 15, 0.636; 0.65: 1, 0.780
- **K=5**: model 1796947200, labels learned 187576, probability skill vs chance 0.2046, widened contest next: True
  - now: threshold 0.6939, hit rate recent 0.8807 / long run 0.8119
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.167, naive rule 0.348, lift 5.98x
    - 24h: 68 calls (68 a day), hit rate 0.941, chance 0.186, naive rule 0.409, lift 5.06x
    - 7d: 427 calls (61 a day), hit rate 0.815, chance 0.186, naive rule 0.419, lift 4.38x
    - 30d: 1748 calls (58 a day), hit rate 0.803, chance 0.190, naive rule 0.425, lift 4.23x
  - next: threshold 0.4623, hit rate recent 0.3738 / long run 0.468
    - 6h: 24 calls (98 a day), hit rate 0.292, chance 0.167, lift 1.75x
    - 24h: 80 calls (80 a day), hit rate 0.350, chance 0.186, lift 1.88x
    - 7d: 462 calls (66 a day), hit rate 0.468, chance 0.186, lift 2.51x
    - 30d: 1932 calls (64 a day), hit rate 0.483, chance 0.190, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 375, 0.470; 0.40: 305, 0.537; 0.45: 244, 0.599; 0.50: 189, 0.648; 0.55: 147, 0.686; 0.60: 115, 0.727; 0.65: 88, 0.766; 0.70: 56, 0.810; 0.75: 24, 0.851; 0.80: 2, 0.909
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 332, 0.402; 0.35: 251, 0.430; 0.40: 160, 0.459; 0.45: 65, 0.487; 0.50: 13, 0.554; 0.55: 1, 0.525
- **K=8**: model 1796601600, labels learned 187573, probability skill vs chance 0.1952, widened contest next: True
  - now: threshold 0.5932, hit rate recent 0.7117 / long run 0.6969
    - 6h: 9 calls (37 a day), hit rate 0.667, chance 0.099, naive rule 0.264, lift 6.76x
    - 24h: 51 calls (51 a day), hit rate 0.765, chance 0.118, naive rule 0.345, lift 6.47x
    - 7d: 367 calls (52 a day), hit rate 0.700, chance 0.121, naive rule 0.352, lift 5.78x
    - 30d: 1674 calls (56 a day), hit rate 0.687, chance 0.124, naive rule 0.360, lift 5.54x
  - next: threshold 0.3593, hit rate recent 0.3464 / long run 0.3886
    - 6h: 15 calls (62 a day), hit rate 0.267, chance 0.099, lift 2.71x
    - 24h: 65 calls (65 a day), hit rate 0.354, chance 0.118, lift 2.99x
    - 7d: 511 calls (73 a day), hit rate 0.378, chance 0.121, lift 3.12x
    - 30d: 2177 calls (73 a day), hit rate 0.404, chance 0.124, lift 3.26x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 276, 0.412; 0.35: 222, 0.468; 0.40: 169, 0.526; 0.45: 122, 0.577; 0.50: 90, 0.624; 0.55: 70, 0.662; 0.60: 48, 0.710; 0.65: 27, 0.756; 0.70: 10, 0.780; 0.75: 0, 0.727
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.366; 0.35: 94, 0.399; 0.40: 40, 0.424; 0.45: 11, 0.495; 0.50: 2, 0.593; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 187568, probability skill vs chance 0.1749, widened contest next: False
  - now: threshold 0.4827, hit rate recent 0.6107 / long run 0.5632
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.057, naive rule 0.189, lift 11.06x
    - 24h: 42 calls (42 a day), hit rate 0.690, chance 0.077, naive rule 0.289, lift 8.94x
    - 7d: 354 calls (51 a day), hit rate 0.542, chance 0.077, naive rule 0.292, lift 7.05x
    - 30d: 1545 calls (52 a day), hit rate 0.573, chance 0.080, naive rule 0.308, lift 7.20x
  - next: threshold 0.3164, hit rate recent 0.2879 / long run 0.3042
    - 6h: 18 calls (75 a day), hit rate 0.222, chance 0.057, lift 3.93x
    - 24h: 69 calls (70 a day), hit rate 0.275, chance 0.077, lift 3.57x
    - 7d: 436 calls (62 a day), hit rate 0.280, chance 0.077, lift 3.64x
    - 30d: 1865 calls (62 a day), hit rate 0.317, chance 0.080, lift 3.98x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 158, 0.402; 0.35: 112, 0.460; 0.40: 78, 0.517; 0.45: 56, 0.566; 0.50: 39, 0.594; 0.55: 23, 0.633; 0.60: 9, 0.648; 0.65: 2, 0.545
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.320; 0.35: 20, 0.373; 0.40: 4, 0.409; 0.45: 0, 0.417

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 20.401 | 1.06% | 0.917 | 0.500 | 0.251 | 0.450 | 0.172 |
| 6h | 21.486 | 0.23% | 0.892 | 0.522 | 0.251 | 0.515 | 0.254 |
| 24h | 23.548 | 1.20% | 0.895 | 0.504 | 0.250 | 0.516 | 0.416 |
| 7d | 34.018 | 3.95% | 0.900 | 0.500 | 0.250 | 0.513 | 0.714 |
| 30d | 25.950 | 4.24% | 0.900 | 0.500 | 0.250 | 0.512 | 0.707 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 20.619 | 20.634 | 20.646 | 20.457 | 20.803 | 20.746 | 20.607 | 20.310 | 20.452 | 20.401 |
| 6h | 21.535 | 21.525 | 21.485 | 21.434 | 21.772 | 21.611 | 21.599 | 21.445 | 21.440 | 21.486 |
| 24h | 23.833 | 23.596 | 23.610 | 23.525 | 24.036 | 23.783 | 23.558 | 23.480 | 23.494 | 23.548 |
| 7d | 35.415 | 34.356 | 34.307 | 34.059 | 34.820 | 34.929 | 33.993 | 33.934 | 33.953 | 34.018 |
| 30d | 27.097 | 26.221 | 26.157 | 25.983 | 26.555 | 26.434 | 25.934 | 25.893 | 25.907 | 25.950 |

## Next candle

- candle starting 2026-12-11 10:24 UTC, last close 1455.6
- P(up) 0.5286, return quantiles (bp): {'05': -12.833, '10': -9.318, '25': -4.358, '40': -0.998, '50': 0.386, '60': 2.03, '75': 5.157, '90': 10.375, '95': 13.147}
- changepoint probability 0.0563, regime age 98.3 min
- agent weights: empirical 0.095, ewma 0.122, garch 0.148, har 0.216, bocpd 0.025, hmm 0.069, online_qr 0.115, lgbm 0.210

## Learning log

- 2026-12-09 00:00 UTC: {"garch": {"alpha": 0.0837, "beta": 0.9074}, "hmm": {"sd_bp": [8.22, 19.22, 73.16], "stay": [0.965, 0.923, 0.824]}, "lgbm": {"challenger_loss": 0.25138, "champion_loss": 0.25141, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47941, "challengers": 3, "chance_loss": 0.61157, "widened": true, "champion_loss": 0.47924, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36622, "challengers": 3, "chance_loss": 0.47934, "widened": true, "champion_loss": 0.36608, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26992, "challengers": 3, "chance_loss": 0.36797, "widened": true, "champion_loss": 0.26983, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20421, "challengers": 3, "chance_loss": 0.27716, "widened": true, "champion_loss": 0.20299, "promoted": false}}
- 2026-12-09 12:00 UTC: {"garch": {"alpha": 0.0895, "beta": 0.8892}, "hmm": {"sd_bp": [7.64, 17.04, 49.02], "stay": [0.962, 0.901, 0.818]}}
- 2026-12-10 00:00 UTC: {"garch": {"alpha": 0.0738, "beta": 0.8835}, "hmm": {"sd_bp": [7.22, 15.19, 47.11], "stay": [0.953, 0.903, 0.516]}, "lgbm": {"challenger_loss": 0.24647, "champion_loss": 0.24653, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48422, "challengers": 3, "chance_loss": 0.61232, "widened": true, "champion_loss": 0.48455, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36734, "challengers": 3, "chance_loss": 0.47205, "widened": true, "champion_loss": 0.36656, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27871, "challengers": 3, "chance_loss": 0.36796, "widened": true, "champion_loss": 0.27779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19589, "challengers": 3, "chance_loss": 0.25896, "widened": true, "champion_loss": 0.19527, "promoted": false}}
- 2026-12-10 12:00 UTC: {"garch": {"alpha": 0.0812, "beta": 0.874}, "hmm": {"sd_bp": [6.89, 14.49, 44.9], "stay": [0.956, 0.898, 0.529]}}
- 2026-12-11 00:00 UTC: {"garch": {"alpha": 0.0778, "beta": 0.874}, "hmm": {"sd_bp": [6.77, 13.75, 39.9], "stay": [0.958, 0.899, 0.591]}, "lgbm": {"challenger_loss": 0.2469, "champion_loss": 0.24705, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48632, "challengers": 1, "chance_loss": 0.61292, "widened": false, "champion_loss": 0.48372, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37372, "challengers": 3, "chance_loss": 0.48222, "widened": true, "champion_loss": 0.37389, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2752, "challengers": 1, "chance_loss": 0.37169, "widened": false, "champion_loss": 0.27399, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19271, "challengers": 1, "chance_loss": 0.26445, "widened": false, "champion_loss": 0.19102, "promoted": false}}
- HMM volatility states (sd, bp per minute): [6.77, 13.75, 39.9], current probabilities: [0.924, 0.074, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-11 10:35 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.542, 'l_abs': 0.653, 'l_hi': 0.761, 'l_lo': 0.717, 'b05': 0.762, 'b25': 0.718, 'b75': 0.582, 'b95': 0.71}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.4], [1.3, 1.4], [1.3, 1.5], [1.3, 1.4], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.4, 1.4], [1.3, 1.4]], 'cone_width': [1.601, 243.546, 602.536, 211.604, 313.525, 88.85, 841.95, 30.466, 821.632, 2.721, 346.005, 132.751, 571.08, 11.519]}
- calibration offsets (in sigma): {'05': -0.0185, '10': 0.013, '25': 0.0475, '40': 0.092, '50': 0.055, '60': 0.028, '75': 0.0225, '90': 0.037, '95': -0.0315}
