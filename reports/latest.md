# ETH-USD 60s candle generator - report

- generated: 2026-12-20 00:09 UTC
- last closed candle: 2026-12-20 00:09 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- OFF TRACK: 24h candle score 0.345 is below the naive 'typical candle' baseline 0.361

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.494 (89) | 0.498 (665) [0.486, 0.510] | 0.501 (2870) [0.488, 0.513] | 0.511 (10447) [0.503, 0.520] | 0.511 (7475) [0.501, 0.522] | - | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.557 (614) | 0.549 (5275) [0.544, 0.554] | 0.548 (23166) [0.542, 0.553] | 0.531 (85393) [0.527, 0.535] | 0.545 (61155) [0.541, 0.548] | 0.250 (4) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.610 (146) | 0.603 (974) [0.581, 0.628] | 0.576 (4478) [0.566, 0.587] | 0.582 (11388) [0.575, 0.590] | 0.582 (11388) [0.575, 0.590] | 1.000 (1) | 0.500 | flat +0.019 (noise 0.023) |
| colour_next | 0.538 (1302) | 0.537 (9900) [0.532, 0.542] | 0.533 (42905) [0.529, 0.537] | 0.522 (155819) [0.519, 0.525] | 0.531 (111470) [0.529, 0.534] | 0.333 (9) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.504 (18151) | 0.502 (138523) [0.498, 0.506] | 0.502 (600593) [0.501, 0.503] | 0.501 (2181389) [0.501, 0.502] | 0.502 (1560503) [0.501, 0.502] | 0.452 (126) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.627 (59) | 0.619 (286) [0.574, 0.667] | 0.591 (1248) [0.568, 0.614] | 0.612 (3061) [0.597, 0.625] | 0.612 (3061) [0.597, 0.625] | - | 0.500 | flat +0.016 (noise 0.043) |
| reversal_k13_next | 0.356 (45) | 0.347 (343) [0.310, 0.387] | 0.327 (1694) [0.307, 0.347] | 0.317 (6941) [0.308, 0.325] | 0.324 (4836) [0.315, 0.335] | - | 0.079 | flat +0.056 (noise 0.034) |
| reversal_k13_now | 0.619 (42) | 0.612 (325) [0.588, 0.642] | 0.589 (1506) [0.565, 0.612] | 0.577 (5590) [0.566, 0.588] | 0.575 (4118) [0.562, 0.589] | - | 0.079 | flat +0.046 (noise 0.038) |
| reversal_k3_next | 0.688 (96) | 0.617 (723) [0.592, 0.643] | 0.615 (3348) [0.602, 0.629] | 0.598 (9916) [0.590, 0.605] | 0.601 (7476) [0.592, 0.610] | 1.000 (1) | 0.296 | flat +0.016 (noise 0.025) |
| reversal_k3_now | 0.977 (44) | 0.944 (408) [0.922, 0.965] | 0.936 (1916) [0.927, 0.945] | 0.935 (6437) [0.930, 0.940] | 0.933 (4674) [0.927, 0.939] | 1.000 (1) | 0.296 | flat +0.014 (noise 0.016) |
| reversal_k5_next | 0.540 (100) | 0.509 (709) [0.484, 0.533] | 0.493 (2222) [0.474, 0.511] | 0.486 (8178) [0.477, 0.496] | 0.484 (6188) [0.473, 0.495] | - | 0.189 | flat +0.045 (noise 0.029) |
| reversal_k5_now | 0.881 (59) | 0.854 (377) [0.817, 0.891] | 0.828 (1704) [0.811, 0.845] | 0.820 (6007) [0.811, 0.829] | 0.813 (4396) [0.803, 0.823] | - | 0.189 | flat +0.045 (noise 0.032) |
| reversal_k8_next | 0.477 (44) | 0.433 (480) [0.410, 0.463] | 0.408 (2163) [0.389, 0.427] | 0.400 (8312) [0.391, 0.408] | 0.401 (6206) [0.391, 0.411] | - | 0.122 | flat +0.058 (noise 0.031) |
| reversal_k8_now | 0.829 (41) | 0.762 (328) [0.736, 0.790] | 0.711 (1607) [0.692, 0.730] | 0.699 (5766) [0.688, 0.710] | 0.694 (4179) [0.682, 0.706] | - | 0.123 | up +0.075 (noise 0.034) |
| overall | 0.510 (20013) | 0.507 (152781) [0.503, 0.511] | 0.507 (662528) [0.505, 0.508] | 0.505 (2404802) [0.504, 0.506] | 0.506 (1721521) [0.505, 0.507] | 0.453 (137) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07761, 0.1173] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5361, 'levels': [{'threshold': 0.07761, 'calls_per_day': 142.2, 'win_rate': 0.6032}, {'threshold': 0.1173, 'calls_per_day': 36.6, 'win_rate': 0.6092}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42904, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14880 | 0.376 | 0.534 (14679) | 0.572 (2018) | 0.778 (2554) |
| volatility: normal | 14880 | 0.384 | 0.530 (14829) | 0.584 (1475) | 0.774 (2302) |
| volatility: wild | 14880 | 0.391 | 0.535 (14842) | 0.573 (1137) | 0.774 (2147) |
| session: Asia 00-08 | 14889 | 0.383 | 0.528 (14829) | 0.571 (1595) | 0.787 (2279) |
| session: Europe 08-13 | 9300 | 0.385 | 0.541 (9265) | 0.595 (1035) | 0.780 (1491) |
| session: US 13-21 | 14871 | 0.386 | 0.536 (14697) | 0.590 (1422) | 0.753 (2380) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5559) | 0.524 (578) | 0.798 (853) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.373 | 0.368 | 0.274 | 0.274 | 0.467 | 0.243 | 0.503 | 1.240 |
| 6h | 360 | 0.363 | 0.351 | 0.270 | 0.307 | 0.530 | 0.253 | 0.474 | 1.503 |
| 24h | 1440 | 0.345 | 0.340 | 0.343 | 0.361 | 0.537 | 0.243 | 0.446 | 1.378 |
| 7d | 10080 | 0.381 | 0.375 | 0.305 | 0.339 | 0.537 | 0.266 | 0.496 | 1.267 |
| 30d | 43200 | 0.383 | 0.378 | 0.299 | 0.334 | 0.533 | 0.266 | 0.501 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.373 / 0.467 / 0.867; 2: 0.365 / 0.533 / 0.967; 3: 0.360 / 0.417 / 0.950; 4: 0.352 / 0.467 / 0.933; 5: 0.326 / 0.417 / 0.933; 6: 0.343 / 0.467 / 1.000; 7: 0.359 / 0.483 / 0.933; 8: 0.364 / 0.550 / 0.933; 9: 0.377 / 0.567 / 1.000; 10: 0.372 / 0.517 / 0.917; 11: 0.357 / 0.433 / 0.900; 12: 0.364 / 0.533 / 0.900; 13: 0.375 / 0.550 / 0.900; 14: 0.354 / 0.533 / 0.917; 15: 0.372 / 0.583 / 0.983
- 6h: 1: 0.363 / 0.530 / 0.915; 2: 0.364 / 0.531 / 0.983; 3: 0.343 / 0.464 / 0.983; 4: 0.350 / 0.509 / 0.972; 5: 0.349 / 0.513 / 0.972; 6: 0.346 / 0.483 / 1.000; 7: 0.357 / 0.539 / 0.977; 8: 0.362 / 0.558 / 0.977; 9: 0.353 / 0.546 / 0.997; 10: 0.337 / 0.477 / 0.977; 11: 0.348 / 0.509 / 0.974; 12: 0.342 / 0.512 / 0.969; 13: 0.348 / 0.509 / 0.966; 14: 0.353 / 0.543 / 0.969; 15: 0.340 / 0.494 / 0.977
- 24h: 1: 0.345 / 0.537 / 0.876; 2: 0.330 / 0.492 / 0.876; 3: 0.326 / 0.488 / 0.875; 4: 0.327 / 0.503 / 0.873; 5: 0.331 / 0.510 / 0.877; 6: 0.330 / 0.509 / 0.952; 7: 0.333 / 0.521 / 0.885; 8: 0.333 / 0.522 / 0.879; 9: 0.327 / 0.522 / 0.952; 10: 0.320 / 0.477 / 0.874; 11: 0.325 / 0.497 / 0.880; 12: 0.326 / 0.507 / 0.885; 13: 0.326 / 0.504 / 0.883; 14: 0.325 / 0.498 / 0.875; 15: 0.329 / 0.504 / 0.880
- 7d: 1: 0.381 / 0.537 / 0.896; 2: 0.370 / 0.511 / 0.914; 3: 0.366 / 0.495 / 0.900; 4: 0.365 / 0.500 / 0.903; 5: 0.367 / 0.499 / 0.899; 6: 0.366 / 0.498 / 0.894; 7: 0.364 / 0.500 / 0.899; 8: 0.365 / 0.508 / 0.904; 9: 0.365 / 0.504 / 0.897; 10: 0.365 / 0.504 / 0.903; 11: 0.363 / 0.502 / 0.898; 12: 0.365 / 0.507 / 0.900; 13: 0.364 / 0.504 / 0.898; 14: 0.361 / 0.494 / 0.901; 15: 0.364 / 0.497 / 0.914
- 30d: 1: 0.383 / 0.533 / 0.897; 2: 0.369 / 0.497 / 0.900; 3: 0.371 / 0.505 / 0.900; 4: 0.368 / 0.500 / 0.899; 5: 0.369 / 0.502 / 0.899; 6: 0.367 / 0.497 / 0.898; 7: 0.367 / 0.503 / 0.900; 8: 0.367 / 0.505 / 0.900; 9: 0.367 / 0.504 / 0.899; 10: 0.367 / 0.505 / 0.900; 11: 0.366 / 0.506 / 0.901; 12: 0.366 / 0.503 / 0.899; 13: 0.365 / 0.503 / 0.899; 14: 0.364 / 0.500 / 0.900; 15: 0.365 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.085 (body 0.065, range 0.106); 'price stays where it was' would score 0.162; colour right 0.500; typical miss of the close 13.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.102 (body 0.070, range 0.135); 'price stays where it was' would score 0.138; colour right 0.518; typical miss of the close 12.2 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.120 (body 0.083, range 0.157); 'price stays where it was' would score 0.134; colour right 0.506; typical miss of the close 10.3 bp; chain ended on the right side 0.494 of 89 chains; n=1440
- 7d: match 0.122 (body 0.079, range 0.165); 'price stays where it was' would score 0.132; colour right 0.500; typical miss of the close 13.7 bp; chain ended on the right side 0.498 of 665 chains; n=10080
- 30d: match 0.123 (body 0.080, range 0.167); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.501 of 2870 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.9; 2: 0.197 / 8.8; 3: 0.164 / 11.0; 4: 0.130 / 11.9; 5: 0.118 / 12.6; 6: 0.121 / 14.2; 7: 0.110 / 14.7; 8: 0.100 / 16.5; 9: 0.089 / 17.0; 10: 0.080 / 18.2; 11: 0.082 / 18.2; 12: 0.078 / 18.7; 13: 0.074 / 19.0; 14: 0.071 / 19.8; 15: 0.064 / 20.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 199923, probability skill vs chance 0.2647, widened contest next: False
  - now: threshold 0.8464, hit rate recent 0.9586 / long run 0.9385
    - 6h: 9 calls (37 a day), hit rate 1.000, chance 0.342, naive rule 0.547, lift 2.92x
    - 24h: 44 calls (44 a day), hit rate 0.977, chance 0.385, naive rule 0.680, lift 2.54x
    - 7d: 409 calls (58 a day), hit rate 0.944, chance 0.312, naive rule 0.543, lift 3.02x
    - 30d: 1916 calls (64 a day), hit rate 0.936, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5566, hit rate recent 0.6646 / long run 0.6203
    - 6h: 25 calls (101 a day), hit rate 0.680, chance 0.342, lift 1.99x
    - 24h: 97 calls (97 a day), hit rate 0.691, chance 0.385, lift 1.79x
    - 7d: 724 calls (103 a day), hit rate 0.617, chance 0.312, lift 1.98x
    - 30d: 3348 calls (112 a day), hit rate 0.615, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 535, 0.541; 0.40: 506, 0.565; 0.45: 455, 0.612; 0.50: 396, 0.666; 0.55: 346, 0.716; 0.60: 296, 0.761; 0.65: 244, 0.799; 0.70: 192, 0.836; 0.75: 145, 0.875; 0.80: 99, 0.909; 0.85: 44, 0.951; 0.90: 1, 0.927
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 602, 0.442; 0.35: 505, 0.485; 0.40: 408, 0.522; 0.45: 324, 0.557; 0.50: 232, 0.580; 0.55: 109, 0.614; 0.60: 24, 0.625; 0.65: 3, 0.679
- **K=5**: model 1797552000, labels learned 199921, probability skill vs chance 0.2669, widened contest next: False
  - now: threshold 0.6958, hit rate recent 0.8498 / long run 0.8331
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.208, naive rule 0.474, lift 4.00x
    - 24h: 57 calls (57 a day), hit rate 0.895, chance 0.278, naive rule 0.648, lift 3.22x
    - 7d: 377 calls (54 a day), hit rate 0.854, chance 0.204, naive rule 0.471, lift 4.19x
    - 30d: 1703 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.440, lift 4.26x
  - next: threshold 0.4069, hit rate recent 0.5372 / long run 0.4991
    - 6h: 31 calls (126 a day), hit rate 0.516, chance 0.208, lift 2.48x
    - 24h: 100 calls (100 a day), hit rate 0.540, chance 0.278, lift 1.94x
    - 7d: 708 calls (101 a day), hit rate 0.510, chance 0.204, lift 2.50x
    - 30d: 2222 calls (74 a day), hit rate 0.493, chance 0.194, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.437; 0.35: 379, 0.476; 0.40: 312, 0.539; 0.45: 250, 0.600; 0.50: 192, 0.653; 0.55: 147, 0.702; 0.60: 115, 0.742; 0.65: 86, 0.781; 0.70: 56, 0.832; 0.75: 24, 0.865; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 346, 0.404; 0.35: 261, 0.441; 0.40: 166, 0.476; 0.45: 70, 0.503; 0.50: 18, 0.544; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 199918, probability skill vs chance 0.2413, widened contest next: False
  - now: threshold 0.5764, hit rate recent 0.7788 / long run 0.7235
    - 6h: 8 calls (33 a day), hit rate 0.875, chance 0.144, naive rule 0.431, lift 6.06x
    - 24h: 39 calls (39 a day), hit rate 0.846, chance 0.213, naive rule 0.638, lift 3.97x
    - 7d: 328 calls (47 a day), hit rate 0.762, chance 0.137, naive rule 0.416, lift 5.55x
    - 30d: 1606 calls (54 a day), hit rate 0.710, chance 0.128, naive rule 0.377, lift 5.57x
  - next: threshold 0.3801, hit rate recent 0.4741 / long run 0.4155
    - 6h: 11 calls (45 a day), hit rate 0.455, chance 0.144, lift 3.15x
    - 24h: 44 calls (44 a day), hit rate 0.477, chance 0.213, lift 2.24x
    - 7d: 480 calls (69 a day), hit rate 0.433, chance 0.137, lift 3.16x
    - 30d: 2163 calls (72 a day), hit rate 0.408, chance 0.128, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.418; 0.35: 226, 0.473; 0.40: 169, 0.533; 0.45: 123, 0.587; 0.50: 91, 0.634; 0.55: 70, 0.672; 0.60: 48, 0.722; 0.65: 28, 0.761; 0.70: 12, 0.777; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.365; 0.35: 95, 0.399; 0.40: 36, 0.425; 0.45: 10, 0.490; 0.50: 2, 0.528; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 199913, probability skill vs chance 0.2135, widened contest next: False
  - now: threshold 0.4772, hit rate recent 0.6001 / long run 0.5895
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.070, naive rule 0.312, lift 8.98x
    - 24h: 41 calls (41 a day), hit rate 0.610, chance 0.153, naive rule 0.630, lift 3.99x
    - 7d: 325 calls (46 a day), hit rate 0.612, chance 0.092, naive rule 0.379, lift 6.63x
    - 30d: 1506 calls (50 a day), hit rate 0.589, chance 0.083, naive rule 0.329, lift 7.09x
  - next: threshold 0.3185, hit rate recent 0.3817 / long run 0.3267
    - 6h: 5 calls (21 a day), hit rate 0.400, chance 0.070, lift 5.75x
    - 24h: 45 calls (45 a day), hit rate 0.356, chance 0.153, lift 2.33x
    - 7d: 343 calls (49 a day), hit rate 0.347, chance 0.092, lift 3.75x
    - 30d: 1693 calls (56 a day), hit rate 0.327, chance 0.083, lift 3.94x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.404; 0.35: 115, 0.468; 0.40: 80, 0.530; 0.45: 58, 0.568; 0.50: 41, 0.598; 0.55: 26, 0.642; 0.60: 12, 0.648; 0.65: 2, 0.639
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.321; 0.35: 22, 0.370; 0.40: 5, 0.401; 0.45: 1, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.101 | 1.43% | 0.900 | 0.433 | 0.253 | 0.517 | 0.193 |
| 6h | 18.630 | 0.13% | 0.858 | 0.475 | 0.255 | 0.501 | 0.192 |
| 24h | 18.971 | 5.93% | 0.910 | 0.535 | 0.251 | 0.508 | 0.494 |
| 7d | 22.198 | 2.98% | 0.901 | 0.505 | 0.250 | 0.512 | 0.545 |
| 30d | 25.214 | 4.00% | 0.900 | 0.501 | 0.250 | 0.515 | 0.698 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.335 | 16.031 | 16.340 | 15.967 | 17.334 | 16.879 | 16.062 | 15.987 | 15.971 | 16.101 |
| 6h | 18.654 | 19.310 | 19.032 | 18.366 | 19.909 | 18.872 | 17.622 | 17.270 | 18.446 | 18.630 |
| 24h | 20.166 | 19.461 | 19.701 | 18.973 | 20.033 | 19.675 | 18.834 | 18.682 | 18.956 | 18.971 |
| 7d | 22.881 | 22.473 | 22.489 | 22.218 | 22.870 | 22.588 | 22.189 | 22.114 | 22.161 | 22.198 |
| 30d | 26.264 | 25.501 | 25.455 | 25.244 | 25.857 | 25.743 | 25.201 | 25.149 | 25.171 | 25.214 |

## Next candle

- candle starting 2026-12-20 00:09 UTC, last close 1559.21
- P(up) 0.4823, return quantiles (bp): {'05': -8.787, '10': -6.403, '25': -2.498, '40': -0.564, '50': -0.239, '60': 1.139, '75': 2.577, '90': 6.915, '95': 9.435}
- changepoint probability 0.9498, regime age 7.7 min
- agent weights: empirical 0.004, ewma 0.055, garch 0.010, har 0.796, bocpd 0.004, hmm 0.006, online_qr 0.037, lgbm 0.088

## Learning log

- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.88, 12.4, 46.87], current probabilities: [0.781, 0.217, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-20 00:20 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.209, 'l_abs': 0.491, 'l_hi': 0.675, 'l_lo': 0.637, 'b05': 0.561, 'b25': 0.524, 'b75': 0.469, 'b95': 0.517}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.1, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.3], [1.2, 1.4], [1.2, 1.3], [1.3, 1.3], [1.3, 1.4], [1.3, 1.3], [1.2, 1.4], [1.2, 1.4], [1.2, 1.3]], 'cone_width': [2.407, 2.954, 3.418, 3.754, 13.956, 4.199, 4.589, 14.949, 5.152, 4.998, 5.336, 5.347, 5.672, 5.43]}
- calibration offsets (in sigma): {'05': 0.114, '10': 0.098, '25': 0.39, '40': 0.292, '50': -0.03, '60': -0.472, '75': -0.14, '90': -0.058, '95': -0.104}
