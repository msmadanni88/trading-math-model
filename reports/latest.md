# ETH-USD 60s candle generator - report

- generated: 2026-12-25 21:12 UTC
- last closed candle: 2026-12-25 21:12 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.406 (96) | 0.477 (664) [0.452, 0.500] | 0.493 (2869) [0.480, 0.506] | 0.509 (10926) [0.501, 0.518] | 0.508 (7954) [0.499, 0.518] | 0.548 (84) | 0.500 | flat -0.014 (noise 0.027) |
| colour_clear | 0.514 (764) | 0.533 (5135) [0.524, 0.543] | 0.543 (23039) [0.537, 0.549] | 0.531 (89157) [0.526, 0.535] | 0.544 (64919) [0.540, 0.547] | 0.550 (698) | 0.500 | flat -0.012 (noise 0.010) |
| colour_confident | 0.556 (151) | 0.603 (936) [0.580, 0.628] | 0.582 (4115) [0.570, 0.594] | 0.583 (12018) [0.576, 0.591] | 0.583 (12018) [0.576, 0.591] | 0.568 (139) | 0.500 | flat +0.013 (noise 0.022) |
| colour_next | 0.522 (1436) | 0.530 (9912) [0.525, 0.535] | 0.531 (42904) [0.528, 0.535] | 0.523 (162996) [0.520, 0.525] | 0.531 (118647) [0.528, 0.533] | 0.530 (1264) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.497 (20104) | 0.500 (138691) [0.496, 0.503] | 0.502 (600579) [0.500, 0.503] | 0.501 (2281867) [0.501, 0.502] | 0.502 (1660981) [0.501, 0.502] | 0.498 (17696) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.818 (22) | 0.617 (167) [0.556, 0.687] | 0.601 (1024) [0.575, 0.625] | 0.612 (3142) [0.598, 0.626] | 0.612 (3142) [0.598, 0.626] | 0.644 (45) | 0.500 | flat -0.005 (noise 0.047) |
| reversal_k13_next | 0.435 (46) | 0.369 (352) [0.319, 0.418] | 0.319 (1686) [0.300, 0.339] | 0.318 (7182) [0.310, 0.327] | 0.326 (5077) [0.316, 0.336] | 0.333 (39) | 0.079 | flat +0.057 (noise 0.036) |
| reversal_k13_now | 0.492 (67) | 0.590 (371) [0.541, 0.644] | 0.584 (1541) [0.560, 0.608] | 0.577 (5872) [0.567, 0.589] | 0.576 (4400) [0.564, 0.590] | 0.518 (54) | 0.079 | flat -0.038 (noise 0.036) |
| reversal_k3_next | 0.693 (88) | 0.637 (774) [0.612, 0.666] | 0.624 (3126) [0.611, 0.637] | 0.600 (10483) [0.593, 0.607] | 0.604 (8043) [0.595, 0.612] | 0.692 (52) | 0.297 | flat +0.028 (noise 0.025) |
| reversal_k3_now | 0.947 (75) | 0.941 (421) [0.924, 0.956] | 0.937 (1937) [0.927, 0.946] | 0.935 (6752) [0.931, 0.940] | 0.933 (4989) [0.928, 0.939] | 0.936 (78) | 0.296 | flat -0.005 (noise 0.016) |
| reversal_k5_next | 0.651 (63) | 0.490 (913) [0.462, 0.531] | 0.484 (2666) [0.468, 0.501] | 0.486 (8871) [0.477, 0.496] | 0.483 (6881) [0.473, 0.494] | 0.473 (55) | 0.189 | flat +0.003 (noise 0.029) |
| reversal_k5_now | 0.893 (56) | 0.833 (412) [0.801, 0.865] | 0.831 (1697) [0.812, 0.848] | 0.821 (6301) [0.812, 0.829] | 0.815 (4690) [0.805, 0.825] | 0.855 (55) | 0.189 | flat -0.035 (noise 0.025) |
| reversal_k8_next | 0.491 (53) | 0.453 (360) [0.422, 0.485] | 0.403 (2033) [0.386, 0.422] | 0.401 (8573) [0.392, 0.409] | 0.402 (6467) [0.393, 0.412] | 0.375 (48) | 0.122 | flat +0.058 (noise 0.034) |
| reversal_k8_now | 0.705 (61) | 0.742 (349) [0.687, 0.801] | 0.720 (1578) [0.699, 0.741] | 0.701 (6031) [0.690, 0.712] | 0.696 (4444) [0.685, 0.709] | 0.714 (56) | 0.123 | flat +0.005 (noise 0.038) |
| overall | 0.502 (22145) | 0.505 (153219) [0.502, 0.508] | 0.506 (662616) [0.505, 0.508] | 0.505 (2515854) [0.504, 0.505] | 0.506 (1832573) [0.505, 0.506] | 0.504 (19481) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0733, 0.104] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5285, 'levels': [{'threshold': 0.0733, 'calls_per_day': 142.4, 'win_rate': 0.5878}, {'threshold': 0.104, 'calls_per_day': 35.1, 'win_rate': 0.612}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5313}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15301 | 0.374 | 0.533 (15100) | 0.566 (1842) | 0.775 (2633) |
| volatility: normal | 15301 | 0.383 | 0.528 (15245) | 0.604 (1435) | 0.793 (2432) |
| volatility: wild | 15301 | 0.389 | 0.533 (15259) | 0.570 (1165) | 0.772 (2194) |
| session: Asia 00-08 | 15360 | 0.381 | 0.528 (15299) | 0.582 (1531) | 0.783 (2416) |
| session: Europe 08-13 | 9600 | 0.383 | 0.538 (9559) | 0.590 (964) | 0.771 (1566) |
| session: US 13-21 | 15351 | 0.385 | 0.535 (15173) | 0.590 (1413) | 0.777 (2457) |
| session: late 21-24 | 5592 | 0.375 | 0.519 (5573) | 0.524 (534) | 0.796 (820) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.358 | 0.398 | 0.337 | 0.337 | 0.424 | 0.231 | 0.486 | 1.016 |
| 6h | 360 | 0.388 | 0.379 | 0.307 | 0.323 | 0.524 | 0.280 | 0.496 | 1.262 |
| 24h | 1440 | 0.380 | 0.372 | 0.281 | 0.311 | 0.526 | 0.266 | 0.494 | 1.238 |
| 7d | 10080 | 0.372 | 0.368 | 0.291 | 0.324 | 0.529 | 0.259 | 0.485 | 1.237 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.332 | 0.531 | 0.265 | 0.498 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.358 / 0.424 / 0.900; 2: 0.391 / 0.559 / 0.800; 3: 0.398 / 0.508 / 0.733; 4: 0.365 / 0.441 / 0.850; 5: 0.409 / 0.559 / 0.833; 6: 0.412 / 0.559 / 0.800; 7: 0.355 / 0.356 / 0.783; 8: 0.412 / 0.627 / 0.783; 9: 0.325 / 0.339 / 0.817; 10: 0.395 / 0.610 / 0.867; 11: 0.392 / 0.559 / 0.900; 12: 0.366 / 0.458 / 0.967; 13: 0.410 / 0.610 / 0.917; 14: 0.394 / 0.508 / 0.967; 15: 0.372 / 0.424 / 0.950
- 6h: 1: 0.388 / 0.524 / 0.914; 2: 0.370 / 0.473 / 0.864; 3: 0.376 / 0.515 / 0.872; 4: 0.362 / 0.490 / 0.914; 5: 0.376 / 0.490 / 0.925; 6: 0.377 / 0.493 / 0.919; 7: 0.370 / 0.485 / 0.919; 8: 0.379 / 0.532 / 0.914; 9: 0.360 / 0.459 / 0.919; 10: 0.376 / 0.541 / 0.939; 11: 0.369 / 0.501 / 0.942; 12: 0.376 / 0.515 / 0.967; 13: 0.386 / 0.552 / 0.950; 14: 0.375 / 0.507 / 0.958; 15: 0.380 / 0.501 / 0.972
- 24h: 1: 0.380 / 0.526 / 0.897; 2: 0.364 / 0.493 / 0.891; 3: 0.368 / 0.505 / 0.892; 4: 0.360 / 0.486 / 0.898; 5: 0.366 / 0.497 / 0.893; 6: 0.370 / 0.512 / 0.897; 7: 0.359 / 0.487 / 0.896; 8: 0.363 / 0.509 / 0.894; 9: 0.355 / 0.472 / 0.899; 10: 0.360 / 0.502 / 0.899; 11: 0.361 / 0.488 / 0.899; 12: 0.362 / 0.488 / 0.905; 13: 0.367 / 0.512 / 0.903; 14: 0.366 / 0.509 / 0.911; 15: 0.367 / 0.503 / 0.915
- 7d: 1: 0.372 / 0.529 / 0.889; 2: 0.357 / 0.488 / 0.899; 3: 0.361 / 0.507 / 0.899; 4: 0.356 / 0.493 / 0.900; 5: 0.360 / 0.504 / 0.900; 6: 0.360 / 0.506 / 0.918; 7: 0.358 / 0.505 / 0.901; 8: 0.357 / 0.500 / 0.900; 9: 0.357 / 0.506 / 0.917; 10: 0.354 / 0.495 / 0.899; 11: 0.355 / 0.497 / 0.900; 12: 0.356 / 0.505 / 0.901; 13: 0.356 / 0.504 / 0.901; 14: 0.357 / 0.507 / 0.899; 15: 0.356 / 0.498 / 0.900
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.900; 3: 0.369 / 0.506 / 0.900; 4: 0.366 / 0.499 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.499 / 0.900; 7: 0.366 / 0.503 / 0.900; 8: 0.365 / 0.502 / 0.901; 9: 0.366 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.901; 11: 0.365 / 0.504 / 0.900; 12: 0.364 / 0.502 / 0.900; 13: 0.365 / 0.505 / 0.900; 14: 0.364 / 0.502 / 0.901; 15: 0.364 / 0.500 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.114 (body 0.068, range 0.159); 'price stays where it was' would score 0.069; colour right 0.458; typical miss of the close 6.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.134 (body 0.086, range 0.182); 'price stays where it was' would score 0.118; colour right 0.457; typical miss of the close 8.2 bp; chain ended on the right side 0.375 of 24 chains; n=360
- 24h: match 0.123 (body 0.082, range 0.165); 'price stays where it was' would score 0.118; colour right 0.490; typical miss of the close 11.5 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.120 (body 0.080, range 0.161); 'price stays where it was' would score 0.132; colour right 0.500; typical miss of the close 12.7 bp; chain ended on the right side 0.480 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.134; colour right 0.502; typical miss of the close 14.1 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.8; 2: 0.193 / 8.5; 3: 0.163 / 10.6; 4: 0.129 / 11.5; 5: 0.117 / 12.1; 6: 0.122 / 13.6; 7: 0.105 / 14.2; 8: 0.100 / 16.0; 9: 0.090 / 16.3; 10: 0.078 / 17.7; 11: 0.078 / 17.9; 12: 0.074 / 18.4; 13: 0.070 / 18.9; 14: 0.064 / 19.4; 15: 0.062 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 208386, probability skill vs chance 0.2434, widened contest next: False
  - now: threshold 0.8188, hit rate recent 0.9271 / long run 0.9374
    - 6h: 20 calls (81 a day), hit rate 0.900, chance 0.330, naive rule 0.556, lift 2.73x
    - 24h: 89 calls (89 a day), hit rate 0.921, chance 0.310, naive rule 0.552, lift 2.97x
    - 7d: 445 calls (64 a day), hit rate 0.942, chance 0.316, naive rule 0.557, lift 2.98x
    - 30d: 1962 calls (65 a day), hit rate 0.937, chance 0.304, naive rule 0.526, lift 3.09x
  - next: threshold 0.5886, hit rate recent 0.6921 / long run 0.6397
    - 6h: 13 calls (53 a day), hit rate 0.692, chance 0.330, lift 2.10x
    - 24h: 57 calls (57 a day), hit rate 0.702, chance 0.310, lift 2.27x
    - 7d: 723 calls (103 a day), hit rate 0.649, chance 0.316, lift 2.05x
    - 30d: 3062 calls (102 a day), hit rate 0.627, chance 0.304, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.541; 0.40: 509, 0.564; 0.45: 458, 0.609; 0.50: 397, 0.664; 0.55: 345, 0.718; 0.60: 297, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 145, 0.879; 0.80: 99, 0.918; 0.85: 48, 0.947; 0.90: 2, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.440; 0.35: 513, 0.483; 0.40: 420, 0.520; 0.45: 337, 0.556; 0.50: 248, 0.578; 0.55: 125, 0.615; 0.60: 30, 0.635; 0.65: 4, 0.701
- **K=5**: model 1797552000, labels learned 208384, probability skill vs chance 0.2428, widened contest next: False
  - now: threshold 0.7023, hit rate recent 0.8629 / long run 0.8369
    - 6h: 16 calls (65 a day), hit rate 0.938, chance 0.225, naive rule 0.549, lift 4.16x
    - 24h: 62 calls (62 a day), hit rate 0.823, chance 0.202, naive rule 0.486, lift 4.06x
    - 7d: 415 calls (59 a day), hit rate 0.846, chance 0.210, naive rule 0.489, lift 4.03x
    - 30d: 1687 calls (56 a day), hit rate 0.834, chance 0.195, naive rule 0.442, lift 4.28x
  - next: threshold 0.4734, hit rate recent 0.5337 / long run 0.489
    - 6h: 16 calls (65 a day), hit rate 0.562, chance 0.225, lift 2.50x
    - 24h: 64 calls (64 a day), hit rate 0.500, chance 0.202, lift 2.47x
    - 7d: 859 calls (123 a day), hit rate 0.485, chance 0.210, lift 2.31x
    - 30d: 2672 calls (89 a day), hit rate 0.485, chance 0.195, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 377, 0.479; 0.40: 312, 0.540; 0.45: 251, 0.599; 0.50: 195, 0.653; 0.55: 146, 0.706; 0.60: 114, 0.747; 0.65: 84, 0.784; 0.70: 55, 0.839; 0.75: 24, 0.865; 0.80: 1, 0.974
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 354, 0.401; 0.35: 268, 0.440; 0.40: 174, 0.474; 0.45: 78, 0.500; 0.50: 21, 0.547; 0.55: 4, 0.469; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 208381, probability skill vs chance 0.2235, widened contest next: False
  - now: threshold 0.5713, hit rate recent 0.7259 / long run 0.725
    - 6h: 14 calls (58 a day), hit rate 0.857, chance 0.149, naive rule 0.514, lift 5.77x
    - 24h: 63 calls (63 a day), hit rate 0.698, chance 0.130, naive rule 0.411, lift 5.38x
    - 7d: 368 calls (53 a day), hit rate 0.739, chance 0.137, naive rule 0.431, lift 5.39x
    - 30d: 1583 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.379, lift 5.67x
  - next: threshold 0.3786, hit rate recent 0.4222 / long run 0.4189
    - 6h: 12 calls (49 a day), hit rate 0.500, chance 0.149, lift 3.37x
    - 24h: 57 calls (57 a day), hit rate 0.368, chance 0.130, lift 2.84x
    - 7d: 358 calls (51 a day), hit rate 0.430, chance 0.137, lift 3.14x
    - 30d: 2012 calls (67 a day), hit rate 0.405, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.417; 0.35: 225, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.635; 0.55: 69, 0.681; 0.60: 48, 0.726; 0.65: 28, 0.763; 0.70: 11, 0.785; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.360; 0.35: 97, 0.392; 0.40: 34, 0.416; 0.45: 9, 0.471; 0.50: 1, 0.500
- **K=13**: model 1798156800, labels learned 208376, probability skill vs chance 0.1901, widened contest next: True
  - now: threshold 0.4645, hit rate recent 0.5325 / long run 0.5801
    - 6h: 13 calls (54 a day), hit rate 0.846, chance 0.103, naive rule 0.557, lift 8.22x
    - 24h: 63 calls (64 a day), hit rate 0.508, chance 0.088, naive rule 0.385, lift 5.79x
    - 7d: 384 calls (55 a day), hit rate 0.581, chance 0.090, naive rule 0.395, lift 6.47x
    - 30d: 1555 calls (52 a day), hit rate 0.578, chance 0.082, naive rule 0.328, lift 7.06x
  - next: threshold 0.3119, hit rate recent 0.3781 / long run 0.3365
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.103, lift 5.30x
    - 24h: 43 calls (43 a day), hit rate 0.349, chance 0.088, lift 3.98x
    - 7d: 331 calls (47 a day), hit rate 0.353, chance 0.090, lift 3.94x
    - 30d: 1661 calls (55 a day), hit rate 0.319, chance 0.082, lift 3.89x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.400; 0.35: 114, 0.468; 0.40: 81, 0.517; 0.45: 60, 0.559; 0.50: 42, 0.595; 0.55: 27, 0.634; 0.60: 13, 0.652; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.351; 0.40: 5, 0.367; 0.45: 1, 0.370

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 10.642 | 6.10% | 0.917 | 0.383 | 0.252 | 0.508 | -0.037 |
| 6h | 12.885 | 5.57% | 0.933 | 0.483 | 0.251 | 0.510 | 0.550 |
| 24h | 17.853 | 2.53% | 0.905 | 0.496 | 0.250 | 0.504 | 0.457 |
| 7d | 20.947 | 3.35% | 0.901 | 0.499 | 0.250 | 0.513 | 0.493 |
| 30d | 24.168 | 3.69% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.334 | 10.683 | 10.668 | 10.641 | 10.587 | 11.203 | 10.688 | 10.647 | 10.614 | 10.642 |
| 6h | 13.644 | 13.027 | 13.075 | 12.904 | 13.168 | 13.477 | 12.818 | 12.842 | 12.871 | 12.885 |
| 24h | 18.316 | 17.987 | 17.958 | 17.897 | 18.225 | 18.092 | 17.816 | 17.809 | 17.821 | 17.853 |
| 7d | 21.673 | 21.200 | 21.259 | 20.993 | 21.634 | 21.288 | 20.926 | 20.859 | 20.911 | 20.947 |
| 30d | 25.095 | 24.438 | 24.419 | 24.206 | 24.803 | 24.669 | 24.154 | 24.105 | 24.125 | 24.168 |

## Next candle

- candle starting 2026-12-25 21:12 UTC, last close 1574.9
- P(up) 0.5093, return quantiles (bp): {'05': -5.577, '10': -4.297, '25': -2.245, '40': -0.834, '50': 0.084, '60': 0.878, '75': 2.252, '90': 4.245, '95': 5.9}
- changepoint probability 0.0219, regime age 203.2 min
- agent weights: empirical 0.006, ewma 0.098, garch 0.083, har 0.175, bocpd 0.029, hmm 0.021, online_qr 0.302, lgbm 0.286

## Learning log

- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- HMM volatility states (sd, bp per minute): [5.6, 11.96, 30.89], current probabilities: [0.966, 0.031, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-25 21:20 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.514, 'l_abs': 0.701, 'l_hi': 0.795, 'l_lo': 0.753, 'b05': 0.736, 'b25': 0.696, 'b75': 0.746, 'b95': 0.784}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.67, 1.969, 1.941, 2.355, 2.534, 2.743, 2.997, 2.941, 2.984, 3.074, 2.911, 3.036, 3.033, 2.962]}
- calibration offsets (in sigma): {'05': 0.0755, '10': 0.041, '25': 0.0075, '40': 0.014, '50': 0.055, '60': 0.036, '75': 0.0225, '90': -0.081, '95': -0.0755}
