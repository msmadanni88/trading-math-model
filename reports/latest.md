# ETH-USD 60s candle generator - report

- generated: 2026-12-01 05:04 UTC
- last closed candle: 2026-12-01 05:04 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.498 (670) [0.471, 0.532] | 0.512 (2877) [0.496, 0.527] | 0.514 (8631) [0.504, 0.525] | 0.516 (5659) [0.503, 0.529] | 0.350 (20) | 0.500 | flat -0.027 (noise 0.027) |
| colour_clear | 0.532 (819) | 0.556 (5456) [0.544, 0.571] | 0.545 (23721) [0.538, 0.552] | 0.529 (70770) [0.523, 0.534] | 0.545 (46532) [0.541, 0.549] | 0.548 (166) | 0.500 | flat +0.006 (noise 0.012) |
| colour_confident | 0.556 (189) | 0.565 (1222) [0.549, 0.581] | 0.566 (4654) [0.556, 0.576] | 0.583 (8937) [0.574, 0.591] | 0.583 (8937) [0.574, 0.591] | 0.489 (45) | 0.500 | flat -0.012 (noise 0.020) |
| colour_next | 0.530 (1437) | 0.538 (10041) [0.530, 0.547] | 0.533 (42949) [0.528, 0.537] | 0.521 (128697) [0.517, 0.524] | 0.531 (84348) [0.528, 0.534] | 0.526 (304) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.501 (20118) | 0.502 (140574) [0.499, 0.504] | 0.502 (601286) [0.501, 0.503] | 0.501 (1801758) [0.500, 0.502] | 0.501 (1180872) [0.501, 0.502] | 0.504 (4256) | 0.500 | flat -0.001 (noise 0.002) |
| colour_strong | 0.685 (54) | 0.552 (353) [0.497, 0.611] | 0.594 (1252) [0.570, 0.614] | 0.613 (2409) [0.596, 0.628] | 0.613 (2409) [0.596, 0.628] | 0.467 (15) | 0.500 | flat -0.070 (noise 0.039) |
| reversal_k13_next | 0.227 (66) | 0.325 (394) [0.276, 0.378] | 0.334 (1835) [0.315, 0.353] | 0.317 (5839) [0.308, 0.327] | 0.327 (3734) [0.316, 0.339] | 0.533 (15) | 0.078 | flat -0.007 (noise 0.041) |
| reversal_k13_now | 0.588 (51) | 0.627 (367) [0.576, 0.678] | 0.584 (1562) [0.563, 0.608] | 0.577 (4643) [0.566, 0.589] | 0.576 (3171) [0.560, 0.592] | 0.778 (9) | 0.078 | up +0.078 (noise 0.038) |
| reversal_k3_next | 0.670 (88) | 0.623 (750) [0.599, 0.649] | 0.611 (2570) [0.596, 0.627] | 0.593 (7961) [0.585, 0.601] | 0.595 (5521) [0.586, 0.605] | 0.765 (17) | 0.295 | flat +0.030 (noise 0.024) |
| reversal_k3_now | 0.934 (61) | 0.937 (428) [0.920, 0.957] | 0.928 (1731) [0.921, 0.936] | 0.935 (5172) [0.930, 0.941] | 0.932 (3409) [0.926, 0.939] | 1.000 (9) | 0.294 | flat -0.001 (noise 0.017) |
| reversal_k5_next | 0.452 (84) | 0.485 (493) [0.456, 0.515] | 0.501 (1794) [0.480, 0.523] | 0.486 (6624) [0.476, 0.496] | 0.482 (4634) [0.469, 0.496] | 0.600 (15) | 0.187 | flat +0.008 (noise 0.045) |
| reversal_k5_now | 0.833 (48) | 0.837 (392) [0.808, 0.869] | 0.798 (1746) [0.779, 0.816] | 0.818 (4926) [0.809, 0.828] | 0.809 (3315) [0.798, 0.820] | 0.778 (9) | 0.188 | flat +0.023 (noise 0.027) |
| reversal_k8_next | 0.380 (71) | 0.413 (496) [0.367, 0.462] | 0.418 (2060) [0.399, 0.439] | 0.399 (6961) [0.390, 0.409] | 0.401 (4855) [0.389, 0.412] | 0.600 (10) | 0.122 | flat +0.003 (noise 0.035) |
| reversal_k8_now | 0.636 (55) | 0.710 (403) [0.663, 0.753] | 0.681 (1669) [0.663, 0.699] | 0.695 (4788) [0.683, 0.706] | 0.685 (3201) [0.671, 0.699] | 0.727 (11) | 0.122 | flat +0.043 (noise 0.032) |
| overall | 0.504 (22175) | 0.507 (155008) [0.505, 0.509] | 0.506 (662079) [0.505, 0.507] | 0.505 (1986000) [0.504, 0.505] | 0.505 (1302719) [0.505, 0.506] | 0.509 (4675) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08978, 0.1294] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5377, 'levels': [{'threshold': 0.08978, 'calls_per_day': 147.4, 'win_rate': 0.5589}, {'threshold': 0.1294, 'calls_per_day': 37.1, 'win_rate': 0.5824}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42952, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14982 | 0.356 | 0.538 (14775) | 0.561 (2034) | 0.747 (2570) |
| volatility: normal | 14981 | 0.381 | 0.526 (14928) | 0.556 (1607) | 0.758 (2360) |
| volatility: wild | 14981 | 0.391 | 0.537 (14947) | 0.587 (1242) | 0.759 (2075) |
| session: Asia 00-08 | 15184 | 0.375 | 0.533 (15088) | 0.556 (1746) | 0.759 (2258) |
| session: Europe 08-13 | 9300 | 0.370 | 0.533 (9226) | 0.585 (1127) | 0.780 (1489) |
| session: US 13-21 | 14880 | 0.383 | 0.537 (14789) | 0.592 (1374) | 0.739 (2362) |
| session: late 21-24 | 5580 | 0.372 | 0.526 (5547) | 0.506 (636) | 0.740 (896) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.345 | 0.324 | 0.262 | 0.262 | 0.483 | 0.251 | 0.438 | 0.922 |
| 6h | 360 | 0.363 | 0.349 | 0.287 | 0.329 | 0.514 | 0.248 | 0.477 | 1.091 |
| 24h | 1440 | 0.376 | 0.380 | 0.301 | 0.337 | 0.532 | 0.256 | 0.495 | 1.065 |
| 7d | 10080 | 0.383 | 0.375 | 0.293 | 0.328 | 0.537 | 0.270 | 0.496 | 1.231 |
| 30d | 43200 | 0.378 | 0.371 | 0.290 | 0.323 | 0.532 | 0.267 | 0.488 | 1.250 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.345 / 0.483 / 0.850; 2: 0.331 / 0.533 / 0.750; 3: 0.343 / 0.483 / 0.800; 4: 0.338 / 0.617 / 0.850; 5: 0.335 / 0.450 / 0.867; 6: 0.335 / 0.433 / 0.950; 7: 0.314 / 0.500 / 0.950; 8: 0.355 / 0.600 / 0.933; 9: 0.319 / 0.517 / 0.900; 10: 0.332 / 0.517 / 0.900; 11: 0.330 / 0.517 / 0.950; 12: 0.330 / 0.550 / 0.983; 13: 0.326 / 0.450 / 0.967; 14: 0.335 / 0.533 / 0.967; 15: 0.342 / 0.483 / 0.967
- 6h: 1: 0.363 / 0.514 / 0.878; 2: 0.358 / 0.500 / 0.781; 3: 0.360 / 0.511 / 0.836; 4: 0.357 / 0.519 / 0.842; 5: 0.354 / 0.503 / 0.847; 6: 0.353 / 0.503 / 0.967; 7: 0.349 / 0.494 / 0.953; 8: 0.361 / 0.550 / 0.933; 9: 0.347 / 0.494 / 0.911; 10: 0.348 / 0.494 / 0.919; 11: 0.351 / 0.481 / 0.914; 12: 0.351 / 0.547 / 0.919; 13: 0.343 / 0.481 / 0.914; 14: 0.345 / 0.497 / 0.917; 15: 0.346 / 0.472 / 0.922
- 24h: 1: 0.376 / 0.532 / 0.884; 2: 0.366 / 0.505 / 0.845; 3: 0.371 / 0.513 / 0.882; 4: 0.365 / 0.509 / 0.881; 5: 0.367 / 0.499 / 0.883; 6: 0.364 / 0.487 / 0.928; 7: 0.365 / 0.507 / 0.929; 8: 0.364 / 0.515 / 0.924; 9: 0.359 / 0.498 / 0.912; 10: 0.361 / 0.495 / 0.915; 11: 0.362 / 0.489 / 0.918; 12: 0.361 / 0.511 / 0.918; 13: 0.361 / 0.509 / 0.917; 14: 0.361 / 0.494 / 0.920; 15: 0.361 / 0.498 / 0.918
- 7d: 1: 0.383 / 0.537 / 0.900; 2: 0.363 / 0.484 / 0.892; 3: 0.371 / 0.519 / 0.896; 4: 0.364 / 0.499 / 0.898; 5: 0.366 / 0.503 / 0.896; 6: 0.363 / 0.497 / 0.903; 7: 0.366 / 0.512 / 0.904; 8: 0.365 / 0.516 / 0.903; 9: 0.361 / 0.497 / 0.901; 10: 0.362 / 0.502 / 0.899; 11: 0.362 / 0.501 / 0.901; 12: 0.361 / 0.503 / 0.902; 13: 0.361 / 0.499 / 0.901; 14: 0.359 / 0.497 / 0.900; 15: 0.360 / 0.499 / 0.901
- 30d: 1: 0.378 / 0.532 / 0.899; 2: 0.363 / 0.489 / 0.898; 3: 0.368 / 0.514 / 0.900; 4: 0.363 / 0.496 / 0.899; 5: 0.365 / 0.504 / 0.899; 6: 0.362 / 0.500 / 0.901; 7: 0.363 / 0.505 / 0.901; 8: 0.363 / 0.508 / 0.901; 9: 0.361 / 0.499 / 0.900; 10: 0.362 / 0.504 / 0.900; 11: 0.362 / 0.506 / 0.900; 12: 0.361 / 0.503 / 0.900; 13: 0.360 / 0.499 / 0.900; 14: 0.360 / 0.502 / 0.900; 15: 0.359 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.179 (body 0.115, range 0.243); 'price stays where it was' would score 0.103; colour right 0.533; typical miss of the close 6.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.100 (body 0.067, range 0.134); 'price stays where it was' would score 0.094; colour right 0.492; typical miss of the close 16.3 bp; chain ended on the right side 0.375 of 24 chains; n=360
- 24h: match 0.109 (body 0.068, range 0.150); 'price stays where it was' would score 0.130; colour right 0.501; typical miss of the close 15.2 bp; chain ended on the right side 0.438 of 96 chains; n=1440
- 7d: match 0.127 (body 0.083, range 0.172); 'price stays where it was' would score 0.140; colour right 0.498; typical miss of the close 11.2 bp; chain ended on the right side 0.494 of 670 chains; n=10080
- 30d: match 0.127 (body 0.084, range 0.170); 'price stays where it was' would score 0.132; colour right 0.501; typical miss of the close 11.4 bp; chain ended on the right side 0.510 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 6.2; 2: 0.206 / 7.0; 3: 0.170 / 8.8; 4: 0.137 / 9.4; 5: 0.123 / 10.0; 6: 0.121 / 11.2; 7: 0.115 / 11.4; 8: 0.104 / 12.6; 9: 0.091 / 13.5; 10: 0.087 / 13.7; 11: 0.086 / 14.2; 12: 0.082 / 14.7; 13: 0.077 / 15.3; 14: 0.069 / 15.8; 15: 0.067 / 16.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1794960000, labels learned 172858, probability skill vs chance 0.2487, widened contest next: False
  - now: threshold 0.8303, hit rate recent 0.9448 / long run 0.9369
    - 6h: 11 calls (45 a day), hit rate 1.000, chance 0.277, naive rule 0.502, lift 3.60x
    - 24h: 58 calls (58 a day), hit rate 0.931, chance 0.287, naive rule 0.516, lift 3.24x
    - 7d: 427 calls (61 a day), hit rate 0.937, chance 0.303, naive rule 0.525, lift 3.09x
    - 30d: 1730 calls (58 a day), hit rate 0.928, chance 0.296, naive rule 0.509, lift 3.14x
  - next: threshold 0.5486, hit rate recent 0.6625 / long run 0.6278
    - 6h: 21 calls (85 a day), hit rate 0.762, chance 0.277, lift 2.75x
    - 24h: 90 calls (90 a day), hit rate 0.678, chance 0.287, lift 2.36x
    - 7d: 730 calls (104 a day), hit rate 0.633, chance 0.303, lift 2.09x
    - 30d: 2558 calls (85 a day), hit rate 0.612, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 559, 0.507; 0.35: 530, 0.531; 0.40: 487, 0.570; 0.45: 426, 0.630; 0.50: 374, 0.679; 0.55: 327, 0.723; 0.60: 277, 0.766; 0.65: 231, 0.798; 0.70: 182, 0.830; 0.75: 145, 0.867; 0.80: 96, 0.899; 0.85: 40, 0.941; 0.90: 2, 0.945
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 581, 0.438; 0.35: 485, 0.475; 0.40: 381, 0.519; 0.45: 289, 0.553; 0.50: 188, 0.580; 0.55: 77, 0.603; 0.60: 9, 0.653; 0.65: 0, 0.538
- **K=5**: model 1795824000, labels learned 172856, probability skill vs chance 0.2259, widened contest next: False
  - now: threshold 0.7023, hit rate recent 0.8374 / long run 0.8158
    - 6h: 11 calls (45 a day), hit rate 0.818, chance 0.169, naive rule 0.399, lift 4.85x
    - 24h: 46 calls (46 a day), hit rate 0.826, chance 0.179, naive rule 0.417, lift 4.61x
    - 7d: 391 calls (56 a day), hit rate 0.836, chance 0.194, naive rule 0.440, lift 4.32x
    - 30d: 1742 calls (58 a day), hit rate 0.797, chance 0.189, naive rule 0.421, lift 4.21x
  - next: threshold 0.4454, hit rate recent 0.466 / long run 0.4924
    - 6h: 18 calls (73 a day), hit rate 0.556, chance 0.169, lift 3.30x
    - 24h: 78 calls (78 a day), hit rate 0.436, chance 0.179, lift 2.43x
    - 7d: 481 calls (69 a day), hit rate 0.491, chance 0.194, lift 2.53x
    - 30d: 1800 calls (60 a day), hit rate 0.502, chance 0.189, lift 2.65x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 367, 0.475; 0.40: 297, 0.543; 0.45: 240, 0.602; 0.50: 187, 0.651; 0.55: 149, 0.685; 0.60: 116, 0.731; 0.65: 87, 0.763; 0.70: 55, 0.807; 0.75: 27, 0.844; 0.80: 4, 0.859
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 328, 0.398; 0.35: 245, 0.436; 0.40: 156, 0.465; 0.45: 63, 0.502; 0.50: 10, 0.583; 0.55: 1, 0.611
- **K=8**: model 1796083200, labels learned 172853, probability skill vs chance 0.219, widened contest next: False
  - now: threshold 0.5964, hit rate recent 0.6752 / long run 0.6875
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.129, naive rule 0.398, lift 5.83x
    - 24h: 52 calls (52 a day), hit rate 0.654, chance 0.119, naive rule 0.367, lift 5.50x
    - 7d: 401 calls (57 a day), hit rate 0.713, chance 0.126, naive rule 0.380, lift 5.64x
    - 30d: 1667 calls (56 a day), hit rate 0.680, chance 0.124, naive rule 0.356, lift 5.48x
  - next: threshold 0.3763, hit rate recent 0.4156 / long run 0.4164
    - 6h: 12 calls (49 a day), hit rate 0.500, chance 0.129, lift 3.89x
    - 24h: 68 calls (68 a day), hit rate 0.397, chance 0.119, lift 3.34x
    - 7d: 493 calls (70 a day), hit rate 0.412, chance 0.126, lift 3.26x
    - 30d: 2062 calls (69 a day), hit rate 0.419, chance 0.124, lift 3.38x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 264, 0.424; 0.35: 208, 0.482; 0.40: 162, 0.533; 0.45: 122, 0.575; 0.50: 90, 0.628; 0.55: 66, 0.665; 0.60: 45, 0.708; 0.65: 26, 0.764; 0.70: 9, 0.812; 0.75: 1, 0.826
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 155, 0.377; 0.35: 85, 0.407; 0.40: 34, 0.441; 0.45: 8, 0.478; 0.50: 2, 0.638; 0.55: 0, 0.333
- **K=13**: model 1796083200, labels learned 172848, probability skill vs chance 0.2051, widened contest next: False
  - now: threshold 0.4678, hit rate recent 0.6262 / long run 0.596
    - 6h: 9 calls (38 a day), hit rate 0.778, chance 0.100, naive rule 0.402, lift 7.78x
    - 24h: 50 calls (51 a day), hit rate 0.620, chance 0.082, naive rule 0.322, lift 7.52x
    - 7d: 368 calls (53 a day), hit rate 0.633, chance 0.083, naive rule 0.335, lift 7.65x
    - 30d: 1556 calls (52 a day), hit rate 0.584, chance 0.080, naive rule 0.306, lift 7.27x
  - next: threshold 0.2928, hit rate recent 0.3243 / long run 0.3343
    - 6h: 17 calls (71 a day), hit rate 0.471, chance 0.100, lift 4.71x
    - 24h: 68 calls (69 a day), hit rate 0.294, chance 0.082, lift 3.57x
    - 7d: 402 calls (58 a day), hit rate 0.331, chance 0.083, lift 4.00x
    - 30d: 1842 calls (61 a day), hit rate 0.336, chance 0.080, lift 4.17x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 146, 0.421; 0.35: 108, 0.467; 0.40: 74, 0.531; 0.45: 52, 0.586; 0.50: 36, 0.618; 0.55: 22, 0.651; 0.60: 10, 0.668; 0.65: 2, 0.511
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 56, 0.342; 0.35: 16, 0.389; 0.40: 2, 0.460

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 21.576 | 0.61% | 0.850 | 0.417 | 0.256 | 0.433 | 0.439 |
| 6h | 22.747 | 2.19% | 0.889 | 0.508 | 0.253 | 0.453 | 0.511 |
| 24h | 21.723 | 2.72% | 0.883 | 0.490 | 0.250 | 0.521 | 0.570 |
| 7d | 19.759 | 4.24% | 0.900 | 0.499 | 0.250 | 0.513 | 0.611 |
| 30d | 20.434 | 4.67% | 0.900 | 0.500 | 0.250 | 0.508 | 0.682 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 21.708 | 21.862 | 21.572 | 21.714 | 22.188 | 21.548 | 21.200 | 21.168 | 21.366 | 21.576 |
| 6h | 23.257 | 23.058 | 22.943 | 22.681 | 23.370 | 23.131 | 22.826 | 22.720 | 22.717 | 22.747 |
| 24h | 22.331 | 21.969 | 21.983 | 21.759 | 22.216 | 22.121 | 21.722 | 21.697 | 21.697 | 21.723 |
| 7d | 20.635 | 19.994 | 19.930 | 19.814 | 20.308 | 20.092 | 19.735 | 19.712 | 19.727 | 19.759 |
| 30d | 21.434 | 20.634 | 20.582 | 20.492 | 20.891 | 20.772 | 20.416 | 20.389 | 20.401 | 20.434 |

## Next candle

- candle starting 2026-12-01 05:04 UTC, last close 1699.7
- P(up) 0.4846, return quantiles (bp): {'05': -10.385, '10': -8.039, '25': -4.298, '40': -1.703, '50': -0.29, '60': 1.63, '75': 4.783, '90': 9.319, '95': 12.067}
- changepoint probability 0.042, regime age 64.9 min
- agent weights: empirical 0.011, ewma 0.050, garch 0.063, har 0.269, bocpd 0.011, hmm 0.029, online_qr 0.237, lgbm 0.331

## Learning log

- 2026-11-29 00:00 UTC: {"garch": {"alpha": 0.07, "beta": 0.9199}, "hmm": {"sd_bp": [4.16, 8.75, 24.76], "stay": [0.969, 0.946, 0.931]}, "lgbm": {"challenger_loss": 0.24835, "champion_loss": 0.24839, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48721, "challengers": 1, "chance_loss": 0.61606, "widened": false, "champion_loss": 0.48464, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38762, "challengers": 1, "chance_loss": 0.50491, "widened": false, "champion_loss": 0.3856, "promoted": false}, "reversal_k8": {"challenger_loss": 0.29596, "challengers": 1, "chance_loss": 0.39113, "widened": false, "champion_loss": 0.29562, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20551, "challengers": 1, "chance_loss": 0.28013, "widened": false, "champion_loss": 0.20446, "promoted": false}}
- 2026-11-29 12:00 UTC: {"garch": {"alpha": 0.1042, "beta": 0.8643}, "hmm": {"sd_bp": [3.99, 8.4, 24.78], "stay": [0.97, 0.936, 0.909]}}
- 2026-11-30 00:00 UTC: {"garch": {"alpha": 0.1526, "beta": 0.7609}, "hmm": {"sd_bp": [3.91, 7.89, 27.16], "stay": [0.965, 0.928, 0.809]}, "lgbm": {"challenger_loss": 0.24261, "champion_loss": 0.24275, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47607, "challengers": 1, "chance_loss": 0.61091, "widened": false, "champion_loss": 0.47342, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38395, "challengers": 1, "chance_loss": 0.49955, "widened": false, "champion_loss": 0.38223, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2845, "challengers": 1, "chance_loss": 0.38428, "widened": false, "champion_loss": 0.28407, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19657, "challengers": 1, "chance_loss": 0.27631, "widened": false, "champion_loss": 0.19634, "promoted": false}}
- 2026-11-30 12:00 UTC: {"garch": {"alpha": 0.1385, "beta": 0.7806}, "hmm": {"sd_bp": [3.91, 7.87, 26.45], "stay": [0.964, 0.926, 0.789]}}
- 2026-12-01 00:00 UTC: {"garch": {"alpha": 0.1423, "beta": 0.7835}, "hmm": {"sd_bp": [3.88, 7.7, 24.53], "stay": [0.965, 0.935, 0.789]}, "lgbm": {"challenger_loss": 0.24473, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47443, "challengers": 1, "chance_loss": 0.61279, "widened": false, "champion_loss": 0.4717, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37313, "challengers": 3, "chance_loss": 0.48511, "widened": true, "champion_loss": 0.37254, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27104, "challengers": 3, "chance_loss": 0.36929, "widened": true, "champion_loss": 0.27176, "promoted": true}, "reversal_k13": {"challenger_loss": 0.18874, "challengers": 3, "chance_loss": 0.26824, "widened": true, "champion_loss": 0.18874, "promoted": true}}
- HMM volatility states (sd, bp per minute): [3.88, 7.7, 24.53], current probabilities: [0.043, 0.917, 0.04]
- live generator: {'versions': 60, 'latest_effective': '2026-12-01 05:15 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.482, 'l_abs': 0.693, 'l_hi': 0.756, 'l_lo': 0.757, 'b05': 0.796, 'b25': 0.661, 'b75': 0.712, 'b95': 0.757}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [7.033, 3.051, 3.901, 4.37, 1.114, 1.332, 1.778, 2.655, 2.589, 2.413, 2.285, 2.383, 2.478, 2.421]}
- calibration offsets (in sigma): {'05': 0.0515, '10': 0.023, '25': 0.0175, '40': 0.022, '50': 0.005, '60': 0.038, '75': 0.0925, '90': 0.107, '95': 0.0585}
