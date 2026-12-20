# ETH-USD 60s candle generator - report

- generated: 2026-12-20 19:43 UTC
- last closed candle: 2026-12-20 19:43 UTC (staleness 0.7 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- 24h coverage of the 50% interval is 0.459

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.494 (89) | 0.498 (665) [0.486, 0.510] | 0.501 (2870) [0.488, 0.513] | 0.511 (10447) [0.503, 0.520] | 0.511 (7475) [0.501, 0.522] | 0.455 (77) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.557 (614) | 0.549 (5275) [0.544, 0.554] | 0.548 (23166) [0.542, 0.553] | 0.531 (85393) [0.527, 0.535] | 0.545 (61155) [0.541, 0.548] | 0.528 (585) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.610 (146) | 0.603 (974) [0.581, 0.628] | 0.576 (4478) [0.566, 0.587] | 0.582 (11388) [0.575, 0.590] | 0.582 (11388) [0.575, 0.590] | 0.683 (60) | 0.500 | flat +0.019 (noise 0.023) |
| colour_next | 0.538 (1302) | 0.537 (9900) [0.532, 0.542] | 0.533 (42905) [0.529, 0.537] | 0.522 (155819) [0.519, 0.525] | 0.531 (111470) [0.529, 0.534] | 0.530 (1182) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.504 (18151) | 0.502 (138523) [0.498, 0.506] | 0.502 (600593) [0.501, 0.503] | 0.501 (2181389) [0.501, 0.502] | 0.502 (1560503) [0.501, 0.502] | 0.508 (16548) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.627 (59) | 0.619 (286) [0.574, 0.667] | 0.591 (1248) [0.568, 0.614] | 0.612 (3061) [0.597, 0.625] | 0.612 (3061) [0.597, 0.625] | 1.000 (4) | 0.500 | flat +0.016 (noise 0.043) |
| reversal_k13_next | 0.356 (45) | 0.347 (343) [0.310, 0.387] | 0.327 (1694) [0.307, 0.347] | 0.317 (6941) [0.308, 0.325] | 0.324 (4836) [0.315, 0.335] | 0.433 (30) | 0.079 | flat +0.056 (noise 0.034) |
| reversal_k13_now | 0.628 (43) | 0.614 (326) [0.589, 0.643] | 0.589 (1507) [0.565, 0.612] | 0.577 (5591) [0.566, 0.588] | 0.575 (4119) [0.562, 0.589] | 0.725 (40) | 0.079 | flat +0.047 (noise 0.038) |
| reversal_k3_next | 0.688 (96) | 0.617 (723) [0.592, 0.643] | 0.615 (3348) [0.602, 0.629] | 0.598 (9916) [0.590, 0.605] | 0.601 (7476) [0.592, 0.610] | 0.657 (105) | 0.296 | flat +0.016 (noise 0.025) |
| reversal_k3_now | 0.977 (44) | 0.944 (408) [0.922, 0.965] | 0.936 (1916) [0.927, 0.945] | 0.935 (6437) [0.930, 0.940] | 0.933 (4674) [0.927, 0.939] | 0.938 (48) | 0.296 | flat +0.014 (noise 0.016) |
| reversal_k5_next | 0.540 (100) | 0.509 (709) [0.484, 0.533] | 0.493 (2222) [0.474, 0.511] | 0.486 (8178) [0.477, 0.496] | 0.484 (6188) [0.473, 0.495] | 0.503 (149) | 0.189 | flat +0.045 (noise 0.029) |
| reversal_k5_now | 0.881 (59) | 0.854 (377) [0.817, 0.891] | 0.828 (1704) [0.811, 0.845] | 0.820 (6007) [0.811, 0.829] | 0.813 (4396) [0.803, 0.823] | 0.909 (44) | 0.189 | flat +0.045 (noise 0.032) |
| reversal_k8_next | 0.477 (44) | 0.433 (480) [0.410, 0.463] | 0.408 (2163) [0.389, 0.427] | 0.400 (8312) [0.391, 0.408] | 0.401 (6206) [0.391, 0.411] | 0.441 (34) | 0.122 | flat +0.058 (noise 0.031) |
| reversal_k8_now | 0.829 (41) | 0.762 (328) [0.736, 0.790] | 0.711 (1607) [0.692, 0.730] | 0.699 (5766) [0.688, 0.710] | 0.694 (4179) [0.682, 0.706] | 0.897 (39) | 0.123 | up +0.075 (noise 0.034) |
| overall | 0.510 (20014) | 0.507 (152782) [0.503, 0.511] | 0.507 (662529) [0.505, 0.508] | 0.505 (2404803) [0.504, 0.506] | 0.506 (1721522) [0.505, 0.507] | 0.513 (18296) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07575, 0.1155] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5343, 'levels': [{'threshold': 0.07575, 'calls_per_day': 140.7, 'win_rate': 0.5968}, {'threshold': 0.1155, 'calls_per_day': 35.4, 'win_rate': 0.5913}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42904, 'rate': 0.5328}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15272 | 0.375 | 0.533 (15072) | 0.572 (2035) | 0.779 (2618) |
| volatility: normal | 15271 | 0.384 | 0.532 (15218) | 0.588 (1505) | 0.777 (2377) |
| volatility: wild | 15271 | 0.390 | 0.535 (15233) | 0.574 (1149) | 0.777 (2179) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15299) | 0.572 (1618) | 0.789 (2351) |
| session: Europe 08-13 | 9600 | 0.385 | 0.541 (9565) | 0.596 (1059) | 0.780 (1543) |
| session: US 13-21 | 15274 | 0.386 | 0.537 (15100) | 0.592 (1434) | 0.757 (2426) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5559) | 0.524 (578) | 0.799 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.365 | 0.344 | 0.230 | 0.230 | 0.517 | 0.261 | 0.468 | 1.168 |
| 6h | 360 | 0.366 | 0.363 | 0.248 | 0.296 | 0.556 | 0.260 | 0.472 | 1.489 |
| 24h | 1440 | 0.370 | 0.363 | 0.266 | 0.308 | 0.527 | 0.261 | 0.480 | 1.154 |
| 7d | 10080 | 0.380 | 0.374 | 0.304 | 0.338 | 0.534 | 0.265 | 0.495 | 1.262 |
| 30d | 43200 | 0.383 | 0.377 | 0.298 | 0.332 | 0.533 | 0.266 | 0.500 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.365 / 0.517 / 0.933; 2: 0.337 / 0.450 / 0.900; 3: 0.356 / 0.600 / 0.933; 4: 0.346 / 0.500 / 0.917; 5: 0.337 / 0.500 / 0.917; 6: 0.321 / 0.367 / 0.900; 7: 0.346 / 0.483 / 0.883; 8: 0.346 / 0.517 / 0.867; 9: 0.320 / 0.433 / 0.850; 10: 0.319 / 0.550 / 0.833; 11: 0.332 / 0.533 / 0.817; 12: 0.360 / 0.617 / 0.800; 13: 0.345 / 0.617 / 0.783; 14: 0.365 / 0.633 / 0.800; 15: 0.353 / 0.500 / 0.783
- 6h: 1: 0.366 / 0.556 / 0.947; 2: 0.349 / 0.489 / 0.944; 3: 0.358 / 0.556 / 0.956; 4: 0.351 / 0.500 / 0.958; 5: 0.359 / 0.511 / 0.961; 6: 0.343 / 0.447 / 0.964; 7: 0.357 / 0.536 / 0.950; 8: 0.357 / 0.531 / 0.947; 9: 0.345 / 0.503 / 0.950; 10: 0.346 / 0.539 / 0.939; 11: 0.356 / 0.531 / 0.939; 12: 0.354 / 0.528 / 0.933; 13: 0.354 / 0.522 / 0.928; 14: 0.359 / 0.511 / 0.928; 15: 0.353 / 0.503 / 0.922
- 24h: 1: 0.370 / 0.527 / 0.906; 2: 0.354 / 0.488 / 0.941; 3: 0.361 / 0.513 / 0.945; 4: 0.355 / 0.491 / 0.940; 5: 0.363 / 0.518 / 0.942; 6: 0.356 / 0.493 / 0.987; 7: 0.357 / 0.516 / 0.941; 8: 0.364 / 0.526 / 0.943; 9: 0.361 / 0.536 / 0.981; 10: 0.356 / 0.512 / 0.942; 11: 0.359 / 0.506 / 0.936; 12: 0.356 / 0.511 / 0.934; 13: 0.358 / 0.508 / 0.928; 14: 0.358 / 0.507 / 0.924; 15: 0.354 / 0.499 / 0.927
- 7d: 1: 0.380 / 0.534 / 0.896; 2: 0.367 / 0.503 / 0.906; 3: 0.366 / 0.497 / 0.906; 4: 0.364 / 0.496 / 0.898; 5: 0.366 / 0.500 / 0.912; 6: 0.365 / 0.495 / 0.906; 7: 0.364 / 0.501 / 0.899; 8: 0.365 / 0.507 / 0.898; 9: 0.365 / 0.506 / 0.914; 10: 0.365 / 0.505 / 0.899; 11: 0.362 / 0.499 / 0.898; 12: 0.365 / 0.509 / 0.904; 13: 0.364 / 0.505 / 0.898; 14: 0.362 / 0.495 / 0.900; 15: 0.363 / 0.494 / 0.903
- 30d: 1: 0.383 / 0.533 / 0.898; 2: 0.368 / 0.496 / 0.901; 3: 0.370 / 0.506 / 0.902; 4: 0.367 / 0.499 / 0.901; 5: 0.369 / 0.502 / 0.901; 6: 0.366 / 0.497 / 0.900; 7: 0.366 / 0.504 / 0.901; 8: 0.366 / 0.505 / 0.901; 9: 0.366 / 0.505 / 0.901; 10: 0.366 / 0.505 / 0.901; 11: 0.366 / 0.506 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.502 / 0.900; 14: 0.363 / 0.500 / 0.900; 15: 0.364 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.155 (body 0.105, range 0.206); 'price stays where it was' would score 0.237; colour right 0.583; typical miss of the close 7.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.126 (body 0.079, range 0.172); 'price stays where it was' would score 0.149; colour right 0.511; typical miss of the close 13.7 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.113 (body 0.075, range 0.151); 'price stays where it was' would score 0.133; colour right 0.509; typical miss of the close 12.0 bp; chain ended on the right side 0.505 of 95 chains; n=1440
- 7d: match 0.120 (body 0.077, range 0.163); 'price stays where it was' would score 0.130; colour right 0.501; typical miss of the close 14.2 bp; chain ended on the right side 0.495 of 664 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.3 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.8; 2: 0.196 / 8.7; 3: 0.163 / 10.8; 4: 0.129 / 11.7; 5: 0.118 / 12.4; 6: 0.120 / 14.1; 7: 0.107 / 14.5; 8: 0.099 / 16.2; 9: 0.089 / 16.6; 10: 0.080 / 18.1; 11: 0.083 / 17.9; 12: 0.078 / 18.5; 13: 0.074 / 18.8; 14: 0.070 / 19.6; 15: 0.064 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 201097, probability skill vs chance 0.2644, widened contest next: False
  - now: threshold 0.8462, hit rate recent 0.9514 / long run 0.9384
    - 6h: 9 calls (37 a day), hit rate 1.000, chance 0.313, naive rule 0.584, lift 3.20x
    - 24h: 55 calls (55 a day), hit rate 0.945, chance 0.318, naive rule 0.550, lift 2.97x
    - 7d: 407 calls (58 a day), hit rate 0.941, chance 0.313, naive rule 0.543, lift 3.01x
    - 30d: 1911 calls (64 a day), hit rate 0.936, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5638, hit rate recent 0.6538 / long run 0.6256
    - 6h: 25 calls (101 a day), hit rate 0.560, chance 0.313, lift 1.79x
    - 24h: 126 calls (126 a day), hit rate 0.651, chance 0.318, lift 2.04x
    - 7d: 741 calls (106 a day), hit rate 0.626, chance 0.313, lift 2.00x
    - 30d: 3320 calls (111 a day), hit rate 0.619, chance 0.304, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.518; 0.35: 535, 0.542; 0.40: 506, 0.566; 0.45: 455, 0.613; 0.50: 395, 0.667; 0.55: 345, 0.719; 0.60: 296, 0.763; 0.65: 243, 0.800; 0.70: 191, 0.838; 0.75: 144, 0.877; 0.80: 98, 0.912; 0.85: 44, 0.950; 0.90: 1, 0.929
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.441; 0.35: 508, 0.484; 0.40: 410, 0.523; 0.45: 326, 0.557; 0.50: 234, 0.581; 0.55: 111, 0.616; 0.60: 25, 0.623; 0.65: 3, 0.686
- **K=5**: model 1797552000, labels learned 201095, probability skill vs chance 0.2507, widened contest next: False
  - now: threshold 0.6935, hit rate recent 0.8867 / long run 0.8386
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.221, naive rule 0.556, lift 4.53x
    - 24h: 54 calls (54 a day), hit rate 0.889, chance 0.203, naive rule 0.459, lift 4.38x
    - 7d: 368 calls (53 a day), hit rate 0.864, chance 0.204, naive rule 0.467, lift 4.23x
    - 30d: 1694 calls (56 a day), hit rate 0.831, chance 0.194, naive rule 0.441, lift 4.27x
  - next: threshold 0.3937, hit rate recent 0.5528 / long run 0.5012
    - 6h: 45 calls (184 a day), hit rate 0.578, chance 0.221, lift 2.61x
    - 24h: 175 calls (176 a day), hit rate 0.497, chance 0.203, lift 2.45x
    - 7d: 794 calls (114 a day), hit rate 0.509, chance 0.204, lift 2.49x
    - 30d: 2331 calls (78 a day), hit rate 0.493, chance 0.194, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.478; 0.40: 311, 0.541; 0.45: 250, 0.601; 0.50: 192, 0.653; 0.55: 146, 0.704; 0.60: 114, 0.744; 0.65: 86, 0.783; 0.70: 55, 0.835; 0.75: 24, 0.867; 0.80: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 347, 0.404; 0.35: 262, 0.441; 0.40: 167, 0.477; 0.45: 71, 0.503; 0.50: 18, 0.545; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 201092, probability skill vs chance 0.2361, widened contest next: False
  - now: threshold 0.5718, hit rate recent 0.8383 / long run 0.7344
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.137, naive rule 0.484, lift 7.29x
    - 24h: 46 calls (46 a day), hit rate 0.891, chance 0.128, naive rule 0.394, lift 6.95x
    - 7d: 318 calls (45 a day), hit rate 0.789, chance 0.138, naive rule 0.415, lift 5.71x
    - 30d: 1594 calls (53 a day), hit rate 0.716, chance 0.128, naive rule 0.379, lift 5.61x
  - next: threshold 0.3805, hit rate recent 0.4596 / long run 0.4169
    - 24h: 44 calls (44 a day), hit rate 0.455, chance 0.128, lift 3.54x
    - 7d: 463 calls (66 a day), hit rate 0.436, chance 0.138, lift 3.15x
    - 30d: 2126 calls (71 a day), hit rate 0.410, chance 0.128, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.420; 0.35: 225, 0.474; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 90, 0.636; 0.55: 70, 0.677; 0.60: 48, 0.726; 0.65: 28, 0.764; 0.70: 12, 0.783; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 94, 0.399; 0.40: 36, 0.425; 0.45: 10, 0.486; 0.50: 2, 0.529; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 201087, probability skill vs chance 0.221, widened contest next: False
  - now: threshold 0.4754, hit rate recent 0.6653 / long run 0.5989
    - 6h: 10 calls (42 a day), hit rate 0.900, chance 0.083, naive rule 0.481, lift 10.89x
    - 24h: 49 calls (50 a day), hit rate 0.714, chance 0.076, naive rule 0.337, lift 9.42x
    - 7d: 319 calls (46 a day), hit rate 0.627, chance 0.093, naive rule 0.379, lift 6.74x
    - 30d: 1508 calls (50 a day), hit rate 0.593, chance 0.083, naive rule 0.330, lift 7.14x
  - next: threshold 0.3188, hit rate recent 0.4024 / long run 0.3319
    - 6h: 5 calls (21 a day), hit rate 0.400, chance 0.083, lift 4.84x
    - 24h: 34 calls (34 a day), hit rate 0.412, chance 0.076, lift 5.43x
    - 7d: 349 calls (50 a day), hit rate 0.358, chance 0.093, lift 3.85x
    - 30d: 1671 calls (56 a day), hit rate 0.328, chance 0.083, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.473; 0.40: 80, 0.531; 0.45: 58, 0.570; 0.50: 41, 0.605; 0.55: 26, 0.647; 0.60: 12, 0.655; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.322; 0.35: 22, 0.363; 0.40: 5, 0.387; 0.45: 1, 0.409

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 17.481 | 3.00% | 0.933 | 0.483 | 0.252 | 0.483 | 0.324 |
| 6h | 25.916 | 5.73% | 0.925 | 0.533 | 0.249 | 0.514 | 0.329 |
| 24h | 18.810 | 2.69% | 0.888 | 0.459 | 0.251 | 0.508 | 0.385 |
| 7d | 22.829 | 3.05% | 0.901 | 0.502 | 0.250 | 0.510 | 0.514 |
| 30d | 24.871 | 3.97% | 0.901 | 0.501 | 0.250 | 0.515 | 0.692 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 18.021 | 17.917 | 17.599 | 17.905 | 19.222 | 18.103 | 17.500 | 17.568 | 17.613 | 17.481 |
| 6h | 27.491 | 26.502 | 26.296 | 26.185 | 27.854 | 26.358 | 26.346 | 26.011 | 25.973 | 25.916 |
| 24h | 19.329 | 19.039 | 18.958 | 18.812 | 19.736 | 19.109 | 18.864 | 18.690 | 18.709 | 18.810 |
| 7d | 23.547 | 23.106 | 23.117 | 22.851 | 23.559 | 23.212 | 22.827 | 22.738 | 22.786 | 22.829 |
| 30d | 25.900 | 25.163 | 25.113 | 24.903 | 25.530 | 25.400 | 24.858 | 24.804 | 24.828 | 24.871 |

## Next candle

- candle starting 2026-12-20 19:43 UTC, last close 1551.86
- P(up) 0.5052, return quantiles (bp): {'05': -7.582, '10': -4.977, '25': -2.673, '40': -0.851, '50': 0.05, '60': 0.857, '75': 2.878, '90': 5.906, '95': 8.348}
- changepoint probability 0.0255, regime age 48.5 min
- agent weights: empirical 0.004, ewma 0.040, garch 0.081, har 0.183, bocpd 0.003, hmm 0.037, online_qr 0.139, lgbm 0.513

## Learning log

- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- HMM volatility states (sd, bp per minute): [5.69, 12.6, 48.46], current probabilities: [0.974, 0.026, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-20 19:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.255, 'l_abs': 0.541, 'l_hi': 0.596, 'l_lo': 0.586, 'b05': 0.579, 'b25': 0.559, 'b75': 0.489, 'b95': 0.546}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.2, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.163, 1.265, 1.586, 1.64, 1.95, 1.948, 2.046, 2.451, 2.343, 2.667, 3.024, 3.555, 4.338, 4.154]}
- calibration offsets (in sigma): {'05': 0.111, '10': 0.172, '25': 0.055, '40': 0.018, '50': 0.0, '60': -0.048, '75': -0.055, '90': -0.092, '95': -0.081}
