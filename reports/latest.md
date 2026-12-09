# ETH-USD 60s candle generator - report

- generated: 2026-12-09 01:46 UTC
- last closed candle: 2026-12-09 01:46 UTC (staleness 0.9 min)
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
| chain_end_side | 0.469 (96) | 0.500 (672) [0.475, 0.533] | 0.513 (2877) [0.498, 0.528] | 0.513 (9399) [0.504, 0.523] | 0.514 (6427) [0.503, 0.526] | 0.571 (7) | 0.500 | flat -0.002 (noise 0.027) |
| colour_clear | 0.524 (777) | 0.531 (5426) [0.524, 0.538] | 0.545 (23625) [0.539, 0.550] | 0.529 (76984) [0.524, 0.534] | 0.544 (52746) [0.540, 0.548] | 0.610 (59) | 0.500 | down -0.027 (noise 0.010) |
| colour_confident | 0.605 (152) | 0.555 (775) [0.524, 0.581] | 0.562 (4278) [0.551, 0.573] | 0.580 (9823) [0.572, 0.589] | 0.580 (9823) [0.572, 0.589] | 0.500 (10) | 0.500 | flat -0.017 (noise 0.023) |
| colour_next | 0.515 (1432) | 0.527 (10045) [0.517, 0.538] | 0.532 (43053) [0.528, 0.536] | 0.521 (140177) [0.518, 0.525] | 0.531 (95828) [0.528, 0.534] | 0.490 (104) | 0.500 | flat -0.013 (noise 0.008) |
| colour_path | 0.501 (20048) | 0.503 (140630) [0.501, 0.506] | 0.502 (602742) [0.501, 0.503] | 0.501 (1962478) [0.501, 0.502] | 0.502 (1341592) [0.501, 0.503] | 0.510 (1456) | 0.500 | flat +0.001 (noise 0.002) |
| colour_strong | 0.571 (28) | 0.605 (162) [0.557, 0.653] | 0.587 (1110) [0.564, 0.613] | 0.612 (2601) [0.596, 0.627] | 0.612 (2601) [0.596, 0.627] | 0.750 (4) | 0.500 | flat +0.029 (noise 0.047) |
| reversal_k13_next | 0.235 (68) | 0.283 (449) [0.261, 0.307] | 0.323 (1882) [0.304, 0.341] | 0.315 (6366) [0.306, 0.324] | 0.323 (4261) [0.313, 0.335] | 0.000 (3) | 0.078 | flat -0.035 (noise 0.031) |
| reversal_k13_now | 0.457 (46) | 0.518 (367) [0.476, 0.557] | 0.573 (1547) [0.549, 0.597] | 0.573 (5064) [0.561, 0.586] | 0.570 (3592) [0.556, 0.585] | 0.200 (5) | 0.078 | down -0.089 (noise 0.036) |
| reversal_k3_next | 0.573 (117) | 0.612 (739) [0.586, 0.641] | 0.612 (2813) [0.597, 0.628] | 0.596 (8777) [0.588, 0.603] | 0.599 (6337) [0.589, 0.609] | 0.778 (9) | 0.295 | flat -0.033 (noise 0.026) |
| reversal_k3_now | 0.901 (81) | 0.920 (489) [0.899, 0.938] | 0.931 (1802) [0.922, 0.940] | 0.934 (5710) [0.930, 0.939] | 0.931 (3947) [0.925, 0.937] | 0.833 (6) | 0.295 | flat -0.028 (noise 0.017) |
| reversal_k5_next | 0.425 (73) | 0.473 (465) [0.443, 0.508] | 0.490 (1854) [0.468, 0.513] | 0.486 (7155) [0.476, 0.497] | 0.483 (5165) [0.471, 0.496] | 0.500 (6) | 0.187 | flat -0.024 (noise 0.032) |
| reversal_k5_now | 0.739 (65) | 0.804 (378) [0.764, 0.844] | 0.795 (1728) [0.776, 0.814] | 0.817 (5355) [0.808, 0.826] | 0.808 (3744) [0.797, 0.818] | 0.800 (5) | 0.188 | flat -0.027 (noise 0.032) |
| reversal_k8_next | 0.329 (73) | 0.377 (499) [0.351, 0.406] | 0.410 (2153) [0.391, 0.429] | 0.399 (7520) [0.390, 0.408] | 0.400 (5414) [0.389, 0.411] | 0.250 (4) | 0.122 | flat -0.033 (noise 0.032) |
| reversal_k8_now | 0.625 (48) | 0.709 (371) [0.673, 0.749] | 0.686 (1685) [0.666, 0.706] | 0.696 (5219) [0.685, 0.708] | 0.688 (3632) [0.676, 0.702] | 0.600 (5) | 0.122 | flat +0.005 (noise 0.034) |
| overall | 0.503 (22147) | 0.507 (155104) [0.504, 0.509] | 0.506 (664136) [0.505, 0.507] | 0.505 (2163220) [0.504, 0.505] | 0.506 (1479939) [0.505, 0.507] | 0.510 (1610) | - | flat -0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08088, 0.1165] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5274, 'levels': [{'threshold': 0.08088, 'calls_per_day': 144.5, 'win_rate': 0.5488}, {'threshold': 0.1165, 'calls_per_day': 35.7, 'win_rate': 0.5578}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43051, 'rate': 0.5319}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14916 | 0.372 | 0.532 (14799) | 0.558 (1955) | 0.744 (2522) |
| volatility: normal | 14915 | 0.385 | 0.534 (14867) | 0.570 (1505) | 0.758 (2257) |
| volatility: wild | 14915 | 0.391 | 0.533 (14882) | 0.560 (1133) | 0.757 (2231) |
| session: Asia 00-08 | 14986 | 0.379 | 0.527 (14905) | 0.546 (1668) | 0.757 (2295) |
| session: Europe 08-13 | 9300 | 0.379 | 0.537 (9250) | 0.585 (1023) | 0.770 (1484) |
| session: US 13-21 | 14880 | 0.390 | 0.538 (14832) | 0.589 (1298) | 0.739 (2338) |
| session: late 21-24 | 5580 | 0.377 | 0.529 (5561) | 0.515 (604) | 0.747 (893) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.403 | 0.385 | 0.318 | 0.318 | 0.610 | 0.294 | 0.513 | 1.200 |
| 6h | 360 | 0.377 | 0.369 | 0.297 | 0.338 | 0.504 | 0.249 | 0.505 | 1.287 |
| 24h | 1440 | 0.385 | 0.383 | 0.307 | 0.343 | 0.511 | 0.254 | 0.517 | 1.248 |
| 7d | 10080 | 0.386 | 0.383 | 0.304 | 0.340 | 0.526 | 0.262 | 0.509 | 1.281 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.332 | 0.532 | 0.268 | 0.500 | 1.200 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.403 / 0.610 / 0.867; 2: 0.413 / 0.712 / 1.000; 3: 0.412 / 0.610 / 1.000; 4: 0.353 / 0.407 / 0.867; 5: 0.358 / 0.390 / 0.733; 6: 0.405 / 0.593 / 1.000; 7: 0.414 / 0.576 / 1.000; 8: 0.402 / 0.576 / 1.000; 9: 0.385 / 0.559 / 1.000; 10: 0.382 / 0.508 / 0.817; 11: 0.399 / 0.559 / 1.000; 12: 0.391 / 0.508 / 1.000; 13: 0.354 / 0.441 / 0.933; 14: 0.382 / 0.525 / 1.000; 15: 0.396 / 0.559 / 1.000
- 6h: 1: 0.377 / 0.504 / 0.906; 2: 0.369 / 0.521 / 1.000; 3: 0.375 / 0.527 / 1.000; 4: 0.365 / 0.482 / 0.864; 5: 0.362 / 0.457 / 0.772; 6: 0.369 / 0.521 / 1.000; 7: 0.368 / 0.524 / 1.000; 8: 0.372 / 0.529 / 1.000; 9: 0.364 / 0.515 / 1.000; 10: 0.369 / 0.496 / 0.836; 11: 0.376 / 0.535 / 0.989; 12: 0.366 / 0.518 / 1.000; 13: 0.369 / 0.515 / 0.964; 14: 0.365 / 0.513 / 0.997; 15: 0.368 / 0.515 / 1.000
- 24h: 1: 0.385 / 0.511 / 0.892; 2: 0.377 / 0.505 / 0.859; 3: 0.378 / 0.504 / 0.855; 4: 0.373 / 0.490 / 0.900; 5: 0.376 / 0.502 / 0.885; 6: 0.374 / 0.501 / 0.851; 7: 0.376 / 0.505 / 0.897; 8: 0.374 / 0.487 / 0.890; 9: 0.373 / 0.491 / 0.800; 10: 0.375 / 0.499 / 0.899; 11: 0.377 / 0.515 / 0.962; 12: 0.375 / 0.512 / 0.760; 13: 0.378 / 0.518 / 0.947; 14: 0.375 / 0.508 / 0.960; 15: 0.373 / 0.499 / 0.774
- 7d: 1: 0.386 / 0.526 / 0.895; 2: 0.372 / 0.495 / 0.895; 3: 0.375 / 0.506 / 0.894; 4: 0.372 / 0.500 / 0.898; 5: 0.373 / 0.498 / 0.893; 6: 0.370 / 0.496 / 0.929; 7: 0.370 / 0.496 / 0.929; 8: 0.371 / 0.498 / 0.918; 9: 0.373 / 0.508 / 0.893; 10: 0.370 / 0.504 / 0.904; 11: 0.372 / 0.511 / 0.912; 12: 0.371 / 0.508 / 0.897; 13: 0.373 / 0.513 / 0.914; 14: 0.371 / 0.509 / 0.915; 15: 0.370 / 0.501 / 0.899
- 30d: 1: 0.384 / 0.532 / 0.898; 2: 0.369 / 0.491 / 0.899; 3: 0.373 / 0.511 / 0.899; 4: 0.369 / 0.497 / 0.900; 5: 0.371 / 0.503 / 0.899; 6: 0.367 / 0.497 / 0.899; 7: 0.369 / 0.504 / 0.900; 8: 0.369 / 0.508 / 0.900; 9: 0.367 / 0.500 / 0.897; 10: 0.368 / 0.505 / 0.899; 11: 0.368 / 0.508 / 0.900; 12: 0.367 / 0.504 / 0.896; 13: 0.366 / 0.503 / 0.900; 14: 0.366 / 0.503 / 0.901; 15: 0.365 / 0.499 / 0.896

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.151 (body 0.096, range 0.206); 'price stays where it was' would score 0.212; colour right 0.593; typical miss of the close 12.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.128 (body 0.075, range 0.182); 'price stays where it was' would score 0.166; colour right 0.496; typical miss of the close 11.2 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.121 (body 0.073, range 0.168); 'price stays where it was' would score 0.136; colour right 0.500; typical miss of the close 14.2 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.112 (body 0.070, range 0.154); 'price stays where it was' would score 0.129; colour right 0.509; typical miss of the close 23.1 bp; chain ended on the right side 0.499 of 672 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.134; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.513 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.376 / 7.8; 2: 0.203 / 8.8; 3: 0.165 / 11.2; 4: 0.134 / 12.1; 5: 0.119 / 12.7; 6: 0.119 / 14.2; 7: 0.112 / 14.8; 8: 0.100 / 16.5; 9: 0.087 / 17.3; 10: 0.083 / 18.0; 11: 0.085 / 18.5; 12: 0.080 / 18.6; 13: 0.075 / 19.4; 14: 0.070 / 20.0; 15: 0.066 / 20.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796688000, labels learned 184180, probability skill vs chance 0.2352, widened contest next: True
  - now: threshold 0.8199, hit rate recent 0.8935 / long run 0.9268
    - 6h: 17 calls (69 a day), hit rate 0.882, chance 0.300, naive rule 0.495, lift 2.94x
    - 24h: 78 calls (78 a day), hit rate 0.897, chance 0.303, naive rule 0.509, lift 2.96x
    - 7d: 487 calls (70 a day), hit rate 0.918, chance 0.297, naive rule 0.512, lift 3.09x
    - 30d: 1803 calls (60 a day), hit rate 0.931, chance 0.296, naive rule 0.512, lift 3.15x
  - next: threshold 0.5607, hit rate recent 0.6008 / long run 0.6189
    - 6h: 37 calls (150 a day), hit rate 0.622, chance 0.300, lift 2.07x
    - 24h: 117 calls (117 a day), hit rate 0.598, chance 0.303, lift 1.98x
    - 7d: 741 calls (106 a day), hit rate 0.613, chance 0.297, lift 2.06x
    - 30d: 2821 calls (94 a day), hit rate 0.613, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.508; 0.35: 530, 0.533; 0.40: 494, 0.564; 0.45: 438, 0.618; 0.50: 384, 0.670; 0.55: 336, 0.718; 0.60: 286, 0.765; 0.65: 237, 0.796; 0.70: 186, 0.829; 0.75: 144, 0.867; 0.80: 96, 0.905; 0.85: 38, 0.947; 0.90: 2, 0.915
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.440; 0.35: 488, 0.480; 0.40: 384, 0.522; 0.45: 295, 0.556; 0.50: 197, 0.584; 0.55: 82, 0.613; 0.60: 12, 0.663; 0.65: 1, 0.696
- **K=5**: model 1796688000, labels learned 184178, probability skill vs chance 0.2186, widened contest next: True
  - now: threshold 0.6826, hit rate recent 0.7517 / long run 0.8069
    - 6h: 13 calls (53 a day), hit rate 0.692, chance 0.197, naive rule 0.447, lift 3.52x
    - 24h: 64 calls (64 a day), hit rate 0.734, chance 0.184, naive rule 0.410, lift 3.99x
    - 7d: 376 calls (54 a day), hit rate 0.803, chance 0.187, naive rule 0.418, lift 4.30x
    - 30d: 1730 calls (58 a day), hit rate 0.796, chance 0.189, naive rule 0.424, lift 4.20x
  - next: threshold 0.4562, hit rate recent 0.4821 / long run 0.4892
    - 6h: 23 calls (94 a day), hit rate 0.609, chance 0.197, lift 3.09x
    - 24h: 72 calls (72 a day), hit rate 0.431, chance 0.184, lift 2.34x
    - 7d: 467 calls (67 a day), hit rate 0.471, chance 0.187, lift 2.52x
    - 30d: 1858 calls (62 a day), hit rate 0.489, chance 0.189, lift 2.58x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 373, 0.471; 0.40: 303, 0.539; 0.45: 243, 0.601; 0.50: 189, 0.647; 0.55: 148, 0.683; 0.60: 116, 0.726; 0.65: 87, 0.764; 0.70: 55, 0.806; 0.75: 24, 0.846; 0.80: 2, 0.891
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.404; 0.35: 247, 0.432; 0.40: 157, 0.462; 0.45: 62, 0.493; 0.50: 11, 0.562; 0.55: 1, 0.560
- **K=8**: model 1796601600, labels learned 184175, probability skill vs chance 0.2011, widened contest next: True
  - now: threshold 0.5912, hit rate recent 0.6551 / long run 0.6962
    - 6h: 10 calls (41 a day), hit rate 0.600, chance 0.147, naive rule 0.396, lift 4.08x
    - 24h: 48 calls (48 a day), hit rate 0.604, chance 0.127, naive rule 0.363, lift 4.76x
    - 7d: 372 calls (53 a day), hit rate 0.707, chance 0.122, naive rule 0.352, lift 5.79x
    - 30d: 1687 calls (56 a day), hit rate 0.686, chance 0.124, naive rule 0.360, lift 5.53x
  - next: threshold 0.3569, hit rate recent 0.3537 / long run 0.3961
    - 6h: 19 calls (78 a day), hit rate 0.526, chance 0.147, lift 3.58x
    - 24h: 71 calls (71 a day), hit rate 0.310, chance 0.127, lift 2.44x
    - 7d: 501 calls (72 a day), hit rate 0.377, chance 0.122, lift 3.09x
    - 30d: 2152 calls (72 a day), hit rate 0.410, chance 0.124, lift 3.30x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 273, 0.415; 0.35: 218, 0.473; 0.40: 168, 0.527; 0.45: 122, 0.578; 0.50: 91, 0.624; 0.55: 69, 0.663; 0.60: 47, 0.710; 0.65: 26, 0.759; 0.70: 9, 0.793; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.369; 0.35: 92, 0.402; 0.40: 39, 0.427; 0.45: 10, 0.485; 0.50: 2, 0.600; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 184170, probability skill vs chance 0.1632, widened contest next: True
  - now: threshold 0.4831, hit rate recent 0.4648 / long run 0.5545
    - 6h: 9 calls (38 a day), hit rate 0.333, chance 0.096, naive rule 0.347, lift 3.48x
    - 24h: 48 calls (49 a day), hit rate 0.417, chance 0.075, naive rule 0.263, lift 5.58x
    - 7d: 367 calls (53 a day), hit rate 0.510, chance 0.077, naive rule 0.292, lift 6.62x
    - 30d: 1547 calls (52 a day), hit rate 0.573, chance 0.080, naive rule 0.310, lift 7.12x
  - next: threshold 0.304, hit rate recent 0.2322 / long run 0.3017
    - 6h: 15 calls (63 a day), hit rate 0.333, chance 0.096, lift 3.48x
    - 24h: 65 calls (66 a day), hit rate 0.185, chance 0.075, lift 2.47x
    - 7d: 451 calls (65 a day), hit rate 0.282, chance 0.077, lift 3.66x
    - 30d: 1878 calls (63 a day), hit rate 0.322, chance 0.080, lift 4.01x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.408; 0.35: 111, 0.465; 0.40: 77, 0.519; 0.45: 55, 0.570; 0.50: 38, 0.593; 0.55: 23, 0.627; 0.60: 9, 0.643; 0.65: 1, 0.486
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 61, 0.326; 0.35: 19, 0.370; 0.40: 3, 0.407; 0.45: 0, 0.500

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 18.654 | -0.00% | 0.883 | 0.483 | 0.246 | 0.593 | 0.345 |
| 6h | 17.364 | 2.25% | 0.897 | 0.500 | 0.249 | 0.501 | 0.220 |
| 24h | 21.560 | 2.43% | 0.899 | 0.496 | 0.250 | 0.521 | 0.560 |
| 7d | 35.668 | 4.51% | 0.900 | 0.501 | 0.250 | 0.516 | 0.724 |
| 30d | 25.408 | 4.36% | 0.900 | 0.500 | 0.250 | 0.511 | 0.711 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 18.654 | 18.765 | 18.794 | 18.772 | 18.899 | 19.017 | 18.551 | 18.447 | 18.566 | 18.654 |
| 6h | 17.764 | 17.467 | 17.571 | 17.449 | 18.028 | 18.506 | 17.295 | 17.253 | 17.328 | 17.364 |
| 24h | 22.098 | 21.699 | 21.749 | 21.632 | 22.075 | 22.365 | 21.526 | 21.468 | 21.520 | 21.560 |
| 7d | 37.351 | 36.052 | 36.023 | 35.716 | 36.486 | 36.714 | 35.636 | 35.588 | 35.605 | 35.668 |
| 30d | 26.566 | 25.672 | 25.617 | 25.458 | 26.003 | 25.896 | 25.388 | 25.351 | 25.366 | 25.408 |

## Next candle

- candle starting 2026-12-09 01:46 UTC, last close 1427.97
- P(up) 0.4853, return quantiles (bp): {'05': -10.694, '10': -7.947, '25': -4.291, '40': -1.625, '50': -0.219, '60': 1.296, '75': 3.654, '90': 7.801, '95': 11.257}
- changepoint probability 0.0477, regime age 141.3 min
- agent weights: empirical 0.029, ewma 0.113, garch 0.098, har 0.145, bocpd 0.017, hmm 0.007, online_qr 0.246, lgbm 0.346

## Learning log

- 2026-12-07 00:00 UTC: {"garch": {"alpha": 0.1129, "beta": 0.8742}, "hmm": {"sd_bp": [7.17, 15.3, 51.57], "stay": [0.955, 0.957, 0.876]}, "lgbm": {"challenger_loss": 0.24183, "champion_loss": 0.24183, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4846, "challengers": 1, "chance_loss": 0.61188, "widened": false, "champion_loss": 0.48168, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3736, "challengers": 1, "chance_loss": 0.48437, "widened": false, "champion_loss": 0.3729, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27803, "challengers": 3, "chance_loss": 0.37001, "widened": true, "champion_loss": 0.2781, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19658, "challengers": 3, "chance_loss": 0.26914, "widened": true, "champion_loss": 0.19644, "promoted": false}}
- 2026-12-07 12:00 UTC: {"garch": {"alpha": 0.123, "beta": 0.8478}, "hmm": {"sd_bp": [8.9, 17.16, 57.21], "stay": [0.946, 0.934, 0.855]}}
- 2026-12-08 00:00 UTC: {"garch": {"alpha": 0.1133, "beta": 0.8646}, "hmm": {"sd_bp": [9.18, 18.83, 66.56], "stay": [0.956, 0.919, 0.825]}, "lgbm": {"challenger_loss": 0.24922, "champion_loss": 0.24924, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47875, "challengers": 3, "chance_loss": 0.61188, "widened": true, "champion_loss": 0.4793, "promoted": true}, "reversal_k5": {"challenger_loss": 0.37585, "challengers": 3, "chance_loss": 0.49115, "widened": true, "champion_loss": 0.37654, "promoted": true}, "reversal_k8": {"challenger_loss": 0.26959, "challengers": 1, "chance_loss": 0.36459, "widened": false, "champion_loss": 0.26747, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20473, "challengers": 1, "chance_loss": 0.28309, "widened": false, "champion_loss": 0.2043, "promoted": false}}
- 2026-12-08 12:00 UTC: {"garch": {"alpha": 0.101, "beta": 0.8845}, "hmm": {"sd_bp": [8.8, 19.48, 71.19], "stay": [0.962, 0.918, 0.809]}}
- 2026-12-09 00:00 UTC: {"garch": {"alpha": 0.0837, "beta": 0.9074}, "hmm": {"sd_bp": [8.22, 19.22, 73.16], "stay": [0.965, 0.923, 0.824]}, "lgbm": {"challenger_loss": 0.25138, "champion_loss": 0.25141, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47941, "challengers": 3, "chance_loss": 0.61157, "widened": true, "champion_loss": 0.47924, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36622, "challengers": 3, "chance_loss": 0.47934, "widened": true, "champion_loss": 0.36608, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26992, "challengers": 3, "chance_loss": 0.36797, "widened": true, "champion_loss": 0.26983, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20421, "challengers": 3, "chance_loss": 0.27716, "widened": true, "champion_loss": 0.20299, "promoted": false}}
- HMM volatility states (sd, bp per minute): [8.22, 19.22, 73.16], current probabilities: [0.961, 0.039, 0.0]
- live generator: {'versions': 60, 'latest_effective': '2026-12-09 01:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.701, 'l_abs': 0.715, 'l_hi': 0.76, 'l_lo': 0.731, 'b05': 0.772, 'b25': 0.699, 'b75': 0.621, 'b95': 0.737}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [3.693, 5.009, 2.453, 5.875, 7.721, 2.568, 3.293, 32.221, 5.514, 2.356, 112.444, 2.571, 2.518, 88.237]}
- calibration offsets (in sigma): {'05': 0.0425, '10': 0.065, '25': -0.0175, '40': 0.02, '50': 0.005, '60': -0.0, '75': -0.0425, '90': -0.065, '95': -0.0025}
