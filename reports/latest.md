# ETH-USD 60s candle generator - report

- generated: 2026-12-20 15:52 UTC
- last closed candle: 2026-12-20 15:52 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- OFF TRACK: 24h candle score 0.340 is below the naive 'typical candle' baseline 0.342

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.494 (89) | 0.498 (665) [0.486, 0.510] | 0.501 (2870) [0.488, 0.513] | 0.511 (10447) [0.503, 0.520] | 0.511 (7475) [0.501, 0.522] | 0.452 (62) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.557 (614) | 0.549 (5275) [0.544, 0.554] | 0.548 (23166) [0.542, 0.553] | 0.531 (85393) [0.527, 0.535] | 0.545 (61155) [0.541, 0.548] | 0.533 (486) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.610 (146) | 0.603 (974) [0.581, 0.628] | 0.576 (4478) [0.566, 0.587] | 0.582 (11388) [0.575, 0.590] | 0.582 (11388) [0.575, 0.590] | 0.673 (52) | 0.500 | flat +0.019 (noise 0.023) |
| colour_next | 0.538 (1302) | 0.537 (9900) [0.532, 0.542] | 0.533 (42905) [0.529, 0.537] | 0.522 (155819) [0.519, 0.525] | 0.531 (111470) [0.529, 0.534] | 0.529 (951) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.504 (18151) | 0.502 (138523) [0.498, 0.506] | 0.502 (600593) [0.501, 0.503] | 0.501 (2181389) [0.501, 0.502] | 0.502 (1560503) [0.501, 0.502] | 0.506 (13314) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.627 (59) | 0.619 (286) [0.574, 0.667] | 0.591 (1248) [0.568, 0.614] | 0.612 (3061) [0.597, 0.625] | 0.612 (3061) [0.597, 0.625] | 1.000 (3) | 0.500 | flat +0.016 (noise 0.043) |
| reversal_k13_next | 0.356 (45) | 0.347 (343) [0.310, 0.387] | 0.327 (1694) [0.307, 0.347] | 0.317 (6941) [0.308, 0.325] | 0.324 (4836) [0.315, 0.335] | 0.444 (27) | 0.079 | flat +0.056 (noise 0.034) |
| reversal_k13_now | 0.628 (43) | 0.614 (326) [0.589, 0.643] | 0.589 (1507) [0.565, 0.612] | 0.577 (5591) [0.566, 0.588] | 0.575 (4119) [0.562, 0.589] | 0.688 (32) | 0.079 | flat +0.047 (noise 0.038) |
| reversal_k3_next | 0.688 (96) | 0.617 (723) [0.592, 0.643] | 0.615 (3348) [0.602, 0.629] | 0.598 (9916) [0.590, 0.605] | 0.601 (7476) [0.592, 0.610] | 0.656 (90) | 0.296 | flat +0.016 (noise 0.025) |
| reversal_k3_now | 0.977 (44) | 0.944 (408) [0.922, 0.965] | 0.936 (1916) [0.927, 0.945] | 0.935 (6437) [0.930, 0.940] | 0.933 (4674) [0.927, 0.939] | 0.927 (41) | 0.296 | flat +0.014 (noise 0.016) |
| reversal_k5_next | 0.540 (100) | 0.509 (709) [0.484, 0.533] | 0.493 (2222) [0.474, 0.511] | 0.486 (8178) [0.477, 0.496] | 0.484 (6188) [0.473, 0.495] | 0.483 (120) | 0.189 | flat +0.045 (noise 0.029) |
| reversal_k5_now | 0.881 (59) | 0.854 (377) [0.817, 0.891] | 0.828 (1704) [0.811, 0.845] | 0.820 (6007) [0.811, 0.829] | 0.813 (4396) [0.803, 0.823] | 0.886 (35) | 0.189 | flat +0.045 (noise 0.032) |
| reversal_k8_next | 0.477 (44) | 0.433 (480) [0.410, 0.463] | 0.408 (2163) [0.389, 0.427] | 0.400 (8312) [0.391, 0.408] | 0.401 (6206) [0.391, 0.411] | 0.452 (31) | 0.122 | flat +0.058 (noise 0.031) |
| reversal_k8_now | 0.829 (41) | 0.762 (328) [0.736, 0.790] | 0.711 (1607) [0.692, 0.730] | 0.699 (5766) [0.688, 0.710] | 0.694 (4179) [0.682, 0.706] | 0.867 (30) | 0.123 | up +0.075 (noise 0.034) |
| overall | 0.510 (20014) | 0.507 (152782) [0.503, 0.511] | 0.507 (662529) [0.505, 0.508] | 0.505 (2404803) [0.504, 0.506] | 0.506 (1721522) [0.505, 0.507] | 0.511 (14733) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07639, 0.1164] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5351, 'levels': [{'threshold': 0.07639, 'calls_per_day': 141.1, 'win_rate': 0.603}, {'threshold': 0.1164, 'calls_per_day': 35.2, 'win_rate': 0.6056}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5329}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15195 | 0.375 | 0.533 (14995) | 0.573 (2028) | 0.780 (2613) |
| volatility: normal | 15194 | 0.384 | 0.531 (15141) | 0.586 (1504) | 0.773 (2357) |
| volatility: wild | 15194 | 0.391 | 0.535 (15156) | 0.574 (1149) | 0.777 (2171) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15299) | 0.572 (1618) | 0.789 (2351) |
| session: Europe 08-13 | 9600 | 0.385 | 0.541 (9565) | 0.596 (1059) | 0.780 (1543) |
| session: US 13-21 | 15043 | 0.386 | 0.537 (14869) | 0.591 (1426) | 0.754 (2393) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5559) | 0.524 (578) | 0.799 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.350 | 0.372 | 0.198 | 0.198 | 0.617 | 0.274 | 0.426 | 1.629 |
| 6h | 360 | 0.386 | 0.380 | 0.276 | 0.307 | 0.572 | 0.288 | 0.483 | 1.016 |
| 24h | 1440 | 0.340 | 0.331 | 0.331 | 0.342 | 0.532 | 0.243 | 0.436 | 1.266 |
| 7d | 10080 | 0.380 | 0.374 | 0.304 | 0.339 | 0.534 | 0.265 | 0.494 | 1.260 |
| 30d | 43200 | 0.383 | 0.377 | 0.298 | 0.333 | 0.533 | 0.266 | 0.500 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.350 / 0.617 / 0.967; 2: 0.358 / 0.533 / 0.967; 3: 0.352 / 0.533 / 1.000; 4: 0.345 / 0.517 / 1.000; 5: 0.321 / 0.433 / 1.000; 6: 0.322 / 0.417 / 1.000; 7: 0.335 / 0.517 / 1.000; 8: 0.324 / 0.450 / 1.000; 9: 0.320 / 0.433 / 1.000; 10: 0.352 / 0.617 / 1.000; 11: 0.344 / 0.517 / 1.000; 12: 0.355 / 0.517 / 1.000; 13: 0.346 / 0.583 / 1.000; 14: 0.334 / 0.450 / 1.000; 15: 0.365 / 0.567 / 1.000
- 6h: 1: 0.386 / 0.572 / 0.919; 2: 0.360 / 0.500 / 0.894; 3: 0.377 / 0.539 / 0.914; 4: 0.356 / 0.475 / 0.889; 5: 0.368 / 0.519 / 0.894; 6: 0.355 / 0.483 / 0.964; 7: 0.348 / 0.489 / 0.906; 8: 0.360 / 0.508 / 0.894; 9: 0.352 / 0.494 / 0.950; 10: 0.362 / 0.539 / 0.911; 11: 0.358 / 0.497 / 0.911; 12: 0.359 / 0.525 / 0.911; 13: 0.359 / 0.514 / 0.894; 14: 0.358 / 0.494 / 0.894; 15: 0.353 / 0.503 / 0.886
- 24h: 1: 0.340 / 0.532 / 0.864; 2: 0.323 / 0.493 / 0.899; 3: 0.329 / 0.507 / 0.901; 4: 0.322 / 0.489 / 0.894; 5: 0.328 / 0.519 / 0.894; 6: 0.322 / 0.500 / 0.943; 7: 0.321 / 0.513 / 0.894; 8: 0.327 / 0.520 / 0.894; 9: 0.327 / 0.537 / 0.939; 10: 0.323 / 0.513 / 0.897; 11: 0.324 / 0.503 / 0.891; 12: 0.322 / 0.510 / 0.886; 13: 0.324 / 0.508 / 0.881; 14: 0.324 / 0.517 / 0.879; 15: 0.318 / 0.498 / 0.881
- 7d: 1: 0.380 / 0.534 / 0.895; 2: 0.368 / 0.506 / 0.907; 3: 0.366 / 0.496 / 0.903; 4: 0.364 / 0.497 / 0.898; 5: 0.366 / 0.500 / 0.906; 6: 0.365 / 0.497 / 0.902; 7: 0.363 / 0.500 / 0.899; 8: 0.365 / 0.507 / 0.898; 9: 0.365 / 0.507 / 0.914; 10: 0.365 / 0.505 / 0.899; 11: 0.362 / 0.500 / 0.899; 12: 0.365 / 0.509 / 0.901; 13: 0.364 / 0.505 / 0.898; 14: 0.361 / 0.494 / 0.899; 15: 0.363 / 0.493 / 0.905
- 30d: 1: 0.383 / 0.533 / 0.897; 2: 0.368 / 0.496 / 0.901; 3: 0.370 / 0.505 / 0.901; 4: 0.367 / 0.499 / 0.901; 5: 0.369 / 0.501 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.366 / 0.503 / 0.901; 8: 0.366 / 0.505 / 0.901; 9: 0.366 / 0.505 / 0.901; 10: 0.366 / 0.505 / 0.901; 11: 0.366 / 0.506 / 0.901; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.502 / 0.900; 14: 0.364 / 0.500 / 0.900; 15: 0.364 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.103 (body 0.074, range 0.132); 'price stays where it was' would score 0.125; colour right 0.467; typical miss of the close 21.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.117 (body 0.082, range 0.152); 'price stays where it was' would score 0.136; colour right 0.522; typical miss of the close 12.3 bp; chain ended on the right side 0.565 of 23 chains; n=360
- 24h: match 0.096 (body 0.067, range 0.126); 'price stays where it was' would score 0.117; colour right 0.508; typical miss of the close 10.8 bp; chain ended on the right side 0.511 of 88 chains; n=1440
- 7d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.129; colour right 0.501; typical miss of the close 14.2 bp; chain ended on the right side 0.498 of 664 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.4 bp; chain ended on the right side 0.498 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.8; 2: 0.197 / 8.7; 3: 0.163 / 10.9; 4: 0.129 / 11.8; 5: 0.118 / 12.5; 6: 0.120 / 14.2; 7: 0.108 / 14.6; 8: 0.099 / 16.3; 9: 0.089 / 16.7; 10: 0.080 / 18.3; 11: 0.082 / 18.1; 12: 0.078 / 18.5; 13: 0.074 / 18.9; 14: 0.070 / 19.8; 15: 0.064 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 200866, probability skill vs chance 0.2637, widened contest next: False
  - now: threshold 0.8467, hit rate recent 0.9453 / long run 0.9377
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.310, naive rule 0.556, lift 2.98x
    - 24h: 49 calls (49 a day), hit rate 0.939, chance 0.383, naive rule 0.661, lift 2.45x
    - 7d: 409 calls (58 a day), hit rate 0.941, chance 0.313, naive rule 0.544, lift 3.01x
    - 30d: 1911 calls (64 a day), hit rate 0.936, chance 0.304, naive rule 0.527, lift 3.08x
  - next: threshold 0.5625, hit rate recent 0.6476 / long run 0.6246
    - 6h: 38 calls (154 a day), hit rate 0.632, chance 0.310, lift 2.04x
    - 24h: 114 calls (114 a day), hit rate 0.658, chance 0.383, lift 1.72x
    - 7d: 741 calls (106 a day), hit rate 0.626, chance 0.313, lift 2.00x
    - 30d: 3334 calls (111 a day), hit rate 0.618, chance 0.304, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.518; 0.35: 535, 0.542; 0.40: 506, 0.566; 0.45: 455, 0.613; 0.50: 395, 0.667; 0.55: 345, 0.719; 0.60: 296, 0.763; 0.65: 243, 0.800; 0.70: 191, 0.838; 0.75: 144, 0.876; 0.80: 98, 0.912; 0.85: 44, 0.950; 0.90: 1, 0.927
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 603, 0.441; 0.35: 507, 0.484; 0.40: 410, 0.523; 0.45: 326, 0.557; 0.50: 234, 0.581; 0.55: 111, 0.615; 0.60: 25, 0.624; 0.65: 3, 0.682
- **K=5**: model 1797552000, labels learned 200864, probability skill vs chance 0.2526, widened contest next: False
  - now: threshold 0.694, hit rate recent 0.8682 / long run 0.8361
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.218, naive rule 0.527, lift 4.58x
    - 24h: 47 calls (47 a day), hit rate 0.872, chance 0.269, naive rule 0.618, lift 3.24x
    - 7d: 368 calls (53 a day), hit rate 0.864, chance 0.204, naive rule 0.469, lift 4.23x
    - 30d: 1693 calls (56 a day), hit rate 0.830, chance 0.194, naive rule 0.441, lift 4.27x
  - next: threshold 0.3951, hit rate recent 0.525 / long run 0.497
    - 6h: 46 calls (188 a day), hit rate 0.587, chance 0.218, lift 2.69x
    - 24h: 155 calls (156 a day), hit rate 0.503, chance 0.269, lift 1.87x
    - 7d: 771 calls (110 a day), hit rate 0.507, chance 0.204, lift 2.48x
    - 30d: 2309 calls (77 a day), hit rate 0.492, chance 0.194, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.478; 0.40: 311, 0.541; 0.45: 250, 0.601; 0.50: 192, 0.654; 0.55: 146, 0.703; 0.60: 114, 0.743; 0.65: 86, 0.781; 0.70: 55, 0.835; 0.75: 24, 0.866; 0.80: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 347, 0.404; 0.35: 262, 0.442; 0.40: 167, 0.477; 0.45: 71, 0.504; 0.50: 18, 0.544; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 200861, probability skill vs chance 0.2356, widened contest next: False
  - now: threshold 0.5732, hit rate recent 0.8119 / long run 0.7304
    - 6h: 9 calls (37 a day), hit rate 0.889, chance 0.124, naive rule 0.443, lift 7.15x
    - 24h: 38 calls (38 a day), hit rate 0.868, chance 0.202, naive rule 0.615, lift 4.30x
    - 7d: 317 calls (45 a day), hit rate 0.782, chance 0.138, naive rule 0.415, lift 5.68x
    - 30d: 1594 calls (53 a day), hit rate 0.715, chance 0.128, naive rule 0.378, lift 5.60x
  - next: threshold 0.3804, hit rate recent 0.4658 / long run 0.4173
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.124, lift 5.03x
    - 24h: 43 calls (43 a day), hit rate 0.442, chance 0.202, lift 2.19x
    - 7d: 466 calls (67 a day), hit rate 0.438, chance 0.138, lift 3.18x
    - 30d: 2141 calls (71 a day), hit rate 0.409, chance 0.128, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.419; 0.35: 225, 0.474; 0.40: 168, 0.534; 0.45: 122, 0.589; 0.50: 90, 0.636; 0.55: 70, 0.675; 0.60: 48, 0.725; 0.65: 28, 0.764; 0.70: 12, 0.783; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 95, 0.399; 0.40: 36, 0.426; 0.45: 10, 0.485; 0.50: 2, 0.529; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 200856, probability skill vs chance 0.2206, widened contest next: False
  - now: threshold 0.4762, hit rate recent 0.6347 / long run 0.5952
    - 6h: 13 calls (54 a day), hit rate 0.538, chance 0.083, naive rule 0.433, lift 6.52x
    - 24h: 41 calls (41 a day), hit rate 0.683, chance 0.147, naive rule 0.611, lift 4.66x
    - 7d: 321 calls (46 a day), hit rate 0.620, chance 0.093, naive rule 0.380, lift 6.68x
    - 30d: 1507 calls (50 a day), hit rate 0.592, chance 0.083, naive rule 0.330, lift 7.13x
  - next: threshold 0.3184, hit rate recent 0.406 / long run 0.3319
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.083, lift 6.60x
    - 24h: 33 calls (33 a day), hit rate 0.424, chance 0.147, lift 2.89x
    - 7d: 348 calls (50 a day), hit rate 0.359, chance 0.093, lift 3.87x
    - 30d: 1679 calls (56 a day), hit rate 0.329, chance 0.083, lift 3.96x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.472; 0.40: 80, 0.531; 0.45: 58, 0.570; 0.50: 41, 0.604; 0.55: 26, 0.648; 0.60: 12, 0.653; 0.65: 2, 0.658
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.322; 0.35: 22, 0.364; 0.40: 5, 0.385; 0.45: 1, 0.409

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 27.990 | 7.58% | 0.900 | 0.533 | 0.248 | 0.567 | 0.375 |
| 6h | 25.573 | 6.51% | 0.911 | 0.514 | 0.248 | 0.525 | 0.372 |
| 24h | 17.911 | 5.06% | 0.892 | 0.504 | 0.251 | 0.510 | 0.422 |
| 7d | 22.734 | 3.05% | 0.901 | 0.502 | 0.250 | 0.511 | 0.517 |
| 30d | 25.036 | 4.01% | 0.901 | 0.500 | 0.250 | 0.515 | 0.693 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 30.288 | 28.435 | 28.866 | 28.216 | 28.743 | 28.598 | 28.605 | 28.079 | 27.900 | 27.990 |
| 6h | 27.354 | 26.412 | 26.031 | 25.726 | 27.861 | 25.962 | 25.846 | 25.577 | 25.568 | 25.573 |
| 24h | 18.866 | 18.341 | 18.483 | 17.826 | 19.010 | 18.606 | 17.720 | 17.580 | 17.834 | 17.911 |
| 7d | 23.449 | 23.014 | 23.024 | 22.750 | 23.455 | 23.111 | 22.726 | 22.641 | 22.689 | 22.734 |
| 30d | 26.081 | 25.329 | 25.280 | 25.067 | 25.697 | 25.567 | 25.022 | 24.968 | 24.992 | 25.036 |

## Next candle

- candle starting 2026-12-20 15:52 UTC, last close 1530.12
- P(up) 0.5124, return quantiles (bp): {'05': -13.273, '10': -9.309, '25': -4.552, '40': -1.434, '50': 0.201, '60': 1.655, '75': 4.347, '90': 8.938, '95': 12.895}
- changepoint probability 0.163, regime age 54.8 min
- agent weights: empirical 0.003, ewma 0.013, garch 0.039, har 0.323, bocpd 0.003, hmm 0.033, online_qr 0.132, lgbm 0.455

## Learning log

- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- HMM volatility states (sd, bp per minute): [5.69, 12.6, 48.46], current probabilities: [0.948, 0.051, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-20 16:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.243, 'l_abs': 0.537, 'l_hi': 0.674, 'l_lo': 0.666, 'b05': 0.582, 'b25': 0.582, 'b75': 0.49, 'b95': 0.556}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.1, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.3], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.423, 1.612, 2.103, 2.355, 2.745, 2.688, 2.767, 3.25, 3.044, 3.397, 3.775, 4.351, 5.417, 5.084]}
- calibration offsets (in sigma): {'05': 0.0655, '10': 0.081, '25': 0.0375, '40': 0.024, '50': 0.015, '60': -0.014, '75': -0.0375, '90': -0.091, '95': -0.0655}
