# ETH-USD 60s candle generator - report

- generated: 2026-12-19 08:33 UTC
- last closed candle: 2026-12-19 08:33 UTC (staleness 0.5 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.501 (672) [0.488, 0.515] | 0.501 (2877) [0.488, 0.514] | 0.511 (10358) [0.503, 0.521] | 0.511 (7386) [0.501, 0.522] | 0.382 (34) | 0.500 | flat +0.014 (noise 0.027) |
| colour_clear | 0.553 (757) | 0.548 (5436) [0.543, 0.552] | 0.547 (23383) [0.542, 0.552] | 0.531 (84779) [0.526, 0.535] | 0.545 (60541) [0.541, 0.548] | 0.551 (236) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.581 (160) | 0.596 (1067) [0.577, 0.622] | 0.575 (4483) [0.565, 0.587] | 0.582 (11242) [0.574, 0.590] | 0.582 (11242) [0.574, 0.590] | 0.683 (41) | 0.500 | flat +0.016 (noise 0.024) |
| colour_next | 0.544 (1433) | 0.536 (10033) [0.531, 0.541] | 0.533 (43039) [0.529, 0.537] | 0.522 (154517) [0.519, 0.525] | 0.531 (110168) [0.528, 0.534] | 0.529 (508) | 0.500 | flat +0.008 (noise 0.007) |
| colour_path | 0.491 (20062) | 0.501 (140462) [0.497, 0.505] | 0.502 (602546) [0.501, 0.503] | 0.501 (2163238) [0.501, 0.502] | 0.502 (1542352) [0.501, 0.502] | 0.500 (7112) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.518 (27) | 0.615 (309) [0.575, 0.662] | 0.592 (1223) [0.568, 0.616] | 0.611 (3002) [0.597, 0.625] | 0.611 (3002) [0.597, 0.625] | 0.750 (12) | 0.500 | flat +0.014 (noise 0.048) |
| reversal_k13_next | 0.439 (66) | 0.340 (341) [0.302, 0.381] | 0.324 (1740) [0.304, 0.344] | 0.317 (6896) [0.308, 0.325] | 0.324 (4791) [0.315, 0.335] | 0.412 (17) | 0.078 | flat +0.055 (noise 0.033) |
| reversal_k13_now | 0.575 (47) | 0.617 (339) [0.591, 0.645] | 0.585 (1532) [0.562, 0.607] | 0.576 (5548) [0.565, 0.587] | 0.575 (4076) [0.562, 0.589] | 0.625 (16) | 0.078 | flat +0.063 (noise 0.037) |
| reversal_k3_next | 0.577 (111) | 0.607 (692) [0.588, 0.627] | 0.611 (3331) [0.599, 0.626] | 0.597 (9820) [0.589, 0.604] | 0.600 (7380) [0.591, 0.609] | 0.808 (26) | 0.296 | flat +0.006 (noise 0.025) |
| reversal_k3_now | 0.935 (62) | 0.942 (445) [0.923, 0.960] | 0.933 (1938) [0.925, 0.943] | 0.935 (6393) [0.930, 0.940] | 0.933 (4630) [0.927, 0.938] | 0.938 (16) | 0.295 | flat +0.013 (noise 0.016) |
| reversal_k5_next | 0.517 (120) | 0.501 (680) [0.476, 0.526] | 0.489 (2176) [0.471, 0.509] | 0.486 (8078) [0.477, 0.496] | 0.483 (6088) [0.472, 0.495] | 0.562 (32) | 0.188 | flat +0.038 (noise 0.030) |
| reversal_k5_now | 0.763 (59) | 0.856 (388) [0.817, 0.891] | 0.826 (1710) [0.810, 0.843] | 0.819 (5948) [0.810, 0.828] | 0.812 (4337) [0.802, 0.823] | 0.875 (24) | 0.188 | flat +0.046 (noise 0.033) |
| reversal_k8_next | 0.527 (55) | 0.422 (502) [0.399, 0.452] | 0.406 (2208) [0.388, 0.426] | 0.399 (8268) [0.390, 0.408] | 0.400 (6162) [0.391, 0.410] | 0.636 (11) | 0.122 | flat +0.049 (noise 0.030) |
| reversal_k8_now | 0.698 (43) | 0.746 (350) [0.723, 0.769] | 0.707 (1637) [0.690, 0.724] | 0.699 (5725) [0.688, 0.709] | 0.693 (4138) [0.681, 0.705] | 0.812 (16) | 0.122 | flat +0.063 (noise 0.034) |
| overall | 0.497 (22154) | 0.506 (154904) [0.502, 0.510] | 0.506 (664734) [0.505, 0.508] | 0.505 (2384789) [0.504, 0.505] | 0.506 (1701508) [0.505, 0.506] | 0.505 (7812) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07853, 0.1165] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5342, 'levels': [{'threshold': 0.07853, 'calls_per_day': 143.1, 'win_rate': 0.6004}, {'threshold': 0.1165, 'calls_per_day': 35.8, 'win_rate': 0.619}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43034, 'rate': 0.5331}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15051 | 0.379 | 0.534 (14968) | 0.575 (2068) | 0.774 (2608) |
| volatility: normal | 15051 | 0.385 | 0.531 (14998) | 0.588 (1500) | 0.775 (2339) |
| volatility: wild | 15051 | 0.391 | 0.535 (15014) | 0.570 (1137) | 0.771 (2180) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15298) | 0.574 (1654) | 0.785 (2349) |
| session: Europe 08-13 | 9333 | 0.385 | 0.540 (9297) | 0.601 (1050) | 0.780 (1507) |
| session: US 13-21 | 14880 | 0.390 | 0.536 (14827) | 0.591 (1397) | 0.749 (2415) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5558) | 0.520 (604) | 0.797 (856) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.358 | 0.378 | 0.309 | 0.309 | 0.492 | 0.222 | 0.494 | 1.206 |
| 6h | 360 | 0.370 | 0.372 | 0.286 | 0.314 | 0.548 | 0.266 | 0.474 | 1.348 |
| 24h | 1440 | 0.387 | 0.385 | 0.298 | 0.333 | 0.536 | 0.272 | 0.502 | 1.226 |
| 7d | 10080 | 0.386 | 0.381 | 0.300 | 0.336 | 0.534 | 0.268 | 0.504 | 1.275 |
| 30d | 43200 | 0.385 | 0.379 | 0.297 | 0.333 | 0.533 | 0.267 | 0.503 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.358 / 0.492 / 0.917; 2: 0.346 / 0.508 / 0.767; 3: 0.341 / 0.492 / 0.783; 4: 0.386 / 0.610 / 0.733; 5: 0.355 / 0.525 / 0.700; 6: 0.382 / 0.576 / 1.000; 7: 0.340 / 0.441 / 0.767; 8: 0.361 / 0.559 / 0.617; 9: 0.366 / 0.525 / 1.000; 10: 0.361 / 0.508 / 0.517; 11: 0.351 / 0.508 / 0.583; 12: 0.342 / 0.407 / 0.750; 13: 0.368 / 0.475 / 0.717; 14: 0.379 / 0.542 / 0.467; 15: 0.371 / 0.492 / 0.583
- 6h: 1: 0.370 / 0.548 / 0.933; 2: 0.347 / 0.478 / 0.878; 3: 0.354 / 0.520 / 0.889; 4: 0.356 / 0.506 / 0.869; 5: 0.357 / 0.531 / 0.883; 6: 0.354 / 0.522 / 1.000; 7: 0.348 / 0.508 / 0.908; 8: 0.351 / 0.503 / 0.867; 9: 0.352 / 0.522 / 1.000; 10: 0.346 / 0.492 / 0.842; 11: 0.341 / 0.483 / 0.856; 12: 0.347 / 0.478 / 0.897; 13: 0.353 / 0.503 / 0.883; 14: 0.355 / 0.500 / 0.828; 15: 0.358 / 0.500 / 0.844
- 24h: 1: 0.387 / 0.536 / 0.913; 2: 0.364 / 0.479 / 0.897; 3: 0.369 / 0.503 / 0.901; 4: 0.369 / 0.513 / 0.889; 5: 0.372 / 0.509 / 0.889; 6: 0.364 / 0.488 / 1.000; 7: 0.362 / 0.492 / 0.892; 8: 0.363 / 0.501 / 0.883; 9: 0.364 / 0.495 / 1.000; 10: 0.367 / 0.500 / 0.878; 11: 0.361 / 0.488 / 0.882; 12: 0.364 / 0.501 / 0.889; 13: 0.364 / 0.495 / 0.891; 14: 0.365 / 0.494 / 0.893; 15: 0.366 / 0.490 / 0.917
- 7d: 1: 0.386 / 0.534 / 0.901; 2: 0.374 / 0.507 / 0.903; 3: 0.373 / 0.497 / 0.912; 4: 0.371 / 0.501 / 0.915; 5: 0.372 / 0.500 / 0.910; 6: 0.372 / 0.496 / 0.900; 7: 0.370 / 0.499 / 0.905; 8: 0.370 / 0.504 / 0.914; 9: 0.370 / 0.504 / 0.889; 10: 0.372 / 0.507 / 0.912; 11: 0.368 / 0.503 / 0.902; 12: 0.370 / 0.502 / 0.910; 13: 0.370 / 0.503 / 0.904; 14: 0.367 / 0.492 / 0.910; 15: 0.369 / 0.495 / 0.901
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.370 / 0.496 / 0.900; 3: 0.372 / 0.505 / 0.900; 4: 0.369 / 0.500 / 0.900; 5: 0.371 / 0.503 / 0.900; 6: 0.368 / 0.498 / 0.897; 7: 0.368 / 0.502 / 0.900; 8: 0.368 / 0.505 / 0.899; 9: 0.368 / 0.504 / 0.897; 10: 0.368 / 0.506 / 0.899; 11: 0.368 / 0.506 / 0.899; 12: 0.367 / 0.502 / 0.900; 13: 0.367 / 0.503 / 0.900; 14: 0.365 / 0.500 / 0.899; 15: 0.366 / 0.501 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.059 (body 0.038, range 0.080); 'price stays where it was' would score 0.055; colour right 0.407; typical miss of the close 24.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.120 (body 0.083, range 0.157); 'price stays where it was' would score 0.127; colour right 0.500; typical miss of the close 14.6 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.129 (body 0.083, range 0.175); 'price stays where it was' would score 0.148; colour right 0.508; typical miss of the close 16.2 bp; chain ended on the right side 0.458 of 96 chains; n=1440
- 7d: match 0.124 (body 0.079, range 0.168); 'price stays where it was' would score 0.134; colour right 0.499; typical miss of the close 13.4 bp; chain ended on the right side 0.493 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.6 bp; chain ended on the right side 0.499 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.9; 2: 0.198 / 8.8; 3: 0.165 / 11.2; 4: 0.130 / 12.1; 5: 0.118 / 12.8; 6: 0.120 / 14.4; 7: 0.111 / 14.8; 8: 0.101 / 16.6; 9: 0.090 / 17.2; 10: 0.080 / 18.5; 11: 0.082 / 18.4; 12: 0.079 / 19.1; 13: 0.074 / 19.2; 14: 0.071 / 19.9; 15: 0.065 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 198987, probability skill vs chance 0.2462, widened contest next: False
  - now: threshold 0.8491, hit rate recent 0.9327 / long run 0.9355
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.317, naive rule 0.624, lift 2.91x
    - 24h: 55 calls (55 a day), hit rate 0.945, chance 0.306, naive rule 0.561, lift 3.09x
    - 7d: 434 calls (62 a day), hit rate 0.938, chance 0.302, naive rule 0.521, lift 3.10x
    - 30d: 1932 calls (64 a day), hit rate 0.934, chance 0.300, naive rule 0.519, lift 3.11x
  - next: threshold 0.5654, hit rate recent 0.67 / long run 0.6166
    - 6h: 21 calls (85 a day), hit rate 0.762, chance 0.317, lift 2.40x
    - 24h: 95 calls (95 a day), hit rate 0.663, chance 0.306, lift 2.17x
    - 7d: 698 calls (100 a day), hit rate 0.613, chance 0.302, lift 2.03x
    - 30d: 3338 calls (111 a day), hit rate 0.613, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.513; 0.35: 533, 0.538; 0.40: 504, 0.561; 0.45: 453, 0.608; 0.50: 396, 0.664; 0.55: 346, 0.715; 0.60: 298, 0.760; 0.65: 245, 0.797; 0.70: 193, 0.834; 0.75: 146, 0.873; 0.80: 100, 0.908; 0.85: 44, 0.948; 0.90: 1, 0.923
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 598, 0.439; 0.35: 501, 0.481; 0.40: 405, 0.518; 0.45: 320, 0.552; 0.50: 229, 0.576; 0.55: 108, 0.611; 0.60: 24, 0.617; 0.65: 3, 0.671
- **K=5**: model 1797552000, labels learned 198985, probability skill vs chance 0.235, widened contest next: False
  - now: threshold 0.6983, hit rate recent 0.8233 / long run 0.83
    - 6h: 18 calls (73 a day), hit rate 0.889, chance 0.201, naive rule 0.537, lift 4.42x
    - 24h: 62 calls (62 a day), hit rate 0.790, chance 0.190, naive rule 0.460, lift 4.16x
    - 7d: 387 calls (55 a day), hit rate 0.850, chance 0.193, naive rule 0.440, lift 4.40x
    - 30d: 1710 calls (57 a day), hit rate 0.827, chance 0.191, naive rule 0.431, lift 4.32x
  - next: threshold 0.4549, hit rate recent 0.5392 / long run 0.4954
    - 6h: 26 calls (106 a day), hit rate 0.538, chance 0.201, lift 2.68x
    - 24h: 100 calls (100 a day), hit rate 0.550, chance 0.190, lift 2.90x
    - 7d: 691 calls (99 a day), hit rate 0.504, chance 0.193, lift 2.61x
    - 30d: 2196 calls (73 a day), hit rate 0.490, chance 0.191, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.433; 0.35: 378, 0.471; 0.40: 311, 0.535; 0.45: 250, 0.598; 0.50: 193, 0.652; 0.55: 148, 0.700; 0.60: 115, 0.740; 0.65: 87, 0.779; 0.70: 56, 0.831; 0.75: 24, 0.865; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 342, 0.399; 0.35: 258, 0.434; 0.40: 164, 0.469; 0.45: 70, 0.499; 0.50: 18, 0.544; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 198982, probability skill vs chance 0.2276, widened contest next: False
  - now: threshold 0.5828, hit rate recent 0.7423 / long run 0.7185
    - 6h: 11 calls (45 a day), hit rate 0.818, chance 0.146, naive rule 0.523, lift 5.61x
    - 24h: 43 calls (43 a day), hit rate 0.698, chance 0.127, naive rule 0.420, lift 5.50x
    - 7d: 347 calls (50 a day), hit rate 0.746, chance 0.126, naive rule 0.374, lift 5.93x
    - 30d: 1630 calls (54 a day), hit rate 0.707, chance 0.125, naive rule 0.366, lift 5.68x
  - next: threshold 0.3763, hit rate recent 0.5136 / long run 0.415
    - 6h: 10 calls (41 a day), hit rate 0.700, chance 0.146, lift 4.80x
    - 24h: 46 calls (46 a day), hit rate 0.587, chance 0.127, lift 4.62x
    - 7d: 493 calls (70 a day), hit rate 0.424, chance 0.126, lift 3.37x
    - 30d: 2199 calls (73 a day), hit rate 0.406, chance 0.125, lift 3.25x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.411; 0.35: 226, 0.467; 0.40: 171, 0.531; 0.45: 124, 0.585; 0.50: 91, 0.633; 0.55: 71, 0.671; 0.60: 49, 0.723; 0.65: 29, 0.762; 0.70: 12, 0.780; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 96, 0.396; 0.40: 37, 0.422; 0.45: 10, 0.489; 0.50: 2, 0.537; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 198977, probability skill vs chance 0.2115, widened contest next: False
  - now: threshold 0.4796, hit rate recent 0.5905 / long run 0.5884
    - 6h: 11 calls (46 a day), hit rate 0.545, chance 0.087, naive rule 0.432, lift 6.27x
    - 24h: 47 calls (47 a day), hit rate 0.574, chance 0.089, naive rule 0.391, lift 6.42x
    - 7d: 339 calls (49 a day), hit rate 0.611, chance 0.083, naive rule 0.328, lift 7.33x
    - 30d: 1525 calls (51 a day), hit rate 0.586, chance 0.081, naive rule 0.314, lift 7.26x
  - next: threshold 0.3187, hit rate recent 0.4179 / long run 0.327
    - 6h: 11 calls (46 a day), hit rate 0.364, chance 0.087, lift 4.18x
    - 24h: 57 calls (58 a day), hit rate 0.526, chance 0.089, lift 5.88x
    - 7d: 346 calls (50 a day), hit rate 0.341, chance 0.083, lift 4.09x
    - 30d: 1734 calls (58 a day), hit rate 0.324, chance 0.081, lift 4.01x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.402; 0.35: 116, 0.467; 0.40: 80, 0.528; 0.45: 59, 0.566; 0.50: 41, 0.600; 0.55: 26, 0.640; 0.60: 12, 0.641; 0.65: 2, 0.618
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.320; 0.35: 22, 0.369; 0.40: 5, 0.394; 0.45: 1, 0.421

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 18.305 | 3.68% | 0.917 | 0.567 | 0.246 | 0.610 | 0.019 |
| 6h | 20.784 | 3.49% | 0.925 | 0.544 | 0.248 | 0.531 | 0.228 |
| 24h | 27.841 | 3.73% | 0.910 | 0.510 | 0.249 | 0.520 | 0.490 |
| 7d | 21.826 | 2.68% | 0.901 | 0.501 | 0.250 | 0.515 | 0.553 |
| 30d | 25.395 | 3.94% | 0.900 | 0.500 | 0.250 | 0.515 | 0.697 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.004 | 18.476 | 18.537 | 19.107 | 18.800 | 18.620 | 18.619 | 18.595 | 18.581 | 18.305 |
| 6h | 21.535 | 21.267 | 21.177 | 21.015 | 21.710 | 20.938 | 20.924 | 20.750 | 20.825 | 20.784 |
| 24h | 28.920 | 28.234 | 28.165 | 27.951 | 28.929 | 28.180 | 27.919 | 27.754 | 27.808 | 27.841 |
| 7d | 22.426 | 22.077 | 22.060 | 21.863 | 22.444 | 22.223 | 21.837 | 21.771 | 21.789 | 21.826 |
| 30d | 26.436 | 25.676 | 25.622 | 25.429 | 26.027 | 25.911 | 25.386 | 25.338 | 25.353 | 25.395 |

## Next candle

- candle starting 2026-12-19 08:33 UTC, last close 1577.88
- P(up) 0.5448, return quantiles (bp): {'05': -11.299, '10': -8.051, '25': -3.569, '40': -0.807, '50': 0.629, '60': 2.081, '75': 4.351, '90': 9.187, '95': 12.67}
- changepoint probability 0.0929, regime age 37.8 min
- agent weights: empirical 0.007, ewma 0.042, garch 0.063, har 0.144, bocpd 0.005, hmm 0.101, online_qr 0.198, lgbm 0.440

## Learning log

- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- HMM volatility states (sd, bp per minute): [6.12, 11.03, 32.13], current probabilities: [0.717, 0.274, 0.008]
- live generator: {'versions': 60, 'latest_effective': '2026-12-19 08:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.471, 'l_abs': 0.785, 'l_hi': 0.803, 'l_lo': 0.764, 'b05': 0.805, 'b25': 0.733, 'b75': 0.781, 'b95': 0.794}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.5], [1.2, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [1.423, 1.612, 2.188, 2.218, 22.871, 2.384, 3.448, 24.013, 4.727, 4.406, 3.485, 3.859, 6.231, 5.618]}
- calibration offsets (in sigma): {'05': 0.116, '10': 0.112, '25': 0.13, '40': 0.138, '50': 0.1, '60': 0.072, '75': -0.03, '90': -0.042, '95': -0.056}
