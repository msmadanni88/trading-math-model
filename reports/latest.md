# ETH-USD 60s candle generator - report

- generated: 2026-12-19 21:46 UTC
- last closed candle: 2026-12-19 21:46 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- OFF TRACK: 24h candle score 0.345 is below the naive 'typical candle' baseline 0.361
- 24h coverage of the 50% interval is 0.548

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.501 (672) [0.488, 0.515] | 0.501 (2877) [0.488, 0.514] | 0.511 (10358) [0.503, 0.521] | 0.511 (7386) [0.501, 0.522] | 0.487 (80) | 0.500 | flat +0.014 (noise 0.027) |
| colour_clear | 0.553 (757) | 0.548 (5436) [0.543, 0.552] | 0.547 (23383) [0.542, 0.552] | 0.531 (84779) [0.526, 0.535] | 0.545 (60541) [0.541, 0.548] | 0.557 (542) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.581 (160) | 0.596 (1067) [0.577, 0.622] | 0.575 (4483) [0.565, 0.587] | 0.582 (11242) [0.574, 0.590] | 0.582 (11242) [0.574, 0.590] | 0.600 (140) | 0.500 | flat +0.016 (noise 0.024) |
| colour_next | 0.544 (1433) | 0.536 (10033) [0.531, 0.541] | 0.533 (43039) [0.529, 0.537] | 0.522 (154517) [0.519, 0.525] | 0.531 (110168) [0.528, 0.534] | 0.539 (1168) | 0.500 | flat +0.008 (noise 0.007) |
| colour_path | 0.491 (20062) | 0.501 (140462) [0.497, 0.505] | 0.502 (602546) [0.501, 0.503] | 0.501 (2163238) [0.501, 0.502] | 0.502 (1542352) [0.501, 0.502] | 0.502 (16275) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.518 (27) | 0.615 (309) [0.575, 0.662] | 0.592 (1223) [0.568, 0.616] | 0.611 (3002) [0.597, 0.625] | 0.611 (3002) [0.597, 0.625] | 0.627 (59) | 0.500 | flat +0.014 (noise 0.048) |
| reversal_k13_next | 0.439 (66) | 0.340 (341) [0.302, 0.381] | 0.324 (1740) [0.304, 0.344] | 0.317 (6896) [0.308, 0.325] | 0.324 (4791) [0.315, 0.335] | 0.372 (43) | 0.078 | flat +0.055 (noise 0.033) |
| reversal_k13_now | 0.575 (47) | 0.617 (339) [0.591, 0.645] | 0.585 (1532) [0.562, 0.607] | 0.576 (5548) [0.565, 0.587] | 0.575 (4076) [0.562, 0.589] | 0.605 (38) | 0.078 | flat +0.063 (noise 0.037) |
| reversal_k3_next | 0.577 (111) | 0.607 (692) [0.588, 0.627] | 0.611 (3331) [0.599, 0.626] | 0.597 (9820) [0.589, 0.604] | 0.600 (7380) [0.591, 0.609] | 0.693 (88) | 0.296 | flat +0.006 (noise 0.025) |
| reversal_k3_now | 0.935 (62) | 0.942 (445) [0.923, 0.960] | 0.933 (1938) [0.925, 0.943] | 0.935 (6393) [0.930, 0.940] | 0.933 (4630) [0.927, 0.938] | 0.976 (42) | 0.295 | flat +0.013 (noise 0.016) |
| reversal_k5_next | 0.517 (120) | 0.501 (680) [0.476, 0.526] | 0.489 (2176) [0.471, 0.509] | 0.486 (8078) [0.477, 0.496] | 0.483 (6088) [0.472, 0.495] | 0.529 (85) | 0.188 | flat +0.038 (noise 0.030) |
| reversal_k5_now | 0.763 (59) | 0.856 (388) [0.817, 0.891] | 0.826 (1710) [0.810, 0.843] | 0.819 (5948) [0.810, 0.828] | 0.812 (4337) [0.802, 0.823] | 0.893 (56) | 0.188 | flat +0.046 (noise 0.033) |
| reversal_k8_next | 0.527 (55) | 0.422 (502) [0.399, 0.452] | 0.406 (2208) [0.388, 0.426] | 0.399 (8268) [0.390, 0.408] | 0.400 (6162) [0.391, 0.410] | 0.474 (38) | 0.122 | flat +0.049 (noise 0.030) |
| reversal_k8_now | 0.698 (43) | 0.746 (350) [0.723, 0.769] | 0.707 (1637) [0.690, 0.724] | 0.699 (5725) [0.688, 0.709] | 0.693 (4138) [0.681, 0.705] | 0.833 (36) | 0.122 | flat +0.063 (noise 0.034) |
| overall | 0.497 (22154) | 0.506 (154904) [0.502, 0.510] | 0.506 (664734) [0.505, 0.508] | 0.505 (2384789) [0.504, 0.505] | 0.506 (1701508) [0.505, 0.506] | 0.508 (17949) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07804, 0.1164] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.537, 'levels': [{'threshold': 0.07804, 'calls_per_day': 141.9, 'win_rate': 0.6042}, {'threshold': 0.1164, 'calls_per_day': 35.8, 'win_rate': 0.623}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42904, 'rate': 0.5334}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15313 | 0.376 | 0.534 (15108) | 0.574 (2097) | 0.774 (2660) |
| volatility: normal | 15312 | 0.384 | 0.531 (15258) | 0.587 (1530) | 0.777 (2370) |
| volatility: wild | 15312 | 0.391 | 0.535 (15274) | 0.572 (1177) | 0.771 (2196) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15298) | 0.574 (1654) | 0.785 (2349) |
| session: Europe 08-13 | 9600 | 0.385 | 0.540 (9562) | 0.600 (1077) | 0.781 (1552) |
| session: US 13-21 | 15351 | 0.387 | 0.536 (15176) | 0.589 (1466) | 0.752 (2462) |
| session: late 21-24 | 5626 | 0.376 | 0.525 (5604) | 0.522 (607) | 0.797 (863) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.329 | 0.345 | 0.258 | 0.258 | 0.483 | 0.192 | 0.466 | 2.071 |
| 6h | 360 | 0.234 | 0.231 | 0.519 | 0.470 | 0.550 | 0.165 | 0.304 | 3.740 |
| 24h | 1440 | 0.345 | 0.342 | 0.344 | 0.361 | 0.540 | 0.244 | 0.446 | 1.392 |
| 7d | 10080 | 0.381 | 0.375 | 0.306 | 0.339 | 0.537 | 0.266 | 0.496 | 1.275 |
| 30d | 43200 | 0.384 | 0.378 | 0.299 | 0.334 | 0.533 | 0.266 | 0.501 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.329 / 0.483 / 0.933; 2: 0.327 / 0.483 / 0.983; 3: 0.344 / 0.517 / 1.000; 4: 0.327 / 0.483 / 0.983; 5: 0.348 / 0.517 / 0.967; 6: 0.369 / 0.600 / 1.000; 7: 0.358 / 0.583 / 0.983; 8: 0.369 / 0.617 / 1.000; 9: 0.368 / 0.617 / 1.000; 10: 0.348 / 0.550 / 1.000; 11: 0.315 / 0.467 / 1.000; 12: 0.333 / 0.517 / 1.000; 13: 0.335 / 0.500 / 1.000; 14: 0.324 / 0.467 / 1.000; 15: 0.308 / 0.433 / 1.000
- 6h: 1: 0.234 / 0.550 / 0.772; 2: 0.233 / 0.526 / 0.789; 3: 0.223 / 0.493 / 0.792; 4: 0.220 / 0.491 / 0.786; 5: 0.225 / 0.524 / 0.783; 6: 0.221 / 0.500 / 0.806; 7: 0.225 / 0.538 / 0.786; 8: 0.226 / 0.559 / 0.778; 9: 0.224 / 0.527 / 0.803; 10: 0.215 / 0.482 / 0.789; 11: 0.218 / 0.505 / 0.786; 12: 0.217 / 0.509 / 0.772; 13: 0.221 / 0.495 / 0.772; 14: 0.227 / 0.572 / 0.783; 15: 0.214 / 0.505 / 0.778
- 24h: 1: 0.345 / 0.540 / 0.882; 2: 0.329 / 0.489 / 0.871; 3: 0.328 / 0.499 / 0.869; 4: 0.326 / 0.501 / 0.871; 5: 0.330 / 0.508 / 0.875; 6: 0.330 / 0.513 / 0.952; 7: 0.330 / 0.510 / 0.881; 8: 0.330 / 0.517 / 0.874; 9: 0.325 / 0.518 / 0.952; 10: 0.321 / 0.478 / 0.869; 11: 0.323 / 0.497 / 0.874; 12: 0.327 / 0.507 / 0.881; 13: 0.326 / 0.504 / 0.877; 14: 0.323 / 0.493 / 0.865; 15: 0.327 / 0.502 / 0.868
- 7d: 1: 0.381 / 0.537 / 0.897; 2: 0.370 / 0.509 / 0.914; 3: 0.367 / 0.496 / 0.900; 4: 0.365 / 0.500 / 0.904; 5: 0.366 / 0.498 / 0.898; 6: 0.366 / 0.497 / 0.893; 7: 0.364 / 0.498 / 0.896; 8: 0.365 / 0.506 / 0.904; 9: 0.364 / 0.503 / 0.891; 10: 0.365 / 0.504 / 0.903; 11: 0.362 / 0.501 / 0.896; 12: 0.365 / 0.506 / 0.899; 13: 0.364 / 0.504 / 0.896; 14: 0.361 / 0.493 / 0.901; 15: 0.364 / 0.496 / 0.914
- 30d: 1: 0.384 / 0.533 / 0.897; 2: 0.369 / 0.497 / 0.900; 3: 0.371 / 0.505 / 0.899; 4: 0.368 / 0.500 / 0.899; 5: 0.370 / 0.502 / 0.900; 6: 0.367 / 0.497 / 0.898; 7: 0.367 / 0.503 / 0.900; 8: 0.367 / 0.504 / 0.900; 9: 0.367 / 0.504 / 0.899; 10: 0.367 / 0.505 / 0.900; 11: 0.366 / 0.506 / 0.901; 12: 0.365 / 0.502 / 0.900; 13: 0.365 / 0.503 / 0.899; 14: 0.364 / 0.500 / 0.900; 15: 0.365 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.126 (body 0.104, range 0.148); 'price stays where it was' would score 0.126; colour right 0.450; typical miss of the close 10.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.071 (body 0.051, range 0.091); 'price stays where it was' would score 0.095; colour right 0.506; typical miss of the close 5.7 bp; chain ended on the right side 0.706 of 17 chains; n=360
- 24h: match 0.119 (body 0.081, range 0.157); 'price stays where it was' would score 0.138; colour right 0.498; typical miss of the close 10.9 bp; chain ended on the right side 0.483 of 89 chains; n=1440
- 7d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.132; colour right 0.499; typical miss of the close 13.7 bp; chain ended on the right side 0.498 of 665 chains; n=10080
- 30d: match 0.124 (body 0.079, range 0.168); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.501 of 2870 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.9; 2: 0.197 / 8.8; 3: 0.164 / 11.1; 4: 0.130 / 12.0; 5: 0.118 / 12.6; 6: 0.121 / 14.2; 7: 0.110 / 14.7; 8: 0.101 / 16.5; 9: 0.089 / 17.1; 10: 0.080 / 18.2; 11: 0.081 / 18.3; 12: 0.078 / 18.9; 13: 0.074 / 19.1; 14: 0.071 / 19.8; 15: 0.065 / 20.4

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 199780, probability skill vs chance 0.2654, widened contest next: False
  - now: threshold 0.8477, hit rate recent 0.9565 / long run 0.9382
    - 6h: 7 calls (28 a day), hit rate 1.000, chance 0.586, naive rule 0.846, lift 1.71x
    - 24h: 46 calls (46 a day), hit rate 0.978, chance 0.387, naive rule 0.683, lift 2.53x
    - 7d: 412 calls (59 a day), hit rate 0.944, chance 0.312, naive rule 0.543, lift 3.02x
    - 30d: 1920 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.525, lift 3.08x
  - next: threshold 0.5595, hit rate recent 0.6633 / long run 0.6196
    - 6h: 16 calls (65 a day), hit rate 0.688, chance 0.586, lift 1.17x
    - 24h: 93 calls (93 a day), hit rate 0.677, chance 0.387, lift 1.75x
    - 7d: 719 calls (103 a day), hit rate 0.618, chance 0.312, lift 1.98x
    - 30d: 3352 calls (112 a day), hit rate 0.615, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 535, 0.541; 0.40: 506, 0.565; 0.45: 455, 0.612; 0.50: 396, 0.666; 0.55: 346, 0.716; 0.60: 296, 0.761; 0.65: 244, 0.798; 0.70: 192, 0.836; 0.75: 145, 0.875; 0.80: 99, 0.909; 0.85: 44, 0.950; 0.90: 1, 0.929
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 602, 0.442; 0.35: 505, 0.485; 0.40: 409, 0.522; 0.45: 324, 0.557; 0.50: 232, 0.580; 0.55: 109, 0.614; 0.60: 24, 0.624; 0.65: 3, 0.679
- **K=5**: model 1797552000, labels learned 199778, probability skill vs chance 0.2686, widened contest next: False
  - now: threshold 0.6977, hit rate recent 0.859 / long run 0.834
    - 6h: 11 calls (45 a day), hit rate 0.909, chance 0.482, naive rule 0.847, lift 1.89x
    - 24h: 60 calls (60 a day), hit rate 0.900, chance 0.278, naive rule 0.647, lift 3.24x
    - 7d: 378 calls (54 a day), hit rate 0.857, chance 0.204, naive rule 0.470, lift 4.21x
    - 30d: 1703 calls (57 a day), hit rate 0.828, chance 0.194, naive rule 0.440, lift 4.26x
  - next: threshold 0.4228, hit rate recent 0.521 / long run 0.4966
    - 6h: 21 calls (86 a day), hit rate 0.571, chance 0.482, lift 1.19x
    - 24h: 93 calls (93 a day), hit rate 0.527, chance 0.278, lift 1.89x
    - 7d: 701 calls (100 a day), hit rate 0.508, chance 0.204, lift 2.49x
    - 30d: 2213 calls (74 a day), hit rate 0.492, chance 0.194, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.438; 0.35: 379, 0.477; 0.40: 312, 0.540; 0.45: 250, 0.600; 0.50: 192, 0.653; 0.55: 147, 0.702; 0.60: 115, 0.742; 0.65: 86, 0.781; 0.70: 56, 0.832; 0.75: 24, 0.864; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 345, 0.404; 0.35: 261, 0.441; 0.40: 166, 0.475; 0.45: 70, 0.501; 0.50: 18, 0.544; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 199775, probability skill vs chance 0.2402, widened contest next: False
  - now: threshold 0.5797, hit rate recent 0.7763 / long run 0.7228
    - 6h: 5 calls (21 a day), hit rate 1.000, chance 0.443, naive rule 0.878, lift 2.26x
    - 24h: 40 calls (40 a day), hit rate 0.825, chance 0.213, naive rule 0.638, lift 3.87x
    - 7d: 327 calls (47 a day), hit rate 0.765, chance 0.137, naive rule 0.416, lift 5.57x
    - 30d: 1605 calls (54 a day), hit rate 0.710, chance 0.128, naive rule 0.377, lift 5.57x
  - next: threshold 0.3795, hit rate recent 0.4709 / long run 0.4146
    - 6h: 6 calls (25 a day), hit rate 0.333, chance 0.443, lift 0.75x
    - 24h: 42 calls (42 a day), hit rate 0.476, chance 0.213, lift 2.23x
    - 7d: 483 calls (69 a day), hit rate 0.431, chance 0.137, lift 3.14x
    - 30d: 2165 calls (72 a day), hit rate 0.407, chance 0.128, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.418; 0.35: 226, 0.473; 0.40: 169, 0.533; 0.45: 123, 0.587; 0.50: 91, 0.634; 0.55: 70, 0.672; 0.60: 48, 0.723; 0.65: 28, 0.761; 0.70: 12, 0.778; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 95, 0.399; 0.40: 36, 0.424; 0.45: 10, 0.490; 0.50: 2, 0.528; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 199770, probability skill vs chance 0.2121, widened contest next: False
  - now: threshold 0.4783, hit rate recent 0.5892 / long run 0.5884
    - 6h: 5 calls (21 a day), hit rate 0.600, chance 0.362, naive rule 0.847, lift 1.66x
    - 24h: 42 calls (42 a day), hit rate 0.619, chance 0.153, naive rule 0.627, lift 4.04x
    - 7d: 325 calls (46 a day), hit rate 0.612, chance 0.092, naive rule 0.377, lift 6.66x
    - 30d: 1505 calls (50 a day), hit rate 0.588, chance 0.083, naive rule 0.329, lift 7.08x
  - next: threshold 0.3187, hit rate recent 0.3947 / long run 0.3278
    - 24h: 47 calls (47 a day), hit rate 0.404, chance 0.153, lift 2.64x
    - 7d: 345 calls (49 a day), hit rate 0.348, chance 0.092, lift 3.78x
    - 30d: 1700 calls (57 a day), hit rate 0.326, chance 0.083, lift 3.93x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.403; 0.35: 115, 0.468; 0.40: 80, 0.529; 0.45: 58, 0.567; 0.50: 41, 0.599; 0.55: 26, 0.642; 0.60: 12, 0.648; 0.65: 2, 0.639
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.321; 0.35: 22, 0.370; 0.40: 5, 0.399; 0.45: 1, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.452 | 1.38% | 0.883 | 0.500 | 0.246 | 0.533 | 0.179 |
| 6h | 13.166 | 13.84% | 0.925 | 0.694 | 0.254 | 0.498 | 0.488 |
| 24h | 20.691 | 5.99% | 0.919 | 0.548 | 0.251 | 0.511 | 0.509 |
| 7d | 22.149 | 3.05% | 0.902 | 0.507 | 0.250 | 0.512 | 0.547 |
| 30d | 25.237 | 4.00% | 0.901 | 0.502 | 0.250 | 0.515 | 0.698 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.683 | 16.541 | 16.722 | 16.559 | 17.560 | 17.077 | 17.138 | 16.645 | 16.558 | 16.452 |
| 6h | 15.280 | 14.058 | 15.042 | 12.996 | 14.535 | 15.242 | 12.508 | 12.275 | 13.275 | 13.166 |
| 24h | 22.009 | 21.279 | 21.496 | 20.710 | 21.893 | 21.442 | 20.631 | 20.453 | 20.703 | 20.691 |
| 7d | 22.845 | 22.434 | 22.446 | 22.175 | 22.819 | 22.552 | 22.145 | 22.070 | 22.115 | 22.149 |
| 30d | 26.289 | 25.526 | 25.480 | 25.268 | 25.879 | 25.767 | 25.225 | 25.174 | 25.195 | 25.237 |

## Next candle

- candle starting 2026-12-19 21:46 UTC, last close 1562.56
- P(up) 0.505, return quantiles (bp): {'05': -11.074, '10': -8.005, '25': -1.839, '40': -0.877, '50': 0.008, '60': 1.774, '75': 3.08, '90': 8.54, '95': 11.727}
- changepoint probability 0.0543, regime age 32.4 min
- agent weights: empirical 0.003, ewma 0.025, garch 0.005, har 0.913, bocpd 0.005, hmm 0.004, online_qr 0.012, lgbm 0.034

## Learning log

- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- HMM volatility states (sd, bp per minute): [6.28, 12.27, 39.22], current probabilities: [0.925, 0.073, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-19 21:55 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.243, 'l_abs': 0.51, 'l_hi': 0.668, 'l_lo': 0.618, 'b05': 0.529, 'b25': 0.542, 'b75': 0.51, 'b95': 0.477}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.1, 'ahead': [[1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.3], [1.2, 1.4], [1.2, 1.3], [1.2, 1.3], [1.3, 1.4], [1.3, 1.3], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [3.018, 3.63, 4.036, 4.521, 18.576, 5.058, 5.527, 19.898, 6.082, 5.9, 6.299, 6.312, 6.831, 7.085]}
- calibration offsets (in sigma): {'05': 0.1625, '10': 0.155, '25': 0.5025, '40': 0.43, '50': 0.005, '60': -0.44, '75': -0.2125, '90': -0.115, '95': -0.1625}
