# ETH-USD 60s candle generator - report

- generated: 2026-12-27 19:59 UTC
- last closed candle: 2026-12-27 19:59 UTC (staleness 0.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.468 (94) | 0.475 (669) [0.451, 0.500] | 0.494 (2868) [0.481, 0.506] | 0.509 (11116) [0.501, 0.518] | 0.508 (8144) [0.499, 0.518] | 0.519 (79) | 0.500 | flat -0.022 (noise 0.027) |
| colour_clear | 0.548 (742) | 0.532 (5280) [0.523, 0.541] | 0.541 (22972) [0.537, 0.546] | 0.531 (90673) [0.527, 0.535] | 0.544 (66435) [0.540, 0.547] | 0.576 (618) | 0.500 | flat -0.017 (noise 0.010) |
| colour_confident | 0.611 (244) | 0.604 (1026) [0.583, 0.627] | 0.585 (4152) [0.573, 0.597] | 0.584 (12414) [0.577, 0.592] | 0.584 (12414) [0.577, 0.592] | 0.645 (231) | 0.500 | flat +0.002 (noise 0.022) |
| colour_next | 0.533 (1431) | 0.528 (10040) [0.524, 0.532] | 0.530 (42902) [0.527, 0.534] | 0.523 (165859) [0.520, 0.526] | 0.531 (121510) [0.528, 0.533] | 0.546 (1193) | 0.500 | flat -0.009 (noise 0.007) |
| colour_path | 0.498 (20034) | 0.500 (140560) [0.498, 0.502] | 0.502 (600551) [0.500, 0.503] | 0.501 (2321949) [0.501, 0.502] | 0.501 (1701063) [0.501, 0.502] | 0.509 (16702) | 0.500 | flat -0.002 (noise 0.003) |
| colour_strong | 0.628 (86) | 0.641 (217) [0.596, 0.697] | 0.616 (1058) [0.596, 0.637] | 0.614 (3278) [0.600, 0.627] | 0.614 (3278) [0.600, 0.627] | 0.711 (114) | 0.500 | flat +0.022 (noise 0.043) |
| reversal_k13_next | 0.271 (48) | 0.335 (331) [0.289, 0.387] | 0.319 (1654) [0.300, 0.340] | 0.318 (7272) [0.309, 0.326] | 0.325 (5167) [0.316, 0.335] | 0.382 (55) | 0.079 | flat -0.012 (noise 0.037) |
| reversal_k13_now | 0.527 (55) | 0.570 (395) [0.524, 0.623] | 0.577 (1559) [0.555, 0.599] | 0.576 (5986) [0.566, 0.587] | 0.575 (4514) [0.563, 0.588] | 0.641 (39) | 0.079 | flat -0.044 (noise 0.037) |
| reversal_k3_next | 0.636 (44) | 0.645 (664) [0.622, 0.671] | 0.628 (2966) [0.615, 0.641] | 0.601 (10580) [0.593, 0.608] | 0.604 (8140) [0.596, 0.613] | 0.608 (51) | 0.297 | flat +0.028 (noise 0.026) |
| reversal_k3_now | 0.935 (77) | 0.937 (475) [0.922, 0.949] | 0.937 (1980) [0.928, 0.946] | 0.935 (6912) [0.931, 0.940] | 0.933 (5149) [0.928, 0.939] | 0.968 (62) | 0.297 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.458 (48) | 0.476 (798) [0.449, 0.517] | 0.484 (2646) [0.469, 0.501] | 0.486 (8976) [0.477, 0.495] | 0.483 (6986) [0.473, 0.494] | 0.460 (50) | 0.190 | flat -0.033 (noise 0.026) |
| reversal_k5_now | 0.811 (53) | 0.835 (407) [0.812, 0.859] | 0.831 (1671) [0.814, 0.847] | 0.821 (6414) [0.812, 0.829] | 0.815 (4803) [0.806, 0.825] | 0.820 (50) | 0.190 | flat -0.019 (noise 0.026) |
| reversal_k8_next | 0.396 (53) | 0.419 (365) [0.396, 0.446] | 0.406 (1982) [0.389, 0.423] | 0.400 (8677) [0.392, 0.409] | 0.402 (6571) [0.393, 0.412] | 0.393 (56) | 0.122 | flat -0.014 (noise 0.034) |
| reversal_k8_now | 0.653 (49) | 0.721 (376) [0.673, 0.777] | 0.717 (1574) [0.697, 0.739] | 0.701 (6142) [0.690, 0.711] | 0.696 (4555) [0.685, 0.708] | 0.782 (55) | 0.123 | flat -0.042 (noise 0.035) |
| overall | 0.502 (21986) | 0.504 (155080) [0.502, 0.506] | 0.506 (662353) [0.505, 0.508] | 0.505 (2559883) [0.504, 0.505] | 0.506 (1876602) [0.505, 0.506] | 0.515 (18392) | - | flat -0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07749, 0.1119] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5293, 'levels': [{'threshold': 0.07749, 'calls_per_day': 149.1, 'win_rate': 0.6145}, {'threshold': 0.1119, 'calls_per_day': 38.1, 'win_rate': 0.6567}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42898, 'rate': 0.5305}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15277 | 0.373 | 0.532 (15076) | 0.581 (2019) | 0.776 (2608) |
| volatility: normal | 15277 | 0.383 | 0.531 (15215) | 0.606 (1425) | 0.789 (2441) |
| volatility: wild | 15276 | 0.388 | 0.533 (15235) | 0.573 (1130) | 0.770 (2167) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.591 (1610) | 0.784 (2422) |
| session: Europe 08-13 | 9600 | 0.383 | 0.540 (9555) | 0.603 (987) | 0.771 (1557) |
| session: US 13-21 | 15290 | 0.384 | 0.536 (15107) | 0.594 (1415) | 0.778 (2425) |
| session: late 21-24 | 5580 | 0.374 | 0.518 (5564) | 0.528 (562) | 0.781 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.389 | 0.359 | 0.301 | 0.301 | 0.583 | 0.296 | 0.481 | 2.113 |
| 6h | 360 | 0.387 | 0.373 | 0.294 | 0.333 | 0.575 | 0.285 | 0.490 | 1.450 |
| 24h | 1440 | 0.373 | 0.368 | 0.274 | 0.311 | 0.536 | 0.264 | 0.483 | 1.238 |
| 7d | 10080 | 0.377 | 0.372 | 0.282 | 0.316 | 0.530 | 0.263 | 0.491 | 1.250 |
| 30d | 43200 | 0.380 | 0.376 | 0.295 | 0.331 | 0.531 | 0.264 | 0.497 | 1.238 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.389 / 0.583 / 0.950; 2: 0.345 / 0.533 / 0.950; 3: 0.320 / 0.383 / 0.917; 4: 0.334 / 0.400 / 0.933; 5: 0.386 / 0.617 / 0.950; 6: 0.340 / 0.450 / 0.983; 7: 0.358 / 0.567 / 1.000; 8: 0.365 / 0.550 / 1.000; 9: 0.351 / 0.600 / 0.983; 10: 0.381 / 0.633 / 1.000; 11: 0.366 / 0.617 / 1.000; 12: 0.329 / 0.483 / 1.000; 13: 0.330 / 0.417 / 1.000; 14: 0.304 / 0.500 / 1.000; 15: 0.326 / 0.467 / 1.000
- 6h: 1: 0.387 / 0.575 / 0.939; 2: 0.345 / 0.480 / 0.944; 3: 0.357 / 0.517 / 0.939; 4: 0.355 / 0.483 / 0.939; 5: 0.360 / 0.520 / 0.953; 6: 0.356 / 0.528 / 0.953; 7: 0.352 / 0.492 / 0.964; 8: 0.356 / 0.511 / 0.967; 9: 0.354 / 0.514 / 0.956; 10: 0.359 / 0.520 / 0.967; 11: 0.349 / 0.511 / 0.958; 12: 0.352 / 0.500 / 0.958; 13: 0.335 / 0.461 / 0.956; 14: 0.350 / 0.522 / 0.956; 15: 0.336 / 0.494 / 0.958
- 24h: 1: 0.373 / 0.536 / 0.897; 2: 0.359 / 0.506 / 0.908; 3: 0.362 / 0.525 / 0.909; 4: 0.357 / 0.500 / 0.908; 5: 0.360 / 0.517 / 0.907; 6: 0.357 / 0.511 / 0.905; 7: 0.356 / 0.509 / 0.905; 8: 0.359 / 0.531 / 0.905; 9: 0.353 / 0.509 / 0.910; 10: 0.352 / 0.498 / 0.906; 11: 0.358 / 0.516 / 0.904; 12: 0.356 / 0.500 / 0.904; 13: 0.349 / 0.486 / 0.905; 14: 0.352 / 0.496 / 0.904; 15: 0.351 / 0.513 / 0.903
- 7d: 1: 0.377 / 0.530 / 0.893; 2: 0.360 / 0.487 / 0.900; 3: 0.365 / 0.510 / 0.900; 4: 0.360 / 0.491 / 0.900; 5: 0.362 / 0.502 / 0.900; 6: 0.364 / 0.511 / 0.899; 7: 0.361 / 0.501 / 0.899; 8: 0.359 / 0.501 / 0.899; 9: 0.359 / 0.501 / 0.900; 10: 0.357 / 0.493 / 0.899; 11: 0.358 / 0.496 / 0.899; 12: 0.359 / 0.502 / 0.900; 13: 0.357 / 0.500 / 0.900; 14: 0.360 / 0.505 / 0.901; 15: 0.358 / 0.501 / 0.901
- 30d: 1: 0.380 / 0.531 / 0.895; 2: 0.366 / 0.496 / 0.900; 3: 0.369 / 0.507 / 0.901; 4: 0.365 / 0.498 / 0.900; 5: 0.367 / 0.502 / 0.901; 6: 0.366 / 0.501 / 0.901; 7: 0.365 / 0.502 / 0.901; 8: 0.365 / 0.503 / 0.901; 9: 0.365 / 0.506 / 0.902; 10: 0.364 / 0.501 / 0.901; 11: 0.364 / 0.505 / 0.901; 12: 0.363 / 0.502 / 0.901; 13: 0.364 / 0.504 / 0.901; 14: 0.363 / 0.502 / 0.901; 15: 0.363 / 0.499 / 0.901

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.136 (body 0.074, range 0.198); 'price stays where it was' would score 0.165; colour right 0.517; typical miss of the close 5.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.148 (body 0.096, range 0.200); 'price stays where it was' would score 0.165; colour right 0.534; typical miss of the close 8.5 bp; chain ended on the right side 0.375 of 24 chains; n=360
- 24h: match 0.129 (body 0.085, range 0.173); 'price stays where it was' would score 0.140; colour right 0.525; typical miss of the close 7.7 bp; chain ended on the right side 0.500 of 96 chains; n=1440
- 7d: match 0.124 (body 0.082, range 0.167); 'price stays where it was' would score 0.132; colour right 0.500; typical miss of the close 11.4 bp; chain ended on the right side 0.482 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.163); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.9 bp; chain ended on the right side 0.495 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.191 / 8.2; 3: 0.161 / 10.3; 4: 0.131 / 11.2; 5: 0.118 / 11.8; 6: 0.121 / 13.4; 7: 0.102 / 14.1; 8: 0.098 / 15.9; 9: 0.090 / 16.1; 10: 0.077 / 17.4; 11: 0.078 / 17.5; 12: 0.074 / 18.2; 13: 0.069 / 18.8; 14: 0.063 / 19.2; 15: 0.060 / 19.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 211193, probability skill vs chance 0.2322, widened contest next: False
  - now: threshold 0.8435, hit rate recent 0.9517 / long run 0.9404
    - 6h: 14 calls (57 a day), hit rate 1.000, chance 0.346, naive rule 0.619, lift 2.89x
    - 24h: 73 calls (73 a day), hit rate 0.959, chance 0.322, naive rule 0.559, lift 2.98x
    - 7d: 487 calls (70 a day), hit rate 0.943, chance 0.304, naive rule 0.534, lift 3.10x
    - 30d: 1996 calls (67 a day), hit rate 0.938, chance 0.304, naive rule 0.528, lift 3.09x
  - next: threshold 0.5883, hit rate recent 0.6226 / long run 0.6372
    - 6h: 15 calls (61 a day), hit rate 0.600, chance 0.346, lift 1.73x
    - 24h: 60 calls (60 a day), hit rate 0.600, chance 0.322, lift 1.86x
    - 7d: 610 calls (87 a day), hit rate 0.639, chance 0.304, lift 2.10x
    - 30d: 2930 calls (98 a day), hit rate 0.626, chance 0.304, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.517; 0.35: 536, 0.542; 0.40: 509, 0.564; 0.45: 457, 0.609; 0.50: 397, 0.664; 0.55: 344, 0.718; 0.60: 296, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 144, 0.879; 0.80: 98, 0.916; 0.85: 49, 0.948; 0.90: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 609, 0.440; 0.35: 515, 0.481; 0.40: 423, 0.518; 0.45: 340, 0.552; 0.50: 251, 0.574; 0.55: 129, 0.609; 0.60: 32, 0.636; 0.65: 4, 0.707
- **K=5**: model 1797552000, labels learned 211191, probability skill vs chance 0.2216, widened contest next: False
  - now: threshold 0.7018, hit rate recent 0.8295 / long run 0.8334
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.205, naive rule 0.500, lift 4.52x
    - 24h: 57 calls (57 a day), hit rate 0.772, chance 0.189, naive rule 0.440, lift 4.07x
    - 7d: 410 calls (59 a day), hit rate 0.827, chance 0.195, naive rule 0.453, lift 4.24x
    - 30d: 1679 calls (56 a day), hit rate 0.830, chance 0.194, naive rule 0.443, lift 4.27x
  - next: threshold 0.4741, hit rate recent 0.4639 / long run 0.4845
    - 6h: 12 calls (49 a day), hit rate 0.417, chance 0.205, lift 2.03x
    - 24h: 60 calls (60 a day), hit rate 0.433, chance 0.189, lift 2.29x
    - 7d: 696 calls (99 a day), hit rate 0.470, chance 0.195, lift 2.41x
    - 30d: 2650 calls (88 a day), hit rate 0.485, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.440; 0.35: 377, 0.478; 0.40: 312, 0.538; 0.45: 251, 0.597; 0.50: 195, 0.650; 0.55: 146, 0.703; 0.60: 112, 0.746; 0.65: 83, 0.782; 0.70: 54, 0.835; 0.75: 24, 0.867; 0.80: 1, 0.971
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 357, 0.398; 0.35: 269, 0.437; 0.40: 175, 0.472; 0.45: 80, 0.497; 0.50: 21, 0.554; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1798329600, labels learned 211188, probability skill vs chance 0.2072, widened contest next: False
  - now: threshold 0.5786, hit rate recent 0.7428 / long run 0.7243
    - 6h: 15 calls (62 a day), hit rate 0.800, chance 0.120, naive rule 0.417, lift 6.67x
    - 24h: 63 calls (63 a day), hit rate 0.730, chance 0.115, naive rule 0.344, lift 6.37x
    - 7d: 390 calls (56 a day), hit rate 0.713, chance 0.123, naive rule 0.380, lift 5.79x
    - 30d: 1580 calls (53 a day), hit rate 0.723, chance 0.127, naive rule 0.379, lift 5.71x
  - next: threshold 0.3836, hit rate recent 0.3984 / long run 0.4144
    - 6h: 9 calls (37 a day), hit rate 0.444, chance 0.120, lift 3.70x
    - 24h: 69 calls (69 a day), hit rate 0.333, chance 0.115, lift 2.91x
    - 7d: 387 calls (55 a day), hit rate 0.413, chance 0.123, lift 3.36x
    - 30d: 1982 calls (66 a day), hit rate 0.407, chance 0.127, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.418; 0.35: 223, 0.472; 0.40: 167, 0.535; 0.45: 122, 0.591; 0.50: 91, 0.635; 0.55: 68, 0.684; 0.60: 47, 0.734; 0.65: 28, 0.767; 0.70: 11, 0.793; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 178, 0.361; 0.35: 98, 0.393; 0.40: 34, 0.418; 0.45: 8, 0.478; 0.50: 1, 0.500
- **K=13**: model 1798156800, labels learned 211183, probability skill vs chance 0.1874, widened contest next: False
  - now: threshold 0.4782, hit rate recent 0.585 / long run 0.5798
    - 6h: 14 calls (58 a day), hit rate 0.643, chance 0.070, naive rule 0.324, lift 9.24x
    - 24h: 48 calls (49 a day), hit rate 0.583, chance 0.073, naive rule 0.293, lift 8.03x
    - 7d: 392 calls (56 a day), hit rate 0.561, chance 0.078, naive rule 0.327, lift 7.21x
    - 30d: 1550 calls (52 a day), hit rate 0.581, chance 0.082, naive rule 0.328, lift 7.12x
  - next: threshold 0.2987, hit rate recent 0.3617 / long run 0.3346
    - 6h: 18 calls (75 a day), hit rate 0.389, chance 0.070, lift 5.59x
    - 24h: 67 calls (68 a day), hit rate 0.343, chance 0.073, lift 4.73x
    - 7d: 356 calls (51 a day), hit rate 0.334, chance 0.078, lift 4.30x
    - 30d: 1664 calls (55 a day), hit rate 0.323, chance 0.082, lift 3.96x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.398; 0.35: 113, 0.466; 0.40: 81, 0.516; 0.45: 60, 0.562; 0.50: 42, 0.597; 0.55: 27, 0.636; 0.60: 13, 0.658; 0.65: 3, 0.674; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.319; 0.35: 22, 0.349; 0.40: 5, 0.354; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 9.861 | 0.30% | 0.967 | 0.583 | 0.248 | 0.533 | 0.161 |
| 6h | 15.114 | 2.27% | 0.936 | 0.553 | 0.249 | 0.539 | 0.370 |
| 24h | 13.091 | 2.02% | 0.893 | 0.512 | 0.250 | 0.523 | 0.372 |
| 7d | 19.203 | 2.82% | 0.899 | 0.501 | 0.250 | 0.515 | 0.534 |
| 30d | 23.826 | 3.54% | 0.900 | 0.500 | 0.250 | 0.516 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 9.891 | 10.256 | 9.745 | 9.876 | 10.029 | 10.039 | 10.284 | 9.911 | 9.969 | 9.861 |
| 6h | 15.465 | 15.759 | 15.266 | 15.202 | 15.740 | 15.210 | 15.193 | 15.030 | 15.109 | 15.114 |
| 24h | 13.361 | 13.328 | 13.196 | 13.118 | 13.490 | 13.413 | 13.090 | 13.057 | 13.071 | 13.091 |
| 7d | 19.761 | 19.401 | 19.413 | 19.253 | 19.734 | 19.511 | 19.190 | 19.162 | 19.174 | 19.203 |
| 30d | 24.701 | 24.095 | 24.076 | 23.864 | 24.464 | 24.342 | 23.815 | 23.765 | 23.785 | 23.826 |

## Next candle

- candle starting 2026-12-27 19:59 UTC, last close 1607.1
- P(up) 0.5045, return quantiles (bp): {'05': -5.847, '10': -4.016, '25': -1.74, '40': -0.715, '50': 0.043, '60': 0.634, '75': 1.796, '90': 4.058, '95': 6.01}
- changepoint probability 0.0467, regime age 67.4 min
- agent weights: empirical 0.019, ewma 0.009, garch 0.076, har 0.183, bocpd 0.005, hmm 0.042, online_qr 0.238, lgbm 0.428

## Learning log

- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- HMM volatility states (sd, bp per minute): [4.36, 9.08, 25.24], current probabilities: [0.969, 0.029, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-27 20:10 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.431, 'l_abs': 0.716, 'l_hi': 0.732, 'l_lo': 0.689, 'b05': 0.777, 'b25': 0.764, 'b75': 0.665, 'b95': 0.768}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.082, 1.328, 1.567, 1.864, 2.173, 2.305, 2.57, 2.624, 2.884, 3.031, 3.236, 3.243, 3.44, 3.428]}
- calibration offsets (in sigma): {'05': 0.049, '10': 0.088, '25': 0.095, '40': 0.022, '50': 0.02, '60': -0.032, '75': -0.075, '90': -0.098, '95': -0.029}
