# ETH-USD 60s candle generator - report

- generated: 2026-12-26 14:20 UTC
- last closed candle: 2026-12-26 14:20 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.479 (664) [0.453, 0.503] | 0.496 (2869) [0.484, 0.508] | 0.509 (11022) [0.501, 0.518] | 0.509 (8050) [0.499, 0.519] | 0.500 (56) | 0.500 | flat -0.023 (noise 0.027) |
| colour_clear | 0.549 (774) | 0.533 (5152) [0.523, 0.542] | 0.543 (23026) [0.537, 0.549] | 0.531 (89931) [0.527, 0.535] | 0.544 (65693) [0.540, 0.547] | 0.547 (439) | 0.500 | flat -0.015 (noise 0.010) |
| colour_confident | 0.586 (152) | 0.603 (928) [0.581, 0.628] | 0.582 (4099) [0.569, 0.595] | 0.583 (12170) [0.576, 0.591] | 0.583 (12170) [0.576, 0.591] | 0.654 (107) | 0.500 | flat +0.007 (noise 0.022) |
| colour_next | 0.534 (1432) | 0.529 (9911) [0.525, 0.533] | 0.531 (42902) [0.528, 0.535] | 0.523 (164428) [0.520, 0.525] | 0.531 (120079) [0.528, 0.533] | 0.541 (855) | 0.500 | flat -0.007 (noise 0.007) |
| colour_path | 0.497 (20048) | 0.501 (138677) [0.498, 0.503] | 0.502 (600551) [0.500, 0.503] | 0.501 (2301915) [0.501, 0.502] | 0.502 (1681029) [0.501, 0.502] | 0.496 (11970) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.660 (50) | 0.642 (190) [0.593, 0.702] | 0.607 (1026) [0.582, 0.632] | 0.613 (3192) [0.599, 0.627] | 0.613 (3192) [0.599, 0.627] | 0.667 (27) | 0.500 | flat +0.027 (noise 0.044) |
| reversal_k13_next | 0.309 (42) | 0.348 (328) [0.302, 0.396] | 0.320 (1654) [0.300, 0.341] | 0.318 (7224) [0.310, 0.327] | 0.326 (5119) [0.316, 0.336] | 0.208 (24) | 0.079 | flat +0.007 (noise 0.037) |
| reversal_k13_now | 0.525 (59) | 0.582 (383) [0.535, 0.638] | 0.578 (1555) [0.556, 0.601] | 0.577 (5931) [0.566, 0.588] | 0.576 (4459) [0.563, 0.589] | 0.528 (36) | 0.079 | flat -0.034 (noise 0.036) |
| reversal_k3_next | 0.698 (53) | 0.651 (716) [0.627, 0.676] | 0.627 (3048) [0.614, 0.640] | 0.600 (10536) [0.593, 0.607] | 0.604 (8096) [0.596, 0.613] | 0.741 (27) | 0.297 | flat +0.044 (noise 0.026) |
| reversal_k3_now | 0.940 (83) | 0.941 (442) [0.925, 0.955] | 0.938 (1955) [0.928, 0.946] | 0.935 (6835) [0.931, 0.940] | 0.933 (5072) [0.928, 0.939] | 0.979 (48) | 0.296 | flat -0.000 (noise 0.016) |
| reversal_k5_next | 0.474 (57) | 0.485 (850) [0.456, 0.527] | 0.485 (2667) [0.469, 0.502] | 0.486 (8928) [0.477, 0.495] | 0.483 (6938) [0.473, 0.494] | 0.462 (26) | 0.190 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.850 (60) | 0.845 (413) [0.820, 0.869] | 0.834 (1683) [0.816, 0.851] | 0.821 (6361) [0.812, 0.829] | 0.815 (4750) [0.805, 0.824] | 0.889 (36) | 0.190 | flat -0.011 (noise 0.026) |
| reversal_k8_next | 0.372 (51) | 0.430 (356) [0.404, 0.457] | 0.407 (2001) [0.391, 0.424] | 0.400 (8624) [0.392, 0.409] | 0.402 (6518) [0.393, 0.412] | 0.500 (30) | 0.122 | flat +0.007 (noise 0.034) |
| reversal_k8_now | 0.710 (62) | 0.742 (368) [0.691, 0.797] | 0.720 (1584) [0.699, 0.740] | 0.701 (6093) [0.691, 0.712] | 0.697 (4506) [0.685, 0.709] | 0.719 (32) | 0.123 | flat -0.004 (noise 0.035) |
| overall | 0.503 (22043) | 0.505 (153108) [0.503, 0.508] | 0.506 (662469) [0.505, 0.508] | 0.505 (2537897) [0.504, 0.505] | 0.506 (1854616) [0.505, 0.506] | 0.502 (13140) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07332, 0.104] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5289, 'levels': [{'threshold': 0.07332, 'calls_per_day': 144.2, 'win_rate': 0.5975}, {'threshold': 0.104, 'calls_per_day': 35.8, 'win_rate': 0.6196}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5306}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15164 | 0.373 | 0.533 (14965) | 0.573 (1811) | 0.780 (2595) |
| volatility: normal | 15163 | 0.382 | 0.529 (15104) | 0.608 (1430) | 0.785 (2421) |
| volatility: wild | 15164 | 0.388 | 0.533 (15122) | 0.571 (1133) | 0.771 (2152) |
| session: Asia 00-08 | 15360 | 0.380 | 0.528 (15298) | 0.585 (1541) | 0.783 (2408) |
| session: Europe 08-13 | 9600 | 0.383 | 0.541 (9557) | 0.603 (956) | 0.773 (1563) |
| session: US 13-21 | 14951 | 0.384 | 0.535 (14773) | 0.587 (1367) | 0.775 (2385) |
| session: late 21-24 | 5580 | 0.375 | 0.520 (5563) | 0.537 (510) | 0.791 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.396 | 0.349 | 0.235 | 0.235 | 0.600 | 0.305 | 0.488 | 1.193 |
| 6h | 360 | 0.380 | 0.369 | 0.266 | 0.293 | 0.546 | 0.278 | 0.481 | 1.201 |
| 24h | 1440 | 0.377 | 0.367 | 0.279 | 0.304 | 0.541 | 0.271 | 0.483 | 1.301 |
| 7d | 10080 | 0.371 | 0.366 | 0.290 | 0.322 | 0.529 | 0.259 | 0.484 | 1.244 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.396 / 0.600 / 0.933; 2: 0.387 / 0.550 / 0.900; 3: 0.388 / 0.567 / 0.867; 4: 0.357 / 0.433 / 0.967; 5: 0.376 / 0.600 / 0.867; 6: 0.373 / 0.633 / 0.967; 7: 0.389 / 0.583 / 0.983; 8: 0.369 / 0.567 / 0.983; 9: 0.351 / 0.450 / 1.000; 10: 0.351 / 0.433 / 0.983; 11: 0.395 / 0.617 / 1.000; 12: 0.357 / 0.550 / 1.000; 13: 0.362 / 0.567 / 1.000; 14: 0.352 / 0.533 / 1.000; 15: 0.367 / 0.583 / 1.000
- 6h: 1: 0.380 / 0.546 / 0.917; 2: 0.350 / 0.473 / 0.861; 3: 0.366 / 0.510 / 0.850; 4: 0.361 / 0.501 / 0.886; 5: 0.364 / 0.513 / 0.842; 6: 0.357 / 0.507 / 0.867; 7: 0.358 / 0.501 / 0.892; 8: 0.359 / 0.507 / 0.878; 9: 0.352 / 0.468 / 0.878; 10: 0.348 / 0.457 / 0.897; 11: 0.359 / 0.499 / 0.925; 12: 0.358 / 0.515 / 0.928; 13: 0.356 / 0.524 / 0.939; 14: 0.353 / 0.513 / 0.936; 15: 0.358 / 0.527 / 0.956
- 24h: 1: 0.377 / 0.541 / 0.914; 2: 0.347 / 0.457 / 0.884; 3: 0.363 / 0.517 / 0.883; 4: 0.353 / 0.474 / 0.891; 5: 0.357 / 0.489 / 0.889; 6: 0.359 / 0.510 / 0.892; 7: 0.351 / 0.485 / 0.897; 8: 0.359 / 0.520 / 0.892; 9: 0.350 / 0.479 / 0.889; 10: 0.350 / 0.491 / 0.892; 11: 0.353 / 0.497 / 0.895; 12: 0.354 / 0.508 / 0.894; 13: 0.357 / 0.521 / 0.895; 14: 0.349 / 0.494 / 0.895; 15: 0.355 / 0.501 / 0.899
- 7d: 1: 0.371 / 0.529 / 0.889; 2: 0.355 / 0.486 / 0.899; 3: 0.361 / 0.509 / 0.898; 4: 0.355 / 0.489 / 0.899; 5: 0.358 / 0.503 / 0.898; 6: 0.359 / 0.506 / 0.907; 7: 0.357 / 0.503 / 0.899; 8: 0.356 / 0.501 / 0.898; 9: 0.356 / 0.503 / 0.906; 10: 0.353 / 0.494 / 0.899; 11: 0.354 / 0.496 / 0.898; 12: 0.355 / 0.504 / 0.898; 13: 0.355 / 0.504 / 0.898; 14: 0.356 / 0.508 / 0.899; 15: 0.354 / 0.498 / 0.899
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.495 / 0.900; 3: 0.369 / 0.506 / 0.900; 4: 0.366 / 0.498 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.900; 7: 0.365 / 0.502 / 0.900; 8: 0.365 / 0.503 / 0.899; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.364 / 0.504 / 0.900; 12: 0.363 / 0.502 / 0.900; 13: 0.364 / 0.506 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.364 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.164 (body 0.102, range 0.227); 'price stays where it was' would score 0.126; colour right 0.533; typical miss of the close 5.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.135 (body 0.089, range 0.180); 'price stays where it was' would score 0.131; colour right 0.504; typical miss of the close 6.8 bp; chain ended on the right side 0.522 of 23 chains; n=360
- 24h: match 0.129 (body 0.084, range 0.175); 'price stays where it was' would score 0.129; colour right 0.481; typical miss of the close 8.3 bp; chain ended on the right side 0.474 of 95 chains; n=1440
- 7d: match 0.120 (body 0.079, range 0.161); 'price stays where it was' would score 0.130; colour right 0.499; typical miss of the close 12.1 bp; chain ended on the right side 0.486 of 663 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 14.1 bp; chain ended on the right side 0.494 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.192 / 8.4; 3: 0.162 / 10.6; 4: 0.129 / 11.4; 5: 0.117 / 12.1; 6: 0.122 / 13.5; 7: 0.103 / 14.2; 8: 0.099 / 16.0; 9: 0.089 / 16.4; 10: 0.077 / 17.7; 11: 0.078 / 17.9; 12: 0.074 / 18.5; 13: 0.070 / 18.9; 14: 0.064 / 19.4; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 209414, probability skill vs chance 0.2468, widened contest next: False
  - now: threshold 0.8255, hit rate recent 0.9611 / long run 0.9411
    - 6h: 23 calls (93 a day), hit rate 1.000, chance 0.306, naive rule 0.577, lift 3.27x
    - 24h: 77 calls (77 a day), hit rate 0.961, chance 0.316, naive rule 0.564, lift 3.04x
    - 7d: 459 calls (66 a day), hit rate 0.943, chance 0.315, naive rule 0.556, lift 2.99x
    - 30d: 1976 calls (66 a day), hit rate 0.938, chance 0.304, naive rule 0.527, lift 3.09x
  - next: threshold 0.5881, hit rate recent 0.7168 / long run 0.6448
    - 6h: 16 calls (65 a day), hit rate 0.750, chance 0.306, lift 2.45x
    - 24h: 43 calls (43 a day), hit rate 0.744, chance 0.316, lift 2.35x
    - 7d: 680 calls (97 a day), hit rate 0.651, chance 0.315, lift 2.07x
    - 30d: 2988 calls (100 a day), hit rate 0.629, chance 0.304, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.542; 0.40: 508, 0.564; 0.45: 457, 0.609; 0.50: 397, 0.664; 0.55: 345, 0.718; 0.60: 297, 0.763; 0.65: 246, 0.801; 0.70: 192, 0.841; 0.75: 144, 0.879; 0.80: 98, 0.918; 0.85: 49, 0.948; 0.90: 2, 0.942
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.440; 0.35: 513, 0.482; 0.40: 421, 0.521; 0.45: 338, 0.556; 0.50: 248, 0.578; 0.55: 126, 0.613; 0.60: 30, 0.635; 0.65: 4, 0.706
- **K=5**: model 1797552000, labels learned 209412, probability skill vs chance 0.2408, widened contest next: False
  - now: threshold 0.7012, hit rate recent 0.8812 / long run 0.8398
    - 6h: 15 calls (61 a day), hit rate 1.000, chance 0.200, naive rule 0.467, lift 5.01x
    - 24h: 60 calls (60 a day), hit rate 0.900, chance 0.204, naive rule 0.503, lift 4.40x
    - 7d: 407 calls (58 a day), hit rate 0.845, chance 0.208, naive rule 0.488, lift 4.05x
    - 30d: 1682 calls (56 a day), hit rate 0.834, chance 0.195, naive rule 0.443, lift 4.28x
  - next: threshold 0.4735, hit rate recent 0.5133 / long run 0.488
    - 6h: 7 calls (29 a day), hit rate 0.571, chance 0.200, lift 2.86x
    - 24h: 46 calls (46 a day), hit rate 0.500, chance 0.204, lift 2.45x
    - 7d: 816 calls (117 a day), hit rate 0.480, chance 0.208, lift 2.30x
    - 30d: 2649 calls (88 a day), hit rate 0.484, chance 0.195, lift 2.48x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.440; 0.35: 377, 0.479; 0.40: 312, 0.540; 0.45: 252, 0.600; 0.50: 195, 0.652; 0.55: 146, 0.706; 0.60: 113, 0.747; 0.65: 84, 0.786; 0.70: 55, 0.838; 0.75: 24, 0.869; 0.80: 1, 0.972
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 355, 0.402; 0.35: 268, 0.441; 0.40: 174, 0.475; 0.45: 78, 0.500; 0.50: 21, 0.545; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 209409, probability skill vs chance 0.2249, widened contest next: False
  - now: threshold 0.5734, hit rate recent 0.7226 / long run 0.7241
    - 6h: 13 calls (53 a day), hit rate 0.769, chance 0.133, naive rule 0.411, lift 5.79x
    - 24h: 54 calls (54 a day), hit rate 0.741, chance 0.130, naive rule 0.437, lift 5.69x
    - 7d: 372 calls (53 a day), hit rate 0.737, chance 0.135, naive rule 0.428, lift 5.44x
    - 30d: 1583 calls (53 a day), hit rate 0.721, chance 0.127, naive rule 0.380, lift 5.68x
  - next: threshold 0.3797, hit rate recent 0.4493 / long run 0.4225
    - 6h: 10 calls (41 a day), hit rate 0.400, chance 0.133, lift 3.01x
    - 24h: 46 calls (46 a day), hit rate 0.500, chance 0.130, lift 3.84x
    - 7d: 356 calls (51 a day), hit rate 0.427, chance 0.135, lift 3.15x
    - 30d: 1983 calls (66 a day), hit rate 0.409, chance 0.127, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.418; 0.35: 224, 0.472; 0.40: 167, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.634; 0.55: 68, 0.682; 0.60: 48, 0.729; 0.65: 28, 0.763; 0.70: 11, 0.785; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 177, 0.362; 0.35: 97, 0.394; 0.40: 34, 0.419; 0.45: 8, 0.471; 0.50: 1, 0.460
- **K=13**: model 1798156800, labels learned 209404, probability skill vs chance 0.1739, widened contest next: True
  - now: threshold 0.4649, hit rate recent 0.5369 / long run 0.5773
    - 6h: 17 calls (71 a day), hit rate 0.588, chance 0.083, naive rule 0.355, lift 7.12x
    - 24h: 58 calls (59 a day), hit rate 0.603, chance 0.079, naive rule 0.365, lift 7.64x
    - 7d: 389 calls (56 a day), hit rate 0.576, chance 0.088, naive rule 0.388, lift 6.51x
    - 30d: 1564 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.328, lift 7.06x
  - next: threshold 0.31, hit rate recent 0.3115 / long run 0.3299
    - 6h: 9 calls (38 a day), hit rate 0.222, chance 0.083, lift 2.69x
    - 24h: 39 calls (39 a day), hit rate 0.308, chance 0.079, lift 3.90x
    - 7d: 317 calls (45 a day), hit rate 0.334, chance 0.088, lift 3.78x
    - 30d: 1649 calls (55 a day), hit rate 0.319, chance 0.082, lift 3.90x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.399; 0.35: 114, 0.465; 0.40: 81, 0.514; 0.45: 60, 0.558; 0.50: 42, 0.595; 0.55: 27, 0.631; 0.60: 13, 0.650; 0.65: 3, 0.656; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.348; 0.40: 5, 0.359; 0.45: 1, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 11.139 | 2.18% | 0.917 | 0.433 | 0.252 | 0.467 | 0.277 |
| 6h | 12.585 | 3.02% | 0.908 | 0.497 | 0.250 | 0.493 | 0.291 |
| 24h | 15.171 | 3.30% | 0.915 | 0.502 | 0.250 | 0.512 | 0.467 |
| 7d | 20.070 | 3.24% | 0.900 | 0.500 | 0.250 | 0.513 | 0.502 |
| 30d | 24.146 | 3.63% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.387 | 11.232 | 11.266 | 11.075 | 11.391 | 11.544 | 11.125 | 11.059 | 11.097 | 11.139 |
| 6h | 12.977 | 12.706 | 12.732 | 12.644 | 13.110 | 13.189 | 12.570 | 12.537 | 12.577 | 12.585 |
| 24h | 15.689 | 15.366 | 15.303 | 15.201 | 15.714 | 15.650 | 15.152 | 15.155 | 15.161 | 15.171 |
| 7d | 20.742 | 20.293 | 20.349 | 20.110 | 20.703 | 20.426 | 20.040 | 19.988 | 20.035 | 20.070 |
| 30d | 25.056 | 24.417 | 24.396 | 24.183 | 24.784 | 24.653 | 24.134 | 24.085 | 24.104 | 24.146 |

## Next candle

- candle starting 2026-12-26 14:20 UTC, last close 1576.86
- P(up) 0.489, return quantiles (bp): {'05': -6.037, '10': -4.651, '25': -2.378, '40': -0.855, '50': -0.114, '60': 0.944, '75': 2.44, '90': 4.928, '95': 6.881}
- changepoint probability 0.0499, regime age 63.7 min
- agent weights: empirical 0.011, ewma 0.089, garch 0.101, har 0.194, bocpd 0.008, hmm 0.009, online_qr 0.266, lgbm 0.322

## Learning log

- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- HMM volatility states (sd, bp per minute): [5.17, 11.27, 30.61], current probabilities: [0.967, 0.031, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-26 14:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.45, 'l_abs': 0.693, 'l_hi': 0.78, 'l_lo': 0.745, 'b05': 0.752, 'b25': 0.737, 'b75': 0.658, 'b95': 0.755}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.2, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.5, 1.6], [1.3, 1.6], [1.4, 1.6]], 'cone_width': [1.89, 2.366, 2.38, 3.192, 2.986, 2.809, 3.462, 3.906, 3.964, 3.846, 4.025, 4.033, 4.453, 4.437]}
- calibration offsets (in sigma): {'05': 0.1395, '10': 0.059, '25': 0.0575, '40': 0.026, '50': -0.005, '60': 0.024, '75': -0.0175, '90': -0.089, '95': -0.1195}
