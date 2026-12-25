# ETH-USD 60s candle generator - report

- generated: 2026-12-25 15:57 UTC
- last closed candle: 2026-12-25 15:57 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.406 (96) | 0.477 (664) [0.452, 0.500] | 0.493 (2869) [0.480, 0.506] | 0.509 (10926) [0.501, 0.518] | 0.508 (7954) [0.499, 0.518] | 0.603 (63) | 0.500 | flat -0.014 (noise 0.027) |
| colour_clear | 0.514 (764) | 0.533 (5135) [0.524, 0.543] | 0.543 (23039) [0.537, 0.549] | 0.531 (89157) [0.526, 0.535] | 0.544 (64919) [0.540, 0.547] | 0.544 (524) | 0.500 | flat -0.012 (noise 0.010) |
| colour_confident | 0.556 (151) | 0.603 (936) [0.580, 0.628] | 0.582 (4115) [0.570, 0.594] | 0.583 (12018) [0.576, 0.591] | 0.583 (12018) [0.576, 0.591] | 0.598 (107) | 0.500 | flat +0.013 (noise 0.022) |
| colour_next | 0.522 (1436) | 0.530 (9912) [0.525, 0.535] | 0.531 (42904) [0.528, 0.535] | 0.523 (162996) [0.520, 0.525] | 0.531 (118647) [0.528, 0.533] | 0.531 (951) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.497 (20104) | 0.500 (138691) [0.496, 0.503] | 0.502 (600579) [0.500, 0.503] | 0.501 (2281867) [0.501, 0.502] | 0.502 (1660981) [0.501, 0.502] | 0.497 (13314) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.818 (22) | 0.617 (167) [0.556, 0.687] | 0.601 (1024) [0.575, 0.625] | 0.612 (3142) [0.598, 0.626] | 0.612 (3142) [0.598, 0.626] | 0.697 (33) | 0.500 | flat -0.005 (noise 0.047) |
| reversal_k13_next | 0.435 (46) | 0.369 (352) [0.319, 0.418] | 0.319 (1686) [0.300, 0.339] | 0.318 (7182) [0.310, 0.327] | 0.326 (5077) [0.316, 0.336] | 0.276 (29) | 0.079 | flat +0.057 (noise 0.036) |
| reversal_k13_now | 0.492 (67) | 0.590 (371) [0.541, 0.644] | 0.584 (1541) [0.560, 0.608] | 0.577 (5872) [0.567, 0.589] | 0.576 (4400) [0.564, 0.590] | 0.429 (42) | 0.079 | flat -0.038 (noise 0.036) |
| reversal_k3_next | 0.693 (88) | 0.637 (774) [0.612, 0.666] | 0.624 (3126) [0.611, 0.637] | 0.600 (10483) [0.593, 0.607] | 0.604 (8043) [0.595, 0.612] | 0.700 (40) | 0.297 | flat +0.028 (noise 0.025) |
| reversal_k3_now | 0.947 (75) | 0.941 (421) [0.924, 0.956] | 0.937 (1937) [0.927, 0.946] | 0.935 (6752) [0.931, 0.940] | 0.933 (4989) [0.928, 0.939] | 0.936 (63) | 0.296 | flat -0.005 (noise 0.016) |
| reversal_k5_next | 0.651 (63) | 0.490 (913) [0.462, 0.531] | 0.484 (2666) [0.468, 0.501] | 0.486 (8871) [0.477, 0.496] | 0.483 (6881) [0.473, 0.494] | 0.450 (40) | 0.189 | flat +0.003 (noise 0.029) |
| reversal_k5_now | 0.893 (56) | 0.833 (412) [0.801, 0.865] | 0.831 (1697) [0.812, 0.848] | 0.821 (6301) [0.812, 0.829] | 0.815 (4690) [0.805, 0.825] | 0.837 (43) | 0.189 | flat -0.035 (noise 0.025) |
| reversal_k8_next | 0.491 (53) | 0.453 (360) [0.422, 0.485] | 0.403 (2033) [0.386, 0.422] | 0.401 (8573) [0.392, 0.409] | 0.402 (6467) [0.393, 0.412] | 0.351 (37) | 0.122 | flat +0.058 (noise 0.034) |
| reversal_k8_now | 0.705 (61) | 0.742 (349) [0.687, 0.801] | 0.720 (1578) [0.699, 0.741] | 0.701 (6031) [0.690, 0.712] | 0.696 (4444) [0.685, 0.709] | 0.667 (45) | 0.123 | flat +0.005 (noise 0.038) |
| overall | 0.502 (22145) | 0.505 (153219) [0.502, 0.508] | 0.506 (662616) [0.505, 0.508] | 0.505 (2515854) [0.504, 0.505] | 0.506 (1832573) [0.505, 0.506] | 0.502 (14667) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07363, 0.1043] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5289, 'levels': [{'threshold': 0.07363, 'calls_per_day': 143.5, 'win_rate': 0.5886}, {'threshold': 0.1043, 'calls_per_day': 35.1, 'win_rate': 0.62}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42902, 'rate': 0.5314}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15196 | 0.374 | 0.532 (14996) | 0.568 (1832) | 0.772 (2645) |
| volatility: normal | 15196 | 0.383 | 0.528 (15140) | 0.605 (1420) | 0.794 (2386) |
| volatility: wild | 15196 | 0.389 | 0.533 (15155) | 0.570 (1158) | 0.771 (2178) |
| session: Asia 00-08 | 15360 | 0.381 | 0.528 (15299) | 0.582 (1531) | 0.783 (2416) |
| session: Europe 08-13 | 9600 | 0.383 | 0.538 (9559) | 0.590 (964) | 0.771 (1566) |
| session: US 13-21 | 15048 | 0.385 | 0.535 (14872) | 0.593 (1381) | 0.775 (2407) |
| session: late 21-24 | 5580 | 0.375 | 0.519 (5561) | 0.524 (534) | 0.796 (820) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.362 | 0.338 | 0.272 | 0.272 | 0.492 | 0.254 | 0.470 | 1.315 |
| 6h | 360 | 0.374 | 0.356 | 0.267 | 0.308 | 0.537 | 0.259 | 0.489 | 1.389 |
| 24h | 1440 | 0.376 | 0.370 | 0.274 | 0.316 | 0.524 | 0.259 | 0.494 | 1.279 |
| 7d | 10080 | 0.373 | 0.368 | 0.292 | 0.325 | 0.529 | 0.259 | 0.486 | 1.241 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.332 | 0.531 | 0.265 | 0.498 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.362 / 0.492 / 0.917; 2: 0.345 / 0.441 / 0.917; 3: 0.372 / 0.508 / 0.917; 4: 0.339 / 0.508 / 0.883; 5: 0.375 / 0.475 / 0.883; 6: 0.367 / 0.525 / 0.900; 7: 0.352 / 0.492 / 0.917; 8: 0.345 / 0.475 / 0.917; 9: 0.357 / 0.559 / 0.917; 10: 0.351 / 0.542 / 0.917; 11: 0.317 / 0.390 / 0.917; 12: 0.362 / 0.525 / 0.883; 13: 0.354 / 0.542 / 0.900; 14: 0.382 / 0.610 / 0.883; 15: 0.368 / 0.475 / 0.933
- 6h: 1: 0.374 / 0.537 / 0.906; 2: 0.359 / 0.492 / 0.925; 3: 0.357 / 0.497 / 0.914; 4: 0.353 / 0.489 / 0.881; 5: 0.361 / 0.489 / 0.853; 6: 0.359 / 0.503 / 0.869; 7: 0.354 / 0.497 / 0.872; 8: 0.355 / 0.506 / 0.864; 9: 0.345 / 0.475 / 0.869; 10: 0.358 / 0.542 / 0.847; 11: 0.349 / 0.466 / 0.847; 12: 0.347 / 0.475 / 0.822; 13: 0.353 / 0.520 / 0.858; 14: 0.363 / 0.525 / 0.853; 15: 0.357 / 0.500 / 0.861
- 24h: 1: 0.376 / 0.524 / 0.896; 2: 0.360 / 0.490 / 0.912; 3: 0.365 / 0.497 / 0.911; 4: 0.356 / 0.476 / 0.903; 5: 0.361 / 0.485 / 0.899; 6: 0.369 / 0.521 / 0.901; 7: 0.357 / 0.484 / 0.899; 8: 0.358 / 0.494 / 0.901; 9: 0.358 / 0.491 / 0.902; 10: 0.357 / 0.497 / 0.894; 11: 0.356 / 0.472 / 0.899; 12: 0.360 / 0.493 / 0.889; 13: 0.362 / 0.509 / 0.894; 14: 0.362 / 0.511 / 0.890; 15: 0.360 / 0.496 / 0.891
- 7d: 1: 0.373 / 0.529 / 0.890; 2: 0.357 / 0.487 / 0.902; 3: 0.361 / 0.507 / 0.901; 4: 0.357 / 0.494 / 0.902; 5: 0.360 / 0.505 / 0.902; 6: 0.360 / 0.505 / 0.920; 7: 0.358 / 0.504 / 0.903; 8: 0.356 / 0.498 / 0.903; 9: 0.358 / 0.507 / 0.920; 10: 0.354 / 0.495 / 0.901; 11: 0.355 / 0.494 / 0.902; 12: 0.356 / 0.503 / 0.902; 13: 0.356 / 0.502 / 0.902; 14: 0.357 / 0.506 / 0.900; 15: 0.355 / 0.498 / 0.900
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.900; 3: 0.369 / 0.506 / 0.901; 4: 0.366 / 0.499 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.499 / 0.900; 7: 0.366 / 0.503 / 0.900; 8: 0.365 / 0.502 / 0.901; 9: 0.366 / 0.506 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.504 / 0.900; 12: 0.364 / 0.502 / 0.900; 13: 0.364 / 0.504 / 0.900; 14: 0.364 / 0.502 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.091 (body 0.062, range 0.121); 'price stays where it was' would score 0.099; colour right 0.492; typical miss of the close 19.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.115 (body 0.075, range 0.155); 'price stays where it was' would score 0.115; colour right 0.514; typical miss of the close 14.4 bp; chain ended on the right side 0.708 of 24 chains; n=360
- 24h: match 0.121 (body 0.080, range 0.162); 'price stays where it was' would score 0.122; colour right 0.499; typical miss of the close 13.6 bp; chain ended on the right side 0.542 of 96 chains; n=1440
- 7d: match 0.120 (body 0.079, range 0.160); 'price stays where it was' would score 0.132; colour right 0.502; typical miss of the close 13.1 bp; chain ended on the right side 0.485 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 14.2 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.8; 2: 0.193 / 8.6; 3: 0.163 / 10.8; 4: 0.129 / 11.6; 5: 0.117 / 12.1; 6: 0.122 / 13.7; 7: 0.104 / 14.4; 8: 0.099 / 16.1; 9: 0.090 / 16.4; 10: 0.078 / 18.0; 11: 0.078 / 18.1; 12: 0.073 / 18.6; 13: 0.069 / 19.1; 14: 0.064 / 19.5; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 208071, probability skill vs chance 0.2415, widened contest next: False
  - now: threshold 0.8099, hit rate recent 0.9259 / long run 0.9375
    - 6h: 22 calls (89 a day), hit rate 0.864, chance 0.283, naive rule 0.523, lift 3.05x
    - 24h: 88 calls (88 a day), hit rate 0.932, chance 0.305, naive rule 0.540, lift 3.05x
    - 7d: 442 calls (63 a day), hit rate 0.941, chance 0.315, naive rule 0.557, lift 2.99x
    - 30d: 1955 calls (65 a day), hit rate 0.937, chance 0.303, naive rule 0.526, lift 3.09x
  - next: threshold 0.5885, hit rate recent 0.6929 / long run 0.6391
    - 6h: 15 calls (61 a day), hit rate 0.600, chance 0.283, lift 2.12x
    - 24h: 65 calls (65 a day), hit rate 0.708, chance 0.305, lift 2.32x
    - 7d: 734 calls (105 a day), hit rate 0.653, chance 0.315, lift 2.07x
    - 30d: 3081 calls (103 a day), hit rate 0.627, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.516; 0.35: 536, 0.541; 0.40: 509, 0.564; 0.45: 458, 0.608; 0.50: 397, 0.664; 0.55: 345, 0.718; 0.60: 297, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.840; 0.75: 145, 0.878; 0.80: 99, 0.918; 0.85: 48, 0.947; 0.90: 2, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.440; 0.35: 513, 0.482; 0.40: 420, 0.520; 0.45: 337, 0.555; 0.50: 247, 0.577; 0.55: 125, 0.615; 0.60: 30, 0.636; 0.65: 4, 0.702
- **K=5**: model 1797552000, labels learned 208069, probability skill vs chance 0.2378, widened contest next: False
  - now: threshold 0.702, hit rate recent 0.8513 / long run 0.8353
    - 6h: 16 calls (65 a day), hit rate 0.812, chance 0.177, naive rule 0.458, lift 4.59x
    - 24h: 59 calls (59 a day), hit rate 0.831, chance 0.195, naive rule 0.467, lift 4.25x
    - 7d: 416 calls (59 a day), hit rate 0.841, chance 0.208, naive rule 0.488, lift 4.04x
    - 30d: 1688 calls (56 a day), hit rate 0.834, chance 0.194, naive rule 0.441, lift 4.29x
  - next: threshold 0.4727, hit rate recent 0.5326 / long run 0.4879
    - 6h: 15 calls (61 a day), hit rate 0.533, chance 0.177, lift 3.01x
    - 24h: 62 calls (62 a day), hit rate 0.516, chance 0.195, lift 2.64x
    - 7d: 865 calls (124 a day), hit rate 0.490, chance 0.208, lift 2.35x
    - 30d: 2676 calls (89 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.439; 0.35: 377, 0.478; 0.40: 312, 0.539; 0.45: 251, 0.599; 0.50: 195, 0.652; 0.55: 146, 0.706; 0.60: 114, 0.747; 0.65: 84, 0.784; 0.70: 55, 0.838; 0.75: 24, 0.866; 0.80: 1, 0.973
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 354, 0.401; 0.35: 268, 0.439; 0.40: 174, 0.474; 0.45: 78, 0.500; 0.50: 21, 0.549; 0.55: 4, 0.469; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 208066, probability skill vs chance 0.2128, widened contest next: True
  - now: threshold 0.5702, hit rate recent 0.6886 / long run 0.7216
    - 6h: 15 calls (62 a day), hit rate 0.533, chance 0.127, naive rule 0.430, lift 4.19x
    - 24h: 64 calls (64 a day), hit rate 0.703, chance 0.131, naive rule 0.405, lift 5.35x
    - 7d: 364 calls (52 a day), hit rate 0.731, chance 0.137, naive rule 0.429, lift 5.35x
    - 30d: 1582 calls (53 a day), hit rate 0.717, chance 0.127, naive rule 0.378, lift 5.66x
  - next: threshold 0.3785, hit rate recent 0.4156 / long run 0.4183
    - 6h: 13 calls (53 a day), hit rate 0.308, chance 0.127, lift 2.42x
    - 24h: 59 calls (59 a day), hit rate 0.390, chance 0.131, lift 2.97x
    - 7d: 357 calls (51 a day), hit rate 0.437, chance 0.137, lift 3.20x
    - 30d: 2022 calls (67 a day), hit rate 0.405, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.589; 0.50: 91, 0.633; 0.55: 69, 0.679; 0.60: 48, 0.725; 0.65: 28, 0.761; 0.70: 10, 0.784; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.360; 0.35: 97, 0.391; 0.40: 35, 0.415; 0.45: 9, 0.472; 0.50: 1, 0.512
- **K=13**: model 1798156800, labels learned 208061, probability skill vs chance 0.1779, widened contest next: True
  - now: threshold 0.4488, hit rate recent 0.4669 / long run 0.575
    - 6h: 14 calls (58 a day), hit rate 0.357, chance 0.081, naive rule 0.400, lift 4.40x
    - 24h: 64 calls (65 a day), hit rate 0.391, chance 0.079, naive rule 0.324, lift 4.95x
    - 7d: 380 calls (54 a day), hit rate 0.571, chance 0.090, naive rule 0.393, lift 6.35x
    - 30d: 1553 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.327, lift 7.05x
  - next: threshold 0.3128, hit rate recent 0.3554 / long run 0.3338
    - 6h: 12 calls (50 a day), hit rate 0.167, chance 0.081, lift 2.05x
    - 24h: 42 calls (42 a day), hit rate 0.357, chance 0.079, lift 4.52x
    - 7d: 333 calls (48 a day), hit rate 0.360, chance 0.090, lift 4.01x
    - 30d: 1670 calls (56 a day), hit rate 0.317, chance 0.082, lift 3.88x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.400; 0.35: 114, 0.466; 0.40: 81, 0.515; 0.45: 60, 0.558; 0.50: 42, 0.594; 0.55: 26, 0.633; 0.60: 13, 0.650; 0.65: 3, 0.663; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.314; 0.35: 22, 0.350; 0.40: 5, 0.372; 0.45: 1, 0.370

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 22.352 | 0.82% | 0.917 | 0.500 | 0.251 | 0.441 | 0.254 |
| 6h | 23.179 | 1.94% | 0.911 | 0.525 | 0.252 | 0.469 | 0.353 |
| 24h | 21.048 | 2.37% | 0.901 | 0.506 | 0.249 | 0.508 | 0.418 |
| 7d | 21.487 | 3.33% | 0.900 | 0.501 | 0.250 | 0.512 | 0.496 |
| 30d | 24.332 | 3.69% | 0.900 | 0.500 | 0.250 | 0.515 | 0.687 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 22.537 | 22.647 | 22.468 | 22.426 | 22.616 | 22.570 | 22.222 | 22.276 | 22.319 | 22.352 |
| 6h | 23.637 | 23.303 | 23.198 | 23.195 | 23.649 | 23.149 | 23.105 | 23.138 | 23.098 | 23.179 |
| 24h | 21.558 | 21.220 | 21.194 | 21.136 | 21.494 | 21.193 | 20.990 | 20.978 | 20.996 | 21.048 |
| 7d | 22.226 | 21.738 | 21.798 | 21.538 | 22.182 | 21.818 | 21.465 | 21.391 | 21.448 | 21.487 |
| 30d | 25.265 | 24.602 | 24.583 | 24.370 | 24.969 | 24.836 | 24.318 | 24.268 | 24.289 | 24.332 |

## Next candle

- candle starting 2026-12-25 15:57 UTC, last close 1569.89
- P(up) 0.4883, return quantiles (bp): {'05': -9.991, '10': -7.734, '25': -3.736, '40': -1.302, '50': -0.127, '60': 1.001, '75': 3.448, '90': 7.149, '95': 10.395}
- changepoint probability 0.0631, regime age 40.9 min
- agent weights: empirical 0.016, ewma 0.073, garch 0.100, har 0.151, bocpd 0.013, hmm 0.104, online_qr 0.282, lgbm 0.262

## Learning log

- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- HMM volatility states (sd, bp per minute): [5.6, 11.96, 30.89], current probabilities: [0.966, 0.031, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-25 16:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.576, 'l_abs': 0.72, 'l_hi': 0.79, 'l_lo': 0.733, 'b05': 0.753, 'b25': 0.713, 'b75': 0.751, 'b95': 0.786}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6]], 'cone_width': [1.2, 1.503, 2.04, 2.629, 2.718, 2.942, 3.151, 3.218, 3.756, 3.947, 4.565, 4.057, 4.391, 4.554]}
- calibration offsets (in sigma): {'05': 0.018, '10': -0.004, '25': 0.01, '40': 0.014, '50': 0.0, '60': -0.034, '75': -0.04, '90': -0.066, '95': -0.038}
