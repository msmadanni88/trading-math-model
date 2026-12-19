# ETH-USD 60s candle generator - report

- generated: 2026-12-19 18:48 UTC
- last closed candle: 2026-12-19 18:48 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- OFF TRACK: 24h candle score 0.352 is below the naive 'typical candle' baseline 0.367
- 24h coverage of the 50% interval is 0.551

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.501 (672) [0.488, 0.515] | 0.501 (2877) [0.488, 0.514] | 0.511 (10358) [0.503, 0.521] | 0.511 (7386) [0.501, 0.522] | 0.441 (68) | 0.500 | flat +0.014 (noise 0.027) |
| colour_clear | 0.553 (757) | 0.548 (5436) [0.543, 0.552] | 0.547 (23383) [0.542, 0.552] | 0.531 (84779) [0.526, 0.535] | 0.545 (60541) [0.541, 0.548] | 0.556 (487) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.581 (160) | 0.596 (1067) [0.577, 0.622] | 0.575 (4483) [0.565, 0.587] | 0.582 (11242) [0.574, 0.590] | 0.582 (11242) [0.574, 0.590] | 0.606 (132) | 0.500 | flat +0.016 (noise 0.024) |
| colour_next | 0.544 (1433) | 0.536 (10033) [0.531, 0.541] | 0.533 (43039) [0.529, 0.537] | 0.522 (154517) [0.519, 0.525] | 0.531 (110168) [0.528, 0.534] | 0.541 (990) | 0.500 | flat +0.008 (noise 0.007) |
| colour_path | 0.491 (20062) | 0.501 (140462) [0.497, 0.505] | 0.502 (602546) [0.501, 0.503] | 0.501 (2163238) [0.501, 0.502] | 0.502 (1542352) [0.501, 0.502] | 0.501 (13783) | 0.500 | flat -0.000 (noise 0.003) |
| colour_strong | 0.518 (27) | 0.615 (309) [0.575, 0.662] | 0.592 (1223) [0.568, 0.616] | 0.611 (3002) [0.597, 0.625] | 0.611 (3002) [0.597, 0.625] | 0.614 (57) | 0.500 | flat +0.014 (noise 0.048) |
| reversal_k13_next | 0.439 (66) | 0.340 (341) [0.302, 0.381] | 0.324 (1740) [0.304, 0.344] | 0.317 (6896) [0.308, 0.325] | 0.324 (4791) [0.315, 0.335] | 0.366 (41) | 0.078 | flat +0.055 (noise 0.033) |
| reversal_k13_now | 0.575 (47) | 0.617 (339) [0.591, 0.645] | 0.585 (1532) [0.562, 0.607] | 0.576 (5548) [0.565, 0.587] | 0.575 (4076) [0.562, 0.589] | 0.618 (34) | 0.078 | flat +0.063 (noise 0.037) |
| reversal_k3_next | 0.577 (111) | 0.607 (692) [0.588, 0.627] | 0.611 (3331) [0.599, 0.626] | 0.597 (9820) [0.589, 0.604] | 0.600 (7380) [0.591, 0.609] | 0.699 (73) | 0.296 | flat +0.006 (noise 0.025) |
| reversal_k3_now | 0.935 (62) | 0.942 (445) [0.923, 0.960] | 0.933 (1938) [0.925, 0.943] | 0.935 (6393) [0.930, 0.940] | 0.933 (4630) [0.927, 0.938] | 0.972 (36) | 0.295 | flat +0.013 (noise 0.016) |
| reversal_k5_next | 0.517 (120) | 0.501 (680) [0.476, 0.526] | 0.489 (2176) [0.471, 0.509] | 0.486 (8078) [0.477, 0.496] | 0.483 (6088) [0.472, 0.495] | 0.563 (71) | 0.188 | flat +0.038 (noise 0.030) |
| reversal_k5_now | 0.763 (59) | 0.856 (388) [0.817, 0.891] | 0.826 (1710) [0.810, 0.843] | 0.819 (5948) [0.810, 0.828] | 0.812 (4337) [0.802, 0.823] | 0.896 (48) | 0.188 | flat +0.046 (noise 0.033) |
| reversal_k8_next | 0.527 (55) | 0.422 (502) [0.399, 0.452] | 0.406 (2208) [0.388, 0.426] | 0.399 (8268) [0.390, 0.408] | 0.400 (6162) [0.391, 0.410] | 0.485 (33) | 0.122 | flat +0.049 (noise 0.030) |
| reversal_k8_now | 0.698 (43) | 0.746 (350) [0.723, 0.769] | 0.707 (1637) [0.690, 0.724] | 0.699 (5725) [0.688, 0.709] | 0.693 (4138) [0.681, 0.705] | 0.818 (33) | 0.122 | flat +0.063 (noise 0.034) |
| overall | 0.497 (22154) | 0.506 (154904) [0.502, 0.510] | 0.506 (664734) [0.505, 0.508] | 0.505 (2384789) [0.504, 0.505] | 0.506 (1701508) [0.505, 0.506] | 0.507 (15210) | - | flat +0.001 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07804, 0.1164] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.537, 'levels': [{'threshold': 0.07804, 'calls_per_day': 141.9, 'win_rate': 0.6042}, {'threshold': 0.1164, 'calls_per_day': 35.8, 'win_rate': 0.623}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5335}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15253 | 0.376 | 0.534 (15048) | 0.575 (2094) | 0.776 (2651) |
| volatility: normal | 15253 | 0.385 | 0.531 (15199) | 0.587 (1525) | 0.775 (2361) |
| volatility: wild | 15253 | 0.391 | 0.534 (15215) | 0.572 (1177) | 0.771 (2193) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15298) | 0.574 (1654) | 0.785 (2349) |
| session: Europe 08-13 | 9600 | 0.385 | 0.540 (9562) | 0.600 (1077) | 0.781 (1552) |
| session: US 13-21 | 15219 | 0.387 | 0.536 (15044) | 0.590 (1461) | 0.751 (2448) |
| session: late 21-24 | 5580 | 0.376 | 0.525 (5558) | 0.520 (604) | 0.797 (856) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.232 | 0.214 | 0.566 | 0.566 | 0.625 | 0.182 | 0.281 | 4.275 |
| 6h | 360 | 0.253 | 0.249 | 0.535 | 0.543 | 0.568 | 0.180 | 0.326 | 2.527 |
| 24h | 1440 | 0.352 | 0.345 | 0.351 | 0.367 | 0.545 | 0.251 | 0.452 | 1.343 |
| 7d | 10080 | 0.382 | 0.376 | 0.307 | 0.340 | 0.536 | 0.266 | 0.497 | 1.276 |
| 30d | 43200 | 0.384 | 0.378 | 0.299 | 0.334 | 0.533 | 0.266 | 0.501 | 1.228 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.232 / 0.625 / 0.980; 2: 0.197 / 0.387 / 0.961; 3: 0.200 / 0.667 / 0.961; 4: 0.185 / 0.517 / 0.941; 5: 0.161 / 0.500 / 0.961; 6: 0.166 / 0.481 / 1.000; 7: 0.168 / 0.500 / 1.000; 8: 0.163 / 0.480 / 0.980; 9: 0.141 / 0.280 / 0.980; 10: 0.158 / 0.480 / 0.961; 11: 0.134 / 0.480 / 0.941; 12: 0.138 / 0.560 / 0.902; 13: 0.147 / 0.560 / 0.882; 14: 0.145 / 0.640 / 0.882; 15: 0.137 / 0.600 / 0.863
- 6h: 1: 0.253 / 0.568 / 0.752; 2: 0.243 / 0.504 / 0.746; 3: 0.237 / 0.542 / 0.732; 4: 0.235 / 0.487 / 0.744; 5: 0.236 / 0.507 / 0.749; 6: 0.238 / 0.527 / 0.806; 7: 0.245 / 0.534 / 0.758; 8: 0.234 / 0.500 / 0.761; 9: 0.232 / 0.495 / 0.803; 10: 0.233 / 0.500 / 0.778; 11: 0.227 / 0.486 / 0.769; 12: 0.233 / 0.518 / 0.746; 13: 0.228 / 0.482 / 0.749; 14: 0.224 / 0.491 / 0.783; 15: 0.230 / 0.486 / 0.778
- 24h: 1: 0.352 / 0.545 / 0.878; 2: 0.329 / 0.478 / 0.867; 3: 0.333 / 0.511 / 0.862; 4: 0.333 / 0.516 / 0.869; 5: 0.333 / 0.509 / 0.877; 6: 0.332 / 0.512 / 0.952; 7: 0.331 / 0.500 / 0.883; 8: 0.331 / 0.507 / 0.876; 9: 0.327 / 0.510 / 0.952; 10: 0.326 / 0.487 / 0.868; 11: 0.325 / 0.490 / 0.874; 12: 0.329 / 0.511 / 0.881; 13: 0.330 / 0.513 / 0.877; 14: 0.325 / 0.486 / 0.862; 15: 0.332 / 0.510 / 0.864
- 7d: 1: 0.382 / 0.536 / 0.896; 2: 0.370 / 0.508 / 0.914; 3: 0.367 / 0.497 / 0.900; 4: 0.366 / 0.500 / 0.904; 5: 0.367 / 0.499 / 0.898; 6: 0.367 / 0.496 / 0.893; 7: 0.364 / 0.499 / 0.893; 8: 0.365 / 0.503 / 0.904; 9: 0.365 / 0.503 / 0.884; 10: 0.366 / 0.503 / 0.903; 11: 0.363 / 0.502 / 0.893; 12: 0.365 / 0.506 / 0.899; 13: 0.365 / 0.506 / 0.894; 14: 0.361 / 0.490 / 0.901; 15: 0.364 / 0.495 / 0.913
- 30d: 1: 0.384 / 0.533 / 0.897; 2: 0.369 / 0.497 / 0.900; 3: 0.371 / 0.505 / 0.899; 4: 0.368 / 0.500 / 0.899; 5: 0.370 / 0.502 / 0.900; 6: 0.367 / 0.497 / 0.898; 7: 0.367 / 0.503 / 0.900; 8: 0.367 / 0.504 / 0.900; 9: 0.367 / 0.504 / 0.898; 10: 0.367 / 0.505 / 0.900; 11: 0.366 / 0.506 / 0.901; 12: 0.366 / 0.502 / 0.900; 13: 0.365 / 0.503 / 0.899; 14: 0.364 / 0.499 / 0.900; 15: 0.365 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.041 (body 0.025, range 0.056); 'price stays where it was' would score 0.085; colour right 0.618; typical miss of the close 9.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.099 (body 0.070, range 0.127); 'price stays where it was' would score 0.102; colour right 0.494; typical miss of the close 4.0 bp; chain ended on the right side 0.529 of 17 chains; n=360
- 24h: match 0.120 (body 0.082, range 0.159); 'price stays where it was' would score 0.138; colour right 0.508; typical miss of the close 11.3 bp; chain ended on the right side 0.449 of 89 chains; n=1440
- 7d: match 0.123 (body 0.079, range 0.167); 'price stays where it was' would score 0.134; colour right 0.499; typical miss of the close 13.5 bp; chain ended on the right side 0.492 of 665 chains; n=10080
- 30d: match 0.124 (body 0.079, range 0.168); 'price stays where it was' would score 0.136; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.499 of 2870 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.9; 2: 0.197 / 8.8; 3: 0.164 / 11.1; 4: 0.129 / 12.0; 5: 0.118 / 12.7; 6: 0.121 / 14.2; 7: 0.110 / 14.7; 8: 0.101 / 16.5; 9: 0.089 / 17.1; 10: 0.080 / 18.3; 11: 0.082 / 18.3; 12: 0.078 / 19.0; 13: 0.074 / 19.1; 14: 0.071 / 19.9; 15: 0.065 / 20.5

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 199602, probability skill vs chance 0.2718, widened contest next: False
  - now: threshold 0.8477, hit rate recent 0.9519 / long run 0.9376
    - 6h: 8 calls (32 a day), hit rate 1.000, chance 0.592, naive rule 0.865, lift 1.69x
    - 24h: 50 calls (50 a day), hit rate 0.960, chance 0.377, naive rule 0.678, lift 2.54x
    - 7d: 416 calls (59 a day), hit rate 0.942, chance 0.312, naive rule 0.543, lift 3.02x
    - 30d: 1918 calls (64 a day), hit rate 0.935, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5595, hit rate recent 0.6658 / long run 0.6184
    - 6h: 20 calls (81 a day), hit rate 0.700, chance 0.592, lift 1.18x
    - 24h: 89 calls (89 a day), hit rate 0.697, chance 0.377, lift 1.85x
    - 7d: 713 calls (102 a day), hit rate 0.614, chance 0.312, lift 1.97x
    - 30d: 3349 calls (112 a day), hit rate 0.615, chance 0.303, lift 2.03x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 534, 0.541; 0.40: 506, 0.564; 0.45: 455, 0.612; 0.50: 396, 0.665; 0.55: 346, 0.716; 0.60: 296, 0.761; 0.65: 244, 0.798; 0.70: 192, 0.836; 0.75: 145, 0.875; 0.80: 99, 0.909; 0.85: 44, 0.950; 0.90: 1, 0.929
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 601, 0.442; 0.35: 504, 0.485; 0.40: 408, 0.522; 0.45: 323, 0.557; 0.50: 231, 0.580; 0.55: 109, 0.615; 0.60: 24, 0.625; 0.65: 3, 0.679
- **K=5**: model 1797552000, labels learned 199600, probability skill vs chance 0.2738, widened contest next: False
  - now: threshold 0.6977, hit rate recent 0.8562 / long run 0.8334
    - 6h: 10 calls (41 a day), hit rate 1.000, chance 0.501, naive rule 0.860, lift 1.99x
    - 24h: 62 calls (62 a day), hit rate 0.871, chance 0.275, naive rule 0.641, lift 3.16x
    - 7d: 378 calls (54 a day), hit rate 0.857, chance 0.204, naive rule 0.470, lift 4.20x
    - 30d: 1700 calls (57 a day), hit rate 0.827, chance 0.194, naive rule 0.439, lift 4.26x
  - next: threshold 0.4228, hit rate recent 0.5662 / long run 0.4999
    - 6h: 19 calls (78 a day), hit rate 0.737, chance 0.501, lift 1.47x
    - 24h: 91 calls (91 a day), hit rate 0.582, chance 0.275, lift 2.12x
    - 7d: 696 calls (99 a day), hit rate 0.513, chance 0.204, lift 2.52x
    - 30d: 2204 calls (73 a day), hit rate 0.493, chance 0.194, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 423, 0.437; 0.35: 379, 0.476; 0.40: 312, 0.539; 0.45: 250, 0.600; 0.50: 192, 0.653; 0.55: 147, 0.702; 0.60: 115, 0.741; 0.65: 86, 0.779; 0.70: 56, 0.831; 0.75: 24, 0.865; 0.80: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 345, 0.404; 0.35: 260, 0.440; 0.40: 166, 0.475; 0.45: 70, 0.501; 0.50: 18, 0.545; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 199597, probability skill vs chance 0.2444, widened contest next: False
  - now: threshold 0.5797, hit rate recent 0.7648 / long run 0.7214
    - 6h: 8 calls (33 a day), hit rate 1.000, chance 0.436, naive rule 0.835, lift 2.30x
    - 24h: 44 calls (44 a day), hit rate 0.750, chance 0.211, naive rule 0.628, lift 3.55x
    - 7d: 331 calls (47 a day), hit rate 0.767, chance 0.137, naive rule 0.416, lift 5.59x
    - 30d: 1611 calls (54 a day), hit rate 0.709, chance 0.127, naive rule 0.377, lift 5.56x
  - next: threshold 0.3795, hit rate recent 0.4771 / long run 0.4148
    - 6h: 8 calls (33 a day), hit rate 0.375, chance 0.436, lift 0.86x
    - 24h: 44 calls (44 a day), hit rate 0.523, chance 0.211, lift 2.48x
    - 7d: 486 calls (69 a day), hit rate 0.432, chance 0.137, lift 3.15x
    - 30d: 2173 calls (72 a day), hit rate 0.407, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.417; 0.35: 226, 0.472; 0.40: 170, 0.532; 0.45: 123, 0.587; 0.50: 91, 0.633; 0.55: 70, 0.670; 0.60: 48, 0.721; 0.65: 28, 0.761; 0.70: 12, 0.778; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.364; 0.35: 95, 0.398; 0.40: 37, 0.424; 0.45: 10, 0.493; 0.50: 2, 0.528; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 199592, probability skill vs chance 0.2114, widened contest next: False
  - now: threshold 0.4783, hit rate recent 0.5954 / long run 0.589
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.375, naive rule 0.829, lift 1.67x
    - 24h: 44 calls (44 a day), hit rate 0.591, chance 0.159, naive rule 0.634, lift 3.72x
    - 7d: 328 calls (47 a day), hit rate 0.616, chance 0.093, naive rule 0.379, lift 6.63x
    - 30d: 1513 calls (50 a day), hit rate 0.586, chance 0.083, naive rule 0.328, lift 7.05x
  - next: threshold 0.3187, hit rate recent 0.3913 / long run 0.3272
    - 6h: 10 calls (42 a day), hit rate 0.400, chance 0.375, lift 1.07x
    - 24h: 52 calls (53 a day), hit rate 0.442, chance 0.159, lift 2.78x
    - 7d: 346 calls (50 a day), hit rate 0.350, chance 0.093, lift 3.76x
    - 30d: 1715 calls (57 a day), hit rate 0.325, chance 0.083, lift 3.91x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.403; 0.35: 115, 0.467; 0.40: 80, 0.528; 0.45: 58, 0.565; 0.50: 41, 0.598; 0.55: 26, 0.640; 0.60: 12, 0.648; 0.65: 2, 0.634
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.320; 0.35: 22, 0.371; 0.40: 5, 0.399; 0.45: 1, 0.429

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 26.272 | 7.58% | 0.967 | 0.717 | 0.249 | 0.529 | 0.428 |
| 6h | 12.618 | 17.38% | 0.950 | 0.656 | 0.251 | 0.502 | 0.574 |
| 24h | 21.239 | 5.87% | 0.926 | 0.551 | 0.250 | 0.508 | 0.511 |
| 7d | 22.030 | 3.07% | 0.903 | 0.506 | 0.250 | 0.515 | 0.553 |
| 30d | 25.276 | 4.00% | 0.901 | 0.502 | 0.250 | 0.515 | 0.698 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 28.425 | 29.231 | 30.528 | 26.012 | 30.742 | 28.564 | 19.108 | 18.652 | 26.562 | 26.272 |
| 6h | 15.273 | 13.246 | 14.668 | 12.530 | 13.916 | 14.738 | 11.363 | 11.367 | 12.803 | 12.618 |
| 24h | 22.563 | 21.742 | 22.029 | 21.292 | 22.398 | 21.944 | 21.022 | 20.911 | 21.259 | 21.239 |
| 7d | 22.729 | 22.306 | 22.330 | 22.060 | 22.693 | 22.452 | 22.005 | 21.941 | 22.000 | 22.030 |
| 30d | 26.329 | 25.564 | 25.520 | 25.309 | 25.917 | 25.806 | 25.260 | 25.210 | 25.235 | 25.276 |

## Next candle

- candle starting 2026-12-19 18:48 UTC, last close 1543.94
- P(up) 0.5403, return quantiles (bp): {'05': -10.923, '10': -7.82, '25': -6.534, '40': 0.074, '50': 0.132, '60': 0.654, '75': 5.769, '90': 7.402, '95': 11.069}
- changepoint probability 0.9775, regime age 4.3 min
- agent weights: empirical 0.003, ewma 0.028, garch 0.003, har 0.878, bocpd 0.004, hmm 0.003, online_qr 0.035, lgbm 0.047

## Learning log

- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- HMM volatility states (sd, bp per minute): [6.28, 12.27, 39.22], current probabilities: [0.082, 0.851, 0.066]
- live generator: {'versions': 60, 'latest_effective': '2026-12-19 19:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.317, 'l_abs': 0.644, 'l_hi': 0.691, 'l_lo': 0.623, 'b05': 0.584, 'b25': 0.6, 'b75': 0.692, 'b95': 0.601}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.2, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.3], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.2, 1.4], [1.2, 1.4]], 'cone_width': [4.223, 5.183, 5.647, 6.078, 26.519, 6.8, 7.582, 28.406, 8.682, 8.423, 8.993, 9.011, 9.753, 10.115]}
- calibration offsets (in sigma): {'05': 0.1835, '10': 0.157, '25': 0.3475, '40': 0.528, '50': 0.015, '60': -0.468, '75': -0.2975, '90': -0.277, '95': -0.2035}
