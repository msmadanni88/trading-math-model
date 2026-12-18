# ETH-USD 60s candle generator - report

- generated: 2026-12-18 02:41 UTC
- last closed candle: 2026-12-18 02:41 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.491 (672) [0.475, 0.507] | 0.502 (2877) [0.489, 0.515] | 0.511 (10262) [0.503, 0.520] | 0.511 (7290) [0.501, 0.522] | 0.600 (10) | 0.500 | flat -0.019 (noise 0.027) |
| colour_clear | 0.560 (750) | 0.545 (5495) [0.541, 0.551] | 0.548 (23428) [0.542, 0.554] | 0.531 (84022) [0.526, 0.535] | 0.544 (59784) [0.541, 0.548] | 0.542 (96) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.599 (167) | 0.590 (1036) [0.566, 0.619] | 0.577 (4504) [0.566, 0.588] | 0.582 (11082) [0.574, 0.590] | 0.582 (11082) [0.574, 0.590] | 0.583 (12) | 0.500 | flat +0.012 (noise 0.028) |
| colour_next | 0.543 (1432) | 0.532 (10038) [0.526, 0.538] | 0.533 (43039) [0.529, 0.537] | 0.522 (153084) [0.519, 0.525] | 0.531 (108735) [0.528, 0.534] | 0.534 (161) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.498 (20048) | 0.503 (140532) [0.500, 0.506] | 0.502 (602546) [0.501, 0.504] | 0.501 (2143176) [0.501, 0.502] | 0.502 (1522290) [0.501, 0.503] | 0.475 (2254) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.577 (52) | 0.622 (315) [0.588, 0.668] | 0.597 (1252) [0.573, 0.621] | 0.612 (2975) [0.597, 0.626] | 0.612 (2975) [0.597, 0.626] | - | 0.500 | flat +0.043 (noise 0.049) |
| reversal_k13_next | 0.304 (56) | 0.313 (339) [0.292, 0.337] | 0.319 (1761) [0.301, 0.339] | 0.316 (6830) [0.307, 0.324] | 0.323 (4725) [0.313, 0.333] | 0.333 (6) | 0.078 | flat +0.027 (noise 0.033) |
| reversal_k13_now | 0.585 (41) | 0.628 (344) [0.602, 0.654] | 0.584 (1544) [0.562, 0.608] | 0.576 (5501) [0.565, 0.588] | 0.575 (4029) [0.562, 0.589] | 0.250 (4) | 0.078 | up +0.094 (noise 0.037) |
| reversal_k3_next | 0.609 (92) | 0.609 (685) [0.590, 0.628] | 0.612 (3282) [0.600, 0.627] | 0.597 (9709) [0.590, 0.604] | 0.600 (7269) [0.592, 0.609] | 0.750 (4) | 0.295 | flat -0.006 (noise 0.025) |
| reversal_k3_now | 0.880 (50) | 0.946 (460) [0.926, 0.964] | 0.935 (1933) [0.925, 0.944] | 0.935 (6331) [0.930, 0.940] | 0.933 (4568) [0.927, 0.938] | 1.000 (5) | 0.295 | flat +0.020 (noise 0.015) |
| reversal_k5_next | 0.447 (103) | 0.487 (643) [0.456, 0.520] | 0.486 (2111) [0.469, 0.506] | 0.485 (7958) [0.476, 0.495] | 0.483 (5968) [0.471, 0.494] | 0.700 (10) | 0.188 | flat +0.016 (noise 0.030) |
| reversal_k5_now | 0.780 (50) | 0.867 (391) [0.840, 0.894] | 0.827 (1708) [0.810, 0.844] | 0.820 (5889) [0.811, 0.829] | 0.813 (4278) [0.803, 0.823] | 0.667 (3) | 0.188 | up +0.067 (noise 0.030) |
| reversal_k8_next | 0.424 (59) | 0.395 (529) [0.368, 0.420] | 0.403 (2240) [0.385, 0.421] | 0.398 (8213) [0.390, 0.407] | 0.399 (6107) [0.390, 0.409] | 0.500 (2) | 0.122 | flat +0.013 (noise 0.030) |
| reversal_k8_now | 0.737 (38) | 0.737 (357) [0.706, 0.766] | 0.706 (1659) [0.690, 0.724] | 0.699 (5682) [0.687, 0.709] | 0.693 (4095) [0.681, 0.705] | 0.333 (3) | 0.122 | flat +0.043 (noise 0.033) |
| overall | 0.503 (22065) | 0.507 (154990) [0.504, 0.511] | 0.507 (664700) [0.506, 0.508] | 0.505 (2362635) [0.504, 0.506] | 0.506 (1679354) [0.505, 0.507] | 0.481 (2462) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07743, 0.1153] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5322, 'levels': [{'threshold': 0.07743, 'calls_per_day': 145.4, 'win_rate': 0.5969}, {'threshold': 0.1153, 'calls_per_day': 37.1, 'win_rate': 0.6169}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43038, 'rate': 0.5329}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14934 | 0.378 | 0.532 (14851) | 0.571 (2044) | 0.774 (2548) |
| volatility: normal | 14933 | 0.384 | 0.531 (14886) | 0.586 (1539) | 0.774 (2321) |
| volatility: wild | 14934 | 0.392 | 0.533 (14899) | 0.566 (1122) | 0.763 (2213) |
| session: Asia 00-08 | 15041 | 0.382 | 0.528 (14985) | 0.566 (1656) | 0.780 (2300) |
| session: Europe 08-13 | 9300 | 0.384 | 0.539 (9264) | 0.597 (1047) | 0.778 (1491) |
| session: US 13-21 | 14880 | 0.390 | 0.535 (14830) | 0.590 (1378) | 0.747 (2438) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5557) | 0.524 (624) | 0.797 (853) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.357 | 0.416 | 0.336 | 0.336 | 0.433 | 0.224 | 0.491 | 1.103 |
| 6h | 360 | 0.386 | 0.388 | 0.290 | 0.323 | 0.501 | 0.263 | 0.509 | 1.162 |
| 24h | 1440 | 0.389 | 0.384 | 0.290 | 0.329 | 0.534 | 0.279 | 0.498 | 1.215 |
| 7d | 10080 | 0.386 | 0.380 | 0.299 | 0.338 | 0.533 | 0.267 | 0.505 | 1.261 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.334 | 0.533 | 0.267 | 0.503 | 1.219 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.357 / 0.433 / 0.883; 2: 0.384 / 0.517 / 0.883; 3: 0.341 / 0.417 / 0.917; 4: 0.402 / 0.533 / 0.817; 5: 0.351 / 0.433 / 0.933; 6: 0.362 / 0.467 / 1.000; 7: 0.376 / 0.533 / 0.800; 8: 0.357 / 0.450 / 0.783; 9: 0.349 / 0.467 / 1.000; 10: 0.373 / 0.483 / 0.867; 11: 0.322 / 0.350 / 0.850; 12: 0.372 / 0.433 / 0.883; 13: 0.368 / 0.483 / 0.833; 14: 0.376 / 0.550 / 1.000; 15: 0.361 / 0.567 / 1.000
- 6h: 1: 0.386 / 0.501 / 0.889; 2: 0.388 / 0.532 / 0.878; 3: 0.375 / 0.468 / 0.875; 4: 0.379 / 0.490 / 0.850; 5: 0.373 / 0.476 / 0.967; 6: 0.379 / 0.482 / 1.000; 7: 0.383 / 0.513 / 0.869; 8: 0.365 / 0.451 / 0.867; 9: 0.373 / 0.496 / 1.000; 10: 0.381 / 0.493 / 0.847; 11: 0.365 / 0.457 / 0.867; 12: 0.375 / 0.471 / 0.917; 13: 0.375 / 0.493 / 0.853; 14: 0.371 / 0.499 / 1.000; 15: 0.382 / 0.526 / 1.000
- 24h: 1: 0.389 / 0.534 / 0.897; 2: 0.378 / 0.525 / 0.928; 3: 0.371 / 0.480 / 0.906; 4: 0.363 / 0.469 / 0.898; 5: 0.376 / 0.502 / 0.992; 6: 0.372 / 0.497 / 1.000; 7: 0.368 / 0.500 / 0.904; 8: 0.367 / 0.493 / 0.904; 9: 0.372 / 0.499 / 1.000; 10: 0.372 / 0.501 / 0.908; 11: 0.364 / 0.480 / 0.904; 12: 0.372 / 0.494 / 0.974; 13: 0.374 / 0.520 / 0.906; 14: 0.367 / 0.495 / 1.000; 15: 0.366 / 0.487 / 1.000
- 7d: 1: 0.386 / 0.533 / 0.898; 2: 0.376 / 0.511 / 0.900; 3: 0.373 / 0.499 / 0.908; 4: 0.372 / 0.499 / 0.909; 5: 0.373 / 0.499 / 0.907; 6: 0.373 / 0.500 / 0.879; 7: 0.372 / 0.502 / 0.921; 8: 0.371 / 0.502 / 0.908; 9: 0.371 / 0.506 / 0.888; 10: 0.372 / 0.505 / 0.906; 11: 0.371 / 0.509 / 0.898; 12: 0.371 / 0.501 / 0.905; 13: 0.372 / 0.506 / 0.903; 14: 0.367 / 0.491 / 0.902; 15: 0.370 / 0.501 / 0.893
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.506 / 0.900; 4: 0.370 / 0.499 / 0.900; 5: 0.371 / 0.503 / 0.900; 6: 0.368 / 0.498 / 0.894; 7: 0.369 / 0.503 / 0.900; 8: 0.369 / 0.506 / 0.900; 9: 0.368 / 0.504 / 0.893; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.506 / 0.900; 12: 0.367 / 0.502 / 0.900; 13: 0.367 / 0.503 / 0.899; 14: 0.366 / 0.501 / 0.899; 15: 0.366 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.101 (body 0.086, range 0.115); 'price stays where it was' would score 0.102; colour right 0.533; typical miss of the close 38.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.117 (body 0.082, range 0.151); 'price stays where it was' would score 0.115; colour right 0.485; typical miss of the close 18.0 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.122 (body 0.080, range 0.164); 'price stays where it was' would score 0.131; colour right 0.489; typical miss of the close 14.7 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.134; colour right 0.501; typical miss of the close 12.9 bp; chain ended on the right side 0.494 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.169); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.198 / 8.8; 3: 0.163 / 11.2; 4: 0.130 / 11.9; 5: 0.118 / 12.7; 6: 0.121 / 14.3; 7: 0.112 / 14.7; 8: 0.100 / 16.5; 9: 0.090 / 17.1; 10: 0.080 / 18.1; 11: 0.084 / 18.2; 12: 0.080 / 18.8; 13: 0.076 / 19.0; 14: 0.072 / 19.8; 15: 0.065 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 197195, probability skill vs chance 0.2318, widened contest next: False
  - now: threshold 0.8491, hit rate recent 0.9222 / long run 0.9359
    - 6h: 12 calls (49 a day), hit rate 0.917, chance 0.262, naive rule 0.463, lift 3.50x
    - 24h: 50 calls (50 a day), hit rate 0.900, chance 0.297, naive rule 0.514, lift 3.03x
    - 7d: 453 calls (65 a day), hit rate 0.947, chance 0.300, naive rule 0.512, lift 3.16x
    - 30d: 1933 calls (64 a day), hit rate 0.935, chance 0.300, naive rule 0.517, lift 3.12x
  - next: threshold 0.5666, hit rate recent 0.6178 / long run 0.6151
    - 6h: 20 calls (81 a day), hit rate 0.550, chance 0.262, lift 2.10x
    - 24h: 93 calls (93 a day), hit rate 0.624, chance 0.297, lift 2.10x
    - 7d: 679 calls (97 a day), hit rate 0.613, chance 0.300, lift 2.04x
    - 30d: 3276 calls (109 a day), hit rate 0.613, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.512; 0.35: 533, 0.536; 0.40: 505, 0.559; 0.45: 454, 0.606; 0.50: 397, 0.661; 0.55: 348, 0.713; 0.60: 298, 0.760; 0.65: 245, 0.796; 0.70: 193, 0.834; 0.75: 147, 0.872; 0.80: 100, 0.906; 0.85: 43, 0.950; 0.90: 1, 0.914
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 596, 0.439; 0.35: 499, 0.481; 0.40: 403, 0.518; 0.45: 319, 0.551; 0.50: 227, 0.575; 0.55: 106, 0.608; 0.60: 22, 0.616; 0.65: 3, 0.658
- **K=5**: model 1797552000, labels learned 197193, probability skill vs chance 0.2178, widened contest next: False
  - now: threshold 0.6991, hit rate recent 0.8229 / long run 0.8339
    - 6h: 11 calls (45 a day), hit rate 0.636, chance 0.178, naive rule 0.391, lift 3.57x
    - 24h: 47 calls (47 a day), hit rate 0.809, chance 0.194, naive rule 0.436, lift 4.18x
    - 7d: 385 calls (55 a day), hit rate 0.865, chance 0.192, naive rule 0.428, lift 4.51x
    - 30d: 1704 calls (57 a day), hit rate 0.827, chance 0.192, naive rule 0.429, lift 4.32x
  - next: threshold 0.44, hit rate recent 0.4868 / long run 0.4893
    - 6h: 28 calls (114 a day), hit rate 0.393, chance 0.178, lift 2.20x
    - 24h: 103 calls (104 a day), hit rate 0.495, chance 0.194, lift 2.56x
    - 7d: 644 calls (92 a day), hit rate 0.491, chance 0.192, lift 2.56x
    - 30d: 2114 calls (70 a day), hit rate 0.488, chance 0.192, lift 2.55x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.432; 0.35: 380, 0.470; 0.40: 311, 0.534; 0.45: 250, 0.598; 0.50: 193, 0.653; 0.55: 148, 0.699; 0.60: 116, 0.739; 0.65: 87, 0.778; 0.70: 56, 0.832; 0.75: 24, 0.865; 0.80: 2, 0.906
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 341, 0.399; 0.35: 257, 0.433; 0.40: 163, 0.467; 0.45: 68, 0.494; 0.50: 17, 0.533; 0.55: 4, 0.477; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 197190, probability skill vs chance 0.1995, widened contest next: False
  - now: threshold 0.5888, hit rate recent 0.7364 / long run 0.7154
    - 6h: 6 calls (25 a day), hit rate 0.500, chance 0.106, naive rule 0.275, lift 4.73x
    - 24h: 38 calls (38 a day), hit rate 0.711, chance 0.118, naive rule 0.342, lift 6.01x
    - 7d: 353 calls (50 a day), hit rate 0.731, chance 0.124, naive rule 0.360, lift 5.88x
    - 30d: 1655 calls (55 a day), hit rate 0.706, chance 0.124, naive rule 0.363, lift 5.68x
  - next: threshold 0.3736, hit rate recent 0.4177 / long run 0.4
    - 6h: 15 calls (62 a day), hit rate 0.333, chance 0.106, lift 3.15x
    - 24h: 57 calls (57 a day), hit rate 0.439, chance 0.118, lift 3.71x
    - 7d: 525 calls (75 a day), hit rate 0.396, chance 0.124, lift 3.19x
    - 30d: 2234 calls (74 a day), hit rate 0.404, chance 0.124, lift 3.25x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.408; 0.35: 226, 0.465; 0.40: 172, 0.529; 0.45: 124, 0.583; 0.50: 92, 0.630; 0.55: 71, 0.670; 0.60: 49, 0.721; 0.65: 29, 0.761; 0.70: 12, 0.779; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.363; 0.35: 96, 0.396; 0.40: 38, 0.418; 0.45: 11, 0.485; 0.50: 2, 0.552; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 197185, probability skill vs chance 0.1855, widened contest next: False
  - now: threshold 0.4826, hit rate recent 0.5753 / long run 0.5862
    - 6h: 10 calls (42 a day), hit rate 0.400, chance 0.068, naive rule 0.232, lift 5.87x
    - 24h: 39 calls (39 a day), hit rate 0.564, chance 0.077, naive rule 0.293, lift 7.31x
    - 7d: 341 calls (49 a day), hit rate 0.622, chance 0.081, naive rule 0.310, lift 7.67x
    - 30d: 1542 calls (51 a day), hit rate 0.584, chance 0.081, naive rule 0.311, lift 7.25x
  - next: threshold 0.3128, hit rate recent 0.3065 / long run 0.3109
    - 6h: 17 calls (71 a day), hit rate 0.235, chance 0.068, lift 3.45x
    - 24h: 59 calls (60 a day), hit rate 0.322, chance 0.077, lift 4.17x
    - 7d: 339 calls (49 a day), hit rate 0.319, chance 0.081, lift 3.93x
    - 30d: 1757 calls (59 a day), hit rate 0.320, chance 0.081, lift 3.98x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.401; 0.35: 116, 0.464; 0.40: 81, 0.523; 0.45: 59, 0.562; 0.50: 41, 0.599; 0.55: 26, 0.632; 0.60: 11, 0.640; 0.65: 2, 0.586
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.367; 0.40: 5, 0.376; 0.45: 1, 0.389

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 30.943 | 4.21% | 0.900 | 0.433 | 0.250 | 0.550 | 0.527 |
| 6h | 26.285 | 1.97% | 0.894 | 0.475 | 0.251 | 0.507 | 0.503 |
| 24h | 24.095 | 2.52% | 0.894 | 0.490 | 0.250 | 0.518 | 0.532 |
| 7d | 20.517 | 2.48% | 0.900 | 0.500 | 0.250 | 0.516 | 0.565 |
| 30d | 25.115 | 3.94% | 0.900 | 0.500 | 0.250 | 0.514 | 0.703 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 32.305 | 31.577 | 31.412 | 31.331 | 30.674 | 32.004 | 31.385 | 31.369 | 31.254 | 30.943 |
| 6h | 26.815 | 26.466 | 26.442 | 26.303 | 26.503 | 26.561 | 26.312 | 26.298 | 26.259 | 26.285 |
| 24h | 24.718 | 24.343 | 24.239 | 24.153 | 24.623 | 24.327 | 24.153 | 24.036 | 24.057 | 24.095 |
| 7d | 21.039 | 20.721 | 20.721 | 20.537 | 21.028 | 20.933 | 20.520 | 20.470 | 20.481 | 20.517 |
| 30d | 26.144 | 25.388 | 25.334 | 25.148 | 25.719 | 25.624 | 25.101 | 25.058 | 25.073 | 25.115 |

## Next candle

- candle starting 2026-12-18 02:41 UTC, last close 1420.28
- P(up) 0.4724, return quantiles (bp): {'05': -23.383, '10': -17.921, '25': -9.339, '40': -4.326, '50': -0.877, '60': 2.344, '75': 7.685, '90': 14.762, '95': 21.881}
- changepoint probability 0.0191, regime age 34.7 min
- agent weights: empirical 0.015, ewma 0.074, garch 0.131, har 0.203, bocpd 0.032, hmm 0.065, online_qr 0.190, lgbm 0.290

## Learning log

- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.0, 8.85, 25.38], current probabilities: [0.0, 0.633, 0.367]
- live generator: {'versions': 60, 'latest_effective': '2026-12-18 02:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.443, 'l_abs': 0.732, 'l_hi': 0.778, 'l_lo': 0.748, 'b05': 0.753, 'b25': 0.657, 'b75': 0.69, 'b95': 0.74}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5]], 'cone_width': [1.517, 1.825, 2.477, 2.888, 823.76, 3.363, 3.826, 864.899, 4.56, 4.697, 4.538, 5.444, 10.314, 18.357]}
- calibration offsets (in sigma): {'05': 0.02, '10': -0.08, '25': -0.09, '40': -0.09, '50': -0.08, '60': -0.06, '75': -0.05, '90': -0.1, '95': -0.0}
