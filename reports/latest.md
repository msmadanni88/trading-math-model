# ETH-USD 60s candle generator - report

- generated: 2026-12-17 20:00 UTC
- last closed candle: 2026-12-17 20:00 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.500 (672) [0.478, 0.521] | 0.503 (2877) [0.491, 0.516] | 0.511 (10166) [0.503, 0.521] | 0.511 (7194) [0.501, 0.522] | 0.500 (80) | 0.500 | flat +0.005 (noise 0.027) |
| colour_clear | 0.548 (821) | 0.548 (5550) [0.541, 0.556] | 0.547 (23474) [0.541, 0.552] | 0.530 (83272) [0.526, 0.535] | 0.544 (59034) [0.541, 0.548] | 0.568 (607) | 0.500 | flat +0.015 (noise 0.009) |
| colour_confident | 0.585 (123) | 0.597 (966) [0.568, 0.633] | 0.574 (4526) [0.562, 0.585] | 0.582 (10915) [0.573, 0.589] | 0.582 (10915) [0.573, 0.589] | 0.647 (133) | 0.500 | flat +0.046 (noise 0.027) |
| colour_next | 0.525 (1434) | 0.530 (10042) [0.525, 0.536] | 0.532 (43043) [0.528, 0.536] | 0.522 (151652) [0.519, 0.525] | 0.531 (107303) [0.528, 0.533] | 0.549 (1193) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.500 (20076) | 0.503 (140588) [0.500, 0.506] | 0.503 (602602) [0.501, 0.504] | 0.501 (2123128) [0.501, 0.502] | 0.502 (1502242) [0.501, 0.503] | 0.498 (16702) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.540 (37) | 0.623 (284) [0.581, 0.669] | 0.599 (1243) [0.574, 0.622] | 0.613 (2923) [0.598, 0.627] | 0.613 (2923) [0.598, 0.627] | 0.619 (42) | 0.500 | flat +0.028 (noise 0.048) |
| reversal_k13_next | 0.333 (42) | 0.328 (348) [0.300, 0.357] | 0.316 (1778) [0.297, 0.335] | 0.316 (6774) [0.307, 0.324] | 0.323 (4669) [0.313, 0.333] | 0.325 (40) | 0.078 | flat +0.058 (noise 0.033) |
| reversal_k13_now | 0.592 (49) | 0.635 (345) [0.612, 0.661] | 0.579 (1563) [0.556, 0.603] | 0.576 (5460) [0.565, 0.587] | 0.575 (3988) [0.561, 0.589] | 0.625 (32) | 0.078 | up +0.132 (noise 0.037) |
| reversal_k3_next | 0.636 (99) | 0.614 (734) [0.594, 0.634] | 0.611 (3271) [0.597, 0.625] | 0.597 (9617) [0.589, 0.604] | 0.600 (7177) [0.591, 0.609] | 0.639 (72) | 0.295 | flat +0.005 (noise 0.025) |
| reversal_k3_now | 0.942 (69) | 0.954 (499) [0.942, 0.966] | 0.937 (1925) [0.927, 0.946] | 0.935 (6281) [0.931, 0.941] | 0.933 (4518) [0.927, 0.939] | 0.875 (40) | 0.295 | up +0.042 (noise 0.016) |
| reversal_k5_next | 0.529 (87) | 0.491 (621) [0.460, 0.521] | 0.484 (2070) [0.465, 0.503] | 0.486 (7855) [0.476, 0.496] | 0.483 (5865) [0.472, 0.495] | 0.476 (82) | 0.188 | flat +0.029 (noise 0.031) |
| reversal_k5_now | 0.904 (52) | 0.875 (416) [0.857, 0.895] | 0.828 (1718) [0.812, 0.843] | 0.820 (5839) [0.811, 0.829] | 0.813 (4228) [0.803, 0.824] | 0.816 (38) | 0.188 | up +0.089 (noise 0.027) |
| reversal_k8_next | 0.411 (56) | 0.399 (546) [0.369, 0.427] | 0.401 (2266) [0.383, 0.418] | 0.398 (8154) [0.389, 0.407] | 0.399 (6048) [0.389, 0.409] | 0.465 (43) | 0.122 | flat +0.032 (noise 0.030) |
| reversal_k8_now | 0.808 (47) | 0.736 (375) [0.706, 0.764] | 0.703 (1682) [0.686, 0.721] | 0.698 (5644) [0.687, 0.709] | 0.692 (4057) [0.680, 0.705] | 0.774 (31) | 0.122 | flat +0.053 (noise 0.033) |
| overall | 0.505 (22107) | 0.508 (155186) [0.505, 0.511] | 0.507 (664795) [0.506, 0.508] | 0.505 (2340570) [0.504, 0.506] | 0.506 (1657289) [0.505, 0.507] | 0.504 (18353) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07714, 0.1148] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5339, 'levels': [{'threshold': 0.07714, 'calls_per_day': 145.8, 'win_rate': 0.6029}, {'threshold': 0.1148, 'calls_per_day': 37.4, 'win_rate': 0.616}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43038, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15280 | 0.378 | 0.531 (15196) | 0.569 (2102) | 0.772 (2592) |
| volatility: normal | 15280 | 0.385 | 0.532 (15229) | 0.586 (1609) | 0.776 (2368) |
| volatility: wild | 15280 | 0.391 | 0.534 (15243) | 0.572 (1186) | 0.760 (2281) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.568 (1707) | 0.780 (2342) |
| session: Europe 08-13 | 9600 | 0.384 | 0.538 (9561) | 0.594 (1085) | 0.776 (1536) |
| session: US 13-21 | 15300 | 0.390 | 0.534 (15249) | 0.590 (1460) | 0.748 (2499) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5556) | 0.529 (645) | 0.790 (864) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.375 | 0.371 | 0.298 | 0.298 | 0.533 | 0.269 | 0.481 | 1.435 |
| 6h | 360 | 0.384 | 0.383 | 0.305 | 0.349 | 0.532 | 0.273 | 0.495 | 1.355 |
| 24h | 1440 | 0.388 | 0.384 | 0.297 | 0.342 | 0.541 | 0.278 | 0.499 | 1.267 |
| 7d | 10080 | 0.386 | 0.380 | 0.299 | 0.338 | 0.533 | 0.267 | 0.505 | 1.266 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.334 | 0.533 | 0.267 | 0.503 | 1.219 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.375 / 0.533 / 0.917; 2: 0.345 / 0.467 / 0.933; 3: 0.353 / 0.450 / 0.933; 4: 0.333 / 0.383 / 0.933; 5: 0.361 / 0.483 / 1.000; 6: 0.403 / 0.650 / 1.000; 7: 0.360 / 0.517 / 0.950; 8: 0.381 / 0.550 / 0.967; 9: 0.361 / 0.500 / 1.000; 10: 0.379 / 0.583 / 0.983; 11: 0.358 / 0.517 / 1.000; 12: 0.380 / 0.567 / 1.000; 13: 0.367 / 0.517 / 1.000; 14: 0.336 / 0.433 / 1.000; 15: 0.329 / 0.417 / 1.000
- 6h: 1: 0.384 / 0.532 / 0.911; 2: 0.375 / 0.526 / 0.919; 3: 0.369 / 0.499 / 0.917; 4: 0.370 / 0.518 / 0.908; 5: 0.368 / 0.490 / 1.000; 6: 0.371 / 0.532 / 1.000; 7: 0.355 / 0.471 / 0.906; 8: 0.369 / 0.490 / 0.906; 9: 0.367 / 0.493 / 1.000; 10: 0.369 / 0.521 / 0.906; 11: 0.361 / 0.496 / 0.900; 12: 0.357 / 0.474 / 0.978; 13: 0.372 / 0.549 / 0.925; 14: 0.357 / 0.487 / 1.000; 15: 0.350 / 0.460 / 1.000
- 24h: 1: 0.388 / 0.541 / 0.900; 2: 0.381 / 0.528 / 0.962; 3: 0.367 / 0.471 / 0.907; 4: 0.363 / 0.473 / 0.915; 5: 0.378 / 0.516 / 1.000; 6: 0.370 / 0.500 / 1.000; 7: 0.366 / 0.490 / 0.908; 8: 0.373 / 0.510 / 0.910; 9: 0.371 / 0.490 / 1.000; 10: 0.368 / 0.495 / 0.944; 11: 0.368 / 0.491 / 0.896; 12: 0.374 / 0.504 / 0.994; 13: 0.376 / 0.526 / 0.892; 14: 0.366 / 0.487 / 1.000; 15: 0.363 / 0.478 / 1.000
- 7d: 1: 0.386 / 0.533 / 0.899; 2: 0.375 / 0.509 / 0.901; 3: 0.373 / 0.500 / 0.897; 4: 0.372 / 0.499 / 0.896; 5: 0.373 / 0.500 / 0.892; 6: 0.374 / 0.501 / 0.863; 7: 0.372 / 0.502 / 0.924; 8: 0.371 / 0.504 / 0.895; 9: 0.372 / 0.507 / 0.887; 10: 0.372 / 0.504 / 0.896; 11: 0.372 / 0.510 / 0.900; 12: 0.371 / 0.501 / 0.894; 13: 0.372 / 0.508 / 0.897; 14: 0.367 / 0.490 / 0.888; 15: 0.370 / 0.501 / 0.888
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.506 / 0.901; 4: 0.370 / 0.499 / 0.900; 5: 0.371 / 0.503 / 0.899; 6: 0.368 / 0.498 / 0.893; 7: 0.369 / 0.503 / 0.900; 8: 0.369 / 0.506 / 0.900; 9: 0.368 / 0.504 / 0.893; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.506 / 0.900; 12: 0.367 / 0.503 / 0.900; 13: 0.367 / 0.503 / 0.900; 14: 0.366 / 0.501 / 0.898; 15: 0.366 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.195 (body 0.128, range 0.261); 'price stays where it was' would score 0.134; colour right 0.517; typical miss of the close 8.0 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.154 (body 0.103, range 0.205); 'price stays where it was' would score 0.161; colour right 0.493; typical miss of the close 16.3 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.124 (body 0.078, range 0.170); 'price stays where it was' would score 0.134; colour right 0.497; typical miss of the close 14.3 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.125 (body 0.080, range 0.169); 'price stays where it was' would score 0.135; colour right 0.503; typical miss of the close 12.8 bp; chain ended on the right side 0.496 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.198 / 8.8; 3: 0.163 / 11.1; 4: 0.131 / 11.9; 5: 0.119 / 12.6; 6: 0.121 / 14.3; 7: 0.112 / 14.7; 8: 0.100 / 16.6; 9: 0.089 / 17.1; 10: 0.081 / 18.1; 11: 0.084 / 18.2; 12: 0.079 / 18.7; 13: 0.075 / 19.0; 14: 0.072 / 19.8; 15: 0.065 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 196794, probability skill vs chance 0.2329, widened contest next: False
  - now: threshold 0.8496, hit rate recent 0.9181 / long run 0.936
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.303, naive rule 0.490, lift 3.05x
    - 24h: 51 calls (51 a day), hit rate 0.902, chance 0.314, naive rule 0.539, lift 2.88x
    - 7d: 468 calls (67 a day), hit rate 0.949, chance 0.302, naive rule 0.514, lift 3.15x
    - 30d: 1932 calls (64 a day), hit rate 0.935, chance 0.300, naive rule 0.517, lift 3.12x
  - next: threshold 0.5673, hit rate recent 0.6573 / long run 0.6181
    - 6h: 20 calls (81 a day), hit rate 0.650, chance 0.303, lift 2.15x
    - 24h: 85 calls (85 a day), hit rate 0.671, chance 0.314, lift 2.14x
    - 7d: 685 calls (98 a day), hit rate 0.615, chance 0.302, lift 2.04x
    - 30d: 3268 calls (109 a day), hit rate 0.613, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.513; 0.35: 533, 0.536; 0.40: 505, 0.560; 0.45: 454, 0.607; 0.50: 397, 0.662; 0.55: 347, 0.714; 0.60: 298, 0.761; 0.65: 245, 0.797; 0.70: 193, 0.835; 0.75: 147, 0.872; 0.80: 100, 0.907; 0.85: 43, 0.949; 0.90: 1, 0.941
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 596, 0.439; 0.35: 499, 0.481; 0.40: 403, 0.519; 0.45: 318, 0.552; 0.50: 227, 0.576; 0.55: 106, 0.607; 0.60: 22, 0.620; 0.65: 2, 0.693
- **K=5**: model 1797033600, labels learned 196792, probability skill vs chance 0.2246, widened contest next: False
  - now: threshold 0.6995, hit rate recent 0.8677 / long run 0.8382
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.193, naive rule 0.427, lift 4.15x
    - 24h: 47 calls (47 a day), hit rate 0.851, chance 0.196, naive rule 0.455, lift 4.33x
    - 7d: 390 calls (56 a day), hit rate 0.874, chance 0.192, naive rule 0.429, lift 4.54x
    - 30d: 1708 calls (57 a day), hit rate 0.829, chance 0.192, naive rule 0.429, lift 4.33x
  - next: threshold 0.4402, hit rate recent 0.5104 / long run 0.4914
    - 6h: 20 calls (82 a day), hit rate 0.500, chance 0.193, lift 2.60x
    - 24h: 94 calls (94 a day), hit rate 0.500, chance 0.196, lift 2.55x
    - 7d: 631 calls (90 a day), hit rate 0.487, chance 0.192, lift 2.53x
    - 30d: 2095 calls (70 a day), hit rate 0.486, chance 0.192, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.432; 0.35: 380, 0.471; 0.40: 311, 0.535; 0.45: 250, 0.598; 0.50: 192, 0.653; 0.55: 148, 0.700; 0.60: 116, 0.739; 0.65: 87, 0.779; 0.70: 56, 0.834; 0.75: 24, 0.863; 0.80: 2, 0.904
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 340, 0.400; 0.35: 256, 0.433; 0.40: 163, 0.467; 0.45: 68, 0.493; 0.50: 17, 0.535; 0.55: 3, 0.505; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 196789, probability skill vs chance 0.2168, widened contest next: False
  - now: threshold 0.5901, hit rate recent 0.7808 / long run 0.7191
    - 6h: 9 calls (37 a day), hit rate 0.778, chance 0.117, naive rule 0.362, lift 6.64x
    - 24h: 37 calls (37 a day), hit rate 0.811, chance 0.128, naive rule 0.392, lift 6.34x
    - 7d: 358 calls (51 a day), hit rate 0.735, chance 0.124, naive rule 0.362, lift 5.92x
    - 30d: 1664 calls (55 a day), hit rate 0.707, chance 0.125, naive rule 0.364, lift 5.68x
  - next: threshold 0.374, hit rate recent 0.4487 / long run 0.402
    - 6h: 11 calls (45 a day), hit rate 0.636, chance 0.117, lift 5.43x
    - 24h: 49 calls (49 a day), hit rate 0.449, chance 0.128, lift 3.51x
    - 7d: 521 calls (75 a day), hit rate 0.395, chance 0.124, lift 3.18x
    - 30d: 2234 calls (74 a day), hit rate 0.403, chance 0.125, lift 3.24x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.410; 0.35: 226, 0.467; 0.40: 171, 0.531; 0.45: 124, 0.584; 0.50: 92, 0.631; 0.55: 71, 0.672; 0.60: 49, 0.723; 0.65: 29, 0.765; 0.70: 12, 0.781; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 96, 0.396; 0.40: 38, 0.417; 0.45: 11, 0.489; 0.50: 2, 0.552; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 196784, probability skill vs chance 0.1988, widened contest next: False
  - now: threshold 0.4823, hit rate recent 0.6232 / long run 0.5907
    - 6h: 10 calls (42 a day), hit rate 0.500, chance 0.084, naive rule 0.326, lift 5.95x
    - 24h: 38 calls (38 a day), hit rate 0.684, chance 0.085, naive rule 0.347, lift 8.06x
    - 7d: 339 calls (49 a day), hit rate 0.628, chance 0.081, naive rule 0.312, lift 7.72x
    - 30d: 1547 calls (52 a day), hit rate 0.584, chance 0.081, naive rule 0.312, lift 7.25x
  - next: threshold 0.3063, hit rate recent 0.3259 / long run 0.3124
    - 6h: 10 calls (42 a day), hit rate 0.300, chance 0.084, lift 3.57x
    - 24h: 44 calls (44 a day), hit rate 0.341, chance 0.085, lift 4.01x
    - 7d: 333 calls (48 a day), hit rate 0.315, chance 0.081, lift 3.87x
    - 30d: 1754 calls (58 a day), hit rate 0.320, chance 0.081, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.402; 0.35: 116, 0.465; 0.40: 80, 0.523; 0.45: 59, 0.563; 0.50: 41, 0.599; 0.55: 26, 0.631; 0.60: 11, 0.641; 0.65: 2, 0.579
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.368; 0.40: 5, 0.380; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.700 | 0.41% | 0.933 | 0.650 | 0.252 | 0.483 | 0.094 |
| 6h | 31.401 | 3.03% | 0.903 | 0.503 | 0.250 | 0.515 | 0.494 |
| 24h | 23.412 | 2.32% | 0.897 | 0.507 | 0.250 | 0.520 | 0.504 |
| 7d | 20.387 | 2.42% | 0.900 | 0.501 | 0.250 | 0.517 | 0.560 |
| 30d | 25.070 | 3.93% | 0.900 | 0.500 | 0.250 | 0.514 | 0.703 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.769 | 16.593 | 16.793 | 16.988 | 16.898 | 16.770 | 16.933 | 16.651 | 16.723 | 16.700 |
| 6h | 32.381 | 31.806 | 31.226 | 31.459 | 32.087 | 31.566 | 31.631 | 31.234 | 31.279 | 31.401 |
| 24h | 23.969 | 23.661 | 23.604 | 23.485 | 24.102 | 23.634 | 23.484 | 23.349 | 23.386 | 23.412 |
| 7d | 20.893 | 20.589 | 20.587 | 20.401 | 20.907 | 20.806 | 20.389 | 20.336 | 20.350 | 20.387 |
| 30d | 26.096 | 25.342 | 25.288 | 25.102 | 25.674 | 25.578 | 25.056 | 25.012 | 25.027 | 25.070 |

## Next candle

- candle starting 2026-12-17 20:00 UTC, last close 1487.19
- P(up) 0.4926, return quantiles (bp): {'05': -14.425, '10': -10.713, '25': -5.186, '40': -2.096, '50': -0.158, '60': 2.016, '75': 4.765, '90': 9.63, '95': 14.539}
- changepoint probability 0.0337, regime age 72.0 min
- agent weights: empirical 0.011, ewma 0.057, garch 0.160, har 0.161, bocpd 0.010, hmm 0.075, online_qr 0.141, lgbm 0.386

## Learning log

- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- HMM volatility states (sd, bp per minute): [4.63, 8.33, 23.37], current probabilities: [0.798, 0.198, 0.004]
- live generator: {'versions': 60, 'latest_effective': '2026-12-17 20:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.44, 'l_abs': 0.714, 'l_hi': 0.751, 'l_lo': 0.731, 'b05': 0.741, 'b25': 0.638, 'b75': 0.697, 'b95': 0.753}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5]], 'cone_width': [1.244, 1.527, 1.876, 5.067, 1836.983, 2.93, 3.267, 1928.721, 3.385, 4.011, 5.554, 4.206, 23.001, 40.937]}
- calibration offsets (in sigma): {'05': 0.1095, '10': 0.059, '25': 0.0675, '40': 0.016, '50': 0.005, '60': 0.044, '75': -0.0075, '90': -0.039, '95': 0.0605}
