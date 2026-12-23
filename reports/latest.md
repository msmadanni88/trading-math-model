# ETH-USD 60s candle generator - report

- generated: 2026-12-23 17:49 UTC
- last closed candle: 2026-12-23 17:49 UTC (staleness 0.7 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.498 (664) [0.481, 0.514] | 0.497 (2869) [0.486, 0.509] | 0.510 (10734) [0.503, 0.519] | 0.510 (7762) [0.500, 0.520] | 0.507 (71) | 0.500 | flat +0.011 (noise 0.027) |
| colour_clear | 0.534 (789) | 0.544 (5207) [0.536, 0.552] | 0.546 (23124) [0.541, 0.551] | 0.531 (87658) [0.527, 0.535] | 0.544 (63420) [0.541, 0.548] | 0.527 (548) | 0.500 | flat -0.002 (noise 0.010) |
| colour_confident | 0.568 (148) | 0.598 (926) [0.585, 0.615] | 0.577 (4216) [0.566, 0.589] | 0.583 (11718) [0.576, 0.591] | 0.583 (11718) [0.576, 0.591] | 0.636 (110) | 0.500 | flat +0.006 (noise 0.023) |
| colour_next | 0.524 (1432) | 0.531 (9907) [0.526, 0.537] | 0.532 (42901) [0.529, 0.537] | 0.522 (160125) [0.519, 0.525] | 0.531 (115776) [0.528, 0.533] | 0.528 (1065) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.496 (20048) | 0.500 (138621) [0.497, 0.502] | 0.502 (600537) [0.500, 0.503] | 0.501 (2241673) [0.501, 0.502] | 0.502 (1620787) [0.501, 0.502] | 0.500 (14910) | 0.500 | flat -0.004 (noise 0.003) |
| colour_strong | 0.579 (19) | 0.582 (208) [0.548, 0.613] | 0.588 (1101) [0.563, 0.613] | 0.612 (3094) [0.597, 0.625] | 0.612 (3094) [0.597, 0.625] | 0.474 (19) | 0.500 | flat -0.046 (noise 0.045) |
| reversal_k13_next | 0.242 (62) | 0.341 (355) [0.295, 0.389] | 0.317 (1689) [0.298, 0.337] | 0.317 (7087) [0.308, 0.326] | 0.324 (4982) [0.315, 0.335] | 0.405 (37) | 0.079 | flat +0.024 (noise 0.035) |
| reversal_k13_now | 0.500 (60) | 0.605 (337) [0.560, 0.653] | 0.590 (1520) [0.565, 0.613] | 0.578 (5748) [0.567, 0.589] | 0.577 (4276) [0.564, 0.591] | 0.595 (37) | 0.079 | flat -0.017 (noise 0.037) |
| reversal_k3_next | 0.593 (118) | 0.624 (771) [0.603, 0.646] | 0.615 (3228) [0.602, 0.630] | 0.598 (10289) [0.591, 0.606] | 0.602 (7849) [0.593, 0.610] | 0.633 (79) | 0.297 | flat +0.019 (noise 0.025) |
| reversal_k3_now | 0.887 (62) | 0.931 (405) [0.911, 0.950] | 0.935 (1925) [0.925, 0.945] | 0.935 (6617) [0.930, 0.940] | 0.933 (4854) [0.927, 0.938] | 0.917 (36) | 0.296 | flat -0.015 (noise 0.016) |
| reversal_k5_next | 0.431 (137) | 0.479 (929) [0.454, 0.508] | 0.480 (2626) [0.465, 0.497] | 0.485 (8697) [0.475, 0.494] | 0.482 (6707) [0.471, 0.493] | 0.489 (90) | 0.189 | flat +0.004 (noise 0.026) |
| reversal_k5_now | 0.772 (57) | 0.827 (398) [0.792, 0.859] | 0.828 (1708) [0.810, 0.845] | 0.820 (6185) [0.811, 0.829] | 0.814 (4574) [0.803, 0.823] | 0.800 (40) | 0.189 | flat -0.023 (noise 0.029) |
| reversal_k8_next | 0.406 (64) | 0.444 (363) [0.417, 0.474] | 0.403 (2075) [0.385, 0.423] | 0.400 (8461) [0.391, 0.408] | 0.401 (6355) [0.392, 0.412] | 0.422 (45) | 0.122 | flat +0.056 (noise 0.033) |
| reversal_k8_now | 0.604 (53) | 0.764 (318) [0.700, 0.822] | 0.719 (1586) [0.698, 0.742] | 0.701 (5915) [0.690, 0.712] | 0.696 (4328) [0.685, 0.709] | 0.658 (38) | 0.123 | flat +0.050 (noise 0.040) |
| overall | 0.499 (22189) | 0.504 (153068) [0.501, 0.507] | 0.506 (662664) [0.505, 0.508] | 0.505 (2471531) [0.504, 0.506] | 0.506 (1788250) [0.505, 0.507] | 0.504 (16448) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07399, 0.1092] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.07399, 'calls_per_day': 144.8, 'win_rate': 0.5926}, {'threshold': 0.1092, 'calls_per_day': 35.1, 'win_rate': 0.592}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42902, 'rate': 0.5315}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15234 | 0.375 | 0.533 (15033) | 0.571 (1948) | 0.773 (2607) |
| volatility: normal | 15233 | 0.383 | 0.530 (15176) | 0.596 (1486) | 0.787 (2373) |
| volatility: wild | 15233 | 0.389 | 0.534 (15192) | 0.573 (1164) | 0.773 (2141) |
| session: Asia 00-08 | 15360 | 0.381 | 0.529 (15297) | 0.575 (1593) | 0.785 (2342) |
| session: Europe 08-13 | 9600 | 0.383 | 0.539 (9559) | 0.591 (1029) | 0.774 (1566) |
| session: US 13-21 | 15160 | 0.385 | 0.536 (14984) | 0.595 (1406) | 0.768 (2383) |
| session: late 21-24 | 5580 | 0.376 | 0.521 (5561) | 0.532 (570) | 0.795 (830) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.401 | 0.376 | 0.341 | 0.341 | 0.533 | 0.295 | 0.506 | 1.293 |
| 6h | 360 | 0.383 | 0.367 | 0.278 | 0.312 | 0.554 | 0.276 | 0.491 | 1.512 |
| 24h | 1440 | 0.380 | 0.376 | 0.296 | 0.329 | 0.524 | 0.261 | 0.499 | 1.322 |
| 7d | 10080 | 0.376 | 0.372 | 0.295 | 0.329 | 0.531 | 0.264 | 0.489 | 1.232 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.532 | 0.265 | 0.499 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.401 / 0.533 / 0.917; 2: 0.378 / 0.433 / 0.900; 3: 0.425 / 0.600 / 0.817; 4: 0.389 / 0.483 / 0.783; 5: 0.401 / 0.583 / 0.783; 6: 0.398 / 0.500 / 0.717; 7: 0.419 / 0.633 / 0.683; 8: 0.368 / 0.450 / 0.717; 9: 0.386 / 0.500 / 0.717; 10: 0.369 / 0.467 / 0.750; 11: 0.368 / 0.500 / 0.750; 12: 0.349 / 0.417 / 0.817; 13: 0.387 / 0.550 / 0.867; 14: 0.395 / 0.533 / 0.883; 15: 0.394 / 0.550 / 0.867
- 6h: 1: 0.383 / 0.554 / 0.889; 2: 0.362 / 0.513 / 0.875; 3: 0.370 / 0.513 / 0.847; 4: 0.363 / 0.510 / 0.819; 5: 0.360 / 0.521 / 0.786; 6: 0.360 / 0.504 / 0.736; 7: 0.359 / 0.490 / 0.717; 8: 0.353 / 0.504 / 0.728; 9: 0.362 / 0.482 / 0.714; 10: 0.362 / 0.518 / 0.717; 11: 0.358 / 0.504 / 0.683; 12: 0.346 / 0.479 / 0.703; 13: 0.365 / 0.524 / 0.756; 14: 0.375 / 0.549 / 0.747; 15: 0.361 / 0.507 / 0.731
- 24h: 1: 0.380 / 0.524 / 0.895; 2: 0.368 / 0.496 / 0.901; 3: 0.373 / 0.517 / 0.895; 4: 0.366 / 0.489 / 0.885; 5: 0.372 / 0.526 / 0.874; 6: 0.367 / 0.497 / 0.866; 7: 0.366 / 0.494 / 0.863; 8: 0.359 / 0.478 / 0.864; 9: 0.366 / 0.491 / 0.863; 10: 0.362 / 0.488 / 0.864; 11: 0.366 / 0.497 / 0.860; 12: 0.362 / 0.495 / 0.867; 13: 0.367 / 0.498 / 0.874; 14: 0.371 / 0.522 / 0.874; 15: 0.363 / 0.496 / 0.873
- 7d: 1: 0.376 / 0.531 / 0.891; 2: 0.362 / 0.497 / 0.909; 3: 0.363 / 0.502 / 0.898; 4: 0.359 / 0.491 / 0.901; 5: 0.363 / 0.504 / 0.917; 6: 0.361 / 0.495 / 0.944; 7: 0.360 / 0.502 / 0.895; 8: 0.360 / 0.501 / 0.896; 9: 0.360 / 0.502 / 0.943; 10: 0.359 / 0.499 / 0.903; 11: 0.359 / 0.497 / 0.894; 12: 0.359 / 0.503 / 0.913; 13: 0.359 / 0.503 / 0.895; 14: 0.359 / 0.501 / 0.921; 15: 0.358 / 0.495 / 0.924
- 30d: 1: 0.382 / 0.532 / 0.895; 2: 0.368 / 0.497 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.901; 5: 0.369 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.899; 7: 0.367 / 0.503 / 0.899; 8: 0.366 / 0.503 / 0.899; 9: 0.366 / 0.505 / 0.899; 10: 0.366 / 0.503 / 0.899; 11: 0.366 / 0.505 / 0.899; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.503 / 0.900; 14: 0.364 / 0.502 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.109 (body 0.082, range 0.135); 'price stays where it was' would score 0.077; colour right 0.450; typical miss of the close 17.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.108 (body 0.074, range 0.142); 'price stays where it was' would score 0.119; colour right 0.504; typical miss of the close 14.3 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.129 (body 0.086, range 0.171); 'price stays where it was' would score 0.129; colour right 0.498; typical miss of the close 13.5 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.123 (body 0.081, range 0.165); 'price stays where it was' would score 0.135; colour right 0.498; typical miss of the close 13.3 bp; chain ended on the right side 0.488 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.7; 2: 0.194 / 8.7; 3: 0.164 / 11.0; 4: 0.128 / 11.7; 5: 0.116 / 12.4; 6: 0.121 / 13.9; 7: 0.104 / 14.6; 8: 0.100 / 16.1; 9: 0.090 / 16.5; 10: 0.079 / 18.0; 11: 0.080 / 18.1; 12: 0.076 / 18.6; 13: 0.072 / 18.9; 14: 0.066 / 19.8; 15: 0.063 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 205303, probability skill vs chance 0.2344, widened contest next: False
  - now: threshold 0.8453, hit rate recent 0.9064 / long run 0.9341
    - 6h: 11 calls (45 a day), hit rate 0.727, chance 0.283, naive rule 0.500, lift 2.57x
    - 24h: 46 calls (46 a day), hit rate 0.913, chance 0.294, naive rule 0.504, lift 3.10x
    - 7d: 393 calls (56 a day), hit rate 0.931, chance 0.315, naive rule 0.551, lift 2.96x
    - 30d: 1928 calls (64 a day), hit rate 0.934, chance 0.303, naive rule 0.524, lift 3.08x
  - next: threshold 0.5644, hit rate recent 0.6206 / long run 0.6204
    - 6h: 29 calls (118 a day), hit rate 0.552, chance 0.283, lift 1.95x
    - 24h: 102 calls (102 a day), hit rate 0.627, chance 0.294, lift 2.13x
    - 7d: 775 calls (111 a day), hit rate 0.627, chance 0.315, lift 1.99x
    - 30d: 3192 calls (106 a day), hit rate 0.619, chance 0.303, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 565, 0.515; 0.35: 537, 0.540; 0.40: 509, 0.562; 0.45: 459, 0.608; 0.50: 398, 0.662; 0.55: 347, 0.715; 0.60: 298, 0.761; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 145, 0.876; 0.80: 99, 0.912; 0.85: 47, 0.946; 0.90: 2, 0.938
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 606, 0.440; 0.35: 511, 0.482; 0.40: 417, 0.521; 0.45: 334, 0.555; 0.50: 242, 0.577; 0.55: 120, 0.612; 0.60: 28, 0.629; 0.65: 4, 0.698
- **K=5**: model 1797552000, labels learned 205301, probability skill vs chance 0.2211, widened contest next: False
  - now: threshold 0.6975, hit rate recent 0.8 / long run 0.8272
    - 6h: 15 calls (61 a day), hit rate 0.733, chance 0.195, naive rule 0.449, lift 3.75x
    - 24h: 49 calls (49 a day), hit rate 0.816, chance 0.190, naive rule 0.422, lift 4.30x
    - 7d: 402 calls (57 a day), hit rate 0.818, chance 0.206, naive rule 0.474, lift 3.98x
    - 30d: 1706 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.438, lift 4.27x
  - next: threshold 0.4447, hit rate recent 0.4848 / long run 0.4742
    - 6h: 36 calls (147 a day), hit rate 0.472, chance 0.195, lift 2.42x
    - 24h: 111 calls (112 a day), hit rate 0.505, chance 0.190, lift 2.66x
    - 7d: 956 calls (137 a day), hit rate 0.477, chance 0.206, lift 2.32x
    - 30d: 2678 calls (89 a day), hit rate 0.481, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.436; 0.35: 380, 0.474; 0.40: 314, 0.535; 0.45: 252, 0.595; 0.50: 194, 0.650; 0.55: 146, 0.704; 0.60: 114, 0.744; 0.65: 85, 0.781; 0.70: 56, 0.832; 0.75: 24, 0.863; 0.80: 1, 0.930
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 352, 0.400; 0.35: 266, 0.437; 0.40: 172, 0.470; 0.45: 76, 0.500; 0.50: 20, 0.540; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 205298, probability skill vs chance 0.2132, widened contest next: True
  - now: threshold 0.5648, hit rate recent 0.6754 / long run 0.7251
    - 6h: 17 calls (70 a day), hit rate 0.588, chance 0.116, naive rule 0.370, lift 5.08x
    - 24h: 47 calls (47 a day), hit rate 0.638, chance 0.117, naive rule 0.352, lift 5.43x
    - 7d: 321 calls (46 a day), hit rate 0.751, chance 0.135, naive rule 0.416, lift 5.57x
    - 30d: 1582 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.375, lift 5.68x
  - next: threshold 0.3774, hit rate recent 0.4329 / long run 0.4175
    - 6h: 14 calls (58 a day), hit rate 0.429, chance 0.116, lift 3.70x
    - 24h: 61 calls (61 a day), hit rate 0.459, chance 0.117, lift 3.91x
    - 7d: 365 calls (52 a day), hit rate 0.441, chance 0.135, lift 3.27x
    - 30d: 2062 calls (69 a day), hit rate 0.405, chance 0.127, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.414; 0.35: 225, 0.470; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.633; 0.55: 69, 0.679; 0.60: 48, 0.729; 0.65: 28, 0.766; 0.70: 11, 0.788; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.361; 0.35: 97, 0.396; 0.40: 35, 0.415; 0.45: 9, 0.470; 0.50: 2, 0.545
- **K=13**: model 1796515200, labels learned 205293, probability skill vs chance 0.1988, widened contest next: False
  - now: threshold 0.4438, hit rate recent 0.5721 / long run 0.5951
    - 6h: 15 calls (63 a day), hit rate 0.400, chance 0.074, naive rule 0.341, lift 5.41x
    - 24h: 50 calls (51 a day), hit rate 0.540, chance 0.074, naive rule 0.304, lift 7.26x
    - 7d: 336 calls (48 a day), hit rate 0.610, chance 0.091, naive rule 0.385, lift 6.70x
    - 30d: 1522 calls (51 a day), hit rate 0.590, chance 0.083, naive rule 0.328, lift 7.15x
  - next: threshold 0.2954, hit rate recent 0.3449 / long run 0.3269
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.074, lift 6.76x
    - 24h: 54 calls (55 a day), hit rate 0.333, chance 0.074, lift 4.48x
    - 7d: 359 calls (51 a day), hit rate 0.345, chance 0.091, lift 3.79x
    - 30d: 1691 calls (56 a day), hit rate 0.320, chance 0.083, lift 3.88x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.403; 0.35: 114, 0.470; 0.40: 80, 0.523; 0.45: 59, 0.567; 0.50: 42, 0.605; 0.55: 26, 0.643; 0.60: 12, 0.668; 0.65: 3, 0.696; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.316; 0.35: 22, 0.351; 0.40: 5, 0.375; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 19.070 | 0.26% | 0.917 | 0.483 | 0.253 | 0.433 | 0.125 |
| 6h | 24.348 | 2.25% | 0.894 | 0.483 | 0.250 | 0.510 | 0.440 |
| 24h | 24.850 | 4.47% | 0.903 | 0.501 | 0.249 | 0.524 | 0.578 |
| 7d | 22.555 | 3.25% | 0.900 | 0.500 | 0.250 | 0.514 | 0.510 |
| 30d | 24.614 | 3.70% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.119 | 19.087 | 18.956 | 18.981 | 19.218 | 19.069 | 19.150 | 19.169 | 19.058 | 19.070 |
| 6h | 24.908 | 24.400 | 24.592 | 24.291 | 24.948 | 24.712 | 24.346 | 24.304 | 24.295 | 24.348 |
| 24h | 26.012 | 24.951 | 25.249 | 24.917 | 25.413 | 25.261 | 24.888 | 24.836 | 24.841 | 24.850 |
| 7d | 23.314 | 22.829 | 22.853 | 22.601 | 23.283 | 22.888 | 22.558 | 22.462 | 22.518 | 22.555 |
| 30d | 25.560 | 24.885 | 24.860 | 24.653 | 25.255 | 25.128 | 24.600 | 24.548 | 24.570 | 24.614 |

## Next candle

- candle starting 2026-12-23 17:49 UTC, last close 1514.1
- P(up) 0.4688, return quantiles (bp): {'05': -10.64, '10': -7.941, '25': -4.533, '40': -1.946, '50': -0.467, '60': 1.065, '75': 4.293, '90': 9.454, '95': 13.407}
- changepoint probability 0.0438, regime age 95.0 min
- agent weights: empirical 0.006, ewma 0.148, garch 0.051, har 0.229, bocpd 0.014, hmm 0.039, online_qr 0.224, lgbm 0.288

## Learning log

- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- HMM volatility states (sd, bp per minute): [5.19, 11.24, 45.25], current probabilities: [0.277, 0.715, 0.008]
- live generator: {'versions': 60, 'latest_effective': '2026-12-23 18:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.402, 'l_abs': 0.676, 'l_hi': 0.729, 'l_lo': 0.658, 'b05': 0.772, 'b25': 0.711, 'b75': 0.67, 'b95': 0.746}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.6]], 'cone_width': [1.714, 2.419, 2.972, 4.148, 6.025, 6.787, 6.846, 7.573, 7.84, 9.669, 8.452, 6.797, 7.356, 8.101]}
- calibration offsets (in sigma): {'05': 0.114, '10': 0.118, '25': 0.02, '40': 0.012, '50': 0.0, '60': -0.012, '75': -0.0, '90': 0.002, '95': 0.016}
