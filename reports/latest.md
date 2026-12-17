# ETH-USD 60s candle generator - report

- generated: 2026-12-17 23:31 UTC
- last closed candle: 2026-12-17 23:31 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.531 (96) | 0.500 (672) [0.478, 0.521] | 0.503 (2877) [0.491, 0.516] | 0.511 (10166) [0.503, 0.521] | 0.511 (7194) [0.501, 0.522] | 0.489 (94) | 0.500 | flat +0.005 (noise 0.027) |
| colour_clear | 0.548 (821) | 0.548 (5550) [0.541, 0.556] | 0.547 (23474) [0.541, 0.552] | 0.530 (83272) [0.526, 0.535] | 0.544 (59034) [0.541, 0.548] | 0.560 (732) | 0.500 | flat +0.015 (noise 0.009) |
| colour_confident | 0.585 (123) | 0.597 (966) [0.568, 0.633] | 0.574 (4526) [0.562, 0.585] | 0.582 (10915) [0.573, 0.589] | 0.582 (10915) [0.573, 0.589] | 0.596 (166) | 0.500 | flat +0.046 (noise 0.027) |
| colour_next | 0.525 (1434) | 0.530 (10042) [0.525, 0.536] | 0.532 (43043) [0.528, 0.536] | 0.522 (151652) [0.519, 0.525] | 0.531 (107303) [0.528, 0.533] | 0.544 (1403) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.500 (20076) | 0.503 (140588) [0.500, 0.506] | 0.503 (602602) [0.501, 0.504] | 0.501 (2123128) [0.501, 0.502] | 0.502 (1502242) [0.501, 0.503] | 0.498 (19642) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.540 (37) | 0.623 (284) [0.581, 0.669] | 0.599 (1243) [0.574, 0.622] | 0.613 (2923) [0.598, 0.627] | 0.613 (2923) [0.598, 0.627] | 0.569 (51) | 0.500 | flat +0.028 (noise 0.048) |
| reversal_k13_next | 0.333 (42) | 0.328 (348) [0.300, 0.357] | 0.316 (1778) [0.297, 0.335] | 0.316 (6774) [0.307, 0.324] | 0.323 (4669) [0.313, 0.333] | 0.327 (52) | 0.078 | flat +0.058 (noise 0.033) |
| reversal_k13_now | 0.592 (49) | 0.635 (345) [0.612, 0.661] | 0.579 (1563) [0.556, 0.603] | 0.576 (5460) [0.565, 0.587] | 0.575 (3988) [0.561, 0.589] | 0.615 (39) | 0.078 | up +0.132 (noise 0.037) |
| reversal_k3_next | 0.636 (99) | 0.614 (734) [0.594, 0.634] | 0.611 (3271) [0.597, 0.625] | 0.597 (9617) [0.589, 0.604] | 0.600 (7177) [0.591, 0.609] | 0.622 (90) | 0.295 | flat +0.005 (noise 0.025) |
| reversal_k3_now | 0.942 (69) | 0.954 (499) [0.942, 0.966] | 0.937 (1925) [0.927, 0.946] | 0.935 (6281) [0.931, 0.941] | 0.933 (4518) [0.927, 0.939] | 0.878 (49) | 0.295 | up +0.042 (noise 0.016) |
| reversal_k5_next | 0.529 (87) | 0.491 (621) [0.460, 0.521] | 0.484 (2070) [0.465, 0.503] | 0.486 (7855) [0.476, 0.496] | 0.483 (5865) [0.472, 0.495] | 0.460 (100) | 0.188 | flat +0.029 (noise 0.031) |
| reversal_k5_now | 0.904 (52) | 0.875 (416) [0.857, 0.895] | 0.828 (1718) [0.812, 0.843] | 0.820 (5839) [0.811, 0.829] | 0.813 (4228) [0.803, 0.824] | 0.796 (49) | 0.188 | up +0.089 (noise 0.027) |
| reversal_k8_next | 0.411 (56) | 0.399 (546) [0.369, 0.427] | 0.401 (2266) [0.383, 0.418] | 0.398 (8154) [0.389, 0.407] | 0.399 (6048) [0.389, 0.409] | 0.436 (55) | 0.122 | flat +0.032 (noise 0.030) |
| reversal_k8_now | 0.808 (47) | 0.736 (375) [0.706, 0.764] | 0.703 (1682) [0.686, 0.721] | 0.698 (5644) [0.687, 0.709] | 0.692 (4057) [0.680, 0.705] | 0.757 (37) | 0.122 | flat +0.053 (noise 0.033) |
| overall | 0.505 (22107) | 0.508 (155186) [0.505, 0.511] | 0.507 (664795) [0.506, 0.508] | 0.505 (2340570) [0.504, 0.506] | 0.506 (1657289) [0.505, 0.507] | 0.503 (21610) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07714, 0.1148] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5339, 'levels': [{'threshold': 0.07714, 'calls_per_day': 145.8, 'win_rate': 0.6029}, {'threshold': 0.1148, 'calls_per_day': 37.4, 'win_rate': 0.616}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43038, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15351 | 0.378 | 0.531 (15267) | 0.567 (2120) | 0.772 (2601) |
| volatility: normal | 15350 | 0.385 | 0.532 (15299) | 0.584 (1621) | 0.775 (2369) |
| volatility: wild | 15350 | 0.391 | 0.534 (15312) | 0.572 (1189) | 0.761 (2304) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.568 (1707) | 0.780 (2342) |
| session: Europe 08-13 | 9600 | 0.384 | 0.538 (9561) | 0.594 (1085) | 0.776 (1536) |
| session: US 13-21 | 15360 | 0.390 | 0.535 (15308) | 0.590 (1466) | 0.747 (2516) |
| session: late 21-24 | 5731 | 0.376 | 0.525 (5707) | 0.522 (672) | 0.792 (880) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.367 | 0.390 | 0.270 | 0.270 | 0.450 | 0.241 | 0.492 | 1.233 |
| 6h | 360 | 0.378 | 0.373 | 0.285 | 0.333 | 0.517 | 0.257 | 0.498 | 1.300 |
| 24h | 1440 | 0.388 | 0.381 | 0.291 | 0.333 | 0.542 | 0.278 | 0.498 | 1.258 |
| 7d | 10080 | 0.386 | 0.380 | 0.299 | 0.338 | 0.533 | 0.267 | 0.505 | 1.261 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.334 | 0.533 | 0.267 | 0.503 | 1.217 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.367 / 0.450 / 0.933; 2: 0.388 / 0.617 / 0.883; 3: 0.363 / 0.367 / 0.883; 4: 0.379 / 0.567 / 0.900; 5: 0.374 / 0.500 / 1.000; 6: 0.399 / 0.617 / 1.000; 7: 0.384 / 0.567 / 0.850; 8: 0.356 / 0.417 / 0.867; 9: 0.390 / 0.567 / 1.000; 10: 0.369 / 0.467 / 0.733; 11: 0.389 / 0.567 / 0.817; 12: 0.387 / 0.550 / 0.983; 13: 0.352 / 0.517 / 0.733; 14: 0.353 / 0.483 / 1.000; 15: 0.373 / 0.550 / 1.000
- 6h: 1: 0.378 / 0.517 / 0.900; 2: 0.375 / 0.528 / 0.886; 3: 0.369 / 0.469 / 0.894; 4: 0.364 / 0.472 / 0.919; 5: 0.365 / 0.469 / 0.989; 6: 0.383 / 0.536 / 1.000; 7: 0.373 / 0.522 / 0.936; 8: 0.365 / 0.483 / 0.947; 9: 0.377 / 0.517 / 1.000; 10: 0.376 / 0.520 / 0.919; 11: 0.376 / 0.508 / 0.939; 12: 0.373 / 0.506 / 0.964; 13: 0.375 / 0.531 / 0.922; 14: 0.365 / 0.494 / 1.000; 15: 0.368 / 0.492 / 1.000
- 24h: 1: 0.388 / 0.542 / 0.897; 2: 0.379 / 0.531 / 0.940; 3: 0.369 / 0.473 / 0.910; 4: 0.362 / 0.476 / 0.905; 5: 0.376 / 0.507 / 0.997; 6: 0.371 / 0.509 / 1.000; 7: 0.367 / 0.498 / 0.919; 8: 0.369 / 0.507 / 0.924; 9: 0.370 / 0.490 / 1.000; 10: 0.369 / 0.498 / 0.924; 11: 0.368 / 0.496 / 0.894; 12: 0.373 / 0.505 / 0.985; 13: 0.373 / 0.525 / 0.884; 14: 0.364 / 0.488 / 1.000; 15: 0.363 / 0.477 / 1.000
- 7d: 1: 0.386 / 0.533 / 0.898; 2: 0.376 / 0.511 / 0.900; 3: 0.373 / 0.499 / 0.901; 4: 0.372 / 0.500 / 0.903; 5: 0.373 / 0.499 / 0.899; 6: 0.374 / 0.501 / 0.871; 7: 0.372 / 0.502 / 0.924; 8: 0.371 / 0.504 / 0.901; 9: 0.372 / 0.507 / 0.888; 10: 0.372 / 0.505 / 0.900; 11: 0.372 / 0.510 / 0.899; 12: 0.371 / 0.502 / 0.900; 13: 0.372 / 0.508 / 0.900; 14: 0.367 / 0.490 / 0.894; 15: 0.370 / 0.501 / 0.891
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.506 / 0.901; 4: 0.370 / 0.499 / 0.901; 5: 0.371 / 0.503 / 0.900; 6: 0.368 / 0.498 / 0.894; 7: 0.369 / 0.503 / 0.900; 8: 0.369 / 0.506 / 0.900; 9: 0.368 / 0.504 / 0.893; 10: 0.368 / 0.505 / 0.900; 11: 0.368 / 0.506 / 0.900; 12: 0.367 / 0.503 / 0.900; 13: 0.367 / 0.503 / 0.900; 14: 0.366 / 0.501 / 0.898; 15: 0.366 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.065 (body 0.022, range 0.108); 'price stays where it was' would score 0.083; colour right 0.367; typical miss of the close 20.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.142 (body 0.096, range 0.189); 'price stays where it was' would score 0.135; colour right 0.464; typical miss of the close 12.6 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.119 (body 0.076, range 0.162); 'price stays where it was' would score 0.127; colour right 0.483; typical miss of the close 14.7 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.134; colour right 0.502; typical miss of the close 12.8 bp; chain ended on the right side 0.491 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.169); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.4 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.8; 2: 0.198 / 8.8; 3: 0.164 / 11.1; 4: 0.131 / 11.9; 5: 0.118 / 12.7; 6: 0.121 / 14.3; 7: 0.112 / 14.7; 8: 0.100 / 16.5; 9: 0.089 / 17.0; 10: 0.081 / 18.1; 11: 0.084 / 18.2; 12: 0.079 / 18.7; 13: 0.075 / 19.0; 14: 0.072 / 19.8; 15: 0.065 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 197005, probability skill vs chance 0.2296, widened contest next: False
  - now: threshold 0.8496, hit rate recent 0.914 / long run 0.9353
    - 6h: 12 calls (49 a day), hit rate 0.917, chance 0.272, naive rule 0.429, lift 3.37x
    - 24h: 49 calls (49 a day), hit rate 0.878, chance 0.306, naive rule 0.523, lift 2.87x
    - 7d: 460 calls (66 a day), hit rate 0.946, chance 0.301, naive rule 0.512, lift 3.14x
    - 30d: 1932 calls (64 a day), hit rate 0.935, chance 0.300, naive rule 0.517, lift 3.11x
  - next: threshold 0.5673, hit rate recent 0.6298 / long run 0.6162
    - 6h: 26 calls (105 a day), hit rate 0.577, chance 0.272, lift 2.12x
    - 24h: 91 calls (91 a day), hit rate 0.626, chance 0.306, lift 2.05x
    - 7d: 684 calls (98 a day), hit rate 0.611, chance 0.301, lift 2.03x
    - 30d: 3280 calls (109 a day), hit rate 0.613, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 561, 0.513; 0.35: 533, 0.536; 0.40: 505, 0.560; 0.45: 454, 0.607; 0.50: 397, 0.662; 0.55: 348, 0.714; 0.60: 298, 0.760; 0.65: 245, 0.796; 0.70: 193, 0.834; 0.75: 147, 0.872; 0.80: 100, 0.907; 0.85: 43, 0.949; 0.90: 1, 0.914
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 596, 0.439; 0.35: 499, 0.481; 0.40: 403, 0.518; 0.45: 319, 0.551; 0.50: 227, 0.576; 0.55: 106, 0.608; 0.60: 22, 0.618; 0.65: 3, 0.675
- **K=5**: model 1797033600, labels learned 197003, probability skill vs chance 0.2186, widened contest next: False
  - now: threshold 0.6995, hit rate recent 0.8451 / long run 0.8362
    - 6h: 14 calls (57 a day), hit rate 0.714, chance 0.183, naive rule 0.356, lift 3.91x
    - 24h: 49 calls (49 a day), hit rate 0.796, chance 0.197, naive rule 0.438, lift 4.03x
    - 7d: 391 calls (56 a day), hit rate 0.870, chance 0.192, naive rule 0.428, lift 4.52x
    - 30d: 1708 calls (57 a day), hit rate 0.827, chance 0.192, naive rule 0.429, lift 4.31x
  - next: threshold 0.4402, hit rate recent 0.4718 / long run 0.4882
    - 6h: 26 calls (106 a day), hit rate 0.423, chance 0.183, lift 2.32x
    - 24h: 102 calls (102 a day), hit rate 0.461, chance 0.197, lift 2.33x
    - 7d: 641 calls (92 a day), hit rate 0.488, chance 0.192, lift 2.54x
    - 30d: 2108 calls (70 a day), hit rate 0.487, chance 0.192, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.432; 0.35: 380, 0.471; 0.40: 311, 0.535; 0.45: 250, 0.598; 0.50: 192, 0.653; 0.55: 148, 0.699; 0.60: 116, 0.739; 0.65: 87, 0.778; 0.70: 56, 0.832; 0.75: 24, 0.863; 0.80: 2, 0.906
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 341, 0.399; 0.35: 257, 0.433; 0.40: 163, 0.467; 0.45: 68, 0.494; 0.50: 17, 0.534; 0.55: 4, 0.490; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 197000, probability skill vs chance 0.2055, widened contest next: False
  - now: threshold 0.5901, hit rate recent 0.7704 / long run 0.7186
    - 6h: 8 calls (33 a day), hit rate 0.750, chance 0.129, naive rule 0.305, lift 5.83x
    - 24h: 37 calls (37 a day), hit rate 0.757, chance 0.124, naive rule 0.358, lift 6.08x
    - 7d: 357 calls (51 a day), hit rate 0.739, chance 0.125, naive rule 0.361, lift 5.92x
    - 30d: 1659 calls (55 a day), hit rate 0.707, chance 0.125, naive rule 0.364, lift 5.68x
  - next: threshold 0.374, hit rate recent 0.426 / long run 0.4006
    - 6h: 16 calls (66 a day), hit rate 0.438, chance 0.129, lift 3.40x
    - 24h: 57 calls (57 a day), hit rate 0.421, chance 0.124, lift 3.38x
    - 7d: 525 calls (75 a day), hit rate 0.396, chance 0.125, lift 3.17x
    - 30d: 2236 calls (75 a day), hit rate 0.403, chance 0.125, lift 3.24x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 226, 0.466; 0.40: 172, 0.529; 0.45: 124, 0.583; 0.50: 92, 0.630; 0.55: 71, 0.671; 0.60: 49, 0.721; 0.65: 29, 0.764; 0.70: 12, 0.781; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 96, 0.396; 0.40: 38, 0.418; 0.45: 11, 0.488; 0.50: 2, 0.552; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 196995, probability skill vs chance 0.1934, widened contest next: False
  - now: threshold 0.4823, hit rate recent 0.6188 / long run 0.5905
    - 6h: 10 calls (42 a day), hit rate 0.600, chance 0.091, naive rule 0.297, lift 6.57x
    - 24h: 39 calls (39 a day), hit rate 0.615, chance 0.082, naive rule 0.319, lift 7.46x
    - 7d: 342 calls (49 a day), hit rate 0.632, chance 0.082, naive rule 0.312, lift 7.72x
    - 30d: 1543 calls (51 a day), hit rate 0.585, chance 0.081, naive rule 0.312, lift 7.25x
  - next: threshold 0.3063, hit rate recent 0.326 / long run 0.3128
    - 6h: 16 calls (67 a day), hit rate 0.312, chance 0.091, lift 3.42x
    - 24h: 53 calls (54 a day), hit rate 0.340, chance 0.082, lift 4.12x
    - 7d: 335 calls (48 a day), hit rate 0.316, chance 0.082, lift 3.87x
    - 30d: 1757 calls (59 a day), hit rate 0.320, chance 0.081, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.402; 0.35: 116, 0.465; 0.40: 80, 0.524; 0.45: 59, 0.563; 0.50: 41, 0.599; 0.55: 26, 0.632; 0.60: 11, 0.642; 0.65: 2, 0.586
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.318; 0.35: 22, 0.368; 0.40: 5, 0.381; 0.45: 1, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 23.403 | 0.69% | 0.933 | 0.500 | 0.247 | 0.600 | 0.210 |
| 6h | 20.799 | 0.55% | 0.908 | 0.519 | 0.251 | 0.483 | 0.332 |
| 24h | 23.339 | 2.33% | 0.897 | 0.503 | 0.249 | 0.519 | 0.510 |
| 7d | 20.339 | 2.43% | 0.900 | 0.500 | 0.250 | 0.516 | 0.561 |
| 30d | 25.056 | 3.94% | 0.900 | 0.500 | 0.250 | 0.514 | 0.704 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 23.565 | 23.539 | 23.720 | 23.463 | 23.530 | 23.853 | 23.702 | 23.802 | 23.626 | 23.403 |
| 6h | 20.915 | 20.952 | 20.799 | 20.844 | 21.003 | 20.744 | 20.844 | 20.718 | 20.707 | 20.799 |
| 24h | 23.896 | 23.602 | 23.511 | 23.420 | 23.980 | 23.532 | 23.428 | 23.300 | 23.322 | 23.339 |
| 7d | 20.846 | 20.543 | 20.541 | 20.358 | 20.847 | 20.751 | 20.345 | 20.294 | 20.305 | 20.339 |
| 30d | 26.083 | 25.328 | 25.274 | 25.089 | 25.659 | 25.563 | 25.042 | 24.999 | 25.013 | 25.056 |

## Next candle

- candle starting 2026-12-17 23:31 UTC, last close 1447.99
- P(up) 0.4818, return quantiles (bp): {'05': -21.39, '10': -16.03, '25': -7.707, '40': -3.086, '50': -0.635, '60': 2.894, '75': 7.478, '90': 13.905, '95': 20.268}
- changepoint probability 0.0289, regime age 55.7 min
- agent weights: empirical 0.021, ewma 0.073, garch 0.152, har 0.175, bocpd 0.022, hmm 0.108, online_qr 0.151, lgbm 0.298

## Learning log

- 2026-12-15 12:00 UTC: {"garch": {"alpha": 0.1217, "beta": 0.8031}, "hmm": {"sd_bp": [3.95, 7.65, 23.99], "stay": [0.966, 0.944, 0.689]}}
- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- HMM volatility states (sd, bp per minute): [4.63, 8.33, 23.37], current probabilities: [0.0, 0.659, 0.341]
- live generator: {'versions': 60, 'latest_effective': '2026-12-17 23:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.453, 'l_abs': 0.722, 'l_hi': 0.758, 'l_lo': 0.735, 'b05': 0.74, 'b25': 0.639, 'b75': 0.699, 'b95': 0.736}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.2, 1.5]], 'cone_width': [1.547, 1.788, 1.835, 3.599, 1204.572, 2.866, 3.009, 1264.728, 3.886, 4.083, 4.723, 4.828, 15.082, 26.844]}
- calibration offsets (in sigma): {'05': 0.065, '10': -0.04, '25': -0.035, '40': -0.05, '50': -0.11, '60': -0.06, '75': -0.065, '90': -0.13, '95': 0.005}
