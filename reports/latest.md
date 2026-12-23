# ETH-USD 60s candle generator - report

- generated: 2026-12-23 03:42 UTC
- last closed candle: 2026-12-23 03:42 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.498 (664) [0.481, 0.514] | 0.497 (2869) [0.486, 0.509] | 0.510 (10734) [0.503, 0.519] | 0.510 (7762) [0.500, 0.520] | 0.571 (14) | 0.500 | flat +0.011 (noise 0.027) |
| colour_clear | 0.534 (789) | 0.544 (5207) [0.536, 0.552] | 0.546 (23124) [0.541, 0.551] | 0.531 (87658) [0.527, 0.535] | 0.544 (63420) [0.541, 0.548] | 0.467 (105) | 0.500 | flat -0.002 (noise 0.010) |
| colour_confident | 0.568 (148) | 0.598 (926) [0.585, 0.615] | 0.577 (4216) [0.566, 0.589] | 0.583 (11718) [0.576, 0.591] | 0.583 (11718) [0.576, 0.591] | 0.607 (28) | 0.500 | flat +0.006 (noise 0.023) |
| colour_next | 0.524 (1432) | 0.531 (9907) [0.526, 0.537] | 0.532 (42901) [0.529, 0.537] | 0.522 (160125) [0.519, 0.525] | 0.531 (115776) [0.528, 0.533] | 0.513 (222) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.496 (20048) | 0.500 (138621) [0.497, 0.502] | 0.502 (600537) [0.500, 0.503] | 0.501 (2241673) [0.501, 0.502] | 0.502 (1620787) [0.501, 0.502] | 0.494 (3108) | 0.500 | flat -0.004 (noise 0.003) |
| colour_strong | 0.579 (19) | 0.582 (208) [0.548, 0.613] | 0.588 (1101) [0.563, 0.613] | 0.612 (3094) [0.597, 0.625] | 0.612 (3094) [0.597, 0.625] | 0.500 (4) | 0.500 | flat -0.046 (noise 0.045) |
| reversal_k13_next | 0.242 (62) | 0.341 (355) [0.295, 0.389] | 0.317 (1689) [0.298, 0.337] | 0.317 (7087) [0.308, 0.326] | 0.324 (4982) [0.315, 0.335] | 0.400 (5) | 0.079 | flat +0.024 (noise 0.035) |
| reversal_k13_now | 0.500 (60) | 0.605 (337) [0.560, 0.653] | 0.590 (1520) [0.565, 0.613] | 0.578 (5748) [0.567, 0.589] | 0.577 (4276) [0.564, 0.591] | 0.714 (7) | 0.079 | flat -0.017 (noise 0.037) |
| reversal_k3_next | 0.593 (118) | 0.624 (771) [0.603, 0.646] | 0.615 (3228) [0.602, 0.630] | 0.598 (10289) [0.591, 0.606] | 0.602 (7849) [0.593, 0.610] | 0.500 (12) | 0.297 | flat +0.019 (noise 0.025) |
| reversal_k3_now | 0.887 (62) | 0.931 (405) [0.911, 0.950] | 0.935 (1925) [0.925, 0.945] | 0.935 (6617) [0.930, 0.940] | 0.933 (4854) [0.927, 0.938] | 1.000 (7) | 0.296 | flat -0.015 (noise 0.016) |
| reversal_k5_next | 0.431 (137) | 0.479 (929) [0.454, 0.508] | 0.480 (2626) [0.465, 0.497] | 0.485 (8697) [0.475, 0.494] | 0.482 (6707) [0.471, 0.493] | 0.385 (13) | 0.189 | flat +0.004 (noise 0.026) |
| reversal_k5_now | 0.772 (57) | 0.827 (398) [0.792, 0.859] | 0.828 (1708) [0.810, 0.845] | 0.820 (6185) [0.811, 0.829] | 0.814 (4574) [0.803, 0.823] | 1.000 (7) | 0.189 | flat -0.023 (noise 0.029) |
| reversal_k8_next | 0.406 (64) | 0.444 (363) [0.417, 0.474] | 0.403 (2075) [0.385, 0.423] | 0.400 (8461) [0.391, 0.408] | 0.401 (6355) [0.392, 0.412] | 0.375 (8) | 0.122 | flat +0.056 (noise 0.033) |
| reversal_k8_now | 0.604 (53) | 0.764 (318) [0.700, 0.822] | 0.719 (1586) [0.698, 0.742] | 0.701 (5915) [0.690, 0.712] | 0.696 (4328) [0.685, 0.709] | 0.667 (9) | 0.123 | flat +0.050 (noise 0.040) |
| overall | 0.499 (22189) | 0.504 (153068) [0.501, 0.507] | 0.506 (662664) [0.505, 0.508] | 0.505 (2471531) [0.504, 0.506] | 0.506 (1788250) [0.505, 0.507] | 0.497 (3412) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07361, 0.1095] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5309, 'levels': [{'threshold': 0.07361, 'calls_per_day': 144.7, 'win_rate': 0.5864}, {'threshold': 0.1095, 'calls_per_day': 35.5, 'win_rate': 0.585}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5322}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14951 | 0.375 | 0.533 (14751) | 0.570 (1918) | 0.774 (2573) |
| volatility: normal | 14951 | 0.383 | 0.530 (14895) | 0.595 (1450) | 0.787 (2348) |
| volatility: wild | 14951 | 0.389 | 0.534 (14912) | 0.571 (1148) | 0.776 (2079) |
| session: Asia 00-08 | 15102 | 0.382 | 0.529 (15039) | 0.573 (1559) | 0.786 (2308) |
| session: Europe 08-13 | 9300 | 0.383 | 0.538 (9262) | 0.588 (1001) | 0.773 (1519) |
| session: US 13-21 | 14871 | 0.385 | 0.536 (14696) | 0.595 (1386) | 0.770 (2343) |
| session: late 21-24 | 5580 | 0.376 | 0.521 (5561) | 0.532 (570) | 0.795 (830) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.396 | 0.394 | 0.305 | 0.305 | 0.600 | 0.274 | 0.519 | 1.639 |
| 6h | 360 | 0.373 | 0.377 | 0.302 | 0.349 | 0.511 | 0.247 | 0.500 | 1.335 |
| 24h | 1440 | 0.382 | 0.377 | 0.294 | 0.327 | 0.523 | 0.260 | 0.504 | 1.257 |
| 7d | 10080 | 0.377 | 0.373 | 0.296 | 0.331 | 0.531 | 0.265 | 0.489 | 1.220 |
| 30d | 43200 | 0.383 | 0.377 | 0.297 | 0.333 | 0.532 | 0.265 | 0.500 | 1.221 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.396 / 0.600 / 0.933; 2: 0.352 / 0.450 / 0.967; 3: 0.384 / 0.550 / 0.933; 4: 0.370 / 0.450 / 0.900; 5: 0.387 / 0.633 / 0.900; 6: 0.364 / 0.517 / 0.917; 7: 0.354 / 0.517 / 1.000; 8: 0.360 / 0.500 / 0.983; 9: 0.365 / 0.500 / 1.000; 10: 0.372 / 0.500 / 1.000; 11: 0.382 / 0.517 / 1.000; 12: 0.403 / 0.617 / 1.000; 13: 0.387 / 0.500 / 1.000; 14: 0.376 / 0.533 / 1.000; 15: 0.354 / 0.467 / 1.000
- 6h: 1: 0.373 / 0.511 / 0.894; 2: 0.374 / 0.528 / 0.961; 3: 0.369 / 0.489 / 0.942; 4: 0.375 / 0.500 / 0.908; 5: 0.372 / 0.511 / 0.911; 6: 0.369 / 0.494 / 0.906; 7: 0.359 / 0.475 / 0.925; 8: 0.367 / 0.492 / 0.917; 9: 0.365 / 0.508 / 0.914; 10: 0.364 / 0.478 / 0.903; 11: 0.365 / 0.514 / 0.911; 12: 0.364 / 0.492 / 0.919; 13: 0.367 / 0.467 / 0.894; 14: 0.363 / 0.497 / 0.894; 15: 0.370 / 0.500 / 0.903
- 24h: 1: 0.382 / 0.523 / 0.897; 2: 0.372 / 0.504 / 0.906; 3: 0.370 / 0.507 / 0.909; 4: 0.369 / 0.491 / 0.908; 5: 0.368 / 0.487 / 0.910; 6: 0.368 / 0.487 / 0.910; 7: 0.368 / 0.497 / 0.911; 8: 0.371 / 0.500 / 0.910; 9: 0.365 / 0.483 / 0.914; 10: 0.367 / 0.487 / 0.912; 11: 0.367 / 0.505 / 0.911; 12: 0.365 / 0.491 / 0.914; 13: 0.367 / 0.489 / 0.906; 14: 0.363 / 0.500 / 0.907; 15: 0.363 / 0.487 / 0.908
- 7d: 1: 0.377 / 0.531 / 0.893; 2: 0.364 / 0.500 / 0.919; 3: 0.364 / 0.501 / 0.905; 4: 0.360 / 0.490 / 0.898; 5: 0.363 / 0.499 / 0.927; 6: 0.361 / 0.494 / 0.955; 7: 0.361 / 0.502 / 0.902; 8: 0.361 / 0.502 / 0.901; 9: 0.360 / 0.503 / 0.954; 10: 0.361 / 0.501 / 0.896; 11: 0.359 / 0.497 / 0.902; 12: 0.360 / 0.505 / 0.895; 13: 0.360 / 0.502 / 0.900; 14: 0.358 / 0.498 / 0.929; 15: 0.360 / 0.497 / 0.932
- 30d: 1: 0.383 / 0.532 / 0.895; 2: 0.368 / 0.497 / 0.900; 3: 0.371 / 0.507 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.501 / 0.901; 6: 0.366 / 0.497 / 0.900; 7: 0.367 / 0.504 / 0.901; 8: 0.366 / 0.504 / 0.901; 9: 0.366 / 0.505 / 0.901; 10: 0.366 / 0.503 / 0.900; 11: 0.366 / 0.505 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.502 / 0.900; 14: 0.364 / 0.501 / 0.900; 15: 0.365 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.105 (body 0.070, range 0.140); 'price stays where it was' would score 0.049; colour right 0.517; typical miss of the close 18.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.115 (body 0.078, range 0.153); 'price stays where it was' would score 0.105; colour right 0.489; typical miss of the close 23.0 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.128; colour right 0.504; typical miss of the close 16.0 bp; chain ended on the right side 0.521 of 96 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.165); 'price stays where it was' would score 0.135; colour right 0.499; typical miss of the close 13.8 bp; chain ended on the right side 0.498 of 664 chains; n=10080
- 30d: match 0.122 (body 0.078, range 0.165); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.4 bp; chain ended on the right side 0.498 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.7; 2: 0.195 / 8.7; 3: 0.163 / 11.0; 4: 0.128 / 11.8; 5: 0.116 / 12.4; 6: 0.121 / 14.0; 7: 0.105 / 14.7; 8: 0.099 / 16.3; 9: 0.090 / 16.6; 10: 0.080 / 18.1; 11: 0.081 / 18.1; 12: 0.075 / 18.8; 13: 0.072 / 19.0; 14: 0.067 / 19.8; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 204456, probability skill vs chance 0.2385, widened contest next: False
  - now: threshold 0.8456, hit rate recent 0.9192 / long run 0.936
    - 6h: 10 calls (41 a day), hit rate 0.900, chance 0.276, naive rule 0.476, lift 3.26x
    - 24h: 53 calls (53 a day), hit rate 0.887, chance 0.289, naive rule 0.499, lift 3.07x
    - 7d: 404 calls (58 a day), hit rate 0.936, chance 0.315, naive rule 0.551, lift 2.97x
    - 30d: 1925 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.525, lift 3.08x
  - next: threshold 0.5646, hit rate recent 0.5875 / long run 0.6163
    - 6h: 19 calls (77 a day), hit rate 0.579, chance 0.276, lift 2.10x
    - 24h: 117 calls (117 a day), hit rate 0.581, chance 0.289, lift 2.01x
    - 7d: 768 calls (110 a day), hit rate 0.622, chance 0.315, lift 1.98x
    - 30d: 3215 calls (107 a day), hit rate 0.615, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.541; 0.40: 508, 0.563; 0.45: 458, 0.609; 0.50: 398, 0.663; 0.55: 347, 0.715; 0.60: 298, 0.760; 0.65: 246, 0.800; 0.70: 193, 0.839; 0.75: 145, 0.876; 0.80: 99, 0.913; 0.85: 46, 0.947; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 605, 0.441; 0.35: 510, 0.483; 0.40: 415, 0.522; 0.45: 332, 0.555; 0.50: 240, 0.575; 0.55: 118, 0.611; 0.60: 27, 0.625; 0.65: 3, 0.700
- **K=5**: model 1797552000, labels learned 204454, probability skill vs chance 0.2202, widened contest next: False
  - now: threshold 0.6973, hit rate recent 0.8253 / long run 0.8311
    - 6h: 10 calls (41 a day), hit rate 0.900, chance 0.176, naive rule 0.390, lift 5.12x
    - 24h: 53 calls (53 a day), hit rate 0.792, chance 0.189, naive rule 0.420, lift 4.20x
    - 7d: 401 calls (57 a day), hit rate 0.828, chance 0.205, naive rule 0.472, lift 4.04x
    - 30d: 1700 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.438, lift 4.27x
  - next: threshold 0.4522, hit rate recent 0.4592 / long run 0.4699
    - 6h: 17 calls (69 a day), hit rate 0.471, chance 0.176, lift 2.68x
    - 24h: 118 calls (119 a day), hit rate 0.458, chance 0.189, lift 2.42x
    - 7d: 923 calls (132 a day), hit rate 0.475, chance 0.205, lift 2.31x
    - 30d: 2632 calls (88 a day), hit rate 0.479, chance 0.194, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.436; 0.35: 380, 0.474; 0.40: 313, 0.535; 0.45: 252, 0.595; 0.50: 194, 0.648; 0.55: 147, 0.702; 0.60: 115, 0.742; 0.65: 85, 0.780; 0.70: 55, 0.832; 0.75: 24, 0.861; 0.80: 2, 0.933
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 351, 0.400; 0.35: 265, 0.436; 0.40: 170, 0.468; 0.45: 75, 0.498; 0.50: 19, 0.539; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 204451, probability skill vs chance 0.2095, widened contest next: True
  - now: threshold 0.5661, hit rate recent 0.6894 / long run 0.7285
    - 6h: 13 calls (53 a day), hit rate 0.538, chance 0.103, naive rule 0.304, lift 5.24x
    - 24h: 52 calls (52 a day), hit rate 0.577, chance 0.112, naive rule 0.333, lift 5.14x
    - 7d: 321 calls (46 a day), hit rate 0.760, chance 0.135, naive rule 0.415, lift 5.63x
    - 30d: 1582 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.375, lift 5.68x
  - next: threshold 0.3777, hit rate recent 0.4255 / long run 0.4165
    - 6h: 12 calls (49 a day), hit rate 0.417, chance 0.103, lift 4.05x
    - 24h: 59 calls (59 a day), hit rate 0.390, chance 0.112, lift 3.47x
    - 7d: 356 calls (51 a day), hit rate 0.441, chance 0.135, lift 3.27x
    - 30d: 2068 calls (69 a day), hit rate 0.403, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 282, 0.414; 0.35: 226, 0.469; 0.40: 168, 0.534; 0.45: 122, 0.589; 0.50: 91, 0.633; 0.55: 69, 0.677; 0.60: 48, 0.729; 0.65: 28, 0.770; 0.70: 11, 0.787; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 175, 0.360; 0.35: 96, 0.394; 0.40: 35, 0.415; 0.45: 9, 0.477; 0.50: 2, 0.543
- **K=13**: model 1796515200, labels learned 204446, probability skill vs chance 0.1979, widened contest next: True
  - now: threshold 0.4446, hit rate recent 0.5805 / long run 0.5966
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.065, naive rule 0.245, lift 8.36x
    - 24h: 57 calls (58 a day), hit rate 0.509, chance 0.069, naive rule 0.271, lift 7.32x
    - 7d: 337 calls (48 a day), hit rate 0.605, chance 0.090, naive rule 0.375, lift 6.74x
    - 30d: 1516 calls (51 a day), hit rate 0.590, chance 0.083, naive rule 0.327, lift 7.15x
  - next: threshold 0.3132, hit rate recent 0.2904 / long run 0.3225
    - 6h: 9 calls (38 a day), hit rate 0.333, chance 0.065, lift 5.11x
    - 24h: 57 calls (58 a day), hit rate 0.263, chance 0.069, lift 3.79x
    - 7d: 350 calls (50 a day), hit rate 0.343, chance 0.090, lift 3.82x
    - 30d: 1685 calls (56 a day), hit rate 0.317, chance 0.083, lift 3.84x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.403; 0.35: 115, 0.468; 0.40: 80, 0.524; 0.45: 59, 0.567; 0.50: 41, 0.606; 0.55: 26, 0.644; 0.60: 12, 0.668; 0.65: 3, 0.683; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.311; 0.35: 22, 0.349; 0.40: 5, 0.376; 0.45: 1, 0.407

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 22.178 | 1.52% | 0.917 | 0.583 | 0.242 | 0.633 | 0.284 |
| 6h | 33.470 | 3.77% | 0.900 | 0.533 | 0.248 | 0.531 | 0.475 |
| 24h | 26.657 | 3.31% | 0.902 | 0.506 | 0.250 | 0.515 | 0.532 |
| 7d | 23.112 | 3.27% | 0.901 | 0.501 | 0.250 | 0.513 | 0.520 |
| 30d | 24.774 | 3.78% | 0.900 | 0.500 | 0.250 | 0.515 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 22.520 | 22.388 | 22.167 | 22.470 | 22.847 | 22.114 | 22.527 | 22.413 | 22.383 | 22.178 |
| 6h | 34.782 | 33.586 | 33.945 | 33.560 | 34.028 | 33.914 | 33.592 | 33.444 | 33.451 | 33.470 |
| 24h | 27.570 | 26.822 | 26.985 | 26.748 | 27.209 | 27.052 | 26.693 | 26.654 | 26.649 | 26.657 |
| 7d | 23.893 | 23.400 | 23.414 | 23.159 | 23.852 | 23.483 | 23.119 | 23.025 | 23.077 | 23.112 |
| 30d | 25.748 | 25.050 | 25.014 | 24.809 | 25.416 | 25.291 | 24.760 | 24.709 | 24.730 | 24.774 |

## Next candle

- candle starting 2026-12-23 03:42 UTC, last close 1515.83
- P(up) 0.4336, return quantiles (bp): {'05': -11.002, '10': -7.859, '25': -4.223, '40': -1.885, '50': -0.796, '60': 0.44, '75': 3.66, '90': 8.828, '95': 12.375}
- changepoint probability 0.0466, regime age 37.8 min
- agent weights: empirical 0.004, ewma 0.157, garch 0.049, har 0.186, bocpd 0.016, hmm 0.045, online_qr 0.232, lgbm 0.311

## Learning log

- 2026-12-21 00:00 UTC: {"garch": {"alpha": 0.196, "beta": 0.6149}, "hmm": {"sd_bp": [5.49, 12.16, 55.55], "stay": [0.969, 0.902, 0.369]}, "lgbm": {"challenger_loss": 0.21727, "champion_loss": 0.21718, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49919, "challengers": 1, "chance_loss": 0.65274, "widened": false, "champion_loss": 0.49356, "promoted": false}, "reversal_k5": {"challenger_loss": 0.41454, "challengers": 1, "chance_loss": 0.55631, "widened": false, "champion_loss": 0.4085, "promoted": false}, "reversal_k8": {"challenger_loss": 0.3321, "challengers": 1, "chance_loss": 0.46526, "widened": false, "champion_loss": 0.32972, "promoted": false}, "reversal_k13": {"challenger_loss": 0.25269, "challengers": 1, "chance_loss": 0.36646, "widened": false, "champion_loss": 0.25238, "promoted": false}}
- 2026-12-21 12:00 UTC: {"garch": {"alpha": 0.1929, "beta": 0.624}, "hmm": {"sd_bp": [5.39, 11.89, 54.6], "stay": [0.97, 0.913, 0.391]}}
- 2026-12-22 00:00 UTC: {"garch": {"alpha": 0.1961, "beta": 0.5944}, "hmm": {"sd_bp": [5.37, 12.05, 53.52], "stay": [0.969, 0.903, 0.372]}, "lgbm": {"challenger_loss": 0.23763, "champion_loss": 0.2378, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48261, "challengers": 1, "chance_loss": 0.61933, "widened": false, "champion_loss": 0.47854, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38336, "challengers": 3, "chance_loss": 0.50103, "widened": true, "champion_loss": 0.38257, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27602, "challengers": 1, "chance_loss": 0.37598, "widened": false, "champion_loss": 0.2756, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20021, "challengers": 1, "chance_loss": 0.28184, "widened": false, "champion_loss": 0.19799, "promoted": false}}
- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.32, 11.64, 50.42], current probabilities: [0.969, 0.03, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-23 03:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.429, 'l_abs': 0.719, 'l_hi': 0.74, 'l_lo': 0.668, 'b05': 0.792, 'b25': 0.716, 'b75': 0.702, 'b95': 0.771}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.6]], 'cone_width': [1.237, 1.678, 2.103, 2.218, 2.534, 2.743, 3.183, 3.316, 3.948, 4.233, 4.257, 5.757, 5.868, 5.848]}
- calibration offsets (in sigma): {'05': 0.0805, '10': 0.111, '25': 0.0225, '40': -0.036, '50': -0.075, '60': -0.114, '75': -0.0825, '90': -0.011, '95': 0.0295}
