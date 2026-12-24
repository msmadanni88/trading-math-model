# ETH-USD 60s candle generator - report

- generated: 2026-12-24 21:41 UTC
- last closed candle: 2026-12-24 21:41 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: reversal_k5_now 0.818 in the last 7 days, -0.057 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.469 (96) | 0.489 (664) [0.475, 0.504] | 0.495 (2869) [0.484, 0.508] | 0.510 (10830) [0.502, 0.519] | 0.510 (7858) [0.500, 0.520] | 0.419 (86) | 0.500 | flat -0.011 (noise 0.027) |
| colour_clear | 0.517 (735) | 0.540 (5121) [0.530, 0.550] | 0.544 (23079) [0.539, 0.550] | 0.531 (88393) [0.527, 0.535] | 0.544 (64155) [0.541, 0.547] | 0.515 (693) | 0.500 | flat -0.008 (noise 0.010) |
| colour_confident | 0.658 (149) | 0.609 (952) [0.591, 0.630] | 0.581 (4152) [0.568, 0.594] | 0.584 (11867) [0.576, 0.592] | 0.584 (11867) [0.576, 0.592] | 0.570 (135) | 0.500 | flat +0.012 (noise 0.023) |
| colour_next | 0.534 (1435) | 0.533 (9908) [0.527, 0.538] | 0.532 (42904) [0.528, 0.536] | 0.523 (161560) [0.520, 0.526] | 0.531 (117211) [0.528, 0.533] | 0.523 (1298) | 0.500 | flat +0.003 (noise 0.007) |
| colour_path | 0.502 (20090) | 0.500 (138635) [0.497, 0.503] | 0.502 (600579) [0.501, 0.503] | 0.501 (2261763) [0.501, 0.502] | 0.502 (1640877) [0.501, 0.502] | 0.498 (18172) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.538 (26) | 0.584 (197) [0.548, 0.616] | 0.587 (1064) [0.561, 0.614] | 0.611 (3120) [0.597, 0.624] | 0.611 (3120) [0.597, 0.624] | 0.800 (20) | 0.500 | flat -0.039 (noise 0.045) |
| reversal_k13_next | 0.408 (49) | 0.351 (362) [0.303, 0.400] | 0.319 (1691) [0.300, 0.339] | 0.317 (7136) [0.309, 0.326] | 0.325 (5031) [0.316, 0.335] | 0.442 (43) | 0.079 | flat +0.023 (noise 0.035) |
| reversal_k13_now | 0.614 (57) | 0.609 (345) [0.565, 0.652] | 0.593 (1529) [0.568, 0.618] | 0.578 (5805) [0.568, 0.589] | 0.577 (4333) [0.565, 0.591] | 0.500 (58) | 0.079 | flat -0.026 (noise 0.037) |
| reversal_k3_next | 0.660 (106) | 0.627 (778) [0.605, 0.652] | 0.620 (3184) [0.608, 0.632] | 0.599 (10395) [0.592, 0.606] | 0.603 (7955) [0.594, 0.611] | 0.691 (84) | 0.297 | flat +0.013 (noise 0.025) |
| reversal_k3_now | 0.950 (60) | 0.932 (396) [0.911, 0.952] | 0.935 (1933) [0.926, 0.945] | 0.935 (6677) [0.930, 0.940] | 0.933 (4914) [0.927, 0.938] | 0.969 (64) | 0.296 | flat -0.022 (noise 0.016) |
| reversal_k5_next | 0.477 (111) | 0.474 (953) [0.451, 0.499] | 0.481 (2677) [0.467, 0.498] | 0.485 (8808) [0.476, 0.494] | 0.482 (6818) [0.471, 0.493] | 0.649 (57) | 0.189 | flat -0.017 (noise 0.026) |
| reversal_k5_now | 0.833 (60) | 0.818 (406) [0.790, 0.847] | 0.829 (1711) [0.812, 0.845] | 0.820 (6245) [0.811, 0.828] | 0.814 (4634) [0.804, 0.824] | 0.939 (49) | 0.189 | down -0.057 (noise 0.025) |
| reversal_k8_next | 0.407 (59) | 0.443 (366) [0.416, 0.474] | 0.405 (2055) [0.388, 0.425] | 0.400 (8520) [0.391, 0.409] | 0.401 (6414) [0.392, 0.412] | 0.543 (46) | 0.122 | flat +0.043 (noise 0.033) |
| reversal_k8_now | 0.709 (55) | 0.749 (326) [0.690, 0.809] | 0.722 (1585) [0.701, 0.744] | 0.701 (5970) [0.690, 0.712] | 0.696 (4383) [0.684, 0.709] | 0.722 (54) | 0.123 | flat +0.013 (noise 0.039) |
| overall | 0.507 (22178) | 0.505 (153139) [0.502, 0.507] | 0.506 (662717) [0.505, 0.508] | 0.505 (2493709) [0.504, 0.506] | 0.506 (1810428) [0.505, 0.507] | 0.504 (20011) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07382, 0.1063] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5305, 'levels': [{'threshold': 0.07382, 'calls_per_day': 142.6, 'win_rate': 0.5892}, {'threshold': 0.1063, 'calls_per_day': 33.9, 'win_rate': 0.5934}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42903, 'rate': 0.5315}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15311 | 0.375 | 0.533 (15109) | 0.572 (1870) | 0.774 (2646) |
| volatility: normal | 15310 | 0.383 | 0.530 (15254) | 0.599 (1452) | 0.792 (2395) |
| volatility: wild | 15311 | 0.389 | 0.533 (15271) | 0.570 (1178) | 0.771 (2154) |
| session: Asia 00-08 | 15360 | 0.381 | 0.529 (15297) | 0.579 (1549) | 0.781 (2379) |
| session: Europe 08-13 | 9600 | 0.383 | 0.539 (9560) | 0.592 (999) | 0.778 (1560) |
| session: US 13-21 | 15351 | 0.385 | 0.536 (15175) | 0.592 (1413) | 0.772 (2430) |
| session: late 21-24 | 5621 | 0.376 | 0.519 (5602) | 0.527 (539) | 0.798 (826) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.376 | 0.382 | 0.307 | 0.307 | 0.467 | 0.206 | 0.546 | 1.402 |
| 6h | 360 | 0.378 | 0.385 | 0.294 | 0.345 | 0.507 | 0.250 | 0.507 | 1.554 |
| 24h | 1440 | 0.371 | 0.369 | 0.293 | 0.328 | 0.523 | 0.253 | 0.489 | 1.251 |
| 7d | 10080 | 0.374 | 0.370 | 0.294 | 0.327 | 0.529 | 0.260 | 0.487 | 1.236 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.333 | 0.531 | 0.265 | 0.499 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.376 / 0.467 / 0.950; 2: 0.396 / 0.517 / 0.967; 3: 0.404 / 0.500 / 0.983; 4: 0.389 / 0.450 / 0.967; 5: 0.394 / 0.567 / 0.967; 6: 0.384 / 0.500 / 1.000; 7: 0.419 / 0.550 / 1.000; 8: 0.389 / 0.500 / 1.000; 9: 0.393 / 0.500 / 1.000; 10: 0.400 / 0.500 / 1.000; 11: 0.403 / 0.433 / 1.000; 12: 0.413 / 0.567 / 1.000; 13: 0.410 / 0.533 / 1.000; 14: 0.399 / 0.533 / 1.000; 15: 0.392 / 0.467 / 1.000
- 6h: 1: 0.378 / 0.507 / 0.911; 2: 0.357 / 0.454 / 0.944; 3: 0.376 / 0.493 / 0.944; 4: 0.357 / 0.437 / 0.933; 5: 0.355 / 0.443 / 0.944; 6: 0.377 / 0.521 / 0.939; 7: 0.372 / 0.479 / 0.936; 8: 0.364 / 0.465 / 0.947; 9: 0.376 / 0.529 / 0.939; 10: 0.370 / 0.496 / 0.925; 11: 0.370 / 0.471 / 0.942; 12: 0.384 / 0.557 / 0.908; 13: 0.374 / 0.543 / 0.919; 14: 0.364 / 0.501 / 0.881; 15: 0.356 / 0.468 / 0.878
- 24h: 1: 0.371 / 0.523 / 0.894; 2: 0.358 / 0.475 / 0.907; 3: 0.363 / 0.501 / 0.910; 4: 0.362 / 0.498 / 0.908; 5: 0.360 / 0.498 / 0.915; 6: 0.364 / 0.523 / 0.923; 7: 0.364 / 0.505 / 0.924; 8: 0.356 / 0.485 / 0.923; 9: 0.363 / 0.518 / 0.923; 10: 0.354 / 0.479 / 0.922; 11: 0.354 / 0.481 / 0.929; 12: 0.363 / 0.519 / 0.921; 13: 0.356 / 0.509 / 0.914; 14: 0.357 / 0.496 / 0.908; 15: 0.353 / 0.479 / 0.908
- 7d: 1: 0.374 / 0.529 / 0.890; 2: 0.358 / 0.488 / 0.901; 3: 0.362 / 0.505 / 0.900; 4: 0.358 / 0.495 / 0.900; 5: 0.361 / 0.503 / 0.904; 6: 0.360 / 0.500 / 0.932; 7: 0.360 / 0.507 / 0.900; 8: 0.357 / 0.497 / 0.901; 9: 0.359 / 0.507 / 0.932; 10: 0.357 / 0.496 / 0.900; 11: 0.357 / 0.496 / 0.901; 12: 0.357 / 0.505 / 0.902; 13: 0.356 / 0.500 / 0.901; 14: 0.358 / 0.503 / 0.908; 15: 0.357 / 0.496 / 0.910
- 30d: 1: 0.382 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.901; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.498 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.506 / 0.900; 10: 0.365 / 0.501 / 0.901; 11: 0.365 / 0.505 / 0.900; 12: 0.364 / 0.503 / 0.900; 13: 0.365 / 0.504 / 0.900; 14: 0.364 / 0.502 / 0.901; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.188 (body 0.120, range 0.257); 'price stays where it was' would score 0.162; colour right 0.533; typical miss of the close 10.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.125 (body 0.078, range 0.173); 'price stays where it was' would score 0.137; colour right 0.490; typical miss of the close 15.5 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.110 (body 0.069, range 0.152); 'price stays where it was' would score 0.120; colour right 0.514; typical miss of the close 14.3 bp; chain ended on the right side 0.396 of 96 chains; n=1440
- 7d: match 0.121 (body 0.079, range 0.162); 'price stays where it was' would score 0.133; colour right 0.500; typical miss of the close 13.2 bp; chain ended on the right side 0.477 of 664 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.163); 'price stays where it was' would score 0.135; colour right 0.503; typical miss of the close 14.3 bp; chain ended on the right side 0.493 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.8; 2: 0.192 / 8.7; 3: 0.163 / 10.9; 4: 0.127 / 11.6; 5: 0.115 / 12.3; 6: 0.121 / 13.8; 7: 0.104 / 14.4; 8: 0.100 / 16.1; 9: 0.090 / 16.5; 10: 0.077 / 18.0; 11: 0.078 / 18.1; 12: 0.074 / 18.6; 13: 0.071 / 19.0; 14: 0.065 / 19.6; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 206975, probability skill vs chance 0.2365, widened contest next: False
  - now: threshold 0.8143, hit rate recent 0.9641 / long run 0.94
    - 6h: 15 calls (61 a day), hit rate 1.000, chance 0.299, naive rule 0.502, lift 3.35x
    - 24h: 72 calls (72 a day), hit rate 0.972, chance 0.302, naive rule 0.532, lift 3.22x
    - 7d: 415 calls (59 a day), hit rate 0.945, chance 0.313, naive rule 0.551, lift 3.02x
    - 30d: 1934 calls (64 a day), hit rate 0.938, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5836, hit rate recent 0.6867 / long run 0.6342
    - 6h: 22 calls (89 a day), hit rate 0.727, chance 0.299, lift 2.44x
    - 24h: 92 calls (92 a day), hit rate 0.696, chance 0.302, lift 2.30x
    - 7d: 783 calls (112 a day), hit rate 0.633, chance 0.313, lift 2.02x
    - 30d: 3132 calls (104 a day), hit rate 0.625, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.541; 0.40: 509, 0.563; 0.45: 458, 0.608; 0.50: 398, 0.664; 0.55: 346, 0.717; 0.60: 298, 0.762; 0.65: 246, 0.802; 0.70: 193, 0.841; 0.75: 145, 0.878; 0.80: 99, 0.918; 0.85: 48, 0.946; 0.90: 2, 0.940
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 607, 0.441; 0.35: 512, 0.482; 0.40: 419, 0.521; 0.45: 336, 0.555; 0.50: 246, 0.577; 0.55: 123, 0.614; 0.60: 29, 0.632; 0.65: 4, 0.700
- **K=5**: model 1797552000, labels learned 206973, probability skill vs chance 0.2353, widened contest next: False
  - now: threshold 0.7004, hit rate recent 0.895 / long run 0.8382
    - 6h: 10 calls (41 a day), hit rate 1.000, chance 0.195, naive rule 0.474, lift 5.12x
    - 24h: 54 calls (54 a day), hit rate 0.944, chance 0.199, naive rule 0.478, lift 4.76x
    - 7d: 411 calls (59 a day), hit rate 0.835, chance 0.207, naive rule 0.480, lift 4.04x
    - 30d: 1697 calls (57 a day), hit rate 0.833, chance 0.195, naive rule 0.442, lift 4.28x
  - next: threshold 0.4667, hit rate recent 0.5782 / long run 0.4886
    - 6h: 17 calls (69 a day), hit rate 0.647, chance 0.195, lift 3.31x
    - 24h: 63 calls (63 a day), hit rate 0.619, chance 0.199, lift 3.12x
    - 7d: 921 calls (132 a day), hit rate 0.483, chance 0.207, lift 2.34x
    - 30d: 2663 calls (89 a day), hit rate 0.484, chance 0.195, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.478; 0.40: 312, 0.539; 0.45: 251, 0.599; 0.50: 194, 0.652; 0.55: 146, 0.707; 0.60: 114, 0.747; 0.65: 85, 0.785; 0.70: 55, 0.837; 0.75: 24, 0.866; 0.80: 1, 0.952
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 353, 0.401; 0.35: 267, 0.439; 0.40: 173, 0.473; 0.45: 77, 0.501; 0.50: 20, 0.545; 0.55: 4, 0.469; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 206970, probability skill vs chance 0.2227, widened contest next: False
  - now: threshold 0.5673, hit rate recent 0.7464 / long run 0.7277
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.154, naive rule 0.495, lift 5.98x
    - 24h: 59 calls (59 a day), hit rate 0.712, chance 0.134, naive rule 0.409, lift 5.32x
    - 7d: 344 calls (49 a day), hit rate 0.744, chance 0.136, naive rule 0.424, lift 5.47x
    - 30d: 1578 calls (53 a day), hit rate 0.722, chance 0.127, naive rule 0.378, lift 5.68x
  - next: threshold 0.3784, hit rate recent 0.4973 / long run 0.4257
    - 6h: 16 calls (66 a day), hit rate 0.625, chance 0.154, lift 4.05x
    - 24h: 51 calls (51 a day), hit rate 0.510, chance 0.134, lift 3.81x
    - 7d: 366 calls (52 a day), hit rate 0.454, chance 0.136, lift 3.33x
    - 30d: 2031 calls (68 a day), hit rate 0.406, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.417; 0.35: 225, 0.472; 0.40: 168, 0.536; 0.45: 122, 0.591; 0.50: 91, 0.637; 0.55: 68, 0.682; 0.60: 48, 0.729; 0.65: 28, 0.762; 0.70: 11, 0.786; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.363; 0.35: 97, 0.395; 0.40: 35, 0.416; 0.45: 9, 0.471; 0.50: 1, 0.524
- **K=13**: model 1796515200, labels learned 206965, probability skill vs chance 0.1935, widened contest next: True
  - now: threshold 0.4447, hit rate recent 0.526 / long run 0.5878
    - 6h: 14 calls (58 a day), hit rate 0.286, chance 0.071, naive rule 0.297, lift 4.02x
    - 24h: 63 calls (64 a day), hit rate 0.492, chance 0.074, naive rule 0.313, lift 6.68x
    - 7d: 365 calls (52 a day), hit rate 0.592, chance 0.090, naive rule 0.387, lift 6.59x
    - 30d: 1538 calls (51 a day), hit rate 0.585, chance 0.082, naive rule 0.329, lift 7.12x
  - next: threshold 0.3149, hit rate recent 0.4073 / long run 0.3366
    - 6h: 11 calls (46 a day), hit rate 0.636, chance 0.071, lift 8.96x
    - 24h: 47 calls (47 a day), hit rate 0.426, chance 0.074, lift 5.78x
    - 7d: 359 calls (51 a day), hit rate 0.365, chance 0.090, lift 4.07x
    - 30d: 1685 calls (56 a day), hit rate 0.319, chance 0.082, lift 3.89x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.402; 0.35: 114, 0.470; 0.40: 81, 0.521; 0.45: 59, 0.564; 0.50: 42, 0.603; 0.55: 26, 0.638; 0.60: 12, 0.657; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.350; 0.40: 5, 0.375; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 13.086 | 2.97% | 0.950 | 0.517 | 0.251 | 0.433 | 0.114 |
| 6h | 26.089 | 4.23% | 0.917 | 0.511 | 0.248 | 0.535 | 0.397 |
| 24h | 21.491 | 2.96% | 0.899 | 0.499 | 0.249 | 0.518 | 0.538 |
| 7d | 22.111 | 3.44% | 0.900 | 0.500 | 0.250 | 0.515 | 0.514 |
| 30d | 24.469 | 3.75% | 0.900 | 0.500 | 0.250 | 0.515 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 13.487 | 12.986 | 13.068 | 13.393 | 12.967 | 12.955 | 13.032 | 13.044 | 13.051 | 13.086 |
| 6h | 27.242 | 26.363 | 26.488 | 26.313 | 26.682 | 26.333 | 25.919 | 25.920 | 25.988 | 26.089 |
| 24h | 22.146 | 21.670 | 21.801 | 21.539 | 22.098 | 21.770 | 21.449 | 21.425 | 21.445 | 21.491 |
| 7d | 22.898 | 22.370 | 22.433 | 22.153 | 22.831 | 22.462 | 22.095 | 22.018 | 22.071 | 22.111 |
| 30d | 25.423 | 24.740 | 24.723 | 24.506 | 25.112 | 24.983 | 24.454 | 24.404 | 24.425 | 24.469 |

## Next candle

- candle starting 2026-12-24 21:41 UTC, last close 1544.05
- P(up) 0.4805, return quantiles (bp): {'05': -8.214, '10': -6.473, '25': -3.209, '40': -1.07, '50': -0.224, '60': 0.953, '75': 2.999, '90': 6.12, '95': 8.717}
- changepoint probability 0.0289, regime age 70.4 min
- agent weights: empirical 0.003, ewma 0.067, garch 0.028, har 0.145, bocpd 0.009, hmm 0.042, online_qr 0.351, lgbm 0.354

## Learning log

- 2026-12-22 12:00 UTC: {"garch": {"alpha": 0.2077, "beta": 0.5715}, "hmm": {"sd_bp": [5.34, 11.77, 52.74], "stay": [0.966, 0.894, 0.38]}}
- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- HMM volatility states (sd, bp per minute): [5.41, 11.49, 40.75], current probabilities: [0.963, 0.036, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-24 21:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.397, 'l_abs': 0.689, 'l_hi': 0.757, 'l_lo': 0.7, 'b05': 0.778, 'b25': 0.733, 'b75': 0.658, 'b95': 0.778}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.4, 1.5], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.5], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.5], [1.4, 1.6], [1.3, 1.5], [1.3, 1.6]], 'cone_width': [1.239, 1.521, 1.795, 1.894, 2.164, 2.296, 2.41, 2.666, 2.76, 2.787, 3.16, 3.103, 3.941, 4.255]}
- calibration offsets (in sigma): {'05': 0.09, '10': 0.01, '25': 0.0, '40': 0.01, '50': -0.03, '60': -0.03, '75': -0.03, '90': -0.04, '95': -0.01}
