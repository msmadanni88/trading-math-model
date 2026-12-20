# ETH-USD 60s candle generator - report

- generated: 2026-12-20 04:58 UTC
- last closed candle: 2026-12-20 04:58 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- OFF TRACK: 24h candle score 0.344 is below the naive 'typical candle' baseline 0.355

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.494 (89) | 0.498 (665) [0.486, 0.510] | 0.501 (2870) [0.488, 0.513] | 0.511 (10447) [0.503, 0.520] | 0.511 (7475) [0.501, 0.522] | 0.474 (19) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.557 (614) | 0.549 (5275) [0.544, 0.554] | 0.548 (23166) [0.542, 0.553] | 0.531 (85393) [0.527, 0.535] | 0.545 (61155) [0.541, 0.548] | 0.549 (153) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.610 (146) | 0.603 (974) [0.581, 0.628] | 0.576 (4478) [0.566, 0.587] | 0.582 (11388) [0.575, 0.590] | 0.582 (11388) [0.575, 0.590] | 0.778 (9) | 0.500 | flat +0.019 (noise 0.023) |
| colour_next | 0.538 (1302) | 0.537 (9900) [0.532, 0.542] | 0.533 (42905) [0.529, 0.537] | 0.522 (155819) [0.519, 0.525] | 0.531 (111470) [0.529, 0.534] | 0.530 (298) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.504 (18151) | 0.502 (138523) [0.498, 0.506] | 0.502 (600593) [0.501, 0.503] | 0.501 (2181389) [0.501, 0.502] | 0.502 (1560503) [0.501, 0.502] | 0.507 (4172) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.627 (59) | 0.619 (286) [0.574, 0.667] | 0.591 (1248) [0.568, 0.614] | 0.612 (3061) [0.597, 0.625] | 0.612 (3061) [0.597, 0.625] | - | 0.500 | flat +0.016 (noise 0.043) |
| reversal_k13_next | 0.356 (45) | 0.347 (343) [0.310, 0.387] | 0.327 (1694) [0.307, 0.347] | 0.317 (6941) [0.308, 0.325] | 0.324 (4836) [0.315, 0.335] | 0.375 (8) | 0.079 | flat +0.056 (noise 0.034) |
| reversal_k13_now | 0.628 (43) | 0.614 (326) [0.589, 0.643] | 0.589 (1507) [0.565, 0.612] | 0.577 (5591) [0.566, 0.588] | 0.575 (4119) [0.562, 0.589] | 0.889 (9) | 0.079 | flat +0.047 (noise 0.038) |
| reversal_k3_next | 0.688 (96) | 0.617 (723) [0.592, 0.643] | 0.615 (3348) [0.602, 0.629] | 0.598 (9916) [0.590, 0.605] | 0.601 (7476) [0.592, 0.610] | 0.591 (22) | 0.296 | flat +0.016 (noise 0.025) |
| reversal_k3_now | 0.977 (44) | 0.944 (408) [0.922, 0.965] | 0.936 (1916) [0.927, 0.945] | 0.935 (6437) [0.930, 0.940] | 0.933 (4674) [0.927, 0.939] | 0.882 (17) | 0.296 | flat +0.014 (noise 0.016) |
| reversal_k5_next | 0.540 (100) | 0.509 (709) [0.484, 0.533] | 0.493 (2222) [0.474, 0.511] | 0.486 (8178) [0.477, 0.496] | 0.484 (6188) [0.473, 0.495] | 0.405 (37) | 0.189 | flat +0.045 (noise 0.029) |
| reversal_k5_now | 0.881 (59) | 0.854 (377) [0.817, 0.891] | 0.828 (1704) [0.811, 0.845] | 0.820 (6007) [0.811, 0.829] | 0.813 (4396) [0.803, 0.823] | 0.909 (11) | 0.189 | flat +0.045 (noise 0.032) |
| reversal_k8_next | 0.477 (44) | 0.433 (480) [0.410, 0.463] | 0.408 (2163) [0.389, 0.427] | 0.400 (8312) [0.391, 0.408] | 0.401 (6206) [0.391, 0.411] | 0.500 (12) | 0.122 | flat +0.058 (noise 0.031) |
| reversal_k8_now | 0.829 (41) | 0.762 (328) [0.736, 0.790] | 0.711 (1607) [0.692, 0.730] | 0.699 (5766) [0.688, 0.710] | 0.694 (4179) [0.682, 0.706] | 1.000 (10) | 0.123 | up +0.075 (noise 0.034) |
| overall | 0.510 (20014) | 0.507 (152782) [0.503, 0.511] | 0.507 (662529) [0.505, 0.508] | 0.505 (2404803) [0.504, 0.506] | 0.506 (1721522) [0.505, 0.507] | 0.512 (4615) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07761, 0.1173] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5361, 'levels': [{'threshold': 0.07761, 'calls_per_day': 142.2, 'win_rate': 0.6032}, {'threshold': 0.1173, 'calls_per_day': 36.6, 'win_rate': 0.6092}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42904, 'rate': 0.5331}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14978 | 0.375 | 0.534 (14778) | 0.573 (2014) | 0.778 (2560) |
| volatility: normal | 14975 | 0.384 | 0.531 (14923) | 0.585 (1483) | 0.775 (2334) |
| volatility: wild | 14976 | 0.391 | 0.535 (14938) | 0.572 (1141) | 0.775 (2156) |
| session: Asia 00-08 | 15178 | 0.383 | 0.528 (15118) | 0.572 (1603) | 0.790 (2325) |
| session: Europe 08-13 | 9300 | 0.385 | 0.541 (9265) | 0.595 (1035) | 0.780 (1491) |
| session: US 13-21 | 14871 | 0.386 | 0.536 (14697) | 0.590 (1422) | 0.753 (2380) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5559) | 0.524 (578) | 0.799 (854) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.381 | 0.335 | 0.291 | 0.291 | 0.583 | 0.292 | 0.469 | 1.490 |
| 6h | 360 | 0.379 | 0.360 | 0.268 | 0.306 | 0.522 | 0.275 | 0.483 | 1.064 |
| 24h | 1440 | 0.344 | 0.333 | 0.339 | 0.355 | 0.542 | 0.245 | 0.444 | 1.309 |
| 7d | 10080 | 0.381 | 0.374 | 0.305 | 0.339 | 0.536 | 0.266 | 0.495 | 1.253 |
| 30d | 43200 | 0.383 | 0.378 | 0.299 | 0.333 | 0.533 | 0.266 | 0.501 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.381 / 0.583 / 0.917; 2: 0.345 / 0.550 / 0.967; 3: 0.344 / 0.550 / 0.950; 4: 0.373 / 0.600 / 0.967; 5: 0.374 / 0.600 / 0.950; 6: 0.346 / 0.550 / 1.000; 7: 0.364 / 0.600 / 0.983; 8: 0.350 / 0.483 / 1.000; 9: 0.351 / 0.583 / 1.000; 10: 0.367 / 0.633 / 1.000; 11: 0.374 / 0.567 / 1.000; 12: 0.348 / 0.483 / 1.000; 13: 0.333 / 0.433 / 1.000; 14: 0.341 / 0.500 / 1.000; 15: 0.368 / 0.567 / 1.000
- 6h: 1: 0.379 / 0.522 / 0.869; 2: 0.354 / 0.478 / 0.972; 3: 0.353 / 0.458 / 0.967; 4: 0.362 / 0.494 / 0.972; 5: 0.357 / 0.489 / 0.972; 6: 0.354 / 0.506 / 1.000; 7: 0.355 / 0.533 / 0.961; 8: 0.348 / 0.478 / 0.967; 9: 0.368 / 0.572 / 1.000; 10: 0.366 / 0.531 / 0.967; 11: 0.370 / 0.533 / 0.958; 12: 0.352 / 0.481 / 0.961; 13: 0.360 / 0.497 / 0.958; 14: 0.363 / 0.522 / 0.967; 15: 0.356 / 0.506 / 0.961
- 24h: 1: 0.344 / 0.542 / 0.866; 2: 0.330 / 0.502 / 0.892; 3: 0.324 / 0.487 / 0.890; 4: 0.328 / 0.508 / 0.892; 5: 0.329 / 0.513 / 0.889; 6: 0.328 / 0.515 / 0.952; 7: 0.330 / 0.530 / 0.890; 8: 0.329 / 0.514 / 0.892; 9: 0.330 / 0.546 / 0.952; 10: 0.320 / 0.485 / 0.895; 11: 0.328 / 0.511 / 0.897; 12: 0.323 / 0.500 / 0.895; 13: 0.325 / 0.500 / 0.896; 14: 0.324 / 0.497 / 0.899; 15: 0.325 / 0.498 / 0.897
- 7d: 1: 0.381 / 0.536 / 0.895; 2: 0.369 / 0.510 / 0.913; 3: 0.365 / 0.492 / 0.899; 4: 0.365 / 0.500 / 0.903; 5: 0.366 / 0.499 / 0.898; 6: 0.366 / 0.497 / 0.894; 7: 0.364 / 0.502 / 0.902; 8: 0.364 / 0.505 / 0.903; 9: 0.365 / 0.507 / 0.910; 10: 0.365 / 0.505 / 0.902; 11: 0.363 / 0.503 / 0.903; 12: 0.364 / 0.507 / 0.899; 13: 0.364 / 0.504 / 0.901; 14: 0.361 / 0.493 / 0.901; 15: 0.363 / 0.495 / 0.912
- 30d: 1: 0.383 / 0.533 / 0.897; 2: 0.369 / 0.496 / 0.900; 3: 0.370 / 0.505 / 0.900; 4: 0.368 / 0.500 / 0.900; 5: 0.369 / 0.502 / 0.900; 6: 0.367 / 0.497 / 0.899; 7: 0.367 / 0.503 / 0.900; 8: 0.366 / 0.504 / 0.900; 9: 0.367 / 0.505 / 0.899; 10: 0.366 / 0.505 / 0.900; 11: 0.366 / 0.506 / 0.900; 12: 0.365 / 0.502 / 0.900; 13: 0.365 / 0.502 / 0.900; 14: 0.364 / 0.500 / 0.900; 15: 0.365 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.097 (body 0.057, range 0.137); 'price stays where it was' would score 0.130; colour right 0.600; typical miss of the close 9.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.100 (body 0.066, range 0.134); 'price stays where it was' would score 0.128; colour right 0.461; typical miss of the close 13.5 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.107 (body 0.071, range 0.142); 'price stays where it was' would score 0.126; colour right 0.498; typical miss of the close 10.4 bp; chain ended on the right side 0.517 of 89 chains; n=1440
- 7d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.130; colour right 0.499; typical miss of the close 13.9 bp; chain ended on the right side 0.504 of 665 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.167); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.4 bp; chain ended on the right side 0.501 of 2870 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.372 / 7.9; 2: 0.197 / 8.8; 3: 0.164 / 11.0; 4: 0.130 / 11.9; 5: 0.118 / 12.6; 6: 0.121 / 14.2; 7: 0.109 / 14.7; 8: 0.100 / 16.4; 9: 0.089 / 16.8; 10: 0.080 / 18.1; 11: 0.082 / 18.2; 12: 0.078 / 18.6; 13: 0.074 / 18.9; 14: 0.071 / 19.8; 15: 0.065 / 20.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 200212, probability skill vs chance 0.2626, widened contest next: False
  - now: threshold 0.8464, hit rate recent 0.9389 / long run 0.9369
    - 6h: 19 calls (77 a day), hit rate 0.895, chance 0.323, naive rule 0.530, lift 2.77x
    - 24h: 54 calls (54 a day), hit rate 0.944, chance 0.385, naive rule 0.663, lift 2.46x
    - 7d: 410 calls (59 a day), hit rate 0.941, chance 0.312, naive rule 0.543, lift 3.02x
    - 30d: 1917 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.525, lift 3.08x
  - next: threshold 0.5566, hit rate recent 0.6384 / long run 0.6186
    - 6h: 27 calls (110 a day), hit rate 0.593, chance 0.323, lift 1.84x
    - 24h: 106 calls (106 a day), hit rate 0.642, chance 0.385, lift 1.67x
    - 7d: 721 calls (103 a day), hit rate 0.621, chance 0.312, lift 1.99x
    - 30d: 3341 calls (111 a day), hit rate 0.616, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 535, 0.541; 0.40: 506, 0.565; 0.45: 455, 0.612; 0.50: 396, 0.666; 0.55: 345, 0.717; 0.60: 296, 0.761; 0.65: 244, 0.799; 0.70: 192, 0.836; 0.75: 145, 0.875; 0.80: 98, 0.909; 0.85: 44, 0.950; 0.90: 1, 0.927
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 602, 0.442; 0.35: 506, 0.485; 0.40: 409, 0.522; 0.45: 324, 0.557; 0.50: 232, 0.580; 0.55: 110, 0.614; 0.60: 24, 0.627; 0.65: 3, 0.679
- **K=5**: model 1797552000, labels learned 200210, probability skill vs chance 0.2615, widened contest next: False
  - now: threshold 0.6958, hit rate recent 0.8585 / long run 0.8345
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.193, naive rule 0.406, lift 4.79x
    - 24h: 59 calls (59 a day), hit rate 0.898, chance 0.270, naive rule 0.620, lift 3.33x
    - 7d: 373 calls (53 a day), hit rate 0.858, chance 0.204, naive rule 0.470, lift 4.21x
    - 30d: 1701 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.440, lift 4.26x
  - next: threshold 0.4069, hit rate recent 0.4763 / long run 0.4935
    - 6h: 45 calls (184 a day), hit rate 0.422, chance 0.193, lift 2.19x
    - 24h: 120 calls (121 a day), hit rate 0.492, chance 0.270, lift 1.82x
    - 7d: 720 calls (103 a day), hit rate 0.508, chance 0.204, lift 2.50x
    - 30d: 2249 calls (75 a day), hit rate 0.492, chance 0.194, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.438; 0.35: 379, 0.476; 0.40: 312, 0.539; 0.45: 250, 0.600; 0.50: 192, 0.652; 0.55: 146, 0.702; 0.60: 115, 0.742; 0.65: 86, 0.780; 0.70: 56, 0.832; 0.75: 24, 0.865; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 346, 0.404; 0.35: 261, 0.441; 0.40: 166, 0.476; 0.45: 70, 0.503; 0.50: 18, 0.546; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 200207, probability skill vs chance 0.2425, widened contest next: False
  - now: threshold 0.5764, hit rate recent 0.813 / long run 0.728
    - 6h: 13 calls (53 a day), hit rate 1.000, chance 0.124, naive rule 0.354, lift 8.05x
    - 24h: 44 calls (44 a day), hit rate 0.886, chance 0.211, naive rule 0.612, lift 4.20x
    - 7d: 323 calls (46 a day), hit rate 0.780, chance 0.137, naive rule 0.417, lift 5.68x
    - 30d: 1605 calls (54 a day), hit rate 0.711, chance 0.128, naive rule 0.377, lift 5.57x
  - next: threshold 0.3801, hit rate recent 0.4789 / long run 0.4172
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.124, lift 4.02x
    - 24h: 53 calls (53 a day), hit rate 0.472, chance 0.211, lift 2.24x
    - 7d: 472 calls (67 a day), hit rate 0.439, chance 0.137, lift 3.19x
    - 30d: 2163 calls (72 a day), hit rate 0.408, chance 0.128, lift 3.20x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.418; 0.35: 226, 0.472; 0.40: 169, 0.533; 0.45: 122, 0.588; 0.50: 91, 0.634; 0.55: 70, 0.672; 0.60: 48, 0.723; 0.65: 28, 0.761; 0.70: 12, 0.776; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 95, 0.399; 0.40: 36, 0.426; 0.45: 10, 0.490; 0.50: 2, 0.528; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 200202, probability skill vs chance 0.2169, widened contest next: False
  - now: threshold 0.4772, hit rate recent 0.6464 / long run 0.5946
    - 6h: 12 calls (50 a day), hit rate 0.917, chance 0.078, naive rule 0.329, lift 11.71x
    - 24h: 45 calls (45 a day), hit rate 0.667, chance 0.148, naive rule 0.603, lift 4.51x
    - 7d: 324 calls (46 a day), hit rate 0.623, chance 0.092, naive rule 0.379, lift 6.74x
    - 30d: 1508 calls (50 a day), hit rate 0.590, chance 0.083, naive rule 0.329, lift 7.10x
  - next: threshold 0.3185, hit rate recent 0.3818 / long run 0.3274
    - 6h: 8 calls (33 a day), hit rate 0.375, chance 0.078, lift 4.79x
    - 24h: 45 calls (45 a day), hit rate 0.333, chance 0.148, lift 2.26x
    - 7d: 345 calls (49 a day), hit rate 0.351, chance 0.092, lift 3.79x
    - 30d: 1686 calls (56 a day), hit rate 0.327, chance 0.083, lift 3.93x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.403; 0.35: 115, 0.468; 0.40: 79, 0.530; 0.45: 58, 0.569; 0.50: 41, 0.599; 0.55: 26, 0.643; 0.60: 12, 0.650; 0.65: 2, 0.644
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.320; 0.35: 22, 0.367; 0.40: 5, 0.401; 0.45: 1, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 12.761 | 0.63% | 0.917 | 0.500 | 0.250 | 0.467 | 0.173 |
| 6h | 17.357 | 0.27% | 0.872 | 0.372 | 0.250 | 0.514 | 0.322 |
| 24h | 16.440 | 5.96% | 0.902 | 0.507 | 0.251 | 0.506 | 0.390 |
| 7d | 22.423 | 2.94% | 0.900 | 0.502 | 0.250 | 0.511 | 0.537 |
| 30d | 25.129 | 4.00% | 0.900 | 0.500 | 0.250 | 0.514 | 0.698 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 12.841 | 13.054 | 12.930 | 12.620 | 13.140 | 13.101 | 13.108 | 12.876 | 12.712 | 12.761 |
| 6h | 17.405 | 17.442 | 17.321 | 17.178 | 17.792 | 17.484 | 17.130 | 17.059 | 17.148 | 17.357 |
| 24h | 17.482 | 16.871 | 17.067 | 16.370 | 17.269 | 17.099 | 16.230 | 16.107 | 16.395 | 16.440 |
| 7d | 23.102 | 22.699 | 22.709 | 22.436 | 23.097 | 22.795 | 22.407 | 22.329 | 22.379 | 22.423 |
| 30d | 26.176 | 25.418 | 25.370 | 25.159 | 25.771 | 25.657 | 25.114 | 25.062 | 25.086 | 25.129 |

## Next candle

- candle starting 2026-12-20 04:58 UTC, last close 1543.78
- P(up) 0.5061, return quantiles (bp): {'05': -9.227, '10': -6.795, '25': -2.832, '40': -0.57, '50': 0.047, '60': 0.543, '75': 3.195, '90': 6.649, '95': 8.974}
- changepoint probability 0.6595, regime age 33.2 min
- agent weights: empirical 0.010, ewma 0.046, garch 0.030, har 0.563, bocpd 0.007, hmm 0.016, online_qr 0.108, lgbm 0.219

## Learning log

- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.88, 12.4, 46.87], current probabilities: [0.619, 0.377, 0.004]
- live generator: {'versions': 60, 'latest_effective': '2026-12-20 05:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.218, 'l_abs': 0.538, 'l_hi': 0.683, 'l_lo': 0.67, 'b05': 0.585, 'b25': 0.605, 'b75': 0.487, 'b95': 0.557}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.4, 'reach_scale': 1.1, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.3], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.585, 1.984, 2.162, 2.374, 7.829, 2.878, 3.021, 8.386, 3.324, 3.357, 3.513, 3.591, 3.66, 3.951]}
- calibration offsets (in sigma): {'05': 0.0385, '10': 0.027, '25': 0.0825, '40': 0.228, '50': -0.005, '60': -0.268, '75': -0.0525, '90': -0.057, '95': -0.0985}
