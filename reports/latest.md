# ETH-USD 60s candle generator - report

- generated: 2026-12-26 01:14 UTC
- last closed candle: 2026-12-26 01:14 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.479 (664) [0.453, 0.503] | 0.496 (2869) [0.484, 0.508] | 0.509 (11022) [0.501, 0.518] | 0.509 (8050) [0.499, 0.519] | 0.500 (4) | 0.500 | flat -0.023 (noise 0.027) |
| colour_clear | 0.549 (774) | 0.533 (5152) [0.523, 0.542] | 0.543 (23026) [0.537, 0.549] | 0.531 (89931) [0.527, 0.535] | 0.544 (65693) [0.540, 0.547] | 0.537 (41) | 0.500 | flat -0.015 (noise 0.010) |
| colour_confident | 0.586 (152) | 0.603 (928) [0.581, 0.628] | 0.582 (4099) [0.569, 0.595] | 0.583 (12170) [0.576, 0.591] | 0.583 (12170) [0.576, 0.591] | 0.529 (17) | 0.500 | flat +0.007 (noise 0.022) |
| colour_next | 0.534 (1432) | 0.529 (9911) [0.525, 0.533] | 0.531 (42902) [0.528, 0.535] | 0.523 (164428) [0.520, 0.525] | 0.531 (120079) [0.528, 0.533] | 0.575 (73) | 0.500 | flat -0.007 (noise 0.007) |
| colour_path | 0.497 (20048) | 0.501 (138677) [0.498, 0.503] | 0.502 (600551) [0.500, 0.503] | 0.501 (2301915) [0.501, 0.502] | 0.502 (1681029) [0.501, 0.502] | 0.464 (1022) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.660 (50) | 0.642 (190) [0.593, 0.702] | 0.607 (1026) [0.582, 0.632] | 0.613 (3192) [0.599, 0.627] | 0.613 (3192) [0.599, 0.627] | 0.600 (5) | 0.500 | flat +0.027 (noise 0.044) |
| reversal_k13_next | 0.309 (42) | 0.348 (328) [0.302, 0.396] | 0.320 (1654) [0.300, 0.341] | 0.318 (7224) [0.310, 0.327] | 0.326 (5119) [0.316, 0.336] | 0.000 (1) | 0.079 | flat +0.007 (noise 0.037) |
| reversal_k13_now | 0.525 (59) | 0.582 (383) [0.535, 0.638] | 0.578 (1555) [0.556, 0.601] | 0.577 (5931) [0.566, 0.588] | 0.576 (4459) [0.563, 0.589] | 0.333 (3) | 0.079 | flat -0.034 (noise 0.036) |
| reversal_k3_next | 0.698 (53) | 0.651 (716) [0.627, 0.676] | 0.627 (3048) [0.614, 0.640] | 0.600 (10536) [0.593, 0.607] | 0.604 (8096) [0.596, 0.613] | 1.000 (1) | 0.297 | flat +0.044 (noise 0.026) |
| reversal_k3_now | 0.940 (83) | 0.941 (442) [0.925, 0.955] | 0.938 (1955) [0.928, 0.946] | 0.935 (6835) [0.931, 0.940] | 0.933 (5072) [0.928, 0.939] | 1.000 (5) | 0.296 | flat -0.000 (noise 0.016) |
| reversal_k5_next | 0.474 (57) | 0.485 (850) [0.456, 0.527] | 0.485 (2667) [0.469, 0.502] | 0.486 (8928) [0.477, 0.495] | 0.483 (6938) [0.473, 0.494] | 0.500 (2) | 0.190 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.850 (60) | 0.845 (413) [0.820, 0.869] | 0.834 (1683) [0.816, 0.851] | 0.821 (6361) [0.812, 0.829] | 0.815 (4750) [0.805, 0.824] | 0.800 (5) | 0.190 | flat -0.011 (noise 0.026) |
| reversal_k8_next | 0.372 (51) | 0.430 (356) [0.404, 0.457] | 0.407 (2001) [0.391, 0.424] | 0.400 (8624) [0.392, 0.409] | 0.402 (6518) [0.393, 0.412] | 0.667 (3) | 0.122 | flat +0.007 (noise 0.034) |
| reversal_k8_now | 0.710 (62) | 0.742 (368) [0.691, 0.797] | 0.720 (1584) [0.699, 0.740] | 0.701 (6093) [0.691, 0.712] | 0.697 (4506) [0.685, 0.709] | 0.667 (3) | 0.123 | flat -0.004 (noise 0.035) |
| overall | 0.503 (22043) | 0.505 (153108) [0.503, 0.508] | 0.506 (662469) [0.505, 0.508] | 0.505 (2537897) [0.504, 0.505] | 0.506 (1854616) [0.505, 0.506] | 0.476 (1122) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07308, 0.1039] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5291, 'levels': [{'threshold': 0.07308, 'calls_per_day': 142.8, 'win_rate': 0.5886}, {'threshold': 0.1039, 'calls_per_day': 35.7, 'win_rate': 0.6181}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5317}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14903 | 0.374 | 0.533 (14704) | 0.569 (1787) | 0.776 (2545) |
| volatility: normal | 14901 | 0.383 | 0.529 (14845) | 0.610 (1381) | 0.789 (2365) |
| volatility: wild | 14901 | 0.388 | 0.533 (14860) | 0.568 (1116) | 0.770 (2122) |
| session: Asia 00-08 | 14954 | 0.381 | 0.527 (14893) | 0.582 (1490) | 0.784 (2348) |
| session: Europe 08-13 | 9300 | 0.383 | 0.541 (9260) | 0.599 (923) | 0.769 (1511) |
| session: US 13-21 | 14871 | 0.384 | 0.534 (14693) | 0.587 (1361) | 0.776 (2361) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5563) | 0.537 (510) | 0.791 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.388 | 0.363 | 0.309 | 0.309 | 0.559 | 0.307 | 0.469 | 1.087 |
| 6h | 360 | 0.377 | 0.369 | 0.289 | 0.295 | 0.553 | 0.280 | 0.474 | 1.246 |
| 24h | 1440 | 0.382 | 0.372 | 0.280 | 0.310 | 0.542 | 0.276 | 0.489 | 1.229 |
| 7d | 10080 | 0.372 | 0.367 | 0.291 | 0.324 | 0.529 | 0.259 | 0.485 | 1.235 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.332 | 0.532 | 0.265 | 0.498 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.388 / 0.559 / 0.917; 2: 0.320 / 0.407 / 0.883; 3: 0.365 / 0.508 / 0.867; 4: 0.346 / 0.441 / 0.850; 5: 0.388 / 0.576 / 0.817; 6: 0.357 / 0.525 / 0.867; 7: 0.357 / 0.441 / 0.867; 8: 0.355 / 0.475 / 0.883; 9: 0.373 / 0.525 / 0.883; 10: 0.375 / 0.475 / 0.867; 11: 0.356 / 0.475 / 0.817; 12: 0.354 / 0.492 / 0.783; 13: 0.338 / 0.424 / 0.800; 14: 0.318 / 0.339 / 0.833; 15: 0.341 / 0.407 / 0.717
- 6h: 1: 0.377 / 0.553 / 0.897; 2: 0.340 / 0.430 / 0.881; 3: 0.361 / 0.534 / 0.858; 4: 0.346 / 0.453 / 0.858; 5: 0.363 / 0.520 / 0.858; 6: 0.355 / 0.522 / 0.856; 7: 0.351 / 0.503 / 0.853; 8: 0.360 / 0.539 / 0.864; 9: 0.338 / 0.439 / 0.869; 10: 0.348 / 0.503 / 0.864; 11: 0.347 / 0.494 / 0.850; 12: 0.338 / 0.478 / 0.842; 13: 0.352 / 0.500 / 0.828; 14: 0.337 / 0.453 / 0.839; 15: 0.341 / 0.455 / 0.794
- 24h: 1: 0.382 / 0.542 / 0.897; 2: 0.359 / 0.479 / 0.900; 3: 0.367 / 0.519 / 0.899; 4: 0.356 / 0.477 / 0.896; 5: 0.366 / 0.507 / 0.896; 6: 0.366 / 0.515 / 0.897; 7: 0.358 / 0.500 / 0.899; 8: 0.360 / 0.508 / 0.899; 9: 0.352 / 0.472 / 0.905; 10: 0.356 / 0.500 / 0.901; 11: 0.356 / 0.484 / 0.898; 12: 0.355 / 0.488 / 0.896; 13: 0.361 / 0.506 / 0.892; 14: 0.356 / 0.495 / 0.891; 15: 0.361 / 0.505 / 0.884
- 7d: 1: 0.372 / 0.529 / 0.889; 2: 0.356 / 0.486 / 0.899; 3: 0.361 / 0.508 / 0.898; 4: 0.356 / 0.491 / 0.898; 5: 0.360 / 0.505 / 0.898; 6: 0.360 / 0.507 / 0.914; 7: 0.358 / 0.507 / 0.899; 8: 0.357 / 0.502 / 0.899; 9: 0.357 / 0.505 / 0.914; 10: 0.354 / 0.494 / 0.899; 11: 0.355 / 0.495 / 0.898; 12: 0.355 / 0.503 / 0.899; 13: 0.355 / 0.502 / 0.898; 14: 0.357 / 0.505 / 0.898; 15: 0.355 / 0.497 / 0.897
- 30d: 1: 0.381 / 0.532 / 0.895; 2: 0.367 / 0.495 / 0.900; 3: 0.369 / 0.506 / 0.899; 4: 0.366 / 0.498 / 0.900; 5: 0.368 / 0.502 / 0.899; 6: 0.366 / 0.499 / 0.900; 7: 0.366 / 0.503 / 0.900; 8: 0.365 / 0.502 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.504 / 0.899; 12: 0.364 / 0.502 / 0.899; 13: 0.364 / 0.505 / 0.899; 14: 0.363 / 0.502 / 0.900; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.112 (body 0.069, range 0.155); 'price stays where it was' would score 0.112; colour right 0.492; typical miss of the close 10.7 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.125 (body 0.085, range 0.166); 'price stays where it was' would score 0.114; colour right 0.475; typical miss of the close 9.4 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.126 (body 0.084, range 0.168); 'price stays where it was' would score 0.121; colour right 0.496; typical miss of the close 11.3 bp; chain ended on the right side 0.542 of 96 chains; n=1440
- 7d: match 0.120 (body 0.080, range 0.161); 'price stays where it was' would score 0.130; colour right 0.499; typical miss of the close 12.7 bp; chain ended on the right side 0.480 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.134; colour right 0.502; typical miss of the close 14.2 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.8; 2: 0.193 / 8.5; 3: 0.163 / 10.6; 4: 0.129 / 11.4; 5: 0.118 / 12.1; 6: 0.122 / 13.7; 7: 0.104 / 14.2; 8: 0.099 / 16.1; 9: 0.090 / 16.4; 10: 0.078 / 17.8; 11: 0.078 / 17.9; 12: 0.074 / 18.5; 13: 0.070 / 18.9; 14: 0.064 / 19.4; 15: 0.062 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 208628, probability skill vs chance 0.2413, widened contest next: False
  - now: threshold 0.8227, hit rate recent 0.9384 / long run 0.9384
    - 6h: 13 calls (53 a day), hit rate 1.000, chance 0.294, naive rule 0.529, lift 3.40x
    - 24h: 81 calls (81 a day), hit rate 0.938, chance 0.307, naive rule 0.544, lift 3.06x
    - 7d: 445 calls (64 a day), hit rate 0.942, chance 0.316, naive rule 0.557, lift 2.98x
    - 30d: 1959 calls (65 a day), hit rate 0.938, chance 0.304, naive rule 0.527, lift 3.09x
  - next: threshold 0.5885, hit rate recent 0.7023 / long run 0.6409
    - 6h: 6 calls (24 a day), hit rate 1.000, chance 0.294, lift 3.40x
    - 24h: 51 calls (51 a day), hit rate 0.706, chance 0.307, lift 2.30x
    - 7d: 716 calls (102 a day), hit rate 0.651, chance 0.316, lift 2.06x
    - 30d: 3040 calls (101 a day), hit rate 0.628, chance 0.304, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.541; 0.40: 508, 0.564; 0.45: 458, 0.609; 0.50: 397, 0.664; 0.55: 345, 0.719; 0.60: 297, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 144, 0.880; 0.80: 99, 0.919; 0.85: 48, 0.947; 0.90: 2, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.441; 0.35: 513, 0.483; 0.40: 420, 0.520; 0.45: 337, 0.555; 0.50: 247, 0.578; 0.55: 125, 0.614; 0.60: 30, 0.636; 0.65: 4, 0.703
- **K=5**: model 1797552000, labels learned 208626, probability skill vs chance 0.2405, widened contest next: False
  - now: threshold 0.7019, hit rate recent 0.8526 / long run 0.8363
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.180, naive rule 0.470, lift 4.63x
    - 24h: 61 calls (61 a day), hit rate 0.852, chance 0.199, naive rule 0.489, lift 4.29x
    - 7d: 414 calls (59 a day), hit rate 0.845, chance 0.209, naive rule 0.489, lift 4.05x
    - 30d: 1687 calls (56 a day), hit rate 0.833, chance 0.195, naive rule 0.443, lift 4.28x
  - next: threshold 0.4737, hit rate recent 0.5315 / long run 0.4891
    - 6h: 10 calls (41 a day), hit rate 0.500, chance 0.180, lift 2.78x
    - 24h: 54 calls (54 a day), hit rate 0.481, chance 0.199, lift 2.43x
    - 7d: 851 calls (122 a day), hit rate 0.485, chance 0.209, lift 2.32x
    - 30d: 2666 calls (89 a day), hit rate 0.485, chance 0.195, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.440; 0.35: 377, 0.479; 0.40: 312, 0.540; 0.45: 251, 0.600; 0.50: 195, 0.653; 0.55: 146, 0.706; 0.60: 114, 0.747; 0.65: 84, 0.784; 0.70: 55, 0.838; 0.75: 24, 0.866; 0.80: 1, 0.974
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 354, 0.402; 0.35: 267, 0.440; 0.40: 174, 0.475; 0.45: 78, 0.500; 0.50: 21, 0.549; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 208623, probability skill vs chance 0.2204, widened contest next: False
  - now: threshold 0.5725, hit rate recent 0.7173 / long run 0.7241
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.100, naive rule 0.340, lift 7.50x
    - 24h: 60 calls (60 a day), hit rate 0.700, chance 0.125, naive rule 0.408, lift 5.61x
    - 7d: 367 calls (52 a day), hit rate 0.741, chance 0.136, naive rule 0.429, lift 5.44x
    - 30d: 1586 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.379, lift 5.67x
  - next: threshold 0.3787, hit rate recent 0.4298 / long run 0.4197
    - 6h: 12 calls (49 a day), hit rate 0.500, chance 0.100, lift 5.00x
    - 24h: 50 calls (50 a day), hit rate 0.400, chance 0.125, lift 3.20x
    - 7d: 358 calls (51 a day), hit rate 0.433, chance 0.136, lift 3.18x
    - 30d: 1996 calls (67 a day), hit rate 0.408, chance 0.127, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.418; 0.35: 224, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.634; 0.55: 69, 0.681; 0.60: 48, 0.727; 0.65: 28, 0.762; 0.70: 11, 0.786; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.361; 0.35: 96, 0.393; 0.40: 34, 0.417; 0.45: 9, 0.471; 0.50: 1, 0.487
- **K=13**: model 1798156800, labels learned 208618, probability skill vs chance 0.1805, widened contest next: True
  - now: threshold 0.4557, hit rate recent 0.5284 / long run 0.5791
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.080, naive rule 0.316, lift 7.53x
    - 24h: 57 calls (58 a day), hit rate 0.509, chance 0.082, naive rule 0.364, lift 6.22x
    - 7d: 382 calls (55 a day), hit rate 0.576, chance 0.089, naive rule 0.392, lift 6.46x
    - 30d: 1556 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.329, lift 7.04x
  - next: threshold 0.3114, hit rate recent 0.3535 / long run 0.3343
    - 6h: 11 calls (46 a day), hit rate 0.364, chance 0.080, lift 4.56x
    - 24h: 40 calls (40 a day), hit rate 0.325, chance 0.082, lift 3.98x
    - 7d: 325 calls (46 a day), hit rate 0.345, chance 0.089, lift 3.87x
    - 30d: 1650 calls (55 a day), hit rate 0.320, chance 0.082, lift 3.91x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.400; 0.35: 114, 0.467; 0.40: 81, 0.517; 0.45: 60, 0.559; 0.50: 42, 0.594; 0.55: 27, 0.632; 0.60: 13, 0.649; 0.65: 3, 0.659; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.315; 0.35: 22, 0.353; 0.40: 5, 0.367; 0.45: 1, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.228 | 1.62% | 0.917 | 0.417 | 0.252 | 0.441 | 0.253 |
| 6h | 16.989 | 3.36% | 0.911 | 0.478 | 0.249 | 0.514 | 0.439 |
| 24h | 18.189 | 2.74% | 0.906 | 0.496 | 0.250 | 0.511 | 0.448 |
| 7d | 20.604 | 3.31% | 0.901 | 0.500 | 0.250 | 0.512 | 0.490 |
| 30d | 24.170 | 3.67% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.479 | 15.355 | 15.382 | 15.277 | 15.626 | 15.506 | 15.216 | 15.059 | 15.189 | 15.228 |
| 6h | 17.579 | 17.333 | 17.119 | 16.977 | 17.784 | 17.368 | 16.992 | 17.006 | 16.964 | 16.989 |
| 24h | 18.701 | 18.399 | 18.323 | 18.220 | 18.699 | 18.447 | 18.148 | 18.159 | 18.159 | 18.189 |
| 7d | 21.309 | 20.845 | 20.902 | 20.650 | 21.260 | 20.937 | 20.581 | 20.521 | 20.569 | 20.604 |
| 30d | 25.090 | 24.440 | 24.419 | 24.206 | 24.806 | 24.671 | 24.157 | 24.108 | 24.127 | 24.170 |

## Next candle

- candle starting 2026-12-26 01:14 UTC, last close 1584.81
- P(up) 0.5146, return quantiles (bp): {'05': -7.464, '10': -5.755, '25': -3.298, '40': -1.017, '50': 0.17, '60': 1.162, '75': 3.142, '90': 5.822, '95': 8.145}
- changepoint probability 0.0519, regime age 103.9 min
- agent weights: empirical 0.011, ewma 0.049, garch 0.107, har 0.225, bocpd 0.007, hmm 0.039, online_qr 0.288, lgbm 0.274

## Learning log

- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.44, 11.8, 31.35], current probabilities: [0.965, 0.033, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-26 01:25 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.461, 'l_abs': 0.711, 'l_hi': 0.79, 'l_lo': 0.758, 'b05': 0.729, 'b25': 0.699, 'b75': 0.72, 'b95': 0.778}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.63, 2.167, 2.558, 3.104, 3.34, 3.615, 3.646, 3.723, 4.093, 4.85, 5.283, 5.734, 5.729, 7.554]}
- calibration offsets (in sigma): {'05': 0.0965, '10': 0.043, '25': -0.0375, '40': 0.002, '50': 0.015, '60': -0.012, '75': -0.0125, '90': -0.093, '95': -0.0665}
