# ETH-USD 60s candle generator - report

- generated: 2026-12-28 03:22 UTC
- last closed candle: 2026-12-28 03:22 UTC (staleness 0.4 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: reversal_k13_now 0.548 in the last 7 days, -0.079 against the 7 before
- WIN RATE FALLING: reversal_k8_now 0.698 in the last 7 days, -0.092 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.485 (670) [0.458, 0.509] | 0.495 (2868) [0.483, 0.508] | 0.509 (11212) [0.501, 0.518] | 0.508 (8240) [0.499, 0.518] | 0.538 (13) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.565 (749) | 0.538 (5325) [0.527, 0.549] | 0.541 (22951) [0.537, 0.545] | 0.531 (91422) [0.527, 0.535] | 0.544 (67184) [0.541, 0.547] | 0.552 (125) | 0.500 | flat -0.006 (noise 0.010) |
| colour_confident | 0.620 (292) | 0.605 (1249) [0.586, 0.621] | 0.589 (4289) [0.577, 0.601] | 0.585 (12706) [0.578, 0.592] | 0.585 (12706) [0.578, 0.592] | 0.596 (47) | 0.500 | flat +0.009 (noise 0.021) |
| colour_next | 0.539 (1434) | 0.531 (10035) [0.527, 0.534] | 0.530 (42901) [0.527, 0.533] | 0.523 (167293) [0.520, 0.526] | 0.531 (122944) [0.529, 0.533] | 0.552 (201) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.511 (20076) | 0.501 (140490) [0.498, 0.504] | 0.502 (600537) [0.501, 0.503] | 0.501 (2342025) [0.501, 0.502] | 0.502 (1721139) [0.501, 0.502] | 0.502 (2814) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.671 (140) | 0.649 (353) [0.609, 0.678] | 0.627 (1154) [0.607, 0.646] | 0.616 (3418) [0.602, 0.629] | 0.616 (3418) [0.602, 0.629] | 0.824 (17) | 0.500 | flat +0.050 (noise 0.040) |
| reversal_k13_next | 0.364 (66) | 0.331 (363) [0.290, 0.373] | 0.323 (1667) [0.303, 0.344] | 0.318 (7338) [0.310, 0.327] | 0.326 (5233) [0.316, 0.336] | 0.429 (7) | 0.079 | flat -0.026 (noise 0.036) |
| reversal_k13_now | 0.549 (51) | 0.548 (398) [0.517, 0.584] | 0.579 (1551) [0.557, 0.601] | 0.576 (6037) [0.566, 0.587] | 0.575 (4565) [0.563, 0.588] | 0.714 (7) | 0.079 | down -0.079 (noise 0.037) |
| reversal_k3_next | 0.625 (56) | 0.639 (602) [0.617, 0.667] | 0.627 (2924) [0.614, 0.641] | 0.601 (10636) [0.593, 0.608] | 0.605 (8196) [0.596, 0.613] | 0.778 (9) | 0.297 | flat +0.013 (noise 0.026) |
| reversal_k3_now | 0.947 (75) | 0.939 (492) [0.925, 0.950] | 0.937 (1995) [0.928, 0.946] | 0.936 (6987) [0.931, 0.940] | 0.934 (5224) [0.928, 0.939] | 1.000 (5) | 0.297 | flat -0.002 (noise 0.016) |
| reversal_k5_next | 0.448 (58) | 0.468 (671) [0.442, 0.516] | 0.485 (2649) [0.468, 0.502] | 0.485 (9034) [0.476, 0.494] | 0.483 (7044) [0.472, 0.494] | 0.571 (7) | 0.190 | flat -0.037 (noise 0.026) |
| reversal_k5_now | 0.823 (62) | 0.828 (412) [0.807, 0.849] | 0.832 (1681) [0.815, 0.849] | 0.821 (6476) [0.812, 0.829] | 0.815 (4865) [0.806, 0.824] | 0.600 (5) | 0.190 | flat -0.032 (noise 0.026) |
| reversal_k8_next | 0.375 (64) | 0.406 (387) [0.386, 0.431] | 0.407 (1980) [0.390, 0.423] | 0.400 (8741) [0.392, 0.409] | 0.402 (6635) [0.393, 0.411] | 0.400 (5) | 0.122 | flat -0.036 (noise 0.034) |
| reversal_k8_now | 0.710 (69) | 0.698 (397) [0.667, 0.728] | 0.722 (1584) [0.704, 0.741] | 0.701 (6211) [0.691, 0.711] | 0.696 (4624) [0.686, 0.708] | 0.833 (6) | 0.123 | down -0.092 (noise 0.033) |
| overall | 0.515 (22107) | 0.505 (154917) [0.502, 0.508] | 0.506 (662337) [0.505, 0.508] | 0.505 (2581990) [0.504, 0.506] | 0.506 (1898709) [0.505, 0.506] | 0.508 (3079) | - | flat -0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0787, 0.1146] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.0787, 'calls_per_day': 150.1, 'win_rate': 0.6066}, {'threshold': 0.1146, 'calls_per_day': 39.1, 'win_rate': 0.6473}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.53}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14945 | 0.372 | 0.529 (14751) | 0.581 (1965) | 0.774 (2557) |
| volatility: normal | 14944 | 0.382 | 0.530 (14882) | 0.609 (1421) | 0.787 (2377) |
| volatility: wild | 14944 | 0.388 | 0.533 (14904) | 0.571 (1105) | 0.769 (2129) |
| session: Asia 00-08 | 15082 | 0.380 | 0.527 (15022) | 0.591 (1607) | 0.782 (2387) |
| session: Europe 08-13 | 9300 | 0.382 | 0.538 (9258) | 0.603 (934) | 0.773 (1509) |
| session: US 13-21 | 14871 | 0.384 | 0.535 (14690) | 0.594 (1372) | 0.777 (2362) |
| session: late 21-24 | 5580 | 0.374 | 0.517 (5567) | 0.538 (578) | 0.769 (805) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.393 | 0.416 | 0.309 | 0.309 | 0.533 | 0.299 | 0.486 | 0.999 |
| 6h | 360 | 0.380 | 0.369 | 0.285 | 0.329 | 0.532 | 0.283 | 0.477 | 1.086 |
| 24h | 1440 | 0.377 | 0.369 | 0.277 | 0.312 | 0.540 | 0.273 | 0.481 | 1.292 |
| 7d | 10080 | 0.377 | 0.371 | 0.283 | 0.317 | 0.532 | 0.264 | 0.490 | 1.255 |
| 30d | 43200 | 0.380 | 0.376 | 0.296 | 0.331 | 0.530 | 0.263 | 0.497 | 1.235 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.393 / 0.533 / 0.900; 2: 0.383 / 0.500 / 1.000; 3: 0.350 / 0.450 / 1.000; 4: 0.364 / 0.500 / 1.000; 5: 0.340 / 0.417 / 1.000; 6: 0.372 / 0.483 / 1.000; 7: 0.389 / 0.567 / 1.000; 8: 0.369 / 0.517 / 1.000; 9: 0.348 / 0.467 / 1.000; 10: 0.414 / 0.650 / 1.000; 11: 0.389 / 0.567 / 1.000; 12: 0.379 / 0.550 / 1.000; 13: 0.350 / 0.467 / 1.000; 14: 0.349 / 0.417 / 1.000; 15: 0.369 / 0.467 / 1.000
- 6h: 1: 0.380 / 0.532 / 0.875; 2: 0.363 / 0.507 / 0.872; 3: 0.367 / 0.532 / 0.878; 4: 0.348 / 0.460 / 0.886; 5: 0.359 / 0.501 / 0.894; 6: 0.364 / 0.501 / 0.886; 7: 0.369 / 0.529 / 0.889; 8: 0.360 / 0.515 / 0.903; 9: 0.361 / 0.515 / 0.886; 10: 0.360 / 0.501 / 0.897; 11: 0.362 / 0.524 / 0.900; 12: 0.366 / 0.538 / 0.900; 13: 0.358 / 0.524 / 0.889; 14: 0.361 / 0.521 / 0.897; 15: 0.364 / 0.521 / 0.883
- 24h: 1: 0.377 / 0.540 / 0.894; 2: 0.358 / 0.505 / 0.893; 3: 0.362 / 0.524 / 0.894; 4: 0.352 / 0.482 / 0.891; 5: 0.360 / 0.514 / 0.888; 6: 0.358 / 0.500 / 0.887; 7: 0.358 / 0.510 / 0.886; 8: 0.359 / 0.524 / 0.894; 9: 0.353 / 0.503 / 0.892; 10: 0.355 / 0.508 / 0.896; 11: 0.358 / 0.518 / 0.899; 12: 0.357 / 0.513 / 0.901; 13: 0.347 / 0.487 / 0.901; 14: 0.356 / 0.517 / 0.901; 15: 0.352 / 0.518 / 0.897
- 7d: 1: 0.377 / 0.532 / 0.893; 2: 0.360 / 0.486 / 0.900; 3: 0.365 / 0.513 / 0.900; 4: 0.359 / 0.488 / 0.900; 5: 0.362 / 0.503 / 0.900; 6: 0.363 / 0.510 / 0.899; 7: 0.360 / 0.500 / 0.899; 8: 0.359 / 0.505 / 0.899; 9: 0.358 / 0.497 / 0.899; 10: 0.357 / 0.495 / 0.900; 11: 0.358 / 0.499 / 0.900; 12: 0.359 / 0.504 / 0.900; 13: 0.357 / 0.501 / 0.899; 14: 0.360 / 0.507 / 0.900; 15: 0.358 / 0.502 / 0.899
- 30d: 1: 0.380 / 0.530 / 0.895; 2: 0.366 / 0.496 / 0.899; 3: 0.369 / 0.507 / 0.900; 4: 0.365 / 0.497 / 0.899; 5: 0.367 / 0.502 / 0.900; 6: 0.366 / 0.501 / 0.899; 7: 0.365 / 0.502 / 0.900; 8: 0.365 / 0.504 / 0.900; 9: 0.365 / 0.506 / 0.900; 10: 0.364 / 0.502 / 0.900; 11: 0.364 / 0.505 / 0.900; 12: 0.363 / 0.503 / 0.900; 13: 0.364 / 0.504 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.363 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.124 (body 0.093, range 0.154); 'price stays where it was' would score 0.157; colour right 0.450; typical miss of the close 15.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.091 (body 0.058, range 0.124); 'price stays where it was' would score 0.109; colour right 0.515; typical miss of the close 17.0 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.121 (body 0.079, range 0.162); 'price stays where it was' would score 0.134; colour right 0.517; typical miss of the close 10.0 bp; chain ended on the right side 0.531 of 96 chains; n=1440
- 7d: match 0.123 (body 0.081, range 0.165); 'price stays where it was' would score 0.131; colour right 0.502; typical miss of the close 11.5 bp; chain ended on the right side 0.488 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.133; colour right 0.504; typical miss of the close 14.0 bp; chain ended on the right side 0.495 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.191 / 8.3; 3: 0.161 / 10.5; 4: 0.130 / 11.3; 5: 0.118 / 11.9; 6: 0.121 / 13.5; 7: 0.101 / 14.2; 8: 0.098 / 16.0; 9: 0.090 / 16.2; 10: 0.077 / 17.5; 11: 0.077 / 17.7; 12: 0.073 / 18.3; 13: 0.068 / 18.8; 14: 0.063 / 19.3; 15: 0.060 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 211636, probability skill vs chance 0.2305, widened contest next: False
  - now: threshold 0.8443, hit rate recent 0.9368 / long run 0.9389
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.287, naive rule 0.475, lift 3.21x
    - 24h: 68 calls (68 a day), hit rate 0.941, chance 0.310, naive rule 0.534, lift 3.03x
    - 7d: 490 calls (70 a day), hit rate 0.939, chance 0.303, naive rule 0.530, lift 3.10x
    - 30d: 1994 calls (66 a day), hit rate 0.937, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5882, hit rate recent 0.6559 / long run 0.6407
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.287, lift 2.78x
    - 24h: 57 calls (57 a day), hit rate 0.614, chance 0.310, lift 1.98x
    - 7d: 599 calls (86 a day), hit rate 0.636, chance 0.303, lift 2.10x
    - 30d: 2922 calls (97 a day), hit rate 0.627, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 535, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.608; 0.50: 396, 0.663; 0.55: 344, 0.717; 0.60: 296, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 143, 0.878; 0.80: 98, 0.915; 0.85: 49, 0.947; 0.90: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 609, 0.439; 0.35: 515, 0.480; 0.40: 423, 0.517; 0.45: 340, 0.550; 0.50: 251, 0.573; 0.55: 129, 0.609; 0.60: 32, 0.637; 0.65: 4, 0.707
- **K=5**: model 1798416000, labels learned 211634, probability skill vs chance 0.221, widened contest next: False
  - now: threshold 0.7023, hit rate recent 0.8097 / long run 0.8314
    - 6h: 11 calls (45 a day), hit rate 0.636, chance 0.180, naive rule 0.388, lift 3.54x
    - 24h: 57 calls (57 a day), hit rate 0.825, chance 0.193, naive rule 0.444, lift 4.27x
    - 7d: 407 calls (58 a day), hit rate 0.826, chance 0.195, naive rule 0.450, lift 4.24x
    - 30d: 1679 calls (56 a day), hit rate 0.831, chance 0.194, naive rule 0.442, lift 4.29x
  - next: threshold 0.4746, hit rate recent 0.4656 / long run 0.484
    - 6h: 11 calls (45 a day), hit rate 0.455, chance 0.180, lift 2.53x
    - 24h: 52 calls (52 a day), hit rate 0.442, chance 0.193, lift 2.29x
    - 7d: 652 calls (93 a day), hit rate 0.468, chance 0.195, lift 2.40x
    - 30d: 2646 calls (88 a day), hit rate 0.485, chance 0.194, lift 2.50x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.439; 0.35: 377, 0.477; 0.40: 312, 0.537; 0.45: 252, 0.597; 0.50: 195, 0.649; 0.55: 146, 0.703; 0.60: 113, 0.745; 0.65: 83, 0.782; 0.70: 54, 0.836; 0.75: 24, 0.868; 0.80: 1, 0.971
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 357, 0.398; 0.35: 269, 0.435; 0.40: 175, 0.470; 0.45: 80, 0.497; 0.50: 21, 0.552; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1798416000, labels learned 211631, probability skill vs chance 0.201, widened contest next: True
  - now: threshold 0.5809, hit rate recent 0.6892 / long run 0.7186
    - 6h: 12 calls (49 a day), hit rate 0.500, chance 0.111, naive rule 0.303, lift 4.49x
    - 24h: 66 calls (66 a day), hit rate 0.727, chance 0.124, naive rule 0.373, lift 5.86x
    - 7d: 394 calls (56 a day), hit rate 0.701, chance 0.123, naive rule 0.376, lift 5.70x
    - 30d: 1584 calls (53 a day), hit rate 0.722, chance 0.126, naive rule 0.378, lift 5.71x
  - next: threshold 0.3841, hit rate recent 0.3802 / long run 0.4121
    - 6h: 9 calls (37 a day), hit rate 0.222, chance 0.111, lift 1.99x
    - 24h: 55 calls (55 a day), hit rate 0.418, chance 0.124, lift 3.37x
    - 7d: 387 calls (55 a day), hit rate 0.408, chance 0.123, lift 3.32x
    - 30d: 1979 calls (66 a day), hit rate 0.407, chance 0.126, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.417; 0.35: 224, 0.471; 0.40: 167, 0.535; 0.45: 122, 0.591; 0.50: 91, 0.634; 0.55: 68, 0.683; 0.60: 48, 0.733; 0.65: 28, 0.765; 0.70: 11, 0.793; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 178, 0.361; 0.35: 98, 0.393; 0.40: 34, 0.417; 0.45: 8, 0.484; 0.50: 1, 0.500
- **K=13**: model 1798416000, labels learned 211626, probability skill vs chance 0.1775, widened contest next: True
  - now: threshold 0.4789, hit rate recent 0.5437 / long run 0.5749
    - 6h: 13 calls (54 a day), hit rate 0.462, chance 0.080, naive rule 0.275, lift 5.79x
    - 24h: 53 calls (54 a day), hit rate 0.566, chance 0.080, naive rule 0.330, lift 7.08x
    - 7d: 397 calls (57 a day), hit rate 0.552, chance 0.078, naive rule 0.324, lift 7.08x
    - 30d: 1552 calls (52 a day), hit rate 0.579, chance 0.082, naive rule 0.328, lift 7.10x
  - next: threshold 0.2997, hit rate recent 0.3542 / long run 0.3346
    - 6h: 14 calls (58 a day), hit rate 0.286, chance 0.080, lift 3.58x
    - 24h: 64 calls (65 a day), hit rate 0.406, chance 0.080, lift 5.08x
    - 7d: 366 calls (52 a day), hit rate 0.336, chance 0.078, lift 4.31x
    - 30d: 1666 calls (56 a day), hit rate 0.324, chance 0.082, lift 3.98x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.399; 0.35: 113, 0.467; 0.40: 81, 0.516; 0.45: 60, 0.561; 0.50: 42, 0.594; 0.55: 27, 0.635; 0.60: 13, 0.660; 0.65: 3, 0.674; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.320; 0.35: 22, 0.352; 0.40: 5, 0.360; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 18.164 | 3.09% | 0.900 | 0.417 | 0.248 | 0.583 | 0.241 |
| 6h | 20.225 | 4.20% | 0.892 | 0.450 | 0.251 | 0.485 | 0.278 |
| 24h | 15.730 | 2.96% | 0.897 | 0.495 | 0.250 | 0.515 | 0.385 |
| 7d | 18.989 | 2.87% | 0.899 | 0.500 | 0.250 | 0.513 | 0.535 |
| 30d | 23.908 | 3.53% | 0.900 | 0.500 | 0.250 | 0.516 | 0.687 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 18.742 | 18.553 | 18.779 | 18.217 | 18.580 | 18.261 | 18.110 | 18.174 | 18.177 | 18.164 |
| 6h | 21.112 | 20.327 | 20.672 | 20.254 | 20.468 | 20.423 | 20.162 | 20.177 | 20.173 | 20.225 |
| 24h | 16.209 | 15.970 | 15.936 | 15.769 | 16.108 | 15.976 | 15.726 | 15.701 | 15.708 | 15.730 |
| 7d | 19.551 | 19.169 | 19.203 | 19.034 | 19.489 | 19.301 | 18.972 | 18.949 | 18.960 | 18.989 |
| 30d | 24.782 | 24.177 | 24.161 | 23.946 | 24.545 | 24.422 | 23.897 | 23.847 | 23.867 | 23.908 |

## Next candle

- candle starting 2026-12-28 03:22 UTC, last close 1557.53
- P(up) 0.4948, return quantiles (bp): {'05': -9.809, '10': -7.43, '25': -4.126, '40': -1.859, '50': -0.07, '60': 1.401, '75': 3.321, '90': 6.772, '95': 9.526}
- changepoint probability 0.0393, regime age 165.5 min
- agent weights: empirical 0.005, ewma 0.040, garch 0.027, har 0.197, bocpd 0.018, hmm 0.048, online_qr 0.290, lgbm 0.376

## Learning log

- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- HMM volatility states (sd, bp per minute): [4.1, 8.08, 24.39], current probabilities: [0.546, 0.42, 0.035]
- live generator: {'versions': 60, 'latest_effective': '2026-12-28 03:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.445, 'l_abs': 0.722, 'l_hi': 0.748, 'l_lo': 0.682, 'b05': 0.791, 'b25': 0.744, 'b75': 0.693, 'b95': 0.766}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.3, 1.5], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6]], 'cone_width': [1.773, 2.176, 2.517, 2.935, 3.781, 4.092, 3.887, 4.3, 4.192, 4.319, 4.52, 5.106, 4.901, 5.966]}
- calibration offsets (in sigma): {'05': -0.0295, '10': -0.029, '25': -0.1075, '40': -0.106, '50': -0.045, '60': -0.004, '75': -0.0525, '90': -0.071, '95': -0.0505}
