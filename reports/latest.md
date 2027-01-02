# ETH-USD 60s candle generator - report

- generated: 2027-01-02 07:15 UTC
- last closed candle: 2027-01-02 07:15 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.504 (670) [0.490, 0.518] | 0.495 (2869) [0.484, 0.507] | 0.509 (11692) [0.502, 0.518] | 0.508 (8720) [0.499, 0.518] | 0.483 (29) | 0.500 | flat +0.026 (noise 0.027) |
| colour_clear | 0.535 (751) | 0.544 (5422) [0.535, 0.553] | 0.540 (22987) [0.536, 0.545] | 0.532 (95353) [0.528, 0.536] | 0.544 (71115) [0.541, 0.547] | 0.504 (228) | 0.500 | flat +0.011 (noise 0.010) |
| colour_confident | 0.537 (160) | 0.602 (1572) [0.583, 0.618] | 0.592 (4533) [0.579, 0.605] | 0.586 (13742) [0.579, 0.593] | 0.586 (13742) [0.579, 0.593] | 0.684 (19) | 0.500 | flat -0.002 (noise 0.020) |
| colour_next | 0.510 (1428) | 0.532 (10026) [0.523, 0.541] | 0.530 (42891) [0.527, 0.534] | 0.523 (174454) [0.520, 0.526] | 0.531 (130105) [0.529, 0.533] | 0.520 (433) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.499 (19992) | 0.503 (140364) [0.501, 0.506] | 0.502 (600397) [0.500, 0.503] | 0.501 (2442279) [0.501, 0.502] | 0.502 (1821393) [0.501, 0.502] | 0.501 (6062) | 0.500 | flat +0.003 (noise 0.002) |
| colour_strong | 0.545 (44) | 0.635 (524) [0.608, 0.655] | 0.623 (1240) [0.604, 0.641] | 0.616 (3716) [0.604, 0.628] | 0.616 (3716) [0.604, 0.628] | 1.000 (1) | 0.500 | flat -0.007 (noise 0.041) |
| reversal_k13_next | 0.319 (69) | 0.333 (471) [0.290, 0.372] | 0.322 (1706) [0.302, 0.343] | 0.319 (7695) [0.311, 0.328] | 0.326 (5590) [0.317, 0.336] | 0.471 (17) | 0.079 | flat -0.014 (noise 0.037) |
| reversal_k13_now | 0.537 (54) | 0.577 (369) [0.547, 0.613] | 0.574 (1555) [0.551, 0.597] | 0.577 (6300) [0.567, 0.587] | 0.576 (4828) [0.564, 0.588] | 0.583 (12) | 0.079 | flat -0.005 (noise 0.037) |
| reversal_k3_next | 0.649 (57) | 0.636 (434) [0.610, 0.662] | 0.624 (2855) [0.611, 0.637] | 0.602 (10970) [0.595, 0.609] | 0.606 (8530) [0.598, 0.614] | 0.667 (21) | 0.297 | flat -0.015 (noise 0.029) |
| reversal_k3_now | 0.958 (71) | 0.949 (469) [0.937, 0.960] | 0.937 (2032) [0.928, 0.946] | 0.936 (7304) [0.932, 0.941] | 0.935 (5541) [0.930, 0.940] | 0.882 (17) | 0.297 | flat +0.008 (noise 0.015) |
| reversal_k5_next | 0.667 (72) | 0.546 (502) [0.506, 0.584] | 0.494 (2655) [0.476, 0.514] | 0.489 (9430) [0.480, 0.498] | 0.488 (7440) [0.477, 0.498] | 0.552 (29) | 0.189 | flat +0.061 (noise 0.031) |
| reversal_k5_now | 0.794 (68) | 0.803 (397) [0.782, 0.822] | 0.825 (1732) [0.808, 0.841] | 0.820 (6758) [0.812, 0.827] | 0.814 (5147) [0.805, 0.823] | 0.625 (16) | 0.190 | flat -0.042 (noise 0.027) |
| reversal_k8_next | 0.434 (76) | 0.432 (467) [0.410, 0.456] | 0.408 (1998) [0.393, 0.425] | 0.402 (9091) [0.394, 0.410] | 0.404 (6985) [0.395, 0.413] | 0.500 (16) | 0.122 | flat +0.003 (noise 0.035) |
| reversal_k8_now | 0.597 (62) | 0.679 (396) [0.648, 0.709] | 0.710 (1595) [0.692, 0.729] | 0.700 (6489) [0.690, 0.710] | 0.695 (4902) [0.684, 0.706] | 0.636 (11) | 0.123 | flat -0.062 (noise 0.037) |
| overall | 0.503 (22045) | 0.508 (154565) [0.505, 0.510] | 0.506 (662285) [0.505, 0.508] | 0.505 (2692462) [0.504, 0.506] | 0.506 (2009181) [0.505, 0.507] | 0.504 (6663) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09803, 0.1425] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5301, 'levels': [{'threshold': 0.09803, 'calls_per_day': 144.1, 'win_rate': 0.6223}, {'threshold': 0.1425, 'calls_per_day': 36.0, 'win_rate': 0.6087}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42891, 'rate': 0.5305}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15022 | 0.373 | 0.530 (14820) | 0.592 (2137) | 0.765 (2618) |
| volatility: normal | 15022 | 0.383 | 0.530 (14955) | 0.604 (1488) | 0.788 (2395) |
| volatility: wild | 15022 | 0.388 | 0.530 (14980) | 0.574 (1088) | 0.774 (2150) |
| session: Asia 00-08 | 15315 | 0.380 | 0.525 (15246) | 0.600 (1623) | 0.768 (2392) |
| session: Europe 08-13 | 9300 | 0.382 | 0.536 (9257) | 0.591 (1040) | 0.768 (1479) |
| session: US 13-21 | 14871 | 0.385 | 0.538 (14688) | 0.603 (1446) | 0.789 (2455) |
| session: late 21-24 | 5580 | 0.373 | 0.511 (5564) | 0.541 (604) | 0.768 (837) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.390 | 0.386 | 0.296 | 0.296 | 0.583 | 0.309 | 0.471 | 1.277 |
| 6h | 360 | 0.390 | 0.389 | 0.285 | 0.344 | 0.532 | 0.284 | 0.497 | 1.204 |
| 24h | 1440 | 0.373 | 0.375 | 0.279 | 0.312 | 0.512 | 0.264 | 0.482 | 1.215 |
| 7d | 10080 | 0.379 | 0.373 | 0.290 | 0.320 | 0.531 | 0.268 | 0.490 | 1.190 |
| 30d | 43200 | 0.381 | 0.376 | 0.295 | 0.330 | 0.530 | 0.264 | 0.498 | 1.233 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.390 / 0.583 / 0.950; 2: 0.315 / 0.383 / 0.983; 3: 0.364 / 0.533 / 1.000; 4: 0.355 / 0.567 / 1.000; 5: 0.356 / 0.483 / 1.000; 6: 0.371 / 0.550 / 1.000; 7: 0.356 / 0.500 / 1.000; 8: 0.354 / 0.483 / 1.000; 9: 0.366 / 0.550 / 1.000; 10: 0.340 / 0.500 / 1.000; 11: 0.334 / 0.417 / 1.000; 12: 0.379 / 0.650 / 1.000; 13: 0.399 / 0.650 / 1.000; 14: 0.370 / 0.533 / 1.000; 15: 0.361 / 0.533 / 1.000
- 6h: 1: 0.390 / 0.532 / 0.942; 2: 0.364 / 0.468 / 0.958; 3: 0.367 / 0.487 / 0.969; 4: 0.355 / 0.462 / 0.953; 5: 0.360 / 0.499 / 0.961; 6: 0.369 / 0.499 / 0.975; 7: 0.373 / 0.540 / 0.969; 8: 0.367 / 0.496 / 0.972; 9: 0.373 / 0.513 / 0.975; 10: 0.367 / 0.507 / 0.975; 11: 0.360 / 0.479 / 0.972; 12: 0.362 / 0.499 / 0.975; 13: 0.370 / 0.493 / 0.989; 14: 0.377 / 0.524 / 1.000; 15: 0.371 / 0.521 / 0.989
- 24h: 1: 0.373 / 0.512 / 0.911; 2: 0.356 / 0.484 / 0.915; 3: 0.361 / 0.512 / 0.909; 4: 0.356 / 0.499 / 0.908; 5: 0.353 / 0.494 / 0.901; 6: 0.359 / 0.509 / 0.907; 7: 0.357 / 0.510 / 0.904; 8: 0.357 / 0.500 / 0.903; 9: 0.356 / 0.500 / 0.901; 10: 0.356 / 0.499 / 0.901; 11: 0.356 / 0.497 / 0.903; 12: 0.350 / 0.477 / 0.901; 13: 0.358 / 0.499 / 0.902; 14: 0.359 / 0.503 / 0.899; 15: 0.355 / 0.497 / 0.906
- 7d: 1: 0.379 / 0.531 / 0.897; 2: 0.361 / 0.488 / 0.901; 3: 0.368 / 0.512 / 0.900; 4: 0.360 / 0.491 / 0.900; 5: 0.363 / 0.505 / 0.899; 6: 0.363 / 0.505 / 0.900; 7: 0.364 / 0.507 / 0.901; 8: 0.364 / 0.517 / 0.901; 9: 0.361 / 0.503 / 0.901; 10: 0.360 / 0.501 / 0.901; 11: 0.362 / 0.506 / 0.902; 12: 0.360 / 0.502 / 0.902; 13: 0.361 / 0.505 / 0.902; 14: 0.362 / 0.508 / 0.902; 15: 0.358 / 0.501 / 0.903
- 30d: 1: 0.381 / 0.530 / 0.896; 2: 0.367 / 0.496 / 0.905; 3: 0.369 / 0.506 / 0.911; 4: 0.365 / 0.495 / 0.911; 5: 0.367 / 0.502 / 0.911; 6: 0.367 / 0.502 / 0.904; 7: 0.366 / 0.502 / 0.903; 8: 0.366 / 0.505 / 0.901; 9: 0.365 / 0.504 / 0.906; 10: 0.364 / 0.500 / 0.904; 11: 0.365 / 0.504 / 0.900; 12: 0.365 / 0.503 / 0.899; 13: 0.365 / 0.505 / 0.900; 14: 0.364 / 0.502 / 0.900; 15: 0.364 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.167 (body 0.107, range 0.227); 'price stays where it was' would score 0.107; colour right 0.600; typical miss of the close 9.2 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.150 (body 0.105, range 0.195); 'price stays where it was' would score 0.161; colour right 0.513; typical miss of the close 11.4 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.120 (body 0.080, range 0.160); 'price stays where it was' would score 0.117; colour right 0.505; typical miss of the close 11.7 bp; chain ended on the right side 0.479 of 96 chains; n=1440
- 7d: match 0.125 (body 0.083, range 0.168); 'price stays where it was' would score 0.128; colour right 0.511; typical miss of the close 10.7 bp; chain ended on the right side 0.504 of 670 chains; n=10080
- 30d: match 0.122 (body 0.079, range 0.165); 'price stays where it was' would score 0.132; colour right 0.505; typical miss of the close 13.9 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.193 / 8.2; 3: 0.163 / 10.1; 4: 0.136 / 10.9; 5: 0.123 / 11.9; 6: 0.121 / 13.3; 7: 0.104 / 14.1; 8: 0.099 / 15.6; 9: 0.091 / 16.0; 10: 0.079 / 17.1; 11: 0.079 / 17.5; 12: 0.075 / 18.2; 13: 0.070 / 18.8; 14: 0.066 / 19.3; 15: 0.062 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 219069, probability skill vs chance 0.2369, widened contest next: False
  - now: threshold 0.8467, hit rate recent 0.9436 / long run 0.9428
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.283, naive rule 0.531, lift 3.26x
    - 24h: 69 calls (69 a day), hit rate 0.957, chance 0.288, naive rule 0.518, lift 3.32x
    - 7d: 467 calls (67 a day), hit rate 0.946, chance 0.299, naive rule 0.520, lift 3.16x
    - 30d: 2032 calls (68 a day), hit rate 0.938, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5961, hit rate recent 0.6437 / long run 0.6385
    - 6h: 19 calls (77 a day), hit rate 0.737, chance 0.283, lift 2.60x
    - 24h: 57 calls (57 a day), hit rate 0.649, chance 0.288, lift 2.25x
    - 7d: 446 calls (64 a day), hit rate 0.637, chance 0.299, lift 2.13x
    - 30d: 2847 calls (95 a day), hit rate 0.624, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 537, 0.540; 0.40: 510, 0.563; 0.45: 461, 0.604; 0.50: 399, 0.659; 0.55: 344, 0.714; 0.60: 297, 0.760; 0.65: 246, 0.802; 0.70: 191, 0.841; 0.75: 142, 0.881; 0.80: 99, 0.917; 0.85: 54, 0.945; 0.90: 2, 0.955
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 615, 0.437; 0.35: 522, 0.478; 0.40: 434, 0.512; 0.45: 352, 0.544; 0.50: 263, 0.569; 0.55: 143, 0.605; 0.60: 40, 0.635; 0.65: 6, 0.703
- **K=5**: model 1798416000, labels learned 219067, probability skill vs chance 0.2288, widened contest next: True
  - now: threshold 0.7008, hit rate recent 0.737 / long run 0.8141
    - 6h: 13 calls (53 a day), hit rate 0.692, chance 0.198, naive rule 0.487, lift 3.49x
    - 24h: 66 calls (66 a day), hit rate 0.727, chance 0.183, naive rule 0.424, lift 3.97x
    - 7d: 396 calls (57 a day), hit rate 0.798, chance 0.188, naive rule 0.430, lift 4.25x
    - 30d: 1731 calls (58 a day), hit rate 0.823, chance 0.193, naive rule 0.442, lift 4.26x
  - next: threshold 0.4795, hit rate recent 0.5992 / long run 0.5289
    - 6h: 25 calls (102 a day), hit rate 0.600, chance 0.198, lift 3.03x
    - 24h: 74 calls (74 a day), hit rate 0.635, chance 0.183, lift 3.47x
    - 7d: 515 calls (74 a day), hit rate 0.551, chance 0.188, lift 2.94x
    - 30d: 2656 calls (89 a day), hit rate 0.495, chance 0.193, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 418, 0.440; 0.35: 376, 0.476; 0.40: 315, 0.530; 0.45: 253, 0.591; 0.50: 195, 0.649; 0.55: 146, 0.704; 0.60: 114, 0.745; 0.65: 84, 0.780; 0.70: 56, 0.828; 0.75: 25, 0.859; 0.80: 2, 0.968
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 360, 0.398; 0.35: 272, 0.433; 0.40: 182, 0.469; 0.45: 91, 0.501; 0.50: 27, 0.555; 0.55: 4, 0.496; 0.60: 0, 0.571
- **K=8**: model 1798848000, labels learned 219064, probability skill vs chance 0.2162, widened contest next: True
  - now: threshold 0.5903, hit rate recent 0.6139 / long run 0.6984
    - 6h: 9 calls (37 a day), hit rate 0.667, chance 0.137, naive rule 0.448, lift 4.86x
    - 24h: 59 calls (59 a day), hit rate 0.593, chance 0.121, naive rule 0.356, lift 4.92x
    - 7d: 393 calls (56 a day), hit rate 0.679, chance 0.124, naive rule 0.365, lift 5.46x
    - 30d: 1587 calls (53 a day), hit rate 0.710, chance 0.127, naive rule 0.378, lift 5.60x
  - next: threshold 0.3854, hit rate recent 0.4407 / long run 0.4289
    - 6h: 15 calls (62 a day), hit rate 0.467, chance 0.137, lift 3.40x
    - 24h: 70 calls (70 a day), hit rate 0.429, chance 0.121, lift 3.55x
    - 7d: 466 calls (67 a day), hit rate 0.431, chance 0.124, lift 3.47x
    - 30d: 1988 calls (66 a day), hit rate 0.410, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 224, 0.470; 0.40: 166, 0.536; 0.45: 122, 0.590; 0.50: 91, 0.629; 0.55: 68, 0.673; 0.60: 47, 0.722; 0.65: 28, 0.753; 0.70: 11, 0.759; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.361; 0.35: 103, 0.392; 0.40: 36, 0.422; 0.45: 8, 0.455; 0.50: 1, 0.387
- **K=13**: model 1798416000, labels learned 219059, probability skill vs chance 0.1785, widened contest next: False
  - now: threshold 0.4712, hit rate recent 0.5532 / long run 0.5785
    - 6h: 10 calls (42 a day), hit rate 0.700, chance 0.061, naive rule 0.291, lift 11.50x
    - 24h: 53 calls (54 a day), hit rate 0.566, chance 0.072, naive rule 0.288, lift 7.83x
    - 7d: 366 calls (52 a day), hit rate 0.582, chance 0.077, naive rule 0.305, lift 7.60x
    - 30d: 1546 calls (52 a day), hit rate 0.580, chance 0.081, naive rule 0.325, lift 7.14x
  - next: threshold 0.3034, hit rate recent 0.3305 / long run 0.335
    - 6h: 15 calls (63 a day), hit rate 0.533, chance 0.061, lift 8.76x
    - 24h: 62 calls (63 a day), hit rate 0.323, chance 0.072, lift 4.46x
    - 7d: 475 calls (68 a day), hit rate 0.343, chance 0.077, lift 4.48x
    - 30d: 1701 calls (57 a day), hit rate 0.326, chance 0.081, lift 4.01x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.394; 0.35: 114, 0.464; 0.40: 82, 0.519; 0.45: 60, 0.563; 0.50: 42, 0.596; 0.55: 27, 0.623; 0.60: 12, 0.635; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.319; 0.35: 22, 0.353; 0.40: 6, 0.371; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 14.242 | 0.03% | 0.900 | 0.500 | 0.248 | 0.533 | 0.012 |
| 6h | 17.326 | 0.37% | 0.917 | 0.483 | 0.250 | 0.521 | 0.258 |
| 24h | 18.231 | 4.59% | 0.902 | 0.488 | 0.249 | 0.531 | 0.551 |
| 7d | 16.922 | 2.89% | 0.899 | 0.498 | 0.250 | 0.511 | 0.530 |
| 30d | 23.842 | 3.46% | 0.900 | 0.500 | 0.250 | 0.514 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 14.246 | 14.650 | 14.306 | 14.339 | 14.708 | 14.384 | 14.262 | 14.244 | 14.239 | 14.242 |
| 6h | 17.391 | 17.483 | 17.388 | 17.347 | 18.007 | 17.455 | 17.362 | 17.225 | 17.270 | 17.326 |
| 24h | 19.108 | 18.450 | 18.418 | 18.340 | 18.876 | 18.498 | 18.241 | 18.160 | 18.209 | 18.231 |
| 7d | 17.426 | 17.067 | 17.043 | 16.962 | 17.322 | 17.195 | 16.921 | 16.890 | 16.896 | 16.922 |
| 30d | 24.698 | 24.089 | 24.081 | 23.879 | 24.459 | 24.346 | 23.831 | 23.779 | 23.800 | 23.842 |

## Next candle

- candle starting 2027-01-02 07:15 UTC, last close 1525.78
- P(up) 0.4667, return quantiles (bp): {'05': -9.83, '10': -7.272, '25': -4.265, '40': -1.873, '50': -0.612, '60': 1.254, '75': 4.122, '90': 7.768, '95': 10.466}
- changepoint probability 0.0416, regime age 78.8 min
- agent weights: empirical 0.003, ewma 0.049, garch 0.076, har 0.124, bocpd 0.004, hmm 0.057, online_qr 0.213, lgbm 0.473

## Learning log

- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- 2027-01-01 12:00 UTC: {"garch": {"alpha": 0.066, "beta": 0.9149}, "hmm": {"sd_bp": [4.66, 8.1, 19.81], "stay": [0.973, 0.894, 0.694]}}
- 2027-01-02 00:00 UTC: {"garch": {"alpha": 0.0696, "beta": 0.9135}, "hmm": {"sd_bp": [4.64, 8.26, 22.03], "stay": [0.973, 0.899, 0.658]}, "lgbm": {"challenger_loss": 0.25089, "champion_loss": 0.25089, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48828, "challengers": 1, "chance_loss": 0.61349, "widened": false, "champion_loss": 0.48524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37771, "challengers": 3, "chance_loss": 0.49062, "widened": true, "champion_loss": 0.37735, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27907, "challengers": 3, "chance_loss": 0.3736, "widened": true, "champion_loss": 0.27912, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19798, "challengers": 3, "chance_loss": 0.26626, "widened": true, "champion_loss": 0.19717, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.64, 8.26, 22.03], current probabilities: [0.683, 0.299, 0.017]
- live generator: {'versions': 60, 'latest_effective': '2027-01-02 07:25 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.264, 'l_abs': 0.64, 'l_hi': 0.774, 'l_lo': 0.669, 'b05': 0.734, 'b25': 0.497, 'b75': 0.724, 'b95': 0.677}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.5], [1.3, 1.6], [1.3, 1.6], [1.3, 1.5], [1.4, 1.5], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6]], 'cone_width': [0.967, 1.393, 1.781, 2.205, 2.022, 2.061, 2.252, 2.645, 2.85, 3.056, 3.464, 3.471, 3.989, 3.456]}
- calibration offsets (in sigma): {'05': -0.013, '10': 0.024, '25': -0.055, '40': -0.054, '50': -0.06, '60': -0.016, '75': 0.025, '90': -0.054, '95': -0.097}
