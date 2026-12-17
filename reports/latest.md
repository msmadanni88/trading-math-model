# ETH-USD 60s candle generator - report

- generated: 2026-12-17 15:42 UTC
- last closed candle: 2026-12-17 15:42 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.500 (672) [0.478, 0.521] | 0.503 (2877) [0.491, 0.516] | 0.511 (10166) [0.503, 0.521] | 0.511 (7194) [0.501, 0.522] | 0.468 (62) | 0.500 | flat +0.005 (noise 0.027) |
| colour_clear | 0.548 (821) | 0.548 (5550) [0.541, 0.556] | 0.547 (23474) [0.541, 0.552] | 0.530 (83272) [0.526, 0.535] | 0.544 (59034) [0.541, 0.548] | 0.570 (500) | 0.500 | flat +0.015 (noise 0.009) |
| colour_confident | 0.585 (123) | 0.597 (966) [0.568, 0.633] | 0.574 (4526) [0.562, 0.585] | 0.582 (10915) [0.573, 0.589] | 0.582 (10915) [0.573, 0.589] | 0.615 (117) | 0.500 | flat +0.046 (noise 0.027) |
| colour_next | 0.525 (1434) | 0.530 (10042) [0.525, 0.536] | 0.532 (43043) [0.528, 0.536] | 0.522 (151652) [0.519, 0.525] | 0.531 (107303) [0.528, 0.533] | 0.552 (936) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.500 (20076) | 0.503 (140588) [0.500, 0.506] | 0.503 (602602) [0.501, 0.504] | 0.501 (2123128) [0.501, 0.502] | 0.502 (1502242) [0.501, 0.503] | 0.498 (13104) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.540 (37) | 0.623 (284) [0.581, 0.669] | 0.599 (1243) [0.574, 0.622] | 0.613 (2923) [0.598, 0.627] | 0.613 (2923) [0.598, 0.627] | 0.605 (38) | 0.500 | flat +0.028 (noise 0.048) |
| reversal_k13_next | 0.333 (42) | 0.328 (348) [0.300, 0.357] | 0.316 (1778) [0.297, 0.335] | 0.316 (6774) [0.307, 0.324] | 0.323 (4669) [0.313, 0.333] | 0.344 (32) | 0.078 | flat +0.058 (noise 0.033) |
| reversal_k13_now | 0.592 (49) | 0.635 (345) [0.612, 0.661] | 0.579 (1563) [0.556, 0.603] | 0.576 (5460) [0.565, 0.587] | 0.575 (3988) [0.561, 0.589] | 0.654 (26) | 0.078 | up +0.132 (noise 0.037) |
| reversal_k3_next | 0.636 (99) | 0.614 (734) [0.594, 0.634] | 0.611 (3271) [0.597, 0.625] | 0.597 (9617) [0.589, 0.604] | 0.600 (7177) [0.591, 0.609] | 0.649 (57) | 0.295 | flat +0.005 (noise 0.025) |
| reversal_k3_now | 0.942 (69) | 0.954 (499) [0.942, 0.966] | 0.937 (1925) [0.927, 0.946] | 0.935 (6281) [0.931, 0.941] | 0.933 (4518) [0.927, 0.939] | 0.853 (34) | 0.295 | up +0.042 (noise 0.016) |
| reversal_k5_next | 0.529 (87) | 0.491 (621) [0.460, 0.521] | 0.484 (2070) [0.465, 0.503] | 0.486 (7855) [0.476, 0.496] | 0.483 (5865) [0.472, 0.495] | 0.471 (68) | 0.188 | flat +0.029 (noise 0.031) |
| reversal_k5_now | 0.904 (52) | 0.875 (416) [0.857, 0.895] | 0.828 (1718) [0.812, 0.843] | 0.820 (5839) [0.811, 0.829] | 0.813 (4228) [0.803, 0.824] | 0.812 (32) | 0.188 | up +0.089 (noise 0.027) |
| reversal_k8_next | 0.411 (56) | 0.399 (546) [0.369, 0.427] | 0.401 (2266) [0.383, 0.418] | 0.398 (8154) [0.389, 0.407] | 0.399 (6048) [0.389, 0.409] | 0.429 (35) | 0.122 | flat +0.032 (noise 0.030) |
| reversal_k8_now | 0.808 (47) | 0.736 (375) [0.706, 0.764] | 0.703 (1682) [0.686, 0.721] | 0.698 (5644) [0.687, 0.709] | 0.692 (4057) [0.680, 0.705] | 0.778 (27) | 0.122 | flat +0.053 (noise 0.033) |
| overall | 0.505 (22107) | 0.508 (155186) [0.505, 0.511] | 0.507 (664795) [0.506, 0.508] | 0.505 (2340570) [0.504, 0.506] | 0.506 (1657289) [0.505, 0.507] | 0.504 (14413) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07671, 0.1139] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5328, 'levels': [{'threshold': 0.07671, 'calls_per_day': 145.8, 'win_rate': 0.599}, {'threshold': 0.1139, 'calls_per_day': 37.0, 'win_rate': 0.6192}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43037, 'rate': 0.5328}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15194 | 0.378 | 0.532 (15110) | 0.569 (2094) | 0.772 (2581) |
| volatility: normal | 15195 | 0.384 | 0.531 (15145) | 0.585 (1609) | 0.776 (2346) |
| volatility: wild | 15193 | 0.391 | 0.534 (15156) | 0.569 (1178) | 0.760 (2292) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.568 (1707) | 0.780 (2342) |
| session: Europe 08-13 | 9600 | 0.384 | 0.538 (9561) | 0.594 (1085) | 0.776 (1536) |
| session: US 13-21 | 15042 | 0.390 | 0.534 (14992) | 0.587 (1444) | 0.748 (2477) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5556) | 0.529 (645) | 0.790 (864) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.395 | 0.411 | 0.350 | 0.350 | 0.483 | 0.285 | 0.506 | 1.222 |
| 6h | 360 | 0.392 | 0.390 | 0.295 | 0.335 | 0.536 | 0.291 | 0.492 | 1.172 |
| 24h | 1440 | 0.393 | 0.387 | 0.300 | 0.340 | 0.535 | 0.280 | 0.505 | 1.193 |
| 7d | 10080 | 0.386 | 0.381 | 0.299 | 0.339 | 0.534 | 0.267 | 0.505 | 1.259 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.334 | 0.533 | 0.267 | 0.503 | 1.217 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.395 / 0.483 / 0.900; 2: 0.389 / 0.517 / 0.900; 3: 0.389 / 0.533 / 0.883; 4: 0.374 / 0.533 / 0.833; 5: 0.387 / 0.483 / 1.000; 6: 0.361 / 0.483 / 1.000; 7: 0.360 / 0.483 / 0.717; 8: 0.364 / 0.500 / 0.683; 9: 0.369 / 0.500 / 1.000; 10: 0.347 / 0.417 / 0.683; 11: 0.354 / 0.517 / 0.617; 12: 0.367 / 0.483 / 0.883; 13: 0.357 / 0.533 / 0.650; 14: 0.331 / 0.450 / 1.000; 15: 0.316 / 0.350 / 1.000
- 6h: 1: 0.392 / 0.536 / 0.886; 2: 0.363 / 0.480 / 0.925; 3: 0.373 / 0.506 / 0.925; 4: 0.359 / 0.475 / 0.897; 5: 0.378 / 0.528 / 1.000; 6: 0.363 / 0.494 / 1.000; 7: 0.356 / 0.472 / 0.822; 8: 0.352 / 0.475 / 0.808; 9: 0.372 / 0.511 / 1.000; 10: 0.362 / 0.464 / 0.836; 11: 0.366 / 0.511 / 0.803; 12: 0.374 / 0.528 / 0.981; 13: 0.362 / 0.520 / 0.822; 14: 0.357 / 0.486 / 1.000; 15: 0.348 / 0.444 / 1.000
- 24h: 1: 0.393 / 0.535 / 0.899; 2: 0.385 / 0.521 / 0.976; 3: 0.374 / 0.483 / 0.891; 4: 0.371 / 0.480 / 0.930; 5: 0.385 / 0.517 / 1.000; 6: 0.374 / 0.491 / 1.000; 7: 0.372 / 0.490 / 0.868; 8: 0.378 / 0.520 / 0.865; 9: 0.376 / 0.492 / 1.000; 10: 0.371 / 0.483 / 0.950; 11: 0.373 / 0.499 / 0.870; 12: 0.381 / 0.507 / 0.995; 13: 0.379 / 0.518 / 0.872; 14: 0.370 / 0.483 / 1.000; 15: 0.371 / 0.475 / 1.000
- 7d: 1: 0.386 / 0.534 / 0.898; 2: 0.376 / 0.508 / 0.903; 3: 0.374 / 0.501 / 0.899; 4: 0.372 / 0.498 / 0.898; 5: 0.374 / 0.500 / 0.891; 6: 0.374 / 0.501 / 0.863; 7: 0.373 / 0.504 / 0.913; 8: 0.372 / 0.504 / 0.895; 9: 0.372 / 0.508 / 0.877; 10: 0.372 / 0.503 / 0.896; 11: 0.373 / 0.511 / 0.898; 12: 0.371 / 0.502 / 0.894; 13: 0.373 / 0.507 / 0.896; 14: 0.368 / 0.490 / 0.887; 15: 0.371 / 0.501 / 0.886
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.496 / 0.900; 3: 0.372 / 0.506 / 0.900; 4: 0.369 / 0.499 / 0.900; 5: 0.371 / 0.503 / 0.899; 6: 0.368 / 0.497 / 0.892; 7: 0.369 / 0.504 / 0.900; 8: 0.369 / 0.506 / 0.900; 9: 0.368 / 0.504 / 0.892; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.506 / 0.899; 12: 0.367 / 0.503 / 0.899; 13: 0.367 / 0.503 / 0.899; 14: 0.366 / 0.501 / 0.897; 15: 0.366 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.112 (body 0.066, range 0.159); 'price stays where it was' would score 0.147; colour right 0.467; typical miss of the close 36.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.102 (body 0.064, range 0.140); 'price stays where it was' would score 0.113; colour right 0.506; typical miss of the close 18.3 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.123 (body 0.075, range 0.171); 'price stays where it was' would score 0.137; colour right 0.501; typical miss of the close 15.0 bp; chain ended on the right side 0.427 of 96 chains; n=1440
- 7d: match 0.125 (body 0.080, range 0.169); 'price stays where it was' would score 0.135; colour right 0.505; typical miss of the close 12.8 bp; chain ended on the right side 0.491 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.136; colour right 0.504; typical miss of the close 14.5 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.198 / 8.9; 3: 0.163 / 11.1; 4: 0.131 / 11.9; 5: 0.118 / 12.7; 6: 0.121 / 14.4; 7: 0.112 / 14.7; 8: 0.100 / 16.6; 9: 0.089 / 17.1; 10: 0.080 / 18.1; 11: 0.084 / 18.2; 12: 0.080 / 18.7; 13: 0.076 / 19.0; 14: 0.072 / 19.9; 15: 0.065 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 196536, probability skill vs chance 0.2389, widened contest next: False
  - now: threshold 0.8496, hit rate recent 0.9094 / long run 0.9353
    - 6h: 14 calls (57 a day), hit rate 0.857, chance 0.303, naive rule 0.542, lift 2.83x
    - 24h: 63 calls (63 a day), hit rate 0.905, chance 0.315, naive rule 0.550, lift 2.88x
    - 7d: 476 calls (68 a day), hit rate 0.945, chance 0.301, naive rule 0.514, lift 3.14x
    - 30d: 1934 calls (64 a day), hit rate 0.935, chance 0.300, naive rule 0.517, lift 3.12x
  - next: threshold 0.5682, hit rate recent 0.673 / long run 0.6185
    - 6h: 26 calls (105 a day), hit rate 0.731, chance 0.303, lift 2.41x
    - 24h: 92 calls (92 a day), hit rate 0.674, chance 0.315, lift 2.14x
    - 7d: 695 calls (99 a day), hit rate 0.612, chance 0.301, lift 2.03x
    - 30d: 3268 calls (109 a day), hit rate 0.612, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.512; 0.35: 533, 0.536; 0.40: 505, 0.560; 0.45: 454, 0.607; 0.50: 397, 0.662; 0.55: 347, 0.713; 0.60: 298, 0.761; 0.65: 245, 0.797; 0.70: 193, 0.834; 0.75: 147, 0.872; 0.80: 100, 0.906; 0.85: 43, 0.949; 0.90: 1, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 596, 0.439; 0.35: 499, 0.482; 0.40: 403, 0.519; 0.45: 319, 0.552; 0.50: 227, 0.577; 0.55: 105, 0.608; 0.60: 22, 0.617; 0.65: 2, 0.693
- **K=5**: model 1797033600, labels learned 196534, probability skill vs chance 0.2274, widened contest next: False
  - now: threshold 0.7007, hit rate recent 0.8721 / long run 0.8382
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.178, naive rule 0.432, lift 4.48x
    - 24h: 53 calls (53 a day), hit rate 0.849, chance 0.195, naive rule 0.453, lift 4.35x
    - 7d: 395 calls (56 a day), hit rate 0.876, chance 0.192, naive rule 0.429, lift 4.55x
    - 30d: 1710 calls (57 a day), hit rate 0.829, chance 0.192, naive rule 0.429, lift 4.33x
  - next: threshold 0.4405, hit rate recent 0.5129 / long run 0.4911
    - 6h: 24 calls (98 a day), hit rate 0.583, chance 0.178, lift 3.27x
    - 24h: 98 calls (98 a day), hit rate 0.490, chance 0.195, lift 2.51x
    - 7d: 629 calls (90 a day), hit rate 0.482, chance 0.192, lift 2.50x
    - 30d: 2099 calls (70 a day), hit rate 0.486, chance 0.192, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.432; 0.35: 379, 0.471; 0.40: 311, 0.535; 0.45: 250, 0.598; 0.50: 192, 0.653; 0.55: 148, 0.699; 0.60: 116, 0.739; 0.65: 88, 0.779; 0.70: 56, 0.833; 0.75: 24, 0.864; 0.80: 2, 0.904
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 340, 0.401; 0.35: 256, 0.434; 0.40: 163, 0.467; 0.45: 68, 0.492; 0.50: 17, 0.531; 0.55: 3, 0.495; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 196531, probability skill vs chance 0.2188, widened contest next: False
  - now: threshold 0.5917, hit rate recent 0.7825 / long run 0.7189
    - 6h: 12 calls (49 a day), hit rate 0.750, chance 0.119, naive rule 0.364, lift 6.33x
    - 24h: 45 calls (45 a day), hit rate 0.778, chance 0.128, naive rule 0.386, lift 6.06x
    - 7d: 364 calls (52 a day), hit rate 0.739, chance 0.124, naive rule 0.361, lift 5.96x
    - 30d: 1670 calls (56 a day), hit rate 0.707, chance 0.125, naive rule 0.364, lift 5.67x
  - next: threshold 0.3745, hit rate recent 0.4232 / long run 0.399
    - 6h: 15 calls (62 a day), hit rate 0.467, chance 0.119, lift 3.94x
    - 24h: 50 calls (50 a day), hit rate 0.400, chance 0.128, lift 3.12x
    - 7d: 524 calls (75 a day), hit rate 0.389, chance 0.124, lift 3.14x
    - 30d: 2244 calls (75 a day), hit rate 0.402, chance 0.125, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 226, 0.467; 0.40: 172, 0.531; 0.45: 124, 0.583; 0.50: 92, 0.630; 0.55: 72, 0.672; 0.60: 50, 0.723; 0.65: 29, 0.766; 0.70: 12, 0.781; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 96, 0.395; 0.40: 39, 0.416; 0.45: 11, 0.486; 0.50: 2, 0.542; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 196526, probability skill vs chance 0.1967, widened contest next: False
  - now: threshold 0.4834, hit rate recent 0.6356 / long run 0.5916
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.074, naive rule 0.274, lift 8.12x
    - 24h: 41 calls (41 a day), hit rate 0.659, chance 0.083, naive rule 0.331, lift 7.92x
    - 7d: 340 calls (49 a day), hit rate 0.635, chance 0.081, naive rule 0.312, lift 7.82x
    - 30d: 1551 calls (52 a day), hit rate 0.583, chance 0.081, naive rule 0.312, lift 7.25x
  - next: threshold 0.2931, hit rate recent 0.3371 / long run 0.3132
    - 6h: 14 calls (58 a day), hit rate 0.286, chance 0.074, lift 3.87x
    - 24h: 45 calls (45 a day), hit rate 0.333, chance 0.083, lift 4.01x
    - 7d: 337 calls (48 a day), hit rate 0.315, chance 0.081, lift 3.87x
    - 30d: 1765 calls (59 a day), hit rate 0.320, chance 0.081, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.401; 0.35: 116, 0.464; 0.40: 81, 0.522; 0.45: 59, 0.563; 0.50: 41, 0.600; 0.55: 26, 0.634; 0.60: 11, 0.641; 0.65: 2, 0.579
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.369; 0.40: 4, 0.382; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 58.532 | 6.57% | 0.883 | 0.450 | 0.250 | 0.567 | 0.299 |
| 6h | 29.548 | 2.91% | 0.881 | 0.492 | 0.249 | 0.545 | 0.518 |
| 24h | 24.374 | 2.51% | 0.897 | 0.500 | 0.250 | 0.514 | 0.530 |
| 7d | 20.310 | 2.38% | 0.900 | 0.500 | 0.250 | 0.517 | 0.560 |
| 30d | 25.111 | 3.97% | 0.900 | 0.500 | 0.250 | 0.514 | 0.704 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 62.651 | 58.883 | 57.532 | 58.452 | 59.838 | 59.061 | 59.208 | 57.758 | 58.117 | 58.532 |
| 6h | 30.432 | 29.809 | 29.525 | 29.671 | 30.357 | 29.826 | 29.648 | 29.392 | 29.475 | 29.548 |
| 24h | 25.000 | 24.527 | 24.554 | 24.435 | 25.015 | 24.686 | 24.377 | 24.241 | 24.315 | 24.374 |
| 7d | 20.807 | 20.500 | 20.510 | 20.323 | 20.823 | 20.729 | 20.308 | 20.262 | 20.274 | 20.310 |
| 30d | 26.149 | 25.382 | 25.330 | 25.143 | 25.714 | 25.620 | 25.097 | 25.054 | 25.069 | 25.111 |

## Next candle

- candle starting 2026-12-17 15:42 UTC, last close 1460.58
- P(up) 0.4906, return quantiles (bp): {'05': -20.438, '10': -14.994, '25': -9.5, '40': -4.634, '50': -0.305, '60': 3.131, '75': 8.421, '90': 17.804, '95': 26.522}
- changepoint probability 0.0552, regime age 36.7 min
- agent weights: empirical 0.006, ewma 0.080, garch 0.121, har 0.143, bocpd 0.007, hmm 0.049, online_qr 0.168, lgbm 0.426

## Learning log

- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- HMM volatility states (sd, bp per minute): [4.63, 8.33, 23.37], current probabilities: [0.042, 0.718, 0.24]
- live generator: {'versions': 60, 'latest_effective': '2026-12-17 15:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.497, 'l_abs': 0.715, 'l_hi': 0.756, 'l_lo': 0.727, 'b05': 0.753, 'b25': 0.653, 'b75': 0.674, 'b95': 0.762}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5]], 'cone_width': [1.397, 1.648, 2.065, 8.489, 3077.521, 3.939, 4.663, 3231.211, 4.736, 5.959, 9.12, 6.504, 38.534, 68.582]}
- calibration offsets (in sigma): {'05': 0.1205, '10': 0.081, '25': 0.0125, '40': -0.016, '50': 0.025, '60': 0.046, '75': 0.0275, '90': 0.029, '95': 0.0995}
