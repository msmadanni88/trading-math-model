# ETH-USD 60s candle generator - report

- generated: 2026-12-23 22:18 UTC
- last closed candle: 2026-12-23 22:18 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.498 (664) [0.481, 0.514] | 0.497 (2869) [0.486, 0.509] | 0.510 (10734) [0.503, 0.519] | 0.510 (7762) [0.500, 0.520] | 0.483 (89) | 0.500 | flat +0.011 (noise 0.027) |
| colour_clear | 0.534 (789) | 0.544 (5207) [0.536, 0.552] | 0.546 (23124) [0.541, 0.551] | 0.531 (87658) [0.527, 0.535] | 0.544 (63420) [0.541, 0.548] | 0.520 (690) | 0.500 | flat -0.002 (noise 0.010) |
| colour_confident | 0.568 (148) | 0.598 (926) [0.585, 0.615] | 0.577 (4216) [0.566, 0.589] | 0.583 (11718) [0.576, 0.591] | 0.583 (11718) [0.576, 0.591] | 0.657 (137) | 0.500 | flat +0.006 (noise 0.023) |
| colour_next | 0.524 (1432) | 0.531 (9907) [0.526, 0.537] | 0.532 (42901) [0.529, 0.537] | 0.522 (160125) [0.519, 0.525] | 0.531 (115776) [0.528, 0.533] | 0.534 (1333) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.496 (20048) | 0.500 (138621) [0.497, 0.502] | 0.502 (600537) [0.500, 0.503] | 0.501 (2241673) [0.501, 0.502] | 0.502 (1620787) [0.501, 0.502] | 0.503 (18662) | 0.500 | flat -0.004 (noise 0.003) |
| colour_strong | 0.579 (19) | 0.582 (208) [0.548, 0.613] | 0.588 (1101) [0.563, 0.613] | 0.612 (3094) [0.597, 0.625] | 0.612 (3094) [0.597, 0.625] | 0.538 (26) | 0.500 | flat -0.046 (noise 0.045) |
| reversal_k13_next | 0.242 (62) | 0.341 (355) [0.295, 0.389] | 0.317 (1689) [0.298, 0.337] | 0.317 (7087) [0.308, 0.326] | 0.324 (4982) [0.315, 0.335] | 0.422 (45) | 0.079 | flat +0.024 (noise 0.035) |
| reversal_k13_now | 0.500 (60) | 0.605 (337) [0.560, 0.653] | 0.590 (1520) [0.565, 0.613] | 0.578 (5748) [0.567, 0.589] | 0.577 (4276) [0.564, 0.591] | 0.635 (52) | 0.079 | flat -0.017 (noise 0.037) |
| reversal_k3_next | 0.593 (118) | 0.624 (771) [0.603, 0.646] | 0.615 (3228) [0.602, 0.630] | 0.598 (10289) [0.591, 0.606] | 0.602 (7849) [0.593, 0.610] | 0.653 (101) | 0.297 | flat +0.019 (noise 0.025) |
| reversal_k3_now | 0.887 (62) | 0.931 (405) [0.911, 0.950] | 0.935 (1925) [0.925, 0.945] | 0.935 (6617) [0.930, 0.940] | 0.933 (4854) [0.927, 0.938] | 0.946 (55) | 0.296 | flat -0.015 (noise 0.016) |
| reversal_k5_next | 0.431 (137) | 0.479 (929) [0.454, 0.508] | 0.480 (2626) [0.465, 0.497] | 0.485 (8697) [0.475, 0.494] | 0.482 (6707) [0.471, 0.493] | 0.491 (106) | 0.189 | flat +0.004 (noise 0.026) |
| reversal_k5_now | 0.772 (57) | 0.827 (398) [0.792, 0.859] | 0.828 (1708) [0.810, 0.845] | 0.820 (6185) [0.811, 0.829] | 0.814 (4574) [0.803, 0.823] | 0.828 (58) | 0.189 | flat -0.023 (noise 0.029) |
| reversal_k8_next | 0.406 (64) | 0.444 (363) [0.417, 0.474] | 0.403 (2075) [0.385, 0.423] | 0.400 (8461) [0.391, 0.408] | 0.401 (6355) [0.392, 0.412] | 0.418 (55) | 0.122 | flat +0.056 (noise 0.033) |
| reversal_k8_now | 0.604 (53) | 0.764 (318) [0.700, 0.822] | 0.719 (1586) [0.698, 0.742] | 0.701 (5915) [0.690, 0.712] | 0.696 (4328) [0.685, 0.709] | 0.692 (52) | 0.123 | flat +0.050 (noise 0.040) |
| overall | 0.499 (22189) | 0.504 (153068) [0.501, 0.507] | 0.506 (662664) [0.505, 0.508] | 0.505 (2471531) [0.504, 0.506] | 0.506 (1788250) [0.505, 0.507] | 0.508 (20608) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07397, 0.1091] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5304, 'levels': [{'threshold': 0.07397, 'calls_per_day': 143.7, 'win_rate': 0.5904}, {'threshold': 0.1091, 'calls_per_day': 35.4, 'win_rate': 0.5754}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5317}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15323 | 0.375 | 0.532 (15121) | 0.571 (1957) | 0.775 (2626) |
| volatility: normal | 15323 | 0.383 | 0.530 (15266) | 0.597 (1500) | 0.789 (2403) |
| volatility: wild | 15323 | 0.389 | 0.534 (15282) | 0.574 (1168) | 0.773 (2158) |
| session: Asia 00-08 | 15360 | 0.381 | 0.529 (15297) | 0.575 (1593) | 0.785 (2342) |
| session: Europe 08-13 | 9600 | 0.383 | 0.539 (9559) | 0.591 (1029) | 0.774 (1566) |
| session: US 13-21 | 15351 | 0.385 | 0.537 (15174) | 0.598 (1422) | 0.770 (2435) |
| session: late 21-24 | 5658 | 0.376 | 0.520 (5639) | 0.534 (581) | 0.796 (844) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.383 | 0.386 | 0.326 | 0.326 | 0.533 | 0.276 | 0.490 | 1.078 |
| 6h | 360 | 0.392 | 0.392 | 0.304 | 0.325 | 0.557 | 0.275 | 0.508 | 1.298 |
| 24h | 1440 | 0.380 | 0.378 | 0.294 | 0.329 | 0.532 | 0.261 | 0.499 | 1.322 |
| 7d | 10080 | 0.376 | 0.371 | 0.294 | 0.329 | 0.531 | 0.264 | 0.488 | 1.231 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.532 | 0.265 | 0.500 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.383 / 0.533 / 0.867; 2: 0.328 / 0.333 / 0.850; 3: 0.372 / 0.533 / 0.900; 4: 0.381 / 0.567 / 0.883; 5: 0.356 / 0.567 / 0.917; 6: 0.383 / 0.633 / 0.950; 7: 0.378 / 0.583 / 0.950; 8: 0.346 / 0.483 / 0.933; 9: 0.363 / 0.550 / 0.933; 10: 0.361 / 0.567 / 0.917; 11: 0.328 / 0.467 / 0.900; 12: 0.372 / 0.617 / 0.883; 13: 0.348 / 0.450 / 0.833; 14: 0.374 / 0.533 / 0.850; 15: 0.339 / 0.433 / 0.833
- 6h: 1: 0.392 / 0.557 / 0.903; 2: 0.364 / 0.429 / 0.911; 3: 0.382 / 0.543 / 0.914; 4: 0.371 / 0.504 / 0.919; 5: 0.381 / 0.563 / 0.933; 6: 0.384 / 0.526 / 0.928; 7: 0.391 / 0.568 / 0.922; 8: 0.367 / 0.487 / 0.928; 9: 0.377 / 0.510 / 0.928; 10: 0.365 / 0.487 / 0.936; 11: 0.372 / 0.524 / 0.933; 12: 0.367 / 0.499 / 0.939; 13: 0.357 / 0.479 / 0.936; 14: 0.383 / 0.535 / 0.944; 15: 0.372 / 0.518 / 0.936
- 24h: 1: 0.380 / 0.532 / 0.898; 2: 0.365 / 0.479 / 0.906; 3: 0.371 / 0.516 / 0.902; 4: 0.366 / 0.500 / 0.898; 5: 0.372 / 0.537 / 0.894; 6: 0.372 / 0.520 / 0.886; 7: 0.366 / 0.498 / 0.892; 8: 0.357 / 0.475 / 0.897; 9: 0.368 / 0.500 / 0.893; 10: 0.363 / 0.491 / 0.896; 11: 0.365 / 0.505 / 0.891; 12: 0.362 / 0.498 / 0.896; 13: 0.364 / 0.493 / 0.909; 14: 0.374 / 0.527 / 0.910; 15: 0.365 / 0.501 / 0.905
- 7d: 1: 0.376 / 0.531 / 0.891; 2: 0.361 / 0.494 / 0.906; 3: 0.363 / 0.503 / 0.901; 4: 0.358 / 0.492 / 0.900; 5: 0.363 / 0.506 / 0.916; 6: 0.361 / 0.497 / 0.943; 7: 0.361 / 0.505 / 0.900; 8: 0.359 / 0.500 / 0.901; 9: 0.360 / 0.503 / 0.942; 10: 0.359 / 0.499 / 0.903; 11: 0.358 / 0.498 / 0.896; 12: 0.359 / 0.504 / 0.912; 13: 0.358 / 0.501 / 0.897; 14: 0.359 / 0.503 / 0.920; 15: 0.358 / 0.496 / 0.922
- 30d: 1: 0.382 / 0.532 / 0.895; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.901; 5: 0.369 / 0.502 / 0.900; 6: 0.367 / 0.498 / 0.900; 7: 0.367 / 0.504 / 0.899; 8: 0.366 / 0.503 / 0.899; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.503 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.503 / 0.900; 14: 0.364 / 0.502 / 0.900; 15: 0.365 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.120 (body 0.052, range 0.187); 'price stays where it was' would score 0.193; colour right 0.517; typical miss of the close 10.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.134 (body 0.088, range 0.181); 'price stays where it was' would score 0.161; colour right 0.521; typical miss of the close 11.9 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.128 (body 0.084, range 0.173); 'price stays where it was' would score 0.136; colour right 0.499; typical miss of the close 12.9 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.122 (body 0.081, range 0.164); 'price stays where it was' would score 0.135; colour right 0.497; typical miss of the close 13.2 bp; chain ended on the right side 0.491 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.7; 2: 0.194 / 8.7; 3: 0.165 / 10.9; 4: 0.128 / 11.6; 5: 0.116 / 12.4; 6: 0.121 / 13.9; 7: 0.104 / 14.6; 8: 0.100 / 16.1; 9: 0.090 / 16.5; 10: 0.079 / 18.0; 11: 0.079 / 18.0; 12: 0.076 / 18.6; 13: 0.072 / 19.0; 14: 0.066 / 19.8; 15: 0.063 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 205572, probability skill vs chance 0.2417, widened contest next: False
  - now: threshold 0.8448, hit rate recent 0.932 / long run 0.9362
    - 6h: 21 calls (85 a day), hit rate 1.000, chance 0.301, naive rule 0.549, lift 3.32x
    - 24h: 56 calls (56 a day), hit rate 0.946, chance 0.293, naive rule 0.512, lift 3.23x
    - 7d: 397 calls (57 a day), hit rate 0.932, chance 0.314, naive rule 0.551, lift 2.97x
    - 30d: 1936 calls (65 a day), hit rate 0.935, chance 0.303, naive rule 0.524, lift 3.08x
  - next: threshold 0.5645, hit rate recent 0.6549 / long run 0.6242
    - 6h: 29 calls (118 a day), hit rate 0.690, chance 0.301, lift 2.29x
    - 24h: 104 calls (104 a day), hit rate 0.663, chance 0.293, lift 2.26x
    - 7d: 776 calls (111 a day), hit rate 0.626, chance 0.314, lift 2.00x
    - 30d: 3190 calls (106 a day), hit rate 0.620, chance 0.303, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 565, 0.515; 0.35: 537, 0.540; 0.40: 510, 0.562; 0.45: 459, 0.607; 0.50: 398, 0.662; 0.55: 347, 0.715; 0.60: 299, 0.760; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 146, 0.876; 0.80: 99, 0.913; 0.85: 47, 0.946; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 606, 0.440; 0.35: 511, 0.482; 0.40: 417, 0.521; 0.45: 334, 0.555; 0.50: 243, 0.577; 0.55: 121, 0.613; 0.60: 28, 0.630; 0.65: 4, 0.701
- **K=5**: model 1797552000, labels learned 205570, probability skill vs chance 0.2296, widened contest next: False
  - now: threshold 0.6978, hit rate recent 0.8254 / long run 0.829
    - 6h: 21 calls (86 a day), hit rate 0.905, chance 0.220, naive rule 0.515, lift 4.12x
    - 24h: 59 calls (59 a day), hit rate 0.831, chance 0.197, naive rule 0.447, lift 4.21x
    - 7d: 408 calls (58 a day), hit rate 0.819, chance 0.207, naive rule 0.476, lift 3.96x
    - 30d: 1717 calls (57 a day), hit rate 0.829, chance 0.194, naive rule 0.439, lift 4.27x
  - next: threshold 0.4563, hit rate recent 0.4896 / long run 0.4748
    - 6h: 27 calls (110 a day), hit rate 0.481, chance 0.220, lift 2.19x
    - 24h: 109 calls (110 a day), hit rate 0.495, chance 0.197, lift 2.51x
    - 7d: 954 calls (136 a day), hit rate 0.476, chance 0.207, lift 2.30x
    - 30d: 2678 calls (89 a day), hit rate 0.482, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.436; 0.35: 380, 0.475; 0.40: 313, 0.536; 0.45: 252, 0.596; 0.50: 194, 0.650; 0.55: 147, 0.705; 0.60: 114, 0.745; 0.65: 85, 0.782; 0.70: 56, 0.833; 0.75: 24, 0.864; 0.80: 1, 0.930
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 352, 0.400; 0.35: 266, 0.438; 0.40: 172, 0.471; 0.45: 76, 0.500; 0.50: 20, 0.543; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 205567, probability skill vs chance 0.2151, widened contest next: True
  - now: threshold 0.5643, hit rate recent 0.6953 / long run 0.7264
    - 6h: 17 calls (70 a day), hit rate 0.765, chance 0.134, naive rule 0.444, lift 5.69x
    - 24h: 54 calls (54 a day), hit rate 0.685, chance 0.122, naive rule 0.378, lift 5.60x
    - 7d: 326 calls (47 a day), hit rate 0.748, chance 0.135, naive rule 0.416, lift 5.56x
    - 30d: 1591 calls (53 a day), hit rate 0.721, chance 0.127, naive rule 0.376, lift 5.69x
  - next: threshold 0.3777, hit rate recent 0.4291 / long run 0.4173
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.134, lift 3.72x
    - 24h: 58 calls (58 a day), hit rate 0.431, chance 0.122, lift 3.52x
    - 7d: 368 calls (53 a day), hit rate 0.443, chance 0.135, lift 3.29x
    - 30d: 2056 calls (69 a day), hit rate 0.406, chance 0.127, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.415; 0.35: 225, 0.470; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.633; 0.55: 69, 0.680; 0.60: 48, 0.730; 0.65: 28, 0.767; 0.70: 11, 0.790; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.361; 0.35: 97, 0.396; 0.40: 35, 0.416; 0.45: 9, 0.469; 0.50: 2, 0.545
- **K=13**: model 1796515200, labels learned 205562, probability skill vs chance 0.2093, widened contest next: False
  - now: threshold 0.4432, hit rate recent 0.6095 / long run 0.5985
    - 6h: 17 calls (71 a day), hit rate 0.706, chance 0.080, naive rule 0.429, lift 8.86x
    - 24h: 54 calls (55 a day), hit rate 0.630, chance 0.080, naive rule 0.355, lift 7.84x
    - 7d: 343 calls (49 a day), hit rate 0.615, chance 0.091, naive rule 0.387, lift 6.76x
    - 30d: 1531 calls (51 a day), hit rate 0.592, chance 0.083, naive rule 0.328, lift 7.18x
  - next: threshold 0.3059, hit rate recent 0.366 / long run 0.3293
    - 6h: 11 calls (46 a day), hit rate 0.636, chance 0.080, lift 7.98x
    - 24h: 49 calls (50 a day), hit rate 0.408, chance 0.080, lift 5.08x
    - 7d: 361 calls (52 a day), hit rate 0.355, chance 0.091, lift 3.89x
    - 30d: 1689 calls (56 a day), hit rate 0.319, chance 0.083, lift 3.87x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.404; 0.35: 114, 0.471; 0.40: 81, 0.525; 0.45: 59, 0.570; 0.50: 42, 0.607; 0.55: 26, 0.646; 0.60: 12, 0.670; 0.65: 3, 0.688; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.351; 0.40: 5, 0.378; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 22.683 | 2.95% | 0.867 | 0.433 | 0.247 | 0.533 | 0.525 |
| 6h | 17.663 | 3.62% | 0.903 | 0.492 | 0.250 | 0.526 | 0.420 |
| 24h | 21.924 | 3.79% | 0.904 | 0.502 | 0.249 | 0.532 | 0.556 |
| 7d | 22.366 | 3.35% | 0.900 | 0.500 | 0.250 | 0.515 | 0.511 |
| 30d | 24.572 | 3.72% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 23.373 | 23.277 | 22.946 | 22.911 | 24.144 | 22.889 | 22.748 | 22.523 | 22.723 | 22.683 |
| 6h | 18.327 | 17.781 | 17.854 | 17.746 | 18.200 | 17.944 | 17.649 | 17.577 | 17.640 | 17.663 |
| 24h | 22.786 | 22.014 | 22.203 | 21.948 | 22.496 | 22.232 | 21.928 | 21.837 | 21.881 | 21.924 |
| 7d | 23.141 | 22.638 | 22.669 | 22.414 | 23.101 | 22.705 | 22.368 | 22.275 | 22.330 | 22.366 |
| 30d | 25.522 | 24.841 | 24.818 | 24.610 | 25.212 | 25.086 | 24.557 | 24.506 | 24.528 | 24.572 |

## Next candle

- candle starting 2026-12-23 22:18 UTC, last close 1530.76
- P(up) 0.5059, return quantiles (bp): {'05': -12.27, '10': -8.956, '25': -4.867, '40': -1.979, '50': 0.12, '60': 2.295, '75': 5.707, '90': 11.51, '95': 15.746}
- changepoint probability 0.2835, regime age 15.5 min
- agent weights: empirical 0.005, ewma 0.117, garch 0.056, har 0.177, bocpd 0.010, hmm 0.046, online_qr 0.241, lgbm 0.347

## Learning log

- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- HMM volatility states (sd, bp per minute): [5.19, 11.24, 45.25], current probabilities: [0.722, 0.275, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-23 22:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.387, 'l_abs': 0.673, 'l_hi': 0.745, 'l_lo': 0.676, 'b05': 0.766, 'b25': 0.708, 'b75': 0.665, 'b95': 0.74}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.6], [1.4, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.4, 1.6]], 'cone_width': [1.585, 2.107, 2.39, 2.959, 4.128, 4.558, 4.691, 5.189, 5.372, 6.759, 6.15, 5.251, 5.46, 6.135]}
- calibration offsets (in sigma): {'05': 0.1185, '10': 0.127, '25': 0.0625, '40': 0.028, '50': 0.045, '60': 0.052, '75': 0.0475, '90': 0.043, '95': 0.0115}
