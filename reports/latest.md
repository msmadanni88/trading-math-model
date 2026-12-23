# ETH-USD 60s candle generator - report

- generated: 2026-12-23 10:58 UTC
- last closed candle: 2026-12-23 10:58 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.498 (664) [0.481, 0.514] | 0.497 (2869) [0.486, 0.509] | 0.510 (10734) [0.503, 0.519] | 0.510 (7762) [0.500, 0.520] | 0.535 (43) | 0.500 | flat +0.011 (noise 0.027) |
| colour_clear | 0.534 (789) | 0.544 (5207) [0.536, 0.552] | 0.546 (23124) [0.541, 0.551] | 0.531 (87658) [0.527, 0.535] | 0.544 (63420) [0.541, 0.548] | 0.509 (332) | 0.500 | flat -0.002 (noise 0.010) |
| colour_confident | 0.568 (148) | 0.598 (926) [0.585, 0.615] | 0.577 (4216) [0.566, 0.589] | 0.583 (11718) [0.576, 0.591] | 0.583 (11718) [0.576, 0.591] | 0.634 (82) | 0.500 | flat +0.006 (noise 0.023) |
| colour_next | 0.524 (1432) | 0.531 (9907) [0.526, 0.537] | 0.532 (42901) [0.529, 0.537] | 0.522 (160125) [0.519, 0.525] | 0.531 (115776) [0.528, 0.533] | 0.509 (656) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.496 (20048) | 0.500 (138621) [0.497, 0.502] | 0.502 (600537) [0.500, 0.503] | 0.501 (2241673) [0.501, 0.502] | 0.502 (1620787) [0.501, 0.502] | 0.498 (9184) | 0.500 | flat -0.004 (noise 0.003) |
| colour_strong | 0.579 (19) | 0.582 (208) [0.548, 0.613] | 0.588 (1101) [0.563, 0.613] | 0.612 (3094) [0.597, 0.625] | 0.612 (3094) [0.597, 0.625] | 0.500 (8) | 0.500 | flat -0.046 (noise 0.045) |
| reversal_k13_next | 0.242 (62) | 0.341 (355) [0.295, 0.389] | 0.317 (1689) [0.298, 0.337] | 0.317 (7087) [0.308, 0.326] | 0.324 (4982) [0.315, 0.335] | 0.364 (22) | 0.079 | flat +0.024 (noise 0.035) |
| reversal_k13_now | 0.500 (60) | 0.605 (337) [0.560, 0.653] | 0.590 (1520) [0.565, 0.613] | 0.578 (5748) [0.567, 0.589] | 0.577 (4276) [0.564, 0.591] | 0.727 (22) | 0.079 | flat -0.017 (noise 0.037) |
| reversal_k3_next | 0.593 (118) | 0.624 (771) [0.603, 0.646] | 0.615 (3228) [0.602, 0.630] | 0.598 (10289) [0.591, 0.606] | 0.602 (7849) [0.593, 0.610] | 0.674 (46) | 0.297 | flat +0.019 (noise 0.025) |
| reversal_k3_now | 0.887 (62) | 0.931 (405) [0.911, 0.950] | 0.935 (1925) [0.925, 0.945] | 0.935 (6617) [0.930, 0.940] | 0.933 (4854) [0.927, 0.938] | 1.000 (22) | 0.296 | flat -0.015 (noise 0.016) |
| reversal_k5_next | 0.431 (137) | 0.479 (929) [0.454, 0.508] | 0.480 (2626) [0.465, 0.497] | 0.485 (8697) [0.475, 0.494] | 0.482 (6707) [0.471, 0.493] | 0.500 (48) | 0.189 | flat +0.004 (noise 0.026) |
| reversal_k5_now | 0.772 (57) | 0.827 (398) [0.792, 0.859] | 0.828 (1708) [0.810, 0.845] | 0.820 (6185) [0.811, 0.829] | 0.814 (4574) [0.803, 0.823] | 0.833 (24) | 0.189 | flat -0.023 (noise 0.029) |
| reversal_k8_next | 0.406 (64) | 0.444 (363) [0.417, 0.474] | 0.403 (2075) [0.385, 0.423] | 0.400 (8461) [0.391, 0.408] | 0.401 (6355) [0.392, 0.412] | 0.433 (30) | 0.122 | flat +0.056 (noise 0.033) |
| reversal_k8_now | 0.604 (53) | 0.764 (318) [0.700, 0.822] | 0.719 (1586) [0.698, 0.742] | 0.701 (5915) [0.690, 0.712] | 0.696 (4328) [0.685, 0.709] | 0.714 (21) | 0.123 | flat +0.050 (noise 0.040) |
| overall | 0.499 (22189) | 0.504 (153068) [0.501, 0.507] | 0.506 (662664) [0.505, 0.508] | 0.505 (2471531) [0.504, 0.506] | 0.506 (1788250) [0.505, 0.507] | 0.502 (10118) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07387, 0.1095] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5301, 'levels': [{'threshold': 0.07387, 'calls_per_day': 146.6, 'win_rate': 0.591}, {'threshold': 0.1095, 'calls_per_day': 36.0, 'win_rate': 0.5859}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42902, 'rate': 0.5317}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15097 | 0.375 | 0.532 (14897) | 0.570 (1938) | 0.776 (2581) |
| volatility: normal | 15096 | 0.383 | 0.530 (15039) | 0.596 (1477) | 0.787 (2348) |
| volatility: wild | 15096 | 0.389 | 0.534 (15056) | 0.572 (1155) | 0.775 (2130) |
| session: Asia 00-08 | 15360 | 0.381 | 0.529 (15297) | 0.575 (1593) | 0.785 (2342) |
| session: Europe 08-13 | 9478 | 0.383 | 0.538 (9438) | 0.590 (1021) | 0.777 (1544) |
| session: US 13-21 | 14871 | 0.385 | 0.536 (14696) | 0.595 (1386) | 0.770 (2343) |
| session: late 21-24 | 5580 | 0.376 | 0.521 (5561) | 0.532 (570) | 0.795 (830) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.390 | 0.370 | 0.300 | 0.300 | 0.552 | 0.261 | 0.519 | 1.734 |
| 6h | 360 | 0.380 | 0.376 | 0.290 | 0.324 | 0.506 | 0.265 | 0.494 | 1.263 |
| 24h | 1440 | 0.382 | 0.377 | 0.295 | 0.333 | 0.521 | 0.261 | 0.502 | 1.245 |
| 7d | 10080 | 0.377 | 0.373 | 0.295 | 0.330 | 0.530 | 0.264 | 0.489 | 1.223 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.532 | 0.265 | 0.500 | 1.221 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.390 / 0.552 / 0.900; 2: 0.349 / 0.414 / 0.883; 3: 0.370 / 0.586 / 0.933; 4: 0.360 / 0.466 / 0.917; 5: 0.382 / 0.586 / 0.933; 6: 0.376 / 0.569 / 0.967; 7: 0.349 / 0.431 / 0.967; 8: 0.348 / 0.448 / 0.983; 9: 0.357 / 0.448 / 0.983; 10: 0.339 / 0.500 / 0.983; 11: 0.355 / 0.483 / 0.983; 12: 0.368 / 0.500 / 0.983; 13: 0.329 / 0.500 / 1.000; 14: 0.352 / 0.448 / 1.000; 15: 0.364 / 0.603 / 1.000
- 6h: 1: 0.380 / 0.506 / 0.906; 2: 0.365 / 0.475 / 0.889; 3: 0.376 / 0.522 / 0.900; 4: 0.360 / 0.497 / 0.919; 5: 0.377 / 0.539 / 0.922; 6: 0.377 / 0.531 / 0.939; 7: 0.366 / 0.492 / 0.947; 8: 0.354 / 0.447 / 0.953; 9: 0.366 / 0.480 / 0.956; 10: 0.370 / 0.497 / 0.969; 11: 0.367 / 0.483 / 0.981; 12: 0.367 / 0.497 / 0.983; 13: 0.368 / 0.500 / 1.000; 14: 0.381 / 0.536 / 1.000; 15: 0.363 / 0.480 / 1.000
- 24h: 1: 0.382 / 0.521 / 0.896; 2: 0.370 / 0.486 / 0.896; 3: 0.372 / 0.516 / 0.902; 4: 0.368 / 0.484 / 0.910; 5: 0.373 / 0.510 / 0.911; 6: 0.372 / 0.500 / 0.918; 7: 0.368 / 0.491 / 0.922; 8: 0.369 / 0.495 / 0.922; 9: 0.368 / 0.495 / 0.924; 10: 0.367 / 0.484 / 0.926; 11: 0.373 / 0.510 / 0.929; 12: 0.367 / 0.493 / 0.932; 13: 0.368 / 0.481 / 0.930; 14: 0.373 / 0.521 / 0.933; 15: 0.365 / 0.487 / 0.935
- 7d: 1: 0.377 / 0.530 / 0.892; 2: 0.363 / 0.498 / 0.914; 3: 0.364 / 0.501 / 0.901; 4: 0.359 / 0.492 / 0.903; 5: 0.363 / 0.501 / 0.925; 6: 0.361 / 0.494 / 0.954; 7: 0.360 / 0.501 / 0.901; 8: 0.361 / 0.501 / 0.901; 9: 0.360 / 0.501 / 0.954; 10: 0.360 / 0.499 / 0.907; 11: 0.359 / 0.496 / 0.902; 12: 0.360 / 0.505 / 0.913; 13: 0.359 / 0.502 / 0.902; 14: 0.359 / 0.500 / 0.931; 15: 0.359 / 0.495 / 0.934
- 30d: 1: 0.382 / 0.532 / 0.895; 2: 0.368 / 0.497 / 0.900; 3: 0.371 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.504 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.502 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.365 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.197 (body 0.124, range 0.270); 'price stays where it was' would score 0.202; colour right 0.552; typical miss of the close 5.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.148 (body 0.100, range 0.196); 'price stays where it was' would score 0.164; colour right 0.478; typical miss of the close 8.9 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.136 (body 0.090, range 0.183); 'price stays where it was' would score 0.133; colour right 0.508; typical miss of the close 13.2 bp; chain ended on the right side 0.562 of 96 chains; n=1440
- 7d: match 0.124 (body 0.081, range 0.167); 'price stays where it was' would score 0.136; colour right 0.498; typical miss of the close 13.5 bp; chain ended on the right side 0.494 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.4 bp; chain ended on the right side 0.498 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.8; 2: 0.194 / 8.7; 3: 0.164 / 11.0; 4: 0.128 / 11.8; 5: 0.116 / 12.4; 6: 0.121 / 13.9; 7: 0.104 / 14.6; 8: 0.100 / 16.2; 9: 0.091 / 16.5; 10: 0.079 / 18.0; 11: 0.081 / 18.0; 12: 0.076 / 18.8; 13: 0.072 / 19.0; 14: 0.067 / 19.8; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 204892, probability skill vs chance 0.2346, widened contest next: False
  - now: threshold 0.8454, hit rate recent 0.9372 / long run 0.9376
    - 6h: 12 calls (49 a day), hit rate 1.000, chance 0.323, naive rule 0.533, lift 3.10x
    - 24h: 54 calls (54 a day), hit rate 0.926, chance 0.300, naive rule 0.503, lift 3.08x
    - 7d: 401 calls (57 a day), hit rate 0.938, chance 0.315, naive rule 0.552, lift 2.97x
    - 30d: 1930 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.524, lift 3.08x
  - next: threshold 0.5645, hit rate recent 0.6554 / long run 0.6229
    - 6h: 27 calls (110 a day), hit rate 0.778, chance 0.323, lift 2.41x
    - 24h: 109 calls (109 a day), hit rate 0.651, chance 0.300, lift 2.17x
    - 7d: 768 calls (110 a day), hit rate 0.628, chance 0.315, lift 1.99x
    - 30d: 3203 calls (107 a day), hit rate 0.618, chance 0.303, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.515; 0.35: 536, 0.540; 0.40: 509, 0.563; 0.45: 458, 0.608; 0.50: 398, 0.662; 0.55: 347, 0.715; 0.60: 299, 0.760; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 146, 0.876; 0.80: 99, 0.913; 0.85: 46, 0.948; 0.90: 2, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 605, 0.440; 0.35: 511, 0.482; 0.40: 416, 0.521; 0.45: 333, 0.554; 0.50: 242, 0.576; 0.55: 119, 0.612; 0.60: 28, 0.628; 0.65: 3, 0.699
- **K=5**: model 1797552000, labels learned 204890, probability skill vs chance 0.2223, widened contest next: False
  - now: threshold 0.6977, hit rate recent 0.8133 / long run 0.8293
    - 6h: 14 calls (57 a day), hit rate 0.714, chance 0.201, naive rule 0.442, lift 3.55x
    - 24h: 53 calls (53 a day), hit rate 0.830, chance 0.188, naive rule 0.415, lift 4.42x
    - 7d: 401 calls (57 a day), hit rate 0.825, chance 0.205, naive rule 0.473, lift 4.03x
    - 30d: 1707 calls (57 a day), hit rate 0.827, chance 0.193, naive rule 0.437, lift 4.28x
  - next: threshold 0.422, hit rate recent 0.4966 / long run 0.474
    - 6h: 27 calls (110 a day), hit rate 0.556, chance 0.201, lift 2.76x
    - 24h: 101 calls (101 a day), hit rate 0.515, chance 0.188, lift 2.74x
    - 7d: 928 calls (133 a day), hit rate 0.477, chance 0.205, lift 2.33x
    - 30d: 2660 calls (89 a day), hit rate 0.480, chance 0.193, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.435; 0.35: 380, 0.473; 0.40: 314, 0.534; 0.45: 252, 0.594; 0.50: 194, 0.648; 0.55: 147, 0.703; 0.60: 114, 0.742; 0.65: 85, 0.780; 0.70: 56, 0.832; 0.75: 24, 0.862; 0.80: 2, 0.932
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 351, 0.399; 0.35: 266, 0.436; 0.40: 171, 0.469; 0.45: 76, 0.498; 0.50: 20, 0.541; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 204887, probability skill vs chance 0.2103, widened contest next: False
  - now: threshold 0.5658, hit rate recent 0.7027 / long run 0.729
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.129, naive rule 0.389, lift 5.66x
    - 24h: 49 calls (49 a day), hit rate 0.673, chance 0.116, naive rule 0.343, lift 5.80x
    - 7d: 321 calls (46 a day), hit rate 0.757, chance 0.136, naive rule 0.417, lift 5.58x
    - 30d: 1583 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.375, lift 5.68x
  - next: threshold 0.3777, hit rate recent 0.437 / long run 0.4179
    - 6h: 15 calls (62 a day), hit rate 0.467, chance 0.129, lift 3.63x
    - 24h: 60 calls (60 a day), hit rate 0.450, chance 0.116, lift 3.88x
    - 7d: 359 calls (51 a day), hit rate 0.443, chance 0.136, lift 3.26x
    - 30d: 2073 calls (69 a day), hit rate 0.405, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.414; 0.35: 226, 0.469; 0.40: 168, 0.534; 0.45: 123, 0.588; 0.50: 91, 0.633; 0.55: 69, 0.677; 0.60: 48, 0.729; 0.65: 28, 0.768; 0.70: 11, 0.787; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 175, 0.360; 0.35: 96, 0.395; 0.40: 35, 0.415; 0.45: 10, 0.469; 0.50: 2, 0.543
- **K=13**: model 1796515200, labels learned 204882, probability skill vs chance 0.2008, widened contest next: False
  - now: threshold 0.4447, hit rate recent 0.6176 / long run 0.6
    - 6h: 13 calls (54 a day), hit rate 0.692, chance 0.087, naive rule 0.382, lift 7.96x
    - 24h: 55 calls (56 a day), hit rate 0.600, chance 0.075, naive rule 0.292, lift 8.03x
    - 7d: 337 calls (48 a day), hit rate 0.617, chance 0.091, naive rule 0.382, lift 6.80x
    - 30d: 1523 calls (51 a day), hit rate 0.592, chance 0.083, naive rule 0.327, lift 7.16x
  - next: threshold 0.3145, hit rate recent 0.3057 / long run 0.3234
    - 6h: 14 calls (58 a day), hit rate 0.429, chance 0.087, lift 4.93x
    - 24h: 56 calls (57 a day), hit rate 0.268, chance 0.075, lift 3.58x
    - 7d: 354 calls (51 a day), hit rate 0.342, chance 0.091, lift 3.77x
    - 30d: 1694 calls (56 a day), hit rate 0.318, chance 0.083, lift 3.85x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.404; 0.35: 115, 0.469; 0.40: 80, 0.524; 0.45: 59, 0.569; 0.50: 42, 0.607; 0.55: 26, 0.646; 0.60: 12, 0.669; 0.65: 3, 0.692; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.314; 0.35: 22, 0.348; 0.40: 5, 0.375; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.541 | 7.31% | 0.900 | 0.517 | 0.247 | 0.552 | 0.320 |
| 6h | 15.763 | 5.82% | 0.919 | 0.494 | 0.248 | 0.536 | 0.165 |
| 24h | 24.385 | 3.94% | 0.902 | 0.508 | 0.250 | 0.518 | 0.576 |
| 7d | 22.930 | 3.39% | 0.901 | 0.501 | 0.250 | 0.514 | 0.524 |
| 30d | 24.769 | 3.81% | 0.900 | 0.500 | 0.250 | 0.515 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 17.846 | 17.212 | 17.173 | 16.799 | 17.907 | 17.047 | 16.470 | 16.358 | 16.604 | 16.541 |
| 6h | 16.738 | 15.858 | 16.074 | 15.821 | 16.293 | 16.015 | 15.764 | 15.690 | 15.749 | 15.763 |
| 24h | 25.385 | 24.482 | 24.733 | 24.450 | 24.921 | 24.771 | 24.406 | 24.375 | 24.372 | 24.385 |
| 7d | 23.735 | 23.210 | 23.241 | 22.979 | 23.675 | 23.308 | 22.932 | 22.842 | 22.895 | 22.930 |
| 30d | 25.750 | 25.044 | 25.012 | 24.805 | 25.413 | 25.288 | 24.755 | 24.703 | 24.726 | 24.769 |

## Next candle

- candle starting 2026-12-23 10:58 UTC, last close 1514.44
- P(up) 0.5309, return quantiles (bp): {'05': -7.311, '10': -5.265, '25': -2.599, '40': -0.67, '50': 0.289, '60': 0.932, '75': 2.623, '90': 5.136, '95': 7.593}
- changepoint probability 0.0174, regime age 43.9 min
- agent weights: empirical 0.004, ewma 0.134, garch 0.047, har 0.180, bocpd 0.016, hmm 0.048, online_qr 0.245, lgbm 0.327

## Learning log

- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.32, 11.64, 50.42], current probabilities: [0.969, 0.03, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-23 11:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.42, 'l_abs': 0.699, 'l_hi': 0.714, 'l_lo': 0.646, 'b05': 0.779, 'b25': 0.721, 'b75': 0.682, 'b95': 0.765}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.406, 1.625, 1.735, 1.794, 1.782, 1.781, 1.907, 1.948, 2.057, 2.036, 2.047, 2.407, 2.454, 2.445]}
- calibration offsets (in sigma): {'05': 0.1185, '10': 0.097, '25': 0.0125, '40': 0.008, '50': -0.005, '60': -0.078, '75': -0.0725, '90': -0.077, '95': 0.0115}
