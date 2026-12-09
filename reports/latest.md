# ETH-USD 60s candle generator - report

- generated: 2026-12-09 13:44 UTC
- last closed candle: 2026-12-09 13:44 UTC (staleness 0.7 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.531 in the last 7 days, -0.027 against the 7 before
- WIN RATE FALLING: reversal_k13_now 0.518 in the last 7 days, -0.089 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.469 (96) | 0.500 (672) [0.475, 0.533] | 0.513 (2877) [0.498, 0.528] | 0.513 (9399) [0.504, 0.523] | 0.514 (6427) [0.503, 0.526] | 0.453 (53) | 0.500 | flat -0.002 (noise 0.027) |
| colour_clear | 0.524 (777) | 0.531 (5426) [0.524, 0.538] | 0.545 (23625) [0.539, 0.550] | 0.529 (76984) [0.524, 0.534] | 0.544 (52746) [0.540, 0.548] | 0.560 (434) | 0.500 | down -0.027 (noise 0.010) |
| colour_confident | 0.605 (152) | 0.555 (775) [0.524, 0.581] | 0.562 (4278) [0.551, 0.573] | 0.580 (9823) [0.572, 0.589] | 0.580 (9823) [0.572, 0.589] | 0.587 (75) | 0.500 | flat -0.017 (noise 0.023) |
| colour_next | 0.515 (1432) | 0.527 (10045) [0.517, 0.538] | 0.532 (43053) [0.528, 0.536] | 0.521 (140177) [0.518, 0.525] | 0.531 (95828) [0.528, 0.534] | 0.524 (819) | 0.500 | flat -0.013 (noise 0.008) |
| colour_path | 0.501 (20048) | 0.503 (140630) [0.501, 0.506] | 0.502 (602742) [0.501, 0.503] | 0.501 (1962478) [0.501, 0.502] | 0.502 (1341592) [0.501, 0.503] | 0.507 (11466) | 0.500 | flat +0.001 (noise 0.002) |
| colour_strong | 0.571 (28) | 0.605 (162) [0.557, 0.653] | 0.587 (1110) [0.564, 0.613] | 0.612 (2601) [0.596, 0.627] | 0.612 (2601) [0.596, 0.627] | 0.636 (22) | 0.500 | flat +0.029 (noise 0.047) |
| reversal_k13_next | 0.235 (68) | 0.283 (449) [0.261, 0.307] | 0.323 (1882) [0.304, 0.341] | 0.315 (6366) [0.306, 0.324] | 0.323 (4261) [0.313, 0.335] | 0.231 (39) | 0.078 | flat -0.035 (noise 0.031) |
| reversal_k13_now | 0.457 (46) | 0.518 (367) [0.476, 0.557] | 0.573 (1547) [0.549, 0.597] | 0.573 (5064) [0.561, 0.586] | 0.570 (3592) [0.556, 0.585] | 0.400 (30) | 0.078 | down -0.089 (noise 0.036) |
| reversal_k3_next | 0.573 (117) | 0.612 (739) [0.586, 0.641] | 0.612 (2813) [0.597, 0.628] | 0.596 (8777) [0.588, 0.603] | 0.599 (6337) [0.589, 0.609] | 0.587 (75) | 0.295 | flat -0.033 (noise 0.026) |
| reversal_k3_now | 0.901 (81) | 0.920 (489) [0.899, 0.938] | 0.931 (1802) [0.922, 0.940] | 0.934 (5710) [0.930, 0.939] | 0.931 (3947) [0.925, 0.937] | 0.902 (41) | 0.295 | flat -0.028 (noise 0.017) |
| reversal_k5_next | 0.425 (73) | 0.473 (465) [0.443, 0.508] | 0.490 (1854) [0.468, 0.513] | 0.486 (7155) [0.476, 0.497] | 0.483 (5165) [0.471, 0.496] | 0.353 (51) | 0.187 | flat -0.024 (noise 0.032) |
| reversal_k5_now | 0.739 (65) | 0.804 (378) [0.764, 0.844] | 0.795 (1728) [0.776, 0.814] | 0.817 (5355) [0.808, 0.826] | 0.808 (3744) [0.797, 0.818] | 0.789 (38) | 0.188 | flat -0.027 (noise 0.032) |
| reversal_k8_next | 0.329 (73) | 0.377 (499) [0.351, 0.406] | 0.410 (2153) [0.391, 0.429] | 0.399 (7520) [0.390, 0.408] | 0.400 (5414) [0.389, 0.411] | 0.367 (49) | 0.122 | flat -0.033 (noise 0.032) |
| reversal_k8_now | 0.625 (48) | 0.709 (371) [0.673, 0.749] | 0.686 (1685) [0.666, 0.706] | 0.696 (5219) [0.685, 0.708] | 0.688 (3632) [0.676, 0.702] | 0.633 (30) | 0.122 | flat +0.005 (noise 0.034) |
| overall | 0.503 (22147) | 0.507 (155104) [0.504, 0.509] | 0.506 (664136) [0.505, 0.507] | 0.505 (2163220) [0.504, 0.505] | 0.506 (1479939) [0.505, 0.507] | 0.509 (12691) | - | flat -0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08057, 0.1159] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5276, 'levels': [{'threshold': 0.08057, 'calls_per_day': 140.0, 'win_rate': 0.5493}, {'threshold': 0.1159, 'calls_per_day': 34.6, 'win_rate': 0.5556}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43051, 'rate': 0.5322}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15155 | 0.372 | 0.532 (15035) | 0.560 (1980) | 0.740 (2561) |
| volatility: normal | 15154 | 0.384 | 0.533 (15106) | 0.568 (1533) | 0.760 (2305) |
| volatility: wild | 15155 | 0.391 | 0.533 (15122) | 0.562 (1145) | 0.757 (2262) |
| session: Asia 00-08 | 15360 | 0.379 | 0.527 (15276) | 0.548 (1708) | 0.754 (2372) |
| session: Europe 08-13 | 9600 | 0.379 | 0.536 (9550) | 0.585 (1047) | 0.772 (1521) |
| session: US 13-21 | 14924 | 0.390 | 0.538 (14876) | 0.588 (1299) | 0.739 (2342) |
| session: late 21-24 | 5580 | 0.377 | 0.529 (5561) | 0.515 (604) | 0.747 (893) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.387 | 0.398 | 0.277 | 0.277 | 0.517 | 0.253 | 0.520 | 1.086 |
| 6h | 360 | 0.389 | 0.387 | 0.311 | 0.329 | 0.522 | 0.267 | 0.511 | 1.323 |
| 24h | 1440 | 0.386 | 0.381 | 0.308 | 0.339 | 0.519 | 0.259 | 0.512 | 1.212 |
| 7d | 10080 | 0.387 | 0.384 | 0.305 | 0.339 | 0.528 | 0.263 | 0.510 | 1.264 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.332 | 0.532 | 0.268 | 0.500 | 1.201 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.387 / 0.517 / 0.850; 2: 0.391 / 0.517 / 1.000; 3: 0.386 / 0.450 / 1.000; 4: 0.391 / 0.600 / 0.917; 5: 0.370 / 0.433 / 1.000; 6: 0.365 / 0.433 / 1.000; 7: 0.387 / 0.550 / 0.900; 8: 0.394 / 0.583 / 0.967; 9: 0.369 / 0.467 / 1.000; 10: 0.359 / 0.433 / 1.000; 11: 0.385 / 0.567 / 0.700; 12: 0.359 / 0.400 / 1.000; 13: 0.389 / 0.567 / 0.700; 14: 0.374 / 0.550 / 0.717; 15: 0.363 / 0.467 / 1.000
- 6h: 1: 0.389 / 0.522 / 0.906; 2: 0.381 / 0.517 / 0.994; 3: 0.369 / 0.497 / 0.992; 4: 0.380 / 0.525 / 0.947; 5: 0.368 / 0.511 / 0.989; 6: 0.374 / 0.531 / 0.997; 7: 0.365 / 0.481 / 0.881; 8: 0.368 / 0.511 / 0.922; 9: 0.373 / 0.539 / 1.000; 10: 0.373 / 0.553 / 0.978; 11: 0.364 / 0.494 / 0.789; 12: 0.356 / 0.461 / 1.000; 13: 0.363 / 0.497 / 0.772; 14: 0.371 / 0.542 / 0.764; 15: 0.367 / 0.525 / 1.000
- 24h: 1: 0.386 / 0.519 / 0.893; 2: 0.376 / 0.510 / 0.965; 3: 0.374 / 0.508 / 0.963; 4: 0.373 / 0.500 / 0.908; 5: 0.371 / 0.506 / 0.899; 6: 0.370 / 0.507 / 0.970; 7: 0.371 / 0.498 / 0.918; 8: 0.371 / 0.507 / 0.940; 9: 0.371 / 0.514 / 0.965; 10: 0.372 / 0.510 / 0.908; 11: 0.369 / 0.504 / 0.876; 12: 0.364 / 0.486 / 0.952; 13: 0.366 / 0.496 / 0.849; 14: 0.368 / 0.516 / 0.864; 15: 0.368 / 0.518 / 0.956
- 7d: 1: 0.387 / 0.528 / 0.895; 2: 0.374 / 0.497 / 0.922; 3: 0.376 / 0.508 / 0.939; 4: 0.373 / 0.500 / 0.940; 5: 0.374 / 0.501 / 0.939; 6: 0.370 / 0.498 / 0.928; 7: 0.370 / 0.497 / 0.920; 8: 0.372 / 0.501 / 0.912; 9: 0.373 / 0.510 / 0.893; 10: 0.370 / 0.504 / 0.902; 11: 0.372 / 0.512 / 0.896; 12: 0.371 / 0.506 / 0.897; 13: 0.372 / 0.512 / 0.896; 14: 0.371 / 0.509 / 0.896; 15: 0.371 / 0.503 / 0.899
- 30d: 1: 0.384 / 0.532 / 0.898; 2: 0.369 / 0.491 / 0.900; 3: 0.373 / 0.511 / 0.900; 4: 0.369 / 0.498 / 0.900; 5: 0.370 / 0.503 / 0.900; 6: 0.367 / 0.498 / 0.900; 7: 0.368 / 0.504 / 0.899; 8: 0.369 / 0.507 / 0.900; 9: 0.367 / 0.500 / 0.899; 10: 0.367 / 0.505 / 0.900; 11: 0.368 / 0.508 / 0.898; 12: 0.366 / 0.503 / 0.898; 13: 0.366 / 0.503 / 0.898; 14: 0.366 / 0.504 / 0.898; 15: 0.365 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.057 (body 0.036, range 0.078); 'price stays where it was' would score 0.171; colour right 0.583; typical miss of the close 32.9 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.095 (body 0.060, range 0.131); 'price stays where it was' would score 0.139; colour right 0.500; typical miss of the close 21.5 bp; chain ended on the right side 0.375 of 24 chains; n=360
- 24h: match 0.106 (body 0.067, range 0.146); 'price stays where it was' would score 0.144; colour right 0.499; typical miss of the close 17.2 bp; chain ended on the right side 0.463 of 95 chains; n=1440
- 7d: match 0.111 (body 0.069, range 0.153); 'price stays where it was' would score 0.130; colour right 0.507; typical miss of the close 23.9 bp; chain ended on the right side 0.492 of 671 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.134; colour right 0.504; typical miss of the close 14.6 bp; chain ended on the right side 0.509 of 2876 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.375 / 7.8; 2: 0.201 / 9.0; 3: 0.163 / 11.3; 4: 0.133 / 12.2; 5: 0.118 / 12.7; 6: 0.119 / 14.3; 7: 0.112 / 14.8; 8: 0.100 / 16.6; 9: 0.087 / 17.5; 10: 0.083 / 18.1; 11: 0.084 / 18.5; 12: 0.080 / 18.7; 13: 0.075 / 19.5; 14: 0.070 / 20.1; 15: 0.065 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796688000, labels learned 184898, probability skill vs chance 0.2326, widened contest next: True
  - now: threshold 0.8198, hit rate recent 0.9076 / long run 0.9262
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.293, naive rule 0.500, lift 3.41x
    - 24h: 81 calls (81 a day), hit rate 0.901, chance 0.295, naive rule 0.502, lift 3.05x
    - 7d: 500 calls (71 a day), hit rate 0.916, chance 0.297, naive rule 0.513, lift 3.09x
    - 30d: 1807 calls (60 a day), hit rate 0.930, chance 0.296, naive rule 0.512, lift 3.14x
  - next: threshold 0.5654, hit rate recent 0.5588 / long run 0.6127
    - 6h: 37 calls (150 a day), hit rate 0.459, chance 0.293, lift 1.57x
    - 24h: 126 calls (126 a day), hit rate 0.563, chance 0.295, lift 1.91x
    - 7d: 771 calls (110 a day), hit rate 0.610, chance 0.297, lift 2.05x
    - 30d: 2866 calls (96 a day), hit rate 0.611, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.532; 0.40: 495, 0.563; 0.45: 439, 0.616; 0.50: 384, 0.668; 0.55: 336, 0.717; 0.60: 286, 0.764; 0.65: 237, 0.797; 0.70: 185, 0.829; 0.75: 144, 0.866; 0.80: 96, 0.905; 0.85: 38, 0.948; 0.90: 1, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 585, 0.439; 0.35: 489, 0.479; 0.40: 385, 0.521; 0.45: 296, 0.555; 0.50: 199, 0.582; 0.55: 84, 0.612; 0.60: 12, 0.659; 0.65: 1, 0.704
- **K=5**: model 1796688000, labels learned 184896, probability skill vs chance 0.207, widened contest next: True
  - now: threshold 0.6831, hit rate recent 0.7677 / long run 0.8059
    - 6h: 12 calls (49 a day), hit rate 0.833, chance 0.173, naive rule 0.377, lift 4.82x
    - 24h: 69 calls (69 a day), hit rate 0.754, chance 0.193, naive rule 0.426, lift 3.90x
    - 7d: 383 calls (55 a day), hit rate 0.804, chance 0.186, naive rule 0.417, lift 4.32x
    - 30d: 1741 calls (58 a day), hit rate 0.797, chance 0.190, naive rule 0.424, lift 4.20x
  - next: threshold 0.4574, hit rate recent 0.4033 / long run 0.478
    - 6h: 23 calls (94 a day), hit rate 0.304, chance 0.173, lift 1.76x
    - 24h: 81 calls (81 a day), hit rate 0.383, chance 0.193, lift 1.98x
    - 7d: 460 calls (66 a day), hit rate 0.459, chance 0.186, lift 2.46x
    - 30d: 1885 calls (63 a day), hit rate 0.485, chance 0.190, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.430; 0.35: 373, 0.472; 0.40: 303, 0.539; 0.45: 243, 0.600; 0.50: 188, 0.648; 0.55: 147, 0.683; 0.60: 116, 0.726; 0.65: 87, 0.763; 0.70: 56, 0.807; 0.75: 24, 0.852; 0.80: 2, 0.917
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.403; 0.35: 248, 0.431; 0.40: 158, 0.460; 0.45: 63, 0.489; 0.50: 12, 0.553; 0.55: 1, 0.533
- **K=8**: model 1796601600, labels learned 184893, probability skill vs chance 0.1969, widened contest next: True
  - now: threshold 0.5905, hit rate recent 0.6534 / long run 0.6939
    - 6h: 8 calls (33 a day), hit rate 0.875, chance 0.107, naive rule 0.312, lift 8.17x
    - 24h: 50 calls (50 a day), hit rate 0.620, chance 0.124, naive rule 0.345, lift 4.99x
    - 7d: 372 calls (53 a day), hit rate 0.699, chance 0.122, naive rule 0.350, lift 5.73x
    - 30d: 1685 calls (56 a day), hit rate 0.686, chance 0.124, naive rule 0.359, lift 5.53x
  - next: threshold 0.3538, hit rate recent 0.3678 / long run 0.3948
    - 6h: 21 calls (86 a day), hit rate 0.333, chance 0.107, lift 3.11x
    - 24h: 83 calls (84 a day), hit rate 0.349, chance 0.124, lift 2.81x
    - 7d: 507 calls (73 a day), hit rate 0.379, chance 0.122, lift 3.11x
    - 30d: 2161 calls (72 a day), hit rate 0.409, chance 0.124, lift 3.30x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 274, 0.415; 0.35: 219, 0.472; 0.40: 168, 0.527; 0.45: 121, 0.577; 0.50: 90, 0.622; 0.55: 69, 0.662; 0.60: 47, 0.709; 0.65: 26, 0.757; 0.70: 9, 0.798; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.368; 0.35: 92, 0.402; 0.40: 39, 0.428; 0.45: 10, 0.490; 0.50: 2, 0.597; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 184888, probability skill vs chance 0.1551, widened contest next: True
  - now: threshold 0.483, hit rate recent 0.458 / long run 0.5499
    - 6h: 10 calls (42 a day), hit rate 0.500, chance 0.070, naive rule 0.253, lift 7.19x
    - 24h: 46 calls (46 a day), hit rate 0.435, chance 0.074, naive rule 0.263, lift 5.90x
    - 7d: 366 calls (52 a day), hit rate 0.500, chance 0.075, naive rule 0.282, lift 6.67x
    - 30d: 1552 calls (52 a day), hit rate 0.570, chance 0.080, naive rule 0.308, lift 7.12x
  - next: threshold 0.3093, hit rate recent 0.2428 / long run 0.2987
    - 6h: 19 calls (79 a day), hit rate 0.263, chance 0.070, lift 3.78x
    - 24h: 67 calls (68 a day), hit rate 0.224, chance 0.074, lift 3.04x
    - 7d: 447 calls (64 a day), hit rate 0.268, chance 0.075, lift 3.58x
    - 30d: 1882 calls (63 a day), hit rate 0.321, chance 0.080, lift 4.01x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.406; 0.35: 111, 0.463; 0.40: 77, 0.517; 0.45: 55, 0.567; 0.50: 39, 0.591; 0.55: 23, 0.626; 0.60: 9, 0.649; 0.65: 1, 0.513
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 61, 0.325; 0.35: 19, 0.369; 0.40: 3, 0.409; 0.45: 0, 0.500

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 35.071 | 3.19% | 0.833 | 0.467 | 0.250 | 0.550 | 0.090 |
| 6h | 24.241 | 1.66% | 0.897 | 0.500 | 0.251 | 0.519 | 0.403 |
| 24h | 23.145 | 2.15% | 0.894 | 0.494 | 0.250 | 0.514 | 0.497 |
| 7d | 36.224 | 4.47% | 0.899 | 0.501 | 0.250 | 0.516 | 0.715 |
| 30d | 25.462 | 4.32% | 0.900 | 0.500 | 0.250 | 0.511 | 0.709 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 36.227 | 35.337 | 35.493 | 35.201 | 35.772 | 35.049 | 35.297 | 35.370 | 35.234 | 35.071 |
| 6h | 24.651 | 24.918 | 24.467 | 24.245 | 25.084 | 24.684 | 24.330 | 24.278 | 24.257 | 24.241 |
| 24h | 23.653 | 23.484 | 23.306 | 23.212 | 23.836 | 23.781 | 23.158 | 23.070 | 23.115 | 23.145 |
| 7d | 37.918 | 36.636 | 36.587 | 36.271 | 37.091 | 37.295 | 36.195 | 36.146 | 36.162 | 36.224 |
| 30d | 26.613 | 25.733 | 25.672 | 25.503 | 26.066 | 25.953 | 25.442 | 25.405 | 25.420 | 25.462 |

## Next candle

- candle starting 2026-12-09 13:44 UTC, last close 1479.76
- P(up) 0.4968, return quantiles (bp): {'05': -12.954, '10': -9.287, '25': -4.091, '40': -1.889, '50': -0.055, '60': 1.744, '75': 5.273, '90': 10.718, '95': 15.747}
- changepoint probability 0.0856, regime age 60.5 min
- agent weights: empirical 0.022, ewma 0.029, garch 0.091, har 0.227, bocpd 0.006, hmm 0.016, online_qr 0.251, lgbm 0.359

## Learning log

- 2026-12-07 12:00 UTC: {"garch": {"alpha": 0.123, "beta": 0.8478}, "hmm": {"sd_bp": [8.9, 17.16, 57.21], "stay": [0.946, 0.934, 0.855]}}
- 2026-12-08 00:00 UTC: {"garch": {"alpha": 0.1133, "beta": 0.8646}, "hmm": {"sd_bp": [9.18, 18.83, 66.56], "stay": [0.956, 0.919, 0.825]}, "lgbm": {"challenger_loss": 0.24922, "champion_loss": 0.24924, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47875, "challengers": 3, "chance_loss": 0.61188, "widened": true, "champion_loss": 0.4793, "promoted": true}, "reversal_k5": {"challenger_loss": 0.37585, "challengers": 3, "chance_loss": 0.49115, "widened": true, "champion_loss": 0.37654, "promoted": true}, "reversal_k8": {"challenger_loss": 0.26959, "challengers": 1, "chance_loss": 0.36459, "widened": false, "champion_loss": 0.26747, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20473, "challengers": 1, "chance_loss": 0.28309, "widened": false, "champion_loss": 0.2043, "promoted": false}}
- 2026-12-08 12:00 UTC: {"garch": {"alpha": 0.101, "beta": 0.8845}, "hmm": {"sd_bp": [8.8, 19.48, 71.19], "stay": [0.962, 0.918, 0.809]}}
- 2026-12-09 00:00 UTC: {"garch": {"alpha": 0.0837, "beta": 0.9074}, "hmm": {"sd_bp": [8.22, 19.22, 73.16], "stay": [0.965, 0.923, 0.824]}, "lgbm": {"challenger_loss": 0.25138, "champion_loss": 0.25141, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47941, "challengers": 3, "chance_loss": 0.61157, "widened": true, "champion_loss": 0.47924, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36622, "challengers": 3, "chance_loss": 0.47934, "widened": true, "champion_loss": 0.36608, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26992, "challengers": 3, "chance_loss": 0.36797, "widened": true, "champion_loss": 0.26983, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20421, "challengers": 3, "chance_loss": 0.27716, "widened": true, "champion_loss": 0.20299, "promoted": false}}
- 2026-12-09 12:00 UTC: {"garch": {"alpha": 0.0895, "beta": 0.8892}, "hmm": {"sd_bp": [7.64, 17.04, 49.02], "stay": [0.962, 0.901, 0.818]}}
- HMM volatility states (sd, bp per minute): [7.64, 17.04, 49.02], current probabilities: [0.86, 0.138, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-09 13:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.561, 'l_abs': 0.732, 'l_hi': 0.75, 'l_lo': 0.709, 'b05': 0.766, 'b25': 0.727, 'b75': 0.663, 'b95': 0.749}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.4]], 'cone_width': [0.952, 1.344, 1.618, 1.925, 2.071, 3.923, 2.499, 7.665, 2.296, 17.132, 26.748, 23.771, 26.777, 20.99]}
- calibration offsets (in sigma): {'05': 0.0115, '10': 0.083, '25': 0.0975, '40': 0.062, '50': 0.065, '60': 0.058, '75': 0.0925, '90': -0.003, '95': 0.0185}
