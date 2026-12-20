# ETH-USD 60s candle generator - report

- generated: 2026-12-20 10:43 UTC
- last closed candle: 2026-12-20 10:43 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- OFF TRACK: 24h candle score 0.341 is below the naive 'typical candle' baseline 0.358
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.494 (89) | 0.498 (665) [0.486, 0.510] | 0.501 (2870) [0.488, 0.513] | 0.511 (10447) [0.503, 0.520] | 0.511 (7475) [0.501, 0.522] | 0.415 (41) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.557 (614) | 0.549 (5275) [0.544, 0.554] | 0.548 (23166) [0.542, 0.553] | 0.531 (85393) [0.527, 0.535] | 0.545 (61155) [0.541, 0.548] | 0.527 (349) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.610 (146) | 0.603 (974) [0.581, 0.628] | 0.576 (4478) [0.566, 0.587] | 0.582 (11388) [0.575, 0.590] | 0.582 (11388) [0.575, 0.590] | 0.676 (37) | 0.500 | flat +0.019 (noise 0.023) |
| colour_next | 0.538 (1302) | 0.537 (9900) [0.532, 0.542] | 0.533 (42905) [0.529, 0.537] | 0.522 (155819) [0.519, 0.525] | 0.531 (111470) [0.529, 0.534] | 0.509 (642) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.504 (18151) | 0.502 (138523) [0.498, 0.506] | 0.502 (600593) [0.501, 0.503] | 0.501 (2181389) [0.501, 0.502] | 0.502 (1560503) [0.501, 0.502] | 0.505 (8988) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.627 (59) | 0.619 (286) [0.574, 0.667] | 0.591 (1248) [0.568, 0.614] | 0.612 (3061) [0.597, 0.625] | 0.612 (3061) [0.597, 0.625] | 1.000 (1) | 0.500 | flat +0.016 (noise 0.043) |
| reversal_k13_next | 0.356 (45) | 0.347 (343) [0.310, 0.387] | 0.327 (1694) [0.307, 0.347] | 0.317 (6941) [0.308, 0.325] | 0.324 (4836) [0.315, 0.335] | 0.412 (17) | 0.079 | flat +0.056 (noise 0.034) |
| reversal_k13_now | 0.628 (43) | 0.614 (326) [0.589, 0.643] | 0.589 (1507) [0.565, 0.612] | 0.577 (5591) [0.566, 0.588] | 0.575 (4119) [0.562, 0.589] | 0.762 (21) | 0.079 | flat +0.047 (noise 0.038) |
| reversal_k3_next | 0.688 (96) | 0.617 (723) [0.592, 0.643] | 0.615 (3348) [0.602, 0.629] | 0.598 (9916) [0.590, 0.605] | 0.601 (7476) [0.592, 0.610] | 0.679 (56) | 0.296 | flat +0.016 (noise 0.025) |
| reversal_k3_now | 0.977 (44) | 0.944 (408) [0.922, 0.965] | 0.936 (1916) [0.927, 0.945] | 0.935 (6437) [0.930, 0.940] | 0.933 (4674) [0.927, 0.939] | 0.900 (30) | 0.296 | flat +0.014 (noise 0.016) |
| reversal_k5_next | 0.540 (100) | 0.509 (709) [0.484, 0.533] | 0.493 (2222) [0.474, 0.511] | 0.486 (8178) [0.477, 0.496] | 0.484 (6188) [0.473, 0.495] | 0.423 (78) | 0.189 | flat +0.045 (noise 0.029) |
| reversal_k5_now | 0.881 (59) | 0.854 (377) [0.817, 0.891] | 0.828 (1704) [0.811, 0.845] | 0.820 (6007) [0.811, 0.829] | 0.813 (4396) [0.803, 0.823] | 0.846 (26) | 0.189 | flat +0.045 (noise 0.032) |
| reversal_k8_next | 0.477 (44) | 0.433 (480) [0.410, 0.463] | 0.408 (2163) [0.389, 0.427] | 0.400 (8312) [0.391, 0.408] | 0.401 (6206) [0.391, 0.411] | 0.440 (25) | 0.122 | flat +0.058 (noise 0.031) |
| reversal_k8_now | 0.829 (41) | 0.762 (328) [0.736, 0.790] | 0.711 (1607) [0.692, 0.730] | 0.699 (5766) [0.688, 0.710] | 0.694 (4179) [0.682, 0.706] | 0.870 (23) | 0.123 | up +0.075 (noise 0.034) |
| overall | 0.510 (20014) | 0.507 (152782) [0.503, 0.511] | 0.507 (662529) [0.505, 0.508] | 0.505 (2404803) [0.504, 0.506] | 0.506 (1721522) [0.505, 0.507] | 0.508 (9947) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07683, 0.1169] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5352, 'levels': [{'threshold': 0.07683, 'calls_per_day': 140.5, 'win_rate': 0.6014}, {'threshold': 0.1169, 'calls_per_day': 35.2, 'win_rate': 0.6056}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5327}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15092 | 0.375 | 0.532 (14892) | 0.572 (2021) | 0.779 (2592) |
| volatility: normal | 15091 | 0.384 | 0.532 (15038) | 0.588 (1494) | 0.776 (2345) |
| volatility: wild | 15091 | 0.391 | 0.534 (15053) | 0.573 (1151) | 0.774 (2166) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15299) | 0.572 (1618) | 0.789 (2351) |
| session: Europe 08-13 | 9463 | 0.385 | 0.540 (9428) | 0.596 (1048) | 0.781 (1518) |
| session: US 13-21 | 14871 | 0.386 | 0.536 (14697) | 0.590 (1422) | 0.753 (2380) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5559) | 0.524 (578) | 0.799 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.408 | 0.396 | 0.302 | 0.302 | 0.600 | 0.320 | 0.497 | 1.205 |
| 6h | 360 | 0.364 | 0.363 | 0.267 | 0.319 | 0.493 | 0.252 | 0.475 | 1.198 |
| 24h | 1440 | 0.341 | 0.332 | 0.334 | 0.358 | 0.528 | 0.240 | 0.442 | 1.281 |
| 7d | 10080 | 0.380 | 0.374 | 0.304 | 0.339 | 0.534 | 0.266 | 0.495 | 1.246 |
| 30d | 43200 | 0.383 | 0.378 | 0.298 | 0.333 | 0.533 | 0.266 | 0.500 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.408 / 0.600 / 0.967; 2: 0.366 / 0.467 / 0.983; 3: 0.390 / 0.517 / 0.983; 4: 0.357 / 0.417 / 0.967; 5: 0.399 / 0.600 / 0.967; 6: 0.367 / 0.417 / 1.000; 7: 0.336 / 0.417 / 0.983; 8: 0.415 / 0.600 / 0.967; 9: 0.384 / 0.550 / 1.000; 10: 0.373 / 0.467 / 1.000; 11: 0.371 / 0.433 / 0.983; 12: 0.401 / 0.583 / 1.000; 13: 0.379 / 0.533 / 0.983; 14: 0.387 / 0.433 / 1.000; 15: 0.379 / 0.550 / 1.000
- 6h: 1: 0.364 / 0.493 / 0.903; 2: 0.338 / 0.457 / 0.931; 3: 0.367 / 0.532 / 0.922; 4: 0.345 / 0.471 / 0.922; 5: 0.363 / 0.546 / 0.911; 6: 0.358 / 0.496 / 1.000; 7: 0.344 / 0.474 / 0.917; 8: 0.372 / 0.549 / 0.931; 9: 0.367 / 0.540 / 1.000; 10: 0.357 / 0.501 / 0.919; 11: 0.349 / 0.462 / 0.903; 12: 0.366 / 0.526 / 0.897; 13: 0.362 / 0.518 / 0.894; 14: 0.353 / 0.499 / 0.869; 15: 0.353 / 0.501 / 0.897
- 24h: 1: 0.341 / 0.528 / 0.860; 2: 0.327 / 0.494 / 0.905; 3: 0.328 / 0.495 / 0.899; 4: 0.326 / 0.496 / 0.904; 5: 0.329 / 0.512 / 0.900; 6: 0.328 / 0.505 / 0.952; 7: 0.327 / 0.513 / 0.898; 8: 0.333 / 0.526 / 0.908; 9: 0.332 / 0.543 / 0.952; 10: 0.323 / 0.495 / 0.914; 11: 0.328 / 0.505 / 0.906; 12: 0.327 / 0.512 / 0.898; 13: 0.327 / 0.502 / 0.899; 14: 0.324 / 0.502 / 0.906; 15: 0.324 / 0.497 / 0.909
- 7d: 1: 0.380 / 0.534 / 0.895; 2: 0.368 / 0.506 / 0.911; 3: 0.365 / 0.493 / 0.901; 4: 0.364 / 0.497 / 0.901; 5: 0.366 / 0.499 / 0.901; 6: 0.365 / 0.495 / 0.898; 7: 0.363 / 0.500 / 0.901; 8: 0.365 / 0.507 / 0.901; 9: 0.365 / 0.509 / 0.916; 10: 0.365 / 0.505 / 0.901; 11: 0.363 / 0.500 / 0.902; 12: 0.365 / 0.507 / 0.901; 13: 0.364 / 0.505 / 0.901; 14: 0.361 / 0.493 / 0.900; 15: 0.363 / 0.494 / 0.909
- 30d: 1: 0.383 / 0.533 / 0.897; 2: 0.368 / 0.496 / 0.900; 3: 0.370 / 0.505 / 0.900; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.502 / 0.900; 6: 0.366 / 0.497 / 0.899; 7: 0.367 / 0.503 / 0.900; 8: 0.366 / 0.505 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.505 / 0.900; 11: 0.366 / 0.506 / 0.900; 12: 0.365 / 0.503 / 0.900; 13: 0.365 / 0.503 / 0.900; 14: 0.364 / 0.500 / 0.900; 15: 0.365 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.065 (body 0.032, range 0.098); 'price stays where it was' would score 0.147; colour right 0.567; typical miss of the close 8.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.094 (body 0.067, range 0.122); 'price stays where it was' would score 0.121; colour right 0.543; typical miss of the close 11.3 bp; chain ended on the right side 0.391 of 23 chains; n=360
- 24h: match 0.105 (body 0.072, range 0.137); 'price stays where it was' would score 0.122; colour right 0.500; typical miss of the close 9.8 bp; chain ended on the right side 0.500 of 88 chains; n=1440
- 7d: match 0.120 (body 0.077, range 0.163); 'price stays where it was' would score 0.130; colour right 0.500; typical miss of the close 14.0 bp; chain ended on the right side 0.497 of 664 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.167); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.4 bp; chain ended on the right side 0.499 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.9; 2: 0.197 / 8.8; 3: 0.163 / 11.0; 4: 0.129 / 11.8; 5: 0.118 / 12.6; 6: 0.120 / 14.2; 7: 0.108 / 14.7; 8: 0.100 / 16.3; 9: 0.089 / 16.7; 10: 0.080 / 18.1; 11: 0.083 / 18.1; 12: 0.078 / 18.5; 13: 0.074 / 18.9; 14: 0.070 / 19.8; 15: 0.064 / 20.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 200557, probability skill vs chance 0.2633, widened contest next: False
  - now: threshold 0.8466, hit rate recent 0.9342 / long run 0.9366
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.324, naive rule 0.559, lift 2.87x
    - 24h: 54 calls (54 a day), hit rate 0.944, chance 0.391, naive rule 0.662, lift 2.42x
    - 7d: 416 calls (59 a day), hit rate 0.942, chance 0.313, naive rule 0.544, lift 3.01x
    - 30d: 1918 calls (64 a day), hit rate 0.935, chance 0.304, naive rule 0.525, lift 3.08x
  - next: threshold 0.5605, hit rate recent 0.677 / long run 0.625
    - 6h: 34 calls (138 a day), hit rate 0.735, chance 0.324, lift 2.27x
    - 24h: 112 calls (112 a day), hit rate 0.679, chance 0.391, lift 1.74x
    - 7d: 735 calls (105 a day), hit rate 0.631, chance 0.313, lift 2.02x
    - 30d: 3340 calls (111 a day), hit rate 0.617, chance 0.304, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 535, 0.541; 0.40: 506, 0.565; 0.45: 455, 0.613; 0.50: 396, 0.667; 0.55: 345, 0.718; 0.60: 296, 0.762; 0.65: 244, 0.799; 0.70: 192, 0.836; 0.75: 145, 0.875; 0.80: 99, 0.910; 0.85: 44, 0.950; 0.90: 1, 0.927
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 602, 0.442; 0.35: 506, 0.485; 0.40: 410, 0.522; 0.45: 325, 0.557; 0.50: 233, 0.581; 0.55: 110, 0.614; 0.60: 24, 0.626; 0.65: 3, 0.679
- **K=5**: model 1797552000, labels learned 200555, probability skill vs chance 0.2532, widened contest next: True
  - now: threshold 0.6945, hit rate recent 0.8467 / long run 0.8337
    - 6h: 15 calls (61 a day), hit rate 0.800, chance 0.193, naive rule 0.426, lift 4.15x
    - 24h: 56 calls (56 a day), hit rate 0.875, chance 0.270, naive rule 0.609, lift 3.24x
    - 7d: 375 calls (54 a day), hit rate 0.856, chance 0.204, naive rule 0.468, lift 4.21x
    - 30d: 1705 calls (57 a day), hit rate 0.826, chance 0.194, naive rule 0.440, lift 4.26x
  - next: threshold 0.3989, hit rate recent 0.4535 / long run 0.4898
    - 6h: 42 calls (171 a day), hit rate 0.429, chance 0.193, lift 2.22x
    - 24h: 135 calls (136 a day), hit rate 0.481, chance 0.270, lift 1.79x
    - 7d: 742 calls (106 a day), hit rate 0.503, chance 0.204, lift 2.47x
    - 30d: 2283 calls (76 a day), hit rate 0.490, chance 0.194, lift 2.52x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.438; 0.35: 379, 0.476; 0.40: 312, 0.539; 0.45: 250, 0.600; 0.50: 192, 0.652; 0.55: 146, 0.701; 0.60: 115, 0.741; 0.65: 86, 0.778; 0.70: 56, 0.831; 0.75: 24, 0.864; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 346, 0.403; 0.35: 262, 0.441; 0.40: 166, 0.475; 0.45: 71, 0.502; 0.50: 18, 0.543; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 200552, probability skill vs chance 0.236, widened contest next: False
  - now: threshold 0.5743, hit rate recent 0.8059 / long run 0.7289
    - 6h: 13 calls (53 a day), hit rate 0.769, chance 0.133, naive rule 0.360, lift 5.79x
    - 24h: 45 calls (45 a day), hit rate 0.867, chance 0.204, naive rule 0.591, lift 4.25x
    - 7d: 327 calls (47 a day), hit rate 0.780, chance 0.138, naive rule 0.416, lift 5.65x
    - 30d: 1607 calls (54 a day), hit rate 0.711, chance 0.128, naive rule 0.377, lift 5.57x
  - next: threshold 0.3801, hit rate recent 0.4632 / long run 0.4165
    - 6h: 13 calls (53 a day), hit rate 0.385, chance 0.133, lift 2.89x
    - 24h: 51 calls (51 a day), hit rate 0.412, chance 0.204, lift 2.02x
    - 7d: 469 calls (67 a day), hit rate 0.439, chance 0.138, lift 3.18x
    - 30d: 2160 calls (72 a day), hit rate 0.408, chance 0.128, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.418; 0.35: 226, 0.472; 0.40: 169, 0.533; 0.45: 123, 0.587; 0.50: 91, 0.633; 0.55: 70, 0.672; 0.60: 49, 0.722; 0.65: 28, 0.761; 0.70: 12, 0.776; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.363; 0.35: 95, 0.398; 0.40: 36, 0.424; 0.45: 10, 0.485; 0.50: 2, 0.528; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 200547, probability skill vs chance 0.2141, widened contest next: False
  - now: threshold 0.4765, hit rate recent 0.6506 / long run 0.5961
    - 6h: 12 calls (50 a day), hit rate 0.667, chance 0.078, naive rule 0.277, lift 8.52x
    - 24h: 46 calls (46 a day), hit rate 0.674, chance 0.147, naive rule 0.583, lift 4.59x
    - 7d: 325 calls (46 a day), hit rate 0.622, chance 0.093, naive rule 0.378, lift 6.69x
    - 30d: 1510 calls (50 a day), hit rate 0.589, chance 0.083, naive rule 0.329, lift 7.10x
  - next: threshold 0.3186, hit rate recent 0.3898 / long run 0.3291
    - 6h: 9 calls (38 a day), hit rate 0.444, chance 0.078, lift 5.68x
    - 24h: 39 calls (39 a day), hit rate 0.359, chance 0.147, lift 2.45x
    - 7d: 343 calls (49 a day), hit rate 0.356, chance 0.093, lift 3.83x
    - 30d: 1683 calls (56 a day), hit rate 0.327, chance 0.083, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.403; 0.35: 115, 0.469; 0.40: 80, 0.529; 0.45: 58, 0.568; 0.50: 41, 0.601; 0.55: 26, 0.644; 0.60: 12, 0.651; 0.65: 2, 0.644
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.320; 0.35: 22, 0.366; 0.40: 5, 0.392; 0.45: 1, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 11.140 | 1.30% | 0.967 | 0.483 | 0.249 | 0.533 | 0.166 |
| 6h | 14.482 | 0.21% | 0.892 | 0.467 | 0.253 | 0.501 | 0.209 |
| 24h | 15.125 | 5.03% | 0.893 | 0.494 | 0.252 | 0.503 | 0.406 |
| 7d | 22.366 | 2.88% | 0.900 | 0.500 | 0.250 | 0.510 | 0.540 |
| 30d | 25.083 | 4.00% | 0.900 | 0.500 | 0.250 | 0.515 | 0.699 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.287 | 11.199 | 11.591 | 11.222 | 11.607 | 11.780 | 11.177 | 11.065 | 11.153 | 11.140 |
| 6h | 14.513 | 14.511 | 14.658 | 14.447 | 14.803 | 14.873 | 14.368 | 14.350 | 14.385 | 14.482 |
| 24h | 15.925 | 15.396 | 15.696 | 15.005 | 15.781 | 15.850 | 14.848 | 14.756 | 15.048 | 15.125 |
| 7d | 23.031 | 22.622 | 22.649 | 22.379 | 23.022 | 22.743 | 22.345 | 22.271 | 22.320 | 22.366 |
| 30d | 26.128 | 25.371 | 25.326 | 25.111 | 25.726 | 25.613 | 25.067 | 25.015 | 25.039 | 25.083 |

## Next candle

- candle starting 2026-12-20 10:43 UTC, last close 1550.37
- P(up) 0.4875, return quantiles (bp): {'05': -6.742, '10': -4.755, '25': -2.567, '40': -0.822, '50': -0.073, '60': 0.547, '75': 2.587, '90': 4.725, '95': 6.865}
- changepoint probability 0.0348, regime age 104.8 min
- agent weights: empirical 0.035, ewma 0.086, garch 0.036, har 0.340, bocpd 0.011, hmm 0.014, online_qr 0.177, lgbm 0.300

## Learning log

- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.88, 12.4, 46.87], current probabilities: [0.971, 0.028, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-20 10:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.239, 'l_abs': 0.543, 'l_hi': 0.688, 'l_lo': 0.681, 'b05': 0.582, 'b25': 0.625, 'b75': 0.494, 'b95': 0.551}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.4, 'reach_scale': 1.2, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.259, 1.641, 1.824, 2.127, 3.927, 2.578, 2.499, 4.206, 2.978, 3.39, 3.693, 3.852, 4.7, 4.154]}
- calibration offsets (in sigma): {'05': 0.051, '10': 0.072, '25': 0.015, '40': 0.018, '50': -0.01, '60': -0.068, '75': -0.005, '90': -0.102, '95': -0.071}
