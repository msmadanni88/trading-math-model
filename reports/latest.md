# ETH-USD 60s candle generator - report

- generated: 2026-12-25 08:32 UTC
- last closed candle: 2026-12-25 08:32 UTC (staleness 0.4 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.406 (96) | 0.477 (664) [0.452, 0.500] | 0.493 (2869) [0.480, 0.506] | 0.509 (10926) [0.501, 0.518] | 0.508 (7954) [0.499, 0.518] | 0.500 (34) | 0.500 | flat -0.014 (noise 0.027) |
| colour_clear | 0.514 (764) | 0.533 (5135) [0.524, 0.543] | 0.543 (23039) [0.537, 0.549] | 0.531 (89157) [0.526, 0.535] | 0.544 (64919) [0.540, 0.547] | 0.544 (298) | 0.500 | flat -0.012 (noise 0.010) |
| colour_confident | 0.556 (151) | 0.603 (936) [0.580, 0.628] | 0.582 (4115) [0.570, 0.594] | 0.583 (12018) [0.576, 0.591] | 0.583 (12018) [0.576, 0.591] | 0.593 (59) | 0.500 | flat +0.013 (noise 0.022) |
| colour_next | 0.522 (1436) | 0.530 (9912) [0.525, 0.535] | 0.531 (42904) [0.528, 0.535] | 0.523 (162996) [0.520, 0.525] | 0.531 (118647) [0.528, 0.533] | 0.524 (511) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.497 (20104) | 0.500 (138691) [0.496, 0.503] | 0.502 (600579) [0.500, 0.503] | 0.501 (2281867) [0.501, 0.502] | 0.502 (1660981) [0.501, 0.502] | 0.497 (7154) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.818 (22) | 0.617 (167) [0.556, 0.687] | 0.601 (1024) [0.575, 0.625] | 0.612 (3142) [0.598, 0.626] | 0.612 (3142) [0.598, 0.626] | 0.733 (15) | 0.500 | flat -0.005 (noise 0.047) |
| reversal_k13_next | 0.435 (46) | 0.369 (352) [0.319, 0.418] | 0.319 (1686) [0.300, 0.339] | 0.318 (7182) [0.310, 0.327] | 0.326 (5077) [0.316, 0.336] | 0.400 (15) | 0.079 | flat +0.057 (noise 0.036) |
| reversal_k13_now | 0.492 (67) | 0.590 (371) [0.541, 0.644] | 0.584 (1541) [0.560, 0.608] | 0.577 (5872) [0.567, 0.589] | 0.576 (4400) [0.564, 0.590] | 0.565 (23) | 0.079 | flat -0.038 (noise 0.036) |
| reversal_k3_next | 0.693 (88) | 0.637 (774) [0.612, 0.666] | 0.624 (3126) [0.611, 0.637] | 0.600 (10483) [0.593, 0.607] | 0.604 (8043) [0.595, 0.612] | 0.826 (23) | 0.297 | flat +0.028 (noise 0.025) |
| reversal_k3_now | 0.947 (75) | 0.941 (421) [0.924, 0.956] | 0.937 (1937) [0.927, 0.946] | 0.935 (6752) [0.931, 0.940] | 0.933 (4989) [0.928, 0.939] | 1.000 (33) | 0.296 | flat -0.005 (noise 0.016) |
| reversal_k5_next | 0.651 (63) | 0.490 (913) [0.462, 0.531] | 0.484 (2666) [0.468, 0.501] | 0.486 (8871) [0.477, 0.496] | 0.483 (6881) [0.473, 0.494] | 0.435 (23) | 0.189 | flat +0.003 (noise 0.029) |
| reversal_k5_now | 0.893 (56) | 0.833 (412) [0.801, 0.865] | 0.831 (1697) [0.812, 0.848] | 0.821 (6301) [0.812, 0.829] | 0.815 (4690) [0.805, 0.825] | 0.870 (23) | 0.189 | flat -0.035 (noise 0.025) |
| reversal_k8_next | 0.491 (53) | 0.453 (360) [0.422, 0.485] | 0.403 (2033) [0.386, 0.422] | 0.401 (8573) [0.392, 0.409] | 0.402 (6467) [0.393, 0.412] | 0.391 (23) | 0.122 | flat +0.058 (noise 0.034) |
| reversal_k8_now | 0.705 (61) | 0.742 (349) [0.687, 0.801] | 0.720 (1578) [0.699, 0.741] | 0.701 (6031) [0.690, 0.712] | 0.696 (4444) [0.685, 0.709] | 0.760 (25) | 0.123 | flat +0.005 (noise 0.038) |
| overall | 0.502 (22145) | 0.505 (153219) [0.502, 0.508] | 0.506 (662616) [0.505, 0.508] | 0.505 (2515854) [0.504, 0.505] | 0.506 (1832573) [0.505, 0.506] | 0.503 (7887) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07371, 0.1048] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5302, 'levels': [{'threshold': 0.07371, 'calls_per_day': 143.5, 'win_rate': 0.5935}, {'threshold': 0.1048, 'calls_per_day': 34.6, 'win_rate': 0.626}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42906, 'rate': 0.5311}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15048 | 0.374 | 0.533 (14849) | 0.567 (1818) | 0.775 (2600) |
| volatility: normal | 15047 | 0.383 | 0.529 (14993) | 0.606 (1404) | 0.795 (2366) |
| volatility: wild | 15048 | 0.389 | 0.532 (15009) | 0.568 (1140) | 0.773 (2154) |
| session: Asia 00-08 | 15360 | 0.381 | 0.528 (15299) | 0.582 (1531) | 0.783 (2416) |
| session: Europe 08-13 | 9332 | 0.383 | 0.538 (9295) | 0.590 (943) | 0.778 (1517) |
| session: US 13-21 | 14871 | 0.385 | 0.535 (14696) | 0.593 (1354) | 0.775 (2367) |
| session: late 21-24 | 5580 | 0.375 | 0.519 (5561) | 0.524 (534) | 0.796 (820) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.361 | 0.385 | 0.300 | 0.300 | 0.467 | 0.224 | 0.499 | 1.332 |
| 6h | 360 | 0.381 | 0.379 | 0.289 | 0.319 | 0.526 | 0.266 | 0.496 | 1.077 |
| 24h | 1440 | 0.374 | 0.372 | 0.284 | 0.323 | 0.522 | 0.257 | 0.492 | 1.241 |
| 7d | 10080 | 0.373 | 0.369 | 0.293 | 0.327 | 0.529 | 0.259 | 0.487 | 1.229 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.332 | 0.531 | 0.264 | 0.499 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.361 / 0.467 / 0.800; 2: 0.383 / 0.517 / 0.883; 3: 0.365 / 0.517 / 0.867; 4: 0.372 / 0.533 / 0.883; 5: 0.374 / 0.567 / 0.867; 6: 0.389 / 0.650 / 0.850; 7: 0.348 / 0.467 / 0.833; 8: 0.381 / 0.617 / 0.833; 9: 0.343 / 0.500 / 0.833; 10: 0.340 / 0.450 / 0.800; 11: 0.343 / 0.400 / 0.817; 12: 0.330 / 0.383 / 0.800; 13: 0.325 / 0.367 / 0.767; 14: 0.323 / 0.400 / 0.750; 15: 0.340 / 0.483 / 0.700
- 6h: 1: 0.381 / 0.526 / 0.878; 2: 0.363 / 0.499 / 0.903; 3: 0.376 / 0.532 / 0.919; 4: 0.354 / 0.471 / 0.917; 5: 0.371 / 0.532 / 0.931; 6: 0.379 / 0.554 / 0.914; 7: 0.351 / 0.482 / 0.928; 8: 0.362 / 0.515 / 0.925; 9: 0.367 / 0.524 / 0.936; 10: 0.352 / 0.476 / 0.933; 11: 0.354 / 0.462 / 0.939; 12: 0.356 / 0.482 / 0.942; 13: 0.358 / 0.462 / 0.922; 14: 0.361 / 0.513 / 0.906; 15: 0.362 / 0.504 / 0.903
- 24h: 1: 0.374 / 0.522 / 0.888; 2: 0.358 / 0.481 / 0.902; 3: 0.365 / 0.495 / 0.902; 4: 0.357 / 0.482 / 0.911; 5: 0.358 / 0.490 / 0.915; 6: 0.372 / 0.544 / 0.908; 7: 0.357 / 0.487 / 0.910; 8: 0.358 / 0.498 / 0.910; 9: 0.359 / 0.500 / 0.908; 10: 0.353 / 0.473 / 0.916; 11: 0.358 / 0.482 / 0.910; 12: 0.365 / 0.515 / 0.917; 13: 0.360 / 0.500 / 0.922; 14: 0.361 / 0.511 / 0.923; 15: 0.360 / 0.499 / 0.917
- 7d: 1: 0.373 / 0.529 / 0.889; 2: 0.358 / 0.488 / 0.899; 3: 0.362 / 0.507 / 0.900; 4: 0.357 / 0.495 / 0.899; 5: 0.361 / 0.506 / 0.899; 6: 0.360 / 0.505 / 0.925; 7: 0.359 / 0.504 / 0.898; 8: 0.357 / 0.499 / 0.899; 9: 0.359 / 0.507 / 0.925; 10: 0.355 / 0.493 / 0.899; 11: 0.356 / 0.495 / 0.899; 12: 0.356 / 0.504 / 0.899; 13: 0.356 / 0.500 / 0.899; 14: 0.358 / 0.505 / 0.902; 15: 0.356 / 0.496 / 0.904
- 30d: 1: 0.382 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.901; 3: 0.370 / 0.506 / 0.901; 4: 0.366 / 0.499 / 0.900; 5: 0.368 / 0.502 / 0.901; 6: 0.366 / 0.499 / 0.901; 7: 0.366 / 0.503 / 0.900; 8: 0.365 / 0.502 / 0.900; 9: 0.366 / 0.506 / 0.901; 10: 0.365 / 0.501 / 0.900; 11: 0.365 / 0.504 / 0.901; 12: 0.364 / 0.502 / 0.901; 13: 0.365 / 0.504 / 0.901; 14: 0.364 / 0.502 / 0.900; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.140 (body 0.104, range 0.177); 'price stays where it was' would score 0.113; colour right 0.450; typical miss of the close 14.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.121 (body 0.081, range 0.161); 'price stays where it was' would score 0.125; colour right 0.518; typical miss of the close 11.3 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.119 (body 0.079, range 0.160); 'price stays where it was' would score 0.123; colour right 0.502; typical miss of the close 13.8 bp; chain ended on the right side 0.458 of 96 chains; n=1440
- 7d: match 0.120 (body 0.079, range 0.162); 'price stays where it was' would score 0.134; colour right 0.501; typical miss of the close 13.1 bp; chain ended on the right side 0.474 of 664 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.135; colour right 0.503; typical miss of the close 14.3 bp; chain ended on the right side 0.493 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.369 / 7.8; 2: 0.192 / 8.6; 3: 0.163 / 10.8; 4: 0.127 / 11.6; 5: 0.116 / 12.2; 6: 0.122 / 13.8; 7: 0.104 / 14.4; 8: 0.099 / 16.2; 9: 0.090 / 16.5; 10: 0.077 / 18.0; 11: 0.078 / 18.1; 12: 0.073 / 18.7; 13: 0.070 / 19.1; 14: 0.064 / 19.6; 15: 0.062 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 207626, probability skill vs chance 0.2417, widened contest next: False
  - now: threshold 0.8109, hit rate recent 0.9651 / long run 0.9412
    - 6h: 21 calls (85 a day), hit rate 1.000, chance 0.304, naive rule 0.540, lift 3.29x
    - 24h: 80 calls (80 a day), hit rate 0.975, chance 0.308, naive rule 0.537, lift 3.17x
    - 7d: 431 calls (62 a day), hit rate 0.947, chance 0.315, naive rule 0.555, lift 3.01x
    - 30d: 1950 calls (65 a day), hit rate 0.937, chance 0.304, naive rule 0.526, lift 3.09x
  - next: threshold 0.5882, hit rate recent 0.7375 / long run 0.6422
    - 6h: 18 calls (73 a day), hit rate 0.833, chance 0.304, lift 2.74x
    - 24h: 79 calls (79 a day), hit rate 0.747, chance 0.308, lift 2.43x
    - 7d: 755 calls (108 a day), hit rate 0.649, chance 0.315, lift 2.06x
    - 30d: 3109 calls (104 a day), hit rate 0.626, chance 0.304, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.541; 0.40: 509, 0.564; 0.45: 458, 0.609; 0.50: 398, 0.664; 0.55: 345, 0.718; 0.60: 297, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.840; 0.75: 145, 0.878; 0.80: 99, 0.918; 0.85: 48, 0.946; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 607, 0.441; 0.35: 512, 0.483; 0.40: 419, 0.520; 0.45: 336, 0.555; 0.50: 246, 0.577; 0.55: 124, 0.614; 0.60: 30, 0.636; 0.65: 4, 0.705
- **K=5**: model 1797552000, labels learned 207624, probability skill vs chance 0.2353, widened contest next: False
  - now: threshold 0.7022, hit rate recent 0.866 / long run 0.8365
    - 6h: 15 calls (61 a day), hit rate 0.933, chance 0.200, naive rule 0.465, lift 4.67x
    - 24h: 58 calls (58 a day), hit rate 0.879, chance 0.194, naive rule 0.461, lift 4.53x
    - 7d: 414 calls (59 a day), hit rate 0.836, chance 0.207, naive rule 0.482, lift 4.03x
    - 30d: 1695 calls (57 a day), hit rate 0.832, chance 0.194, naive rule 0.441, lift 4.28x
  - next: threshold 0.4711, hit rate recent 0.545 / long run 0.4883
    - 6h: 13 calls (53 a day), hit rate 0.615, chance 0.200, lift 3.08x
    - 24h: 60 calls (60 a day), hit rate 0.567, chance 0.194, lift 2.92x
    - 7d: 884 calls (126 a day), hit rate 0.489, chance 0.207, lift 2.36x
    - 30d: 2676 calls (89 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.478; 0.40: 312, 0.538; 0.45: 251, 0.599; 0.50: 195, 0.651; 0.55: 147, 0.705; 0.60: 114, 0.746; 0.65: 85, 0.783; 0.70: 55, 0.837; 0.75: 24, 0.867; 0.80: 1, 0.951
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 354, 0.401; 0.35: 267, 0.439; 0.40: 173, 0.473; 0.45: 78, 0.500; 0.50: 20, 0.547; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 207621, probability skill vs chance 0.2146, widened contest next: False
  - now: threshold 0.5692, hit rate recent 0.7427 / long run 0.7274
    - 6h: 15 calls (62 a day), hit rate 0.867, chance 0.146, naive rule 0.435, lift 5.95x
    - 24h: 58 calls (58 a day), hit rate 0.810, chance 0.138, naive rule 0.413, lift 5.88x
    - 7d: 358 calls (51 a day), hit rate 0.740, chance 0.136, naive rule 0.425, lift 5.44x
    - 30d: 1583 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.378, lift 5.67x
  - next: threshold 0.3786, hit rate recent 0.4452 / long run 0.4214
    - 6h: 14 calls (58 a day), hit rate 0.571, chance 0.146, lift 3.92x
    - 24h: 60 calls (60 a day), hit rate 0.483, chance 0.138, lift 3.51x
    - 7d: 363 calls (52 a day), hit rate 0.449, chance 0.136, lift 3.30x
    - 30d: 2033 calls (68 a day), hit rate 0.404, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.589; 0.50: 91, 0.634; 0.55: 69, 0.682; 0.60: 48, 0.728; 0.65: 28, 0.765; 0.70: 11, 0.783; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.361; 0.35: 97, 0.392; 0.40: 35, 0.417; 0.45: 9, 0.469; 0.50: 1, 0.512
- **K=13**: model 1798156800, labels learned 207616, probability skill vs chance 0.1875, widened contest next: True
  - now: threshold 0.4483, hit rate recent 0.5382 / long run 0.585
    - 6h: 12 calls (50 a day), hit rate 0.667, chance 0.087, naive rule 0.357, lift 7.67x
    - 24h: 64 calls (65 a day), hit rate 0.516, chance 0.080, naive rule 0.328, lift 6.42x
    - 7d: 378 calls (54 a day), hit rate 0.587, chance 0.090, naive rule 0.392, lift 6.52x
    - 30d: 1550 calls (52 a day), hit rate 0.583, chance 0.082, naive rule 0.328, lift 7.11x
  - next: threshold 0.3136, hit rate recent 0.4078 / long run 0.3382
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.087, lift 6.27x
    - 24h: 48 calls (49 a day), hit rate 0.417, chance 0.080, lift 5.19x
    - 7d: 341 calls (49 a day), hit rate 0.381, chance 0.090, lift 4.23x
    - 30d: 1676 calls (56 a day), hit rate 0.320, chance 0.082, lift 3.90x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.402; 0.35: 114, 0.469; 0.40: 81, 0.519; 0.45: 60, 0.562; 0.50: 42, 0.601; 0.55: 27, 0.638; 0.60: 13, 0.655; 0.65: 3, 0.671; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.351; 0.40: 5, 0.373; 0.45: 1, 0.370

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 27.439 | 1.44% | 0.817 | 0.500 | 0.248 | 0.533 | 0.326 |
| 6h | 16.873 | 3.10% | 0.886 | 0.492 | 0.248 | 0.529 | 0.417 |
| 24h | 21.745 | 3.27% | 0.893 | 0.495 | 0.249 | 0.518 | 0.544 |
| 7d | 21.710 | 3.45% | 0.900 | 0.499 | 0.250 | 0.514 | 0.511 |
| 30d | 24.430 | 3.75% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 27.840 | 27.639 | 27.764 | 27.300 | 27.972 | 27.614 | 27.663 | 27.734 | 27.590 | 27.439 |
| 6h | 17.412 | 17.083 | 17.059 | 16.917 | 17.308 | 17.170 | 16.866 | 16.842 | 16.874 | 16.873 |
| 24h | 22.480 | 21.952 | 22.015 | 21.788 | 22.295 | 22.017 | 21.674 | 21.671 | 21.697 | 21.745 |
| 7d | 22.485 | 21.969 | 22.026 | 21.758 | 22.427 | 22.058 | 21.697 | 21.619 | 21.673 | 21.710 |
| 30d | 25.381 | 24.701 | 24.683 | 24.468 | 25.071 | 24.944 | 24.417 | 24.367 | 24.387 | 24.430 |

## Next candle

- candle starting 2026-12-25 08:32 UTC, last close 1585.83
- P(up) 0.474, return quantiles (bp): {'05': -14.853, '10': -11.603, '25': -7.072, '40': -2.95, '50': -0.716, '60': 2.073, '75': 5.907, '90': 12.864, '95': 18.437}
- changepoint probability 0.0529, regime age 60.2 min
- agent weights: empirical 0.012, ewma 0.083, garch 0.080, har 0.175, bocpd 0.020, hmm 0.059, online_qr 0.270, lgbm 0.299

## Learning log

- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- HMM volatility states (sd, bp per minute): [5.56, 11.78, 33.27], current probabilities: [0.046, 0.818, 0.136]
- live generator: {'versions': 60, 'latest_effective': '2026-12-25 08:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.568, 'l_abs': 0.706, 'l_hi': 0.774, 'l_lo': 0.721, 'b05': 0.759, 'b25': 0.707, 'b75': 0.745, 'b95': 0.782}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6]], 'cone_width': [1.541, 1.817, 1.941, 2.048, 2.435, 2.688, 2.712, 2.941, 2.925, 3.074, 2.97, 3.492, 3.631, 3.999]}
- calibration offsets (in sigma): {'05': 0.0255, '10': 0.031, '25': 0.0075, '40': 0.094, '50': 0.095, '60': 0.106, '75': 0.0625, '90': 0.009, '95': 0.0045}
