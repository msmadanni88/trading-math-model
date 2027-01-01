# ETH-USD 60s candle generator - report

- generated: 2027-01-01 19:12 UTC
- last closed candle: 2027-01-01 19:12 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.510 (670) [0.495, 0.524] | 0.495 (2869) [0.483, 0.507] | 0.509 (11596) [0.501, 0.517] | 0.509 (8624) [0.499, 0.518] | 0.500 (76) | 0.500 | flat +0.033 (noise 0.027) |
| colour_clear | 0.520 (807) | 0.546 (5445) [0.537, 0.554] | 0.540 (23044) [0.536, 0.545] | 0.532 (94602) [0.527, 0.536] | 0.544 (70364) [0.541, 0.547] | 0.549 (599) | 0.500 | flat +0.013 (noise 0.010) |
| colour_confident | 0.616 (151) | 0.607 (1564) [0.593, 0.620] | 0.593 (4534) [0.581, 0.605] | 0.586 (13582) [0.579, 0.593] | 0.586 (13582) [0.579, 0.593] | 0.554 (139) | 0.500 | flat +0.004 (noise 0.020) |
| colour_next | 0.516 (1433) | 0.536 (10030) [0.528, 0.543] | 0.531 (42894) [0.527, 0.534] | 0.523 (173026) [0.521, 0.526] | 0.531 (128677) [0.529, 0.534] | 0.517 (1142) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.504 (20062) | 0.503 (140420) [0.500, 0.506] | 0.502 (600439) [0.501, 0.504] | 0.501 (2422287) [0.501, 0.502] | 0.502 (1801401) [0.501, 0.502] | 0.501 (15988) | 0.500 | flat +0.003 (noise 0.003) |
| colour_strong | 0.576 (33) | 0.645 (530) [0.626, 0.660] | 0.626 (1233) [0.607, 0.643] | 0.617 (3672) [0.605, 0.629] | 0.617 (3672) [0.605, 0.629] | 0.558 (43) | 0.500 | flat +0.029 (noise 0.043) |
| reversal_k13_next | 0.217 (69) | 0.333 (444) [0.286, 0.374] | 0.323 (1709) [0.304, 0.344] | 0.319 (7626) [0.310, 0.329] | 0.326 (5521) [0.317, 0.337] | 0.357 (56) | 0.079 | flat -0.036 (noise 0.040) |
| reversal_k13_now | 0.547 (53) | 0.575 (374) [0.544, 0.611] | 0.577 (1549) [0.555, 0.598] | 0.577 (6246) [0.567, 0.588] | 0.576 (4774) [0.564, 0.589] | 0.590 (39) | 0.079 | flat -0.015 (noise 0.037) |
| reversal_k3_next | 0.573 (75) | 0.642 (430) [0.614, 0.673] | 0.622 (2875) [0.609, 0.635] | 0.602 (10913) [0.594, 0.609] | 0.606 (8473) [0.597, 0.614] | 0.646 (48) | 0.297 | flat +0.005 (noise 0.029) |
| reversal_k3_now | 0.970 (67) | 0.946 (481) [0.934, 0.957] | 0.937 (2012) [0.928, 0.945] | 0.936 (7233) [0.932, 0.941] | 0.934 (5470) [0.929, 0.939] | 0.944 (54) | 0.297 | flat +0.005 (noise 0.015) |
| reversal_k5_next | 0.506 (77) | 0.519 (487) [0.486, 0.544] | 0.488 (2668) [0.473, 0.506] | 0.488 (9358) [0.479, 0.497] | 0.486 (7368) [0.475, 0.496] | 0.661 (59) | 0.189 | flat +0.030 (noise 0.028) |
| reversal_k5_now | 0.741 (58) | 0.812 (389) [0.788, 0.833] | 0.827 (1713) [0.810, 0.843] | 0.820 (6690) [0.812, 0.828] | 0.815 (5079) [0.805, 0.824] | 0.830 (53) | 0.190 | flat -0.020 (noise 0.027) |
| reversal_k8_next | 0.431 (65) | 0.425 (442) [0.399, 0.453] | 0.407 (1994) [0.391, 0.423] | 0.402 (9015) [0.393, 0.410] | 0.404 (6909) [0.395, 0.413] | 0.422 (64) | 0.122 | flat -0.028 (noise 0.035) |
| reversal_k8_now | 0.655 (58) | 0.697 (396) [0.676, 0.716] | 0.718 (1579) [0.701, 0.737] | 0.701 (6427) [0.691, 0.711] | 0.697 (4840) [0.686, 0.708] | 0.652 (46) | 0.123 | flat -0.045 (noise 0.035) |
| overall | 0.507 (22113) | 0.508 (154563) [0.505, 0.511] | 0.506 (662301) [0.505, 0.508] | 0.505 (2670417) [0.504, 0.506] | 0.506 (1987136) [0.505, 0.507] | 0.505 (17625) | - | flat +0.003 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09757, 0.1421] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5343, 'levels': [{'threshold': 0.09757, 'calls_per_day': 146.7, 'win_rate': 0.626}, {'threshold': 0.1421, 'calls_per_day': 37.0, 'win_rate': 0.6115}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42891, 'rate': 0.5305}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15261 | 0.373 | 0.529 (15060) | 0.591 (2151) | 0.766 (2630) |
| volatility: normal | 15261 | 0.382 | 0.531 (15192) | 0.605 (1510) | 0.790 (2419) |
| volatility: wild | 15261 | 0.388 | 0.531 (15219) | 0.575 (1123) | 0.775 (2209) |
| session: Asia 00-08 | 15360 | 0.379 | 0.526 (15293) | 0.596 (1659) | 0.772 (2398) |
| session: Europe 08-13 | 9600 | 0.382 | 0.537 (9555) | 0.598 (1064) | 0.768 (1533) |
| session: US 13-21 | 15243 | 0.385 | 0.537 (15059) | 0.600 (1462) | 0.789 (2491) |
| session: late 21-24 | 5580 | 0.374 | 0.515 (5564) | 0.549 (599) | 0.769 (836) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.401 | 0.368 | 0.226 | 0.226 | 0.517 | 0.285 | 0.516 | 1.361 |
| 6h | 360 | 0.381 | 0.368 | 0.272 | 0.291 | 0.543 | 0.272 | 0.490 | 1.408 |
| 24h | 1440 | 0.372 | 0.368 | 0.274 | 0.301 | 0.519 | 0.264 | 0.480 | 1.300 |
| 7d | 10080 | 0.379 | 0.372 | 0.288 | 0.317 | 0.534 | 0.268 | 0.489 | 1.206 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.330 | 0.531 | 0.264 | 0.498 | 1.229 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.401 / 0.517 / 0.883; 2: 0.365 / 0.533 / 0.867; 3: 0.390 / 0.467 / 0.933; 4: 0.350 / 0.433 / 0.900; 5: 0.356 / 0.517 / 0.983; 6: 0.361 / 0.400 / 0.983; 7: 0.356 / 0.533 / 0.950; 8: 0.371 / 0.617 / 0.933; 9: 0.344 / 0.500 / 0.983; 10: 0.351 / 0.550 / 0.950; 11: 0.375 / 0.533 / 0.967; 12: 0.341 / 0.450 / 0.933; 13: 0.348 / 0.483 / 0.967; 14: 0.379 / 0.517 / 0.983; 15: 0.357 / 0.500 / 0.950
- 6h: 1: 0.381 / 0.543 / 0.911; 2: 0.353 / 0.485 / 0.869; 3: 0.362 / 0.521 / 0.919; 4: 0.358 / 0.490 / 0.942; 5: 0.346 / 0.521 / 0.969; 6: 0.359 / 0.501 / 0.964; 7: 0.346 / 0.487 / 0.942; 8: 0.351 / 0.504 / 0.936; 9: 0.347 / 0.485 / 0.944; 10: 0.348 / 0.490 / 0.939; 11: 0.363 / 0.529 / 0.942; 12: 0.341 / 0.465 / 0.914; 13: 0.350 / 0.496 / 0.914; 14: 0.357 / 0.524 / 0.931; 15: 0.354 / 0.529 / 0.892
- 24h: 1: 0.372 / 0.519 / 0.901; 2: 0.350 / 0.472 / 0.903; 3: 0.364 / 0.517 / 0.892; 4: 0.356 / 0.499 / 0.893; 5: 0.358 / 0.514 / 0.895; 6: 0.358 / 0.502 / 0.900; 7: 0.358 / 0.513 / 0.894; 8: 0.365 / 0.527 / 0.894; 9: 0.352 / 0.482 / 0.911; 10: 0.357 / 0.511 / 0.907; 11: 0.357 / 0.496 / 0.901; 12: 0.348 / 0.467 / 0.899; 13: 0.358 / 0.504 / 0.906; 14: 0.357 / 0.509 / 0.901; 15: 0.353 / 0.506 / 0.892
- 7d: 1: 0.379 / 0.534 / 0.897; 2: 0.360 / 0.486 / 0.899; 3: 0.367 / 0.514 / 0.900; 4: 0.360 / 0.490 / 0.900; 5: 0.363 / 0.505 / 0.900; 6: 0.363 / 0.505 / 0.900; 7: 0.362 / 0.503 / 0.900; 8: 0.364 / 0.519 / 0.900; 9: 0.360 / 0.501 / 0.900; 10: 0.359 / 0.501 / 0.900; 11: 0.361 / 0.507 / 0.900; 12: 0.360 / 0.503 / 0.900; 13: 0.360 / 0.507 / 0.900; 14: 0.361 / 0.508 / 0.901; 15: 0.357 / 0.499 / 0.900
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.496 / 0.906; 3: 0.370 / 0.506 / 0.913; 4: 0.366 / 0.496 / 0.913; 5: 0.368 / 0.502 / 0.913; 6: 0.367 / 0.501 / 0.906; 7: 0.366 / 0.501 / 0.904; 8: 0.366 / 0.504 / 0.902; 9: 0.365 / 0.505 / 0.899; 10: 0.364 / 0.501 / 0.900; 11: 0.365 / 0.505 / 0.900; 12: 0.364 / 0.502 / 0.901; 13: 0.365 / 0.506 / 0.901; 14: 0.364 / 0.503 / 0.901; 15: 0.364 / 0.500 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.242 (body 0.178, range 0.305); 'price stays where it was' would score 0.243; colour right 0.617; typical miss of the close 4.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.133 (body 0.092, range 0.173); 'price stays where it was' would score 0.123; colour right 0.540; typical miss of the close 10.6 bp; chain ended on the right side 0.583 of 24 chains; n=360
- 24h: match 0.127 (body 0.085, range 0.169); 'price stays where it was' would score 0.119; colour right 0.496; typical miss of the close 8.9 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.126 (body 0.083, range 0.168); 'price stays where it was' would score 0.128; colour right 0.510; typical miss of the close 10.2 bp; chain ended on the right side 0.507 of 670 chains; n=10080
- 30d: match 0.121 (body 0.079, range 0.164); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 14.0 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.193 / 8.2; 3: 0.162 / 10.3; 4: 0.135 / 11.1; 5: 0.122 / 12.1; 6: 0.121 / 13.5; 7: 0.104 / 14.2; 8: 0.099 / 15.8; 9: 0.091 / 16.1; 10: 0.079 / 17.3; 11: 0.078 / 17.4; 12: 0.075 / 18.3; 13: 0.069 / 18.9; 14: 0.066 / 19.5; 15: 0.062 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 218346, probability skill vs chance 0.2301, widened contest next: False
  - now: threshold 0.8451, hit rate recent 0.9517 / long run 0.943
    - 6h: 19 calls (77 a day), hit rate 0.947, chance 0.314, naive rule 0.594, lift 3.02x
    - 24h: 64 calls (64 a day), hit rate 0.953, chance 0.297, naive rule 0.531, lift 3.21x
    - 7d: 460 calls (66 a day), hit rate 0.948, chance 0.301, naive rule 0.523, lift 3.15x
    - 30d: 2025 calls (68 a day), hit rate 0.936, chance 0.304, naive rule 0.526, lift 3.08x
  - next: threshold 0.5948, hit rate recent 0.6225 / long run 0.637
    - 6h: 16 calls (65 a day), hit rate 0.625, chance 0.314, lift 1.99x
    - 24h: 63 calls (63 a day), hit rate 0.635, chance 0.297, lift 2.14x
    - 7d: 430 calls (61 a day), hit rate 0.640, chance 0.301, lift 2.13x
    - 30d: 2859 calls (95 a day), hit rate 0.624, chance 0.304, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 537, 0.540; 0.40: 510, 0.563; 0.45: 461, 0.604; 0.50: 400, 0.659; 0.55: 345, 0.713; 0.60: 298, 0.760; 0.65: 247, 0.801; 0.70: 192, 0.839; 0.75: 143, 0.880; 0.80: 99, 0.917; 0.85: 53, 0.945; 0.90: 2, 0.952
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 614, 0.437; 0.35: 520, 0.478; 0.40: 432, 0.514; 0.45: 350, 0.545; 0.50: 262, 0.569; 0.55: 142, 0.605; 0.60: 39, 0.633; 0.65: 5, 0.698
- **K=5**: model 1798416000, labels learned 218344, probability skill vs chance 0.2247, widened contest next: False
  - now: threshold 0.699, hit rate recent 0.8021 / long run 0.8231
    - 6h: 18 calls (73 a day), hit rate 0.833, chance 0.187, naive rule 0.457, lift 4.46x
    - 24h: 61 calls (61 a day), hit rate 0.820, chance 0.194, naive rule 0.446, lift 4.22x
    - 7d: 389 calls (56 a day), hit rate 0.810, chance 0.189, naive rule 0.434, lift 4.30x
    - 30d: 1726 calls (58 a day), hit rate 0.827, chance 0.194, naive rule 0.441, lift 4.27x
  - next: threshold 0.4759, hit rate recent 0.604 / long run 0.5241
    - 6h: 18 calls (73 a day), hit rate 0.556, chance 0.187, lift 2.97x
    - 24h: 72 calls (72 a day), hit rate 0.625, chance 0.194, lift 3.22x
    - 7d: 497 calls (71 a day), hit rate 0.541, chance 0.189, lift 2.87x
    - 30d: 2652 calls (88 a day), hit rate 0.494, chance 0.194, lift 2.55x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.440; 0.35: 377, 0.476; 0.40: 316, 0.530; 0.45: 254, 0.591; 0.50: 195, 0.649; 0.55: 146, 0.704; 0.60: 114, 0.746; 0.65: 84, 0.783; 0.70: 56, 0.831; 0.75: 25, 0.860; 0.80: 2, 0.967
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 360, 0.399; 0.35: 272, 0.434; 0.40: 181, 0.468; 0.45: 90, 0.501; 0.50: 27, 0.553; 0.55: 4, 0.496; 0.60: 0, 0.571
- **K=8**: model 1798761600, labels learned 218341, probability skill vs chance 0.2054, widened contest next: True
  - now: threshold 0.5886, hit rate recent 0.659 / long run 0.7066
    - 6h: 17 calls (70 a day), hit rate 0.588, chance 0.111, naive rule 0.331, lift 5.28x
    - 24h: 60 calls (60 a day), hit rate 0.667, chance 0.128, naive rule 0.380, lift 5.22x
    - 7d: 389 calls (56 a day), hit rate 0.692, chance 0.124, naive rule 0.367, lift 5.57x
    - 30d: 1588 calls (53 a day), hit rate 0.714, chance 0.127, naive rule 0.377, lift 5.63x
  - next: threshold 0.3836, hit rate recent 0.4047 / long run 0.4255
    - 6h: 20 calls (82 a day), hit rate 0.250, chance 0.111, lift 2.24x
    - 24h: 76 calls (77 a day), hit rate 0.447, chance 0.128, lift 3.51x
    - 7d: 464 calls (66 a day), hit rate 0.431, chance 0.124, lift 3.47x
    - 30d: 1996 calls (67 a day), hit rate 0.409, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.469; 0.40: 167, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.630; 0.55: 68, 0.676; 0.60: 47, 0.725; 0.65: 28, 0.753; 0.70: 11, 0.760; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.361; 0.35: 103, 0.393; 0.40: 36, 0.420; 0.45: 8, 0.450; 0.50: 1, 0.379
- **K=13**: model 1798416000, labels learned 218336, probability skill vs chance 0.1771, widened contest next: False
  - now: threshold 0.4697, hit rate recent 0.5837 / long run 0.5829
    - 6h: 13 calls (54 a day), hit rate 0.692, chance 0.061, naive rule 0.244, lift 11.37x
    - 24h: 49 calls (50 a day), hit rate 0.571, chance 0.074, naive rule 0.290, lift 7.68x
    - 7d: 361 calls (52 a day), hit rate 0.587, chance 0.077, naive rule 0.305, lift 7.66x
    - 30d: 1550 calls (52 a day), hit rate 0.574, chance 0.081, naive rule 0.323, lift 7.11x
  - next: threshold 0.3151, hit rate recent 0.307 / long run 0.3349
    - 6h: 13 calls (54 a day), hit rate 0.231, chance 0.061, lift 3.79x
    - 24h: 73 calls (74 a day), hit rate 0.315, chance 0.074, lift 4.24x
    - 7d: 468 calls (67 a day), hit rate 0.340, chance 0.077, lift 4.43x
    - 30d: 1706 calls (57 a day), hit rate 0.322, chance 0.081, lift 3.98x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.391; 0.35: 114, 0.462; 0.40: 82, 0.514; 0.45: 60, 0.558; 0.50: 42, 0.592; 0.55: 27, 0.618; 0.60: 13, 0.625; 0.65: 3, 0.653
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.316; 0.35: 22, 0.351; 0.40: 5, 0.368; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 14.131 | 0.71% | 0.867 | 0.500 | 0.247 | 0.517 | 0.281 |
| 6h | 16.351 | 1.06% | 0.906 | 0.511 | 0.249 | 0.532 | 0.399 |
| 24h | 13.532 | 2.85% | 0.904 | 0.510 | 0.249 | 0.520 | 0.415 |
| 7d | 16.457 | 2.63% | 0.899 | 0.500 | 0.250 | 0.512 | 0.517 |
| 30d | 23.820 | 3.46% | 0.900 | 0.500 | 0.250 | 0.514 | 0.692 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 14.232 | 14.301 | 14.204 | 14.195 | 14.316 | 14.488 | 14.088 | 14.079 | 14.104 | 14.131 |
| 6h | 16.527 | 16.572 | 16.485 | 16.413 | 17.001 | 16.536 | 16.288 | 16.269 | 16.325 | 16.351 |
| 24h | 13.928 | 13.619 | 13.687 | 13.605 | 13.889 | 13.774 | 13.531 | 13.474 | 13.514 | 13.532 |
| 7d | 16.901 | 16.601 | 16.573 | 16.487 | 16.848 | 16.744 | 16.453 | 16.433 | 16.433 | 16.457 |
| 30d | 24.674 | 24.067 | 24.060 | 23.854 | 24.429 | 24.326 | 23.810 | 23.761 | 23.779 | 23.820 |

## Next candle

- candle starting 2027-01-01 19:12 UTC, last close 1608.94
- P(up) 0.5342, return quantiles (bp): {'05': -10.165, '10': -6.863, '25': -3.119, '40': -0.825, '50': 0.416, '60': 1.657, '75': 3.918, '90': 7.345, '95': 9.636}
- changepoint probability 0.0363, regime age 35.1 min
- agent weights: empirical 0.019, ewma 0.072, garch 0.072, har 0.144, bocpd 0.009, hmm 0.029, online_qr 0.288, lgbm 0.366

## Learning log

- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- 2027-01-01 12:00 UTC: {"garch": {"alpha": 0.066, "beta": 0.9149}, "hmm": {"sd_bp": [4.66, 8.1, 19.81], "stay": [0.973, 0.894, 0.694]}}
- HMM volatility states (sd, bp per minute): [4.66, 8.1, 19.81], current probabilities: [0.167, 0.775, 0.058]
- live generator: {'versions': 60, 'latest_effective': '2027-01-01 19:20 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.26, 'l_abs': 0.638, 'l_hi': 0.751, 'l_lo': 0.689, 'b05': 0.695, 'b25': 0.522, 'b75': 0.72, 'b95': 0.729}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.5], [1.4, 1.5], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [1.67, 1.644, 1.98, 2.048, 2.339, 2.688, 2.88, 2.882, 2.867, 3.136, 3.282, 3.16, 3.157, 3.618]}
- calibration offsets (in sigma): {'05': 0.0055, '10': 0.051, '25': 0.0475, '40': 0.024, '50': -0.015, '60': -0.044, '75': -0.0475, '90': -0.021, '95': -0.0555}
