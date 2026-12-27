# ETH-USD 60s candle generator - report

- generated: 2026-12-27 23:41 UTC
- last closed candle: 2026-12-27 23:41 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.468 (94) | 0.475 (669) [0.451, 0.500] | 0.494 (2868) [0.481, 0.506] | 0.509 (11116) [0.501, 0.518] | 0.508 (8144) [0.499, 0.518] | 0.511 (94) | 0.500 | flat -0.022 (noise 0.027) |
| colour_clear | 0.548 (742) | 0.532 (5280) [0.523, 0.541] | 0.541 (22972) [0.537, 0.546] | 0.531 (90673) [0.527, 0.535] | 0.544 (66435) [0.540, 0.547] | 0.561 (742) | 0.500 | flat -0.017 (noise 0.010) |
| colour_confident | 0.611 (244) | 0.604 (1026) [0.583, 0.627] | 0.585 (4152) [0.573, 0.597] | 0.584 (12414) [0.577, 0.592] | 0.584 (12414) [0.577, 0.592] | 0.619 (291) | 0.500 | flat +0.002 (noise 0.022) |
| colour_next | 0.533 (1431) | 0.528 (10040) [0.524, 0.532] | 0.530 (42902) [0.527, 0.534] | 0.523 (165859) [0.520, 0.526] | 0.531 (121510) [0.528, 0.533] | 0.536 (1415) | 0.500 | flat -0.009 (noise 0.007) |
| colour_path | 0.498 (20034) | 0.500 (140560) [0.498, 0.502] | 0.502 (600551) [0.500, 0.503] | 0.501 (2321949) [0.501, 0.502] | 0.501 (1701063) [0.501, 0.502] | 0.510 (19810) | 0.500 | flat -0.002 (noise 0.003) |
| colour_strong | 0.628 (86) | 0.641 (217) [0.596, 0.697] | 0.616 (1058) [0.596, 0.637] | 0.614 (3278) [0.600, 0.627] | 0.614 (3278) [0.600, 0.627] | 0.671 (140) | 0.500 | flat +0.022 (noise 0.043) |
| reversal_k13_next | 0.271 (48) | 0.335 (331) [0.289, 0.387] | 0.319 (1654) [0.300, 0.340] | 0.318 (7272) [0.309, 0.326] | 0.325 (5167) [0.316, 0.335] | 0.364 (66) | 0.079 | flat -0.012 (noise 0.037) |
| reversal_k13_now | 0.527 (55) | 0.570 (395) [0.524, 0.623] | 0.577 (1559) [0.555, 0.599] | 0.576 (5986) [0.566, 0.587] | 0.575 (4514) [0.563, 0.588] | 0.549 (51) | 0.079 | flat -0.044 (noise 0.037) |
| reversal_k3_next | 0.636 (44) | 0.645 (664) [0.622, 0.671] | 0.628 (2966) [0.615, 0.641] | 0.601 (10580) [0.593, 0.608] | 0.604 (8140) [0.596, 0.613] | 0.625 (56) | 0.297 | flat +0.028 (noise 0.026) |
| reversal_k3_now | 0.935 (77) | 0.937 (475) [0.922, 0.949] | 0.937 (1980) [0.928, 0.946] | 0.935 (6912) [0.931, 0.940] | 0.933 (5149) [0.928, 0.939] | 0.947 (75) | 0.297 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.458 (48) | 0.476 (798) [0.449, 0.517] | 0.484 (2646) [0.469, 0.501] | 0.486 (8976) [0.477, 0.495] | 0.483 (6986) [0.473, 0.494] | 0.448 (58) | 0.190 | flat -0.033 (noise 0.026) |
| reversal_k5_now | 0.811 (53) | 0.835 (407) [0.812, 0.859] | 0.831 (1671) [0.814, 0.847] | 0.821 (6414) [0.812, 0.829] | 0.815 (4803) [0.806, 0.825] | 0.823 (62) | 0.190 | flat -0.019 (noise 0.026) |
| reversal_k8_next | 0.396 (53) | 0.419 (365) [0.396, 0.446] | 0.406 (1982) [0.389, 0.423] | 0.400 (8677) [0.392, 0.409] | 0.402 (6571) [0.393, 0.412] | 0.375 (64) | 0.122 | flat -0.014 (noise 0.034) |
| reversal_k8_now | 0.653 (49) | 0.721 (376) [0.673, 0.777] | 0.717 (1574) [0.697, 0.739] | 0.701 (6142) [0.690, 0.711] | 0.696 (4555) [0.685, 0.708] | 0.710 (69) | 0.123 | flat -0.042 (noise 0.035) |
| overall | 0.502 (21986) | 0.504 (155080) [0.502, 0.506] | 0.506 (662353) [0.505, 0.508] | 0.505 (2559883) [0.504, 0.505] | 0.506 (1876602) [0.505, 0.506] | 0.514 (21820) | - | flat -0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07749, 0.1119] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5293, 'levels': [{'threshold': 0.07749, 'calls_per_day': 149.1, 'win_rate': 0.6145}, {'threshold': 0.1119, 'calls_per_day': 38.1, 'win_rate': 0.6567}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5299}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15351 | 0.373 | 0.532 (15150) | 0.580 (2041) | 0.774 (2626) |
| volatility: normal | 15350 | 0.382 | 0.531 (15289) | 0.603 (1452) | 0.787 (2469) |
| volatility: wild | 15351 | 0.388 | 0.533 (15309) | 0.574 (1141) | 0.771 (2172) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.591 (1610) | 0.784 (2422) |
| session: Europe 08-13 | 9600 | 0.383 | 0.540 (9555) | 0.603 (987) | 0.771 (1557) |
| session: US 13-21 | 15351 | 0.384 | 0.536 (15168) | 0.593 (1438) | 0.776 (2443) |
| session: late 21-24 | 5741 | 0.374 | 0.517 (5725) | 0.527 (599) | 0.774 (845) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.350 | 0.335 | 0.254 | 0.254 | 0.483 | 0.254 | 0.446 | 1.250 |
| 6h | 360 | 0.363 | 0.350 | 0.286 | 0.301 | 0.517 | 0.258 | 0.469 | 1.439 |
| 24h | 1440 | 0.372 | 0.365 | 0.273 | 0.306 | 0.533 | 0.264 | 0.481 | 1.253 |
| 7d | 10080 | 0.376 | 0.371 | 0.282 | 0.316 | 0.530 | 0.263 | 0.490 | 1.254 |
| 30d | 43200 | 0.380 | 0.376 | 0.296 | 0.331 | 0.530 | 0.263 | 0.497 | 1.238 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.350 / 0.483 / 0.833; 2: 0.325 / 0.483 / 0.750; 3: 0.337 / 0.517 / 0.767; 4: 0.346 / 0.517 / 0.817; 5: 0.332 / 0.483 / 0.750; 6: 0.328 / 0.417 / 0.767; 7: 0.336 / 0.517 / 0.817; 8: 0.331 / 0.467 / 0.850; 9: 0.350 / 0.533 / 0.817; 10: 0.336 / 0.483 / 0.800; 11: 0.345 / 0.550 / 0.800; 12: 0.335 / 0.500 / 0.817; 13: 0.343 / 0.550 / 0.800; 14: 0.312 / 0.467 / 0.783; 15: 0.347 / 0.583 / 0.750
- 6h: 1: 0.363 / 0.517 / 0.881; 2: 0.348 / 0.503 / 0.794; 3: 0.346 / 0.506 / 0.789; 4: 0.329 / 0.453 / 0.789; 5: 0.356 / 0.542 / 0.786; 6: 0.329 / 0.436 / 0.781; 7: 0.343 / 0.522 / 0.778; 8: 0.347 / 0.539 / 0.803; 9: 0.332 / 0.483 / 0.778; 10: 0.347 / 0.556 / 0.794; 11: 0.337 / 0.514 / 0.803; 12: 0.338 / 0.536 / 0.811; 13: 0.332 / 0.486 / 0.789; 14: 0.340 / 0.542 / 0.808; 15: 0.340 / 0.531 / 0.778
- 24h: 1: 0.372 / 0.533 / 0.888; 2: 0.358 / 0.502 / 0.881; 3: 0.361 / 0.529 / 0.881; 4: 0.353 / 0.490 / 0.883; 5: 0.360 / 0.520 / 0.881; 6: 0.354 / 0.497 / 0.886; 7: 0.354 / 0.502 / 0.885; 8: 0.357 / 0.525 / 0.892; 9: 0.352 / 0.507 / 0.891; 10: 0.352 / 0.506 / 0.896; 11: 0.356 / 0.515 / 0.898; 12: 0.355 / 0.508 / 0.900; 13: 0.348 / 0.491 / 0.900; 14: 0.354 / 0.517 / 0.899; 15: 0.353 / 0.529 / 0.896
- 7d: 1: 0.376 / 0.530 / 0.891; 2: 0.360 / 0.487 / 0.898; 3: 0.365 / 0.512 / 0.898; 4: 0.359 / 0.490 / 0.898; 5: 0.362 / 0.503 / 0.898; 6: 0.363 / 0.510 / 0.897; 7: 0.361 / 0.501 / 0.897; 8: 0.359 / 0.503 / 0.898; 9: 0.359 / 0.498 / 0.898; 10: 0.357 / 0.495 / 0.899; 11: 0.358 / 0.497 / 0.899; 12: 0.359 / 0.503 / 0.899; 13: 0.357 / 0.499 / 0.898; 14: 0.360 / 0.506 / 0.899; 15: 0.358 / 0.502 / 0.898
- 30d: 1: 0.380 / 0.530 / 0.895; 2: 0.366 / 0.496 / 0.899; 3: 0.369 / 0.507 / 0.900; 4: 0.365 / 0.498 / 0.899; 5: 0.367 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.899; 7: 0.365 / 0.502 / 0.900; 8: 0.364 / 0.504 / 0.900; 9: 0.365 / 0.506 / 0.900; 10: 0.364 / 0.502 / 0.900; 11: 0.364 / 0.505 / 0.900; 12: 0.363 / 0.503 / 0.900; 13: 0.364 / 0.504 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.363 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.061 (body 0.043, range 0.079); 'price stays where it was' would score 0.063; colour right 0.600; typical miss of the close 23.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.091 (body 0.056, range 0.126); 'price stays where it was' would score 0.120; colour right 0.528; typical miss of the close 14.9 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.127 (body 0.085, range 0.170); 'price stays where it was' would score 0.140; colour right 0.531; typical miss of the close 8.3 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.123 (body 0.081, range 0.166); 'price stays where it was' would score 0.131; colour right 0.502; typical miss of the close 11.5 bp; chain ended on the right side 0.482 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.162); 'price stays where it was' would score 0.132; colour right 0.504; typical miss of the close 14.0 bp; chain ended on the right side 0.495 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.191 / 8.3; 3: 0.160 / 10.4; 4: 0.130 / 11.2; 5: 0.118 / 11.9; 6: 0.122 / 13.4; 7: 0.101 / 14.1; 8: 0.098 / 15.9; 9: 0.090 / 16.2; 10: 0.077 / 17.5; 11: 0.078 / 17.6; 12: 0.073 / 18.3; 13: 0.068 / 18.8; 14: 0.063 / 19.3; 15: 0.060 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 211415, probability skill vs chance 0.2282, widened contest next: False
  - now: threshold 0.8435, hit rate recent 0.9312 / long run 0.9384
    - 6h: 16 calls (65 a day), hit rate 0.875, chance 0.289, naive rule 0.497, lift 3.03x
    - 24h: 76 calls (76 a day), hit rate 0.947, chance 0.314, naive rule 0.545, lift 3.02x
    - 7d: 492 calls (70 a day), hit rate 0.939, chance 0.304, naive rule 0.531, lift 3.09x
    - 30d: 1995 calls (67 a day), hit rate 0.937, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5883, hit rate recent 0.6369 / long run 0.6386
    - 6h: 8 calls (32 a day), hit rate 0.500, chance 0.289, lift 1.73x
    - 24h: 57 calls (57 a day), hit rate 0.632, chance 0.314, lift 2.01x
    - 7d: 604 calls (86 a day), hit rate 0.639, chance 0.304, lift 2.10x
    - 30d: 2926 calls (98 a day), hit rate 0.626, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 535, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.608; 0.50: 396, 0.663; 0.55: 344, 0.717; 0.60: 296, 0.763; 0.65: 246, 0.801; 0.70: 192, 0.841; 0.75: 143, 0.878; 0.80: 98, 0.916; 0.85: 49, 0.947; 0.90: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 609, 0.439; 0.35: 515, 0.480; 0.40: 423, 0.517; 0.45: 340, 0.551; 0.50: 251, 0.574; 0.55: 129, 0.609; 0.60: 32, 0.636; 0.65: 4, 0.707
- **K=5**: model 1797552000, labels learned 211413, probability skill vs chance 0.2194, widened contest next: True
  - now: threshold 0.7018, hit rate recent 0.8281 / long run 0.8333
    - 6h: 16 calls (65 a day), hit rate 0.875, chance 0.187, naive rule 0.432, lift 4.68x
    - 24h: 63 calls (63 a day), hit rate 0.825, chance 0.194, naive rule 0.445, lift 4.25x
    - 7d: 412 calls (59 a day), hit rate 0.828, chance 0.195, naive rule 0.453, lift 4.24x
    - 30d: 1681 calls (56 a day), hit rate 0.832, chance 0.194, naive rule 0.442, lift 4.29x
  - next: threshold 0.4741, hit rate recent 0.4523 / long run 0.483
    - 6h: 11 calls (45 a day), hit rate 0.273, chance 0.187, lift 1.46x
    - 24h: 59 calls (59 a day), hit rate 0.441, chance 0.194, lift 2.27x
    - 7d: 676 calls (97 a day), hit rate 0.467, chance 0.195, lift 2.39x
    - 30d: 2650 calls (88 a day), hit rate 0.485, chance 0.194, lift 2.50x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.439; 0.35: 377, 0.478; 0.40: 312, 0.537; 0.45: 251, 0.597; 0.50: 195, 0.650; 0.55: 146, 0.703; 0.60: 113, 0.746; 0.65: 83, 0.783; 0.70: 54, 0.837; 0.75: 24, 0.868; 0.80: 1, 0.971
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 357, 0.398; 0.35: 269, 0.436; 0.40: 175, 0.470; 0.45: 80, 0.497; 0.50: 21, 0.554; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1798329600, labels learned 211410, probability skill vs chance 0.1984, widened contest next: True
  - now: threshold 0.5786, hit rate recent 0.6741 / long run 0.7174
    - 6h: 19 calls (78 a day), hit rate 0.579, chance 0.120, naive rule 0.336, lift 4.82x
    - 24h: 69 calls (69 a day), hit rate 0.710, chance 0.122, naive rule 0.364, lift 5.82x
    - 7d: 397 calls (57 a day), hit rate 0.698, chance 0.122, naive rule 0.376, lift 5.70x
    - 30d: 1584 calls (53 a day), hit rate 0.722, chance 0.126, naive rule 0.379, lift 5.71x
  - next: threshold 0.3836, hit rate recent 0.3784 / long run 0.4122
    - 6h: 9 calls (37 a day), hit rate 0.222, chance 0.120, lift 1.85x
    - 24h: 64 calls (64 a day), hit rate 0.375, chance 0.122, lift 3.07x
    - 7d: 388 calls (55 a day), hit rate 0.407, chance 0.122, lift 3.33x
    - 30d: 1981 calls (66 a day), hit rate 0.406, chance 0.126, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.417; 0.35: 224, 0.471; 0.40: 167, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.634; 0.55: 68, 0.682; 0.60: 48, 0.733; 0.65: 28, 0.766; 0.70: 11, 0.792; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 178, 0.361; 0.35: 98, 0.393; 0.40: 34, 0.416; 0.45: 8, 0.480; 0.50: 1, 0.500
- **K=13**: model 1798156800, labels learned 211405, probability skill vs chance 0.1782, widened contest next: True
  - now: threshold 0.4782, hit rate recent 0.5227 / long run 0.5732
    - 6h: 16 calls (67 a day), hit rate 0.375, chance 0.077, naive rule 0.289, lift 4.88x
    - 24h: 51 calls (52 a day), hit rate 0.549, chance 0.075, naive rule 0.303, lift 7.28x
    - 7d: 398 calls (57 a day), hit rate 0.548, chance 0.077, naive rule 0.322, lift 7.08x
    - 30d: 1551 calls (52 a day), hit rate 0.579, chance 0.082, naive rule 0.328, lift 7.10x
  - next: threshold 0.2987, hit rate recent 0.3452 / long run 0.3335
    - 6h: 17 calls (71 a day), hit rate 0.294, chance 0.077, lift 3.83x
    - 24h: 66 calls (67 a day), hit rate 0.364, chance 0.075, lift 4.82x
    - 7d: 363 calls (52 a day), hit rate 0.331, chance 0.077, lift 4.27x
    - 30d: 1668 calls (56 a day), hit rate 0.323, chance 0.082, lift 3.96x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.398; 0.35: 113, 0.466; 0.40: 81, 0.515; 0.45: 60, 0.561; 0.50: 42, 0.594; 0.55: 27, 0.635; 0.60: 13, 0.659; 0.65: 3, 0.674; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.319; 0.35: 22, 0.350; 0.40: 5, 0.360; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 26.750 | 8.27% | 0.850 | 0.517 | 0.253 | 0.450 | 0.171 |
| 6h | 19.496 | 4.07% | 0.897 | 0.500 | 0.252 | 0.464 | 0.327 |
| 24h | 14.687 | 2.80% | 0.888 | 0.500 | 0.250 | 0.517 | 0.396 |
| 7d | 19.151 | 2.86% | 0.898 | 0.500 | 0.250 | 0.513 | 0.537 |
| 30d | 23.872 | 3.54% | 0.900 | 0.500 | 0.250 | 0.516 | 0.687 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 29.163 | 26.880 | 27.275 | 26.850 | 27.174 | 27.141 | 26.373 | 26.698 | 26.689 | 26.750 |
| 6h | 20.324 | 20.009 | 19.826 | 19.523 | 19.981 | 19.648 | 19.562 | 19.429 | 19.473 | 19.496 |
| 24h | 15.111 | 14.922 | 14.832 | 14.717 | 15.063 | 14.944 | 14.683 | 14.646 | 14.661 | 14.687 |
| 7d | 19.716 | 19.333 | 19.363 | 19.197 | 19.650 | 19.462 | 19.136 | 19.107 | 19.120 | 19.151 |
| 30d | 24.749 | 24.140 | 24.123 | 23.910 | 24.509 | 24.387 | 23.861 | 23.811 | 23.831 | 23.872 |

## Next candle

- candle starting 2026-12-27 23:41 UTC, last close 1573.97
- P(up) 0.4865, return quantiles (bp): {'05': -14.161, '10': -10.619, '25': -5.6, '40': -2.733, '50': -0.145, '60': 1.076, '75': 3.865, '90': 8.797, '95': 12.912}
- changepoint probability 0.0471, regime age 113.2 min
- agent weights: empirical 0.003, ewma 0.021, garch 0.041, har 0.222, bocpd 0.010, hmm 0.041, online_qr 0.229, lgbm 0.433

## Learning log

- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- HMM volatility states (sd, bp per minute): [4.36, 9.08, 25.24], current probabilities: [0.337, 0.642, 0.022]
- live generator: {'versions': 60, 'latest_effective': '2026-12-27 23:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.426, 'l_abs': 0.724, 'l_hi': 0.734, 'l_lo': 0.664, 'b05': 0.783, 'b25': 0.752, 'b75': 0.694, 'b95': 0.767}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.6], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.6]], 'cone_width': [2.546, 3.125, 3.544, 4.387, 5.539, 5.995, 5.811, 6.558, 6.523, 6.586, 6.893, 7.944, 7.626, 9.282]}
- calibration offsets (in sigma): {'05': -0.03, '10': -0.04, '25': -0.03, '40': -0.06, '50': 0.0, '60': -0.03, '75': -0.07, '90': -0.08, '95': -0.03}
