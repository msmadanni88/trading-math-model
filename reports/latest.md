# ETH-USD 60s candle generator - report

- generated: 2027-01-02 19:40 UTC
- last closed candle: 2027-01-02 19:39 UTC (staleness 1.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.504 (670) [0.490, 0.518] | 0.495 (2869) [0.484, 0.507] | 0.509 (11692) [0.502, 0.518] | 0.508 (8720) [0.499, 0.518] | 0.474 (78) | 0.500 | flat +0.026 (noise 0.027) |
| colour_clear | 0.535 (751) | 0.544 (5422) [0.535, 0.553] | 0.540 (22987) [0.536, 0.545] | 0.532 (95353) [0.528, 0.536] | 0.544 (71115) [0.541, 0.547] | 0.526 (591) | 0.500 | flat +0.011 (noise 0.010) |
| colour_confident | 0.537 (160) | 0.602 (1572) [0.583, 0.618] | 0.592 (4533) [0.579, 0.605] | 0.586 (13742) [0.579, 0.593] | 0.586 (13742) [0.579, 0.593] | 0.617 (60) | 0.500 | flat -0.002 (noise 0.020) |
| colour_next | 0.510 (1428) | 0.532 (10026) [0.523, 0.541] | 0.530 (42891) [0.527, 0.534] | 0.523 (174454) [0.520, 0.526] | 0.531 (130105) [0.529, 0.533] | 0.518 (1174) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.499 (19992) | 0.503 (140364) [0.501, 0.506] | 0.502 (600397) [0.500, 0.503] | 0.501 (2442279) [0.501, 0.502] | 0.502 (1821393) [0.501, 0.502] | 0.501 (16436) | 0.500 | flat +0.003 (noise 0.002) |
| colour_strong | 0.545 (44) | 0.635 (524) [0.608, 0.655] | 0.623 (1240) [0.604, 0.641] | 0.616 (3716) [0.604, 0.628] | 0.616 (3716) [0.604, 0.628] | 0.700 (10) | 0.500 | flat -0.007 (noise 0.041) |
| reversal_k13_next | 0.319 (69) | 0.333 (471) [0.290, 0.372] | 0.322 (1706) [0.302, 0.343] | 0.319 (7695) [0.311, 0.328] | 0.326 (5590) [0.317, 0.336] | 0.315 (54) | 0.079 | flat -0.014 (noise 0.037) |
| reversal_k13_now | 0.537 (54) | 0.577 (369) [0.547, 0.613] | 0.574 (1555) [0.551, 0.597] | 0.577 (6300) [0.567, 0.587] | 0.576 (4828) [0.564, 0.588] | 0.600 (35) | 0.079 | flat -0.005 (noise 0.037) |
| reversal_k3_next | 0.649 (57) | 0.636 (434) [0.610, 0.662] | 0.624 (2855) [0.611, 0.637] | 0.602 (10970) [0.595, 0.609] | 0.606 (8530) [0.598, 0.614] | 0.646 (48) | 0.297 | flat -0.015 (noise 0.029) |
| reversal_k3_now | 0.958 (71) | 0.949 (469) [0.937, 0.960] | 0.937 (2032) [0.928, 0.946] | 0.936 (7304) [0.932, 0.941] | 0.935 (5541) [0.930, 0.940] | 0.929 (42) | 0.297 | flat +0.008 (noise 0.015) |
| reversal_k5_next | 0.667 (72) | 0.546 (502) [0.506, 0.584] | 0.494 (2655) [0.476, 0.514] | 0.489 (9430) [0.480, 0.498] | 0.488 (7440) [0.477, 0.498] | 0.449 (69) | 0.189 | flat +0.061 (noise 0.031) |
| reversal_k5_now | 0.794 (68) | 0.803 (397) [0.782, 0.822] | 0.825 (1732) [0.808, 0.841] | 0.820 (6758) [0.812, 0.827] | 0.814 (5147) [0.805, 0.823] | 0.767 (43) | 0.190 | flat -0.042 (noise 0.027) |
| reversal_k8_next | 0.434 (76) | 0.432 (467) [0.410, 0.456] | 0.408 (1998) [0.393, 0.425] | 0.402 (9091) [0.394, 0.410] | 0.404 (6985) [0.395, 0.413] | 0.369 (65) | 0.122 | flat +0.003 (noise 0.035) |
| reversal_k8_now | 0.597 (62) | 0.679 (396) [0.648, 0.709] | 0.710 (1595) [0.692, 0.729] | 0.700 (6489) [0.690, 0.710] | 0.695 (4902) [0.684, 0.706] | 0.694 (36) | 0.123 | flat -0.062 (noise 0.037) |
| overall | 0.503 (22045) | 0.508 (154565) [0.505, 0.510] | 0.506 (662285) [0.505, 0.508] | 0.505 (2692462) [0.504, 0.506] | 0.506 (2009181) [0.505, 0.507] | 0.503 (18080) | - | flat +0.002 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09848, 0.1429] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5296, 'levels': [{'threshold': 0.09848, 'calls_per_day': 144.6, 'win_rate': 0.6146}, {'threshold': 0.1429, 'calls_per_day': 36.2, 'win_rate': 0.6078}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42888, 'rate': 0.5305}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15270 | 0.373 | 0.529 (15067) | 0.591 (2161) | 0.764 (2664) |
| volatility: normal | 15270 | 0.383 | 0.530 (15203) | 0.607 (1502) | 0.789 (2423) |
| volatility: wild | 15270 | 0.387 | 0.529 (15226) | 0.573 (1091) | 0.774 (2176) |
| session: Asia 00-08 | 15360 | 0.380 | 0.526 (15291) | 0.600 (1626) | 0.768 (2404) |
| session: Europe 08-13 | 9600 | 0.381 | 0.535 (9557) | 0.591 (1063) | 0.770 (1510) |
| session: US 13-21 | 15270 | 0.384 | 0.537 (15084) | 0.603 (1461) | 0.789 (2512) |
| session: late 21-24 | 5580 | 0.373 | 0.511 (5564) | 0.541 (604) | 0.768 (837) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.390 | 0.389 | 0.253 | 0.253 | 0.593 | 0.310 | 0.471 | 1.339 |
| 6h | 360 | 0.370 | 0.379 | 0.298 | 0.328 | 0.513 | 0.257 | 0.483 | 1.512 |
| 24h | 1440 | 0.376 | 0.377 | 0.298 | 0.335 | 0.511 | 0.264 | 0.487 | 1.212 |
| 7d | 10080 | 0.378 | 0.373 | 0.291 | 0.322 | 0.529 | 0.267 | 0.490 | 1.182 |
| 30d | 43200 | 0.381 | 0.376 | 0.295 | 0.330 | 0.531 | 0.264 | 0.497 | 1.234 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.390 / 0.593 / 0.933; 2: 0.347 / 0.475 / 0.967; 3: 0.317 / 0.390 / 0.917; 4: 0.368 / 0.593 / 0.883; 5: 0.341 / 0.475 / 0.850; 6: 0.344 / 0.492 / 0.850; 7: 0.368 / 0.610 / 0.967; 8: 0.331 / 0.508 / 0.967; 9: 0.328 / 0.424 / 0.917; 10: 0.351 / 0.475 / 0.883; 11: 0.348 / 0.441 / 0.933; 12: 0.349 / 0.492 / 0.817; 13: 0.363 / 0.508 / 0.883; 14: 0.333 / 0.407 / 1.000; 15: 0.319 / 0.390 / 1.000
- 6h: 1: 0.370 / 0.513 / 0.908; 2: 0.351 / 0.468 / 0.942; 3: 0.344 / 0.471 / 0.919; 4: 0.362 / 0.521 / 0.892; 5: 0.356 / 0.496 / 0.883; 6: 0.358 / 0.493 / 0.881; 7: 0.357 / 0.513 / 0.919; 8: 0.361 / 0.518 / 0.911; 9: 0.352 / 0.496 / 0.889; 10: 0.366 / 0.543 / 0.875; 11: 0.358 / 0.504 / 0.878; 12: 0.356 / 0.499 / 0.819; 13: 0.350 / 0.499 / 0.869; 14: 0.353 / 0.482 / 0.894; 15: 0.343 / 0.510 / 0.906
- 24h: 1: 0.376 / 0.511 / 0.911; 2: 0.361 / 0.479 / 0.893; 3: 0.362 / 0.496 / 0.893; 4: 0.359 / 0.488 / 0.896; 5: 0.362 / 0.503 / 0.892; 6: 0.364 / 0.497 / 0.892; 7: 0.364 / 0.514 / 0.894; 8: 0.364 / 0.510 / 0.894; 9: 0.363 / 0.503 / 0.890; 10: 0.367 / 0.514 / 0.890; 11: 0.363 / 0.499 / 0.893; 12: 0.363 / 0.502 / 0.885; 13: 0.361 / 0.495 / 0.890; 14: 0.360 / 0.484 / 0.893; 15: 0.358 / 0.496 / 0.898
- 7d: 1: 0.378 / 0.529 / 0.898; 2: 0.362 / 0.489 / 0.898; 3: 0.367 / 0.511 / 0.899; 4: 0.361 / 0.492 / 0.900; 5: 0.364 / 0.506 / 0.900; 6: 0.363 / 0.501 / 0.900; 7: 0.364 / 0.507 / 0.899; 8: 0.366 / 0.518 / 0.900; 9: 0.361 / 0.503 / 0.900; 10: 0.362 / 0.504 / 0.900; 11: 0.364 / 0.508 / 0.900; 12: 0.361 / 0.503 / 0.899; 13: 0.362 / 0.505 / 0.900; 14: 0.362 / 0.507 / 0.900; 15: 0.358 / 0.498 / 0.900
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.495 / 0.903; 3: 0.369 / 0.506 / 0.909; 4: 0.365 / 0.495 / 0.909; 5: 0.367 / 0.502 / 0.909; 6: 0.367 / 0.502 / 0.902; 7: 0.366 / 0.502 / 0.901; 8: 0.366 / 0.505 / 0.898; 9: 0.365 / 0.504 / 0.912; 10: 0.364 / 0.501 / 0.906; 11: 0.365 / 0.504 / 0.899; 12: 0.364 / 0.503 / 0.897; 13: 0.364 / 0.505 / 0.898; 14: 0.364 / 0.501 / 0.898; 15: 0.363 / 0.500 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.057 (body 0.047, range 0.067); 'price stays where it was' would score 0.035; colour right 0.492; typical miss of the close 36.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.097 (body 0.064, range 0.130); 'price stays where it was' would score 0.115; colour right 0.518; typical miss of the close 23.4 bp; chain ended on the right side 0.542 of 24 chains; n=360
- 24h: match 0.116 (body 0.078, range 0.155); 'price stays where it was' would score 0.124; colour right 0.502; typical miss of the close 14.5 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.124 (body 0.082, range 0.165); 'price stays where it was' would score 0.127; colour right 0.512; typical miss of the close 11.3 bp; chain ended on the right side 0.504 of 672 chains; n=10080
- 30d: match 0.122 (body 0.080, range 0.165); 'price stays where it was' would score 0.131; colour right 0.505; typical miss of the close 13.7 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.194 / 8.2; 3: 0.163 / 9.9; 4: 0.137 / 10.7; 5: 0.125 / 11.7; 6: 0.122 / 13.1; 7: 0.105 / 13.9; 8: 0.100 / 15.3; 9: 0.092 / 15.7; 10: 0.079 / 16.9; 11: 0.079 / 17.4; 12: 0.076 / 18.0; 13: 0.070 / 18.7; 14: 0.066 / 19.0; 15: 0.062 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1798761600, labels learned 219813, probability skill vs chance 0.2429, widened contest next: False
  - now: threshold 0.8468, hit rate recent 0.9496 / long run 0.9436
    - 6h: 8 calls (33 a day), hit rate 1.000, chance 0.299, naive rule 0.547, lift 3.34x
    - 24h: 57 calls (57 a day), hit rate 0.947, chance 0.286, naive rule 0.508, lift 3.31x
    - 7d: 445 calls (64 a day), hit rate 0.948, chance 0.299, naive rule 0.519, lift 3.17x
    - 30d: 2034 calls (68 a day), hit rate 0.939, chance 0.304, naive rule 0.526, lift 3.09x
  - next: threshold 0.5975, hit rate recent 0.6499 / long run 0.6382
    - 6h: 5 calls (20 a day), hit rate 1.000, chance 0.299, lift 3.34x
    - 24h: 57 calls (57 a day), hit rate 0.649, chance 0.286, lift 2.27x
    - 7d: 449 calls (64 a day), hit rate 0.635, chance 0.299, lift 2.12x
    - 30d: 2831 calls (94 a day), hit rate 0.625, chance 0.304, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 536, 0.541; 0.40: 510, 0.563; 0.45: 461, 0.604; 0.50: 399, 0.660; 0.55: 344, 0.716; 0.60: 296, 0.761; 0.65: 245, 0.803; 0.70: 191, 0.843; 0.75: 142, 0.882; 0.80: 99, 0.918; 0.85: 54, 0.946; 0.90: 2, 0.956
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 616, 0.437; 0.35: 523, 0.477; 0.40: 435, 0.512; 0.45: 354, 0.544; 0.50: 265, 0.568; 0.55: 144, 0.605; 0.60: 41, 0.636; 0.65: 6, 0.694
- **K=5**: model 1798416000, labels learned 219811, probability skill vs chance 0.233, widened contest next: True
  - now: threshold 0.7009, hit rate recent 0.7806 / long run 0.8158
    - 6h: 10 calls (41 a day), hit rate 0.900, chance 0.183, naive rule 0.489, lift 4.91x
    - 24h: 56 calls (56 a day), hit rate 0.750, chance 0.184, naive rule 0.438, lift 4.07x
    - 7d: 394 calls (56 a day), hit rate 0.792, chance 0.187, naive rule 0.430, lift 4.23x
    - 30d: 1740 calls (58 a day), hit rate 0.825, chance 0.194, naive rule 0.443, lift 4.26x
  - next: threshold 0.4733, hit rate recent 0.5 / long run 0.5191
    - 6h: 11 calls (45 a day), hit rate 0.545, chance 0.183, lift 2.98x
    - 24h: 81 calls (81 a day), hit rate 0.494, chance 0.184, lift 2.68x
    - 7d: 534 calls (76 a day), hit rate 0.537, chance 0.187, lift 2.87x
    - 30d: 2660 calls (89 a day), hit rate 0.495, chance 0.194, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 418, 0.441; 0.35: 376, 0.478; 0.40: 314, 0.532; 0.45: 252, 0.594; 0.50: 194, 0.652; 0.55: 145, 0.707; 0.60: 114, 0.747; 0.65: 84, 0.781; 0.70: 56, 0.829; 0.75: 25, 0.866; 0.80: 2, 0.969
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 361, 0.399; 0.35: 273, 0.434; 0.40: 183, 0.470; 0.45: 92, 0.500; 0.50: 28, 0.550; 0.55: 5, 0.489; 0.60: 0, 0.571
- **K=8**: model 1798848000, labels learned 219808, probability skill vs chance 0.2159, widened contest next: True
  - now: threshold 0.5899, hit rate recent 0.6497 / long run 0.6993
    - 6h: 15 calls (62 a day), hit rate 0.733, chance 0.125, naive rule 0.412, lift 5.88x
    - 24h: 49 calls (49 a day), hit rate 0.653, chance 0.129, naive rule 0.385, lift 5.07x
    - 7d: 391 calls (56 a day), hit rate 0.678, chance 0.124, naive rule 0.362, lift 5.47x
    - 30d: 1584 calls (53 a day), hit rate 0.711, chance 0.127, naive rule 0.378, lift 5.61x
  - next: threshold 0.388, hit rate recent 0.3733 / long run 0.4208
    - 6h: 17 calls (70 a day), hit rate 0.294, chance 0.125, lift 2.36x
    - 24h: 76 calls (77 a day), hit rate 0.395, chance 0.129, lift 3.07x
    - 7d: 493 calls (71 a day), hit rate 0.420, chance 0.124, lift 3.39x
    - 30d: 2001 calls (67 a day), hit rate 0.409, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 224, 0.471; 0.40: 165, 0.538; 0.45: 122, 0.592; 0.50: 91, 0.631; 0.55: 68, 0.675; 0.60: 47, 0.724; 0.65: 28, 0.758; 0.70: 11, 0.771; 0.75: 0, 0.750
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.361; 0.35: 104, 0.393; 0.40: 36, 0.417; 0.45: 9, 0.454; 0.50: 1, 0.375
- **K=13**: model 1798416000, labels learned 219803, probability skill vs chance 0.1815, widened contest next: True
  - now: threshold 0.4702, hit rate recent 0.5686 / long run 0.5796
    - 6h: 13 calls (54 a day), hit rate 0.538, chance 0.064, naive rule 0.286, lift 8.42x
    - 24h: 46 calls (47 a day), hit rate 0.565, chance 0.073, naive rule 0.300, lift 7.74x
    - 7d: 358 calls (51 a day), hit rate 0.581, chance 0.076, naive rule 0.300, lift 7.64x
    - 30d: 1542 calls (51 a day), hit rate 0.582, chance 0.081, naive rule 0.326, lift 7.17x
  - next: threshold 0.3104, hit rate recent 0.2897 / long run 0.3295
    - 6h: 13 calls (54 a day), hit rate 0.231, chance 0.064, lift 3.61x
    - 24h: 64 calls (65 a day), hit rate 0.297, chance 0.073, lift 4.06x
    - 7d: 489 calls (70 a day), hit rate 0.333, chance 0.076, lift 4.38x
    - 30d: 1692 calls (56 a day), hit rate 0.324, chance 0.081, lift 3.99x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.395; 0.35: 113, 0.467; 0.40: 81, 0.520; 0.45: 60, 0.566; 0.50: 42, 0.598; 0.55: 27, 0.630; 0.60: 12, 0.646; 0.65: 3, 0.678
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 67, 0.317; 0.35: 22, 0.353; 0.40: 6, 0.373; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 24.782 | 1.04% | 0.900 | 0.483 | 0.249 | 0.542 | 0.099 |
| 6h | 30.843 | 2.18% | 0.897 | 0.525 | 0.251 | 0.504 | 0.265 |
| 24h | 22.837 | 3.91% | 0.898 | 0.494 | 0.250 | 0.512 | 0.456 |
| 7d | 17.709 | 2.81% | 0.899 | 0.501 | 0.250 | 0.511 | 0.512 |
| 30d | 23.383 | 3.27% | 0.900 | 0.500 | 0.250 | 0.514 | 0.680 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 25.044 | 25.317 | 25.385 | 24.803 | 27.101 | 25.183 | 24.701 | 24.653 | 24.777 | 24.782 |
| 6h | 31.531 | 31.342 | 31.161 | 30.930 | 32.166 | 31.194 | 31.089 | 30.741 | 30.805 | 30.843 |
| 24h | 23.765 | 23.112 | 23.017 | 22.934 | 23.636 | 23.072 | 22.905 | 22.751 | 22.795 | 22.837 |
| 7d | 18.220 | 17.865 | 17.833 | 17.749 | 18.133 | 17.957 | 17.717 | 17.675 | 17.681 | 17.709 |
| 30d | 24.174 | 23.625 | 23.613 | 23.421 | 23.999 | 23.863 | 23.375 | 23.321 | 23.342 | 23.383 |

## Next candle

- candle starting 2027-01-02 19:39 UTC, last close 1501.25
- P(up) 0.5099, return quantiles (bp): {'05': -12.533, '10': -8.312, '25': -4.047, '40': -1.222, '50': 0.112, '60': 2.175, '75': 4.202, '90': 8.499, '95': 11.639}
- changepoint probability 0.0676, regime age 43.0 min
- agent weights: empirical 0.010, ewma 0.046, garch 0.083, har 0.167, bocpd 0.003, hmm 0.052, online_qr 0.150, lgbm 0.489

## Learning log

- 2026-12-31 12:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8644}, "hmm": {"sd_bp": [4.39, 7.44, 21.16], "stay": [0.955, 0.904, 0.58]}}
- 2027-01-01 00:00 UTC: {"garch": {"alpha": 0.0677, "beta": 0.9063}, "hmm": {"sd_bp": [4.76, 7.99, 19.16], "stay": [0.965, 0.892, 0.677]}, "lgbm": {"challenger_loss": 0.25478, "champion_loss": 0.2548, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48832, "challengers": 3, "chance_loss": 0.61233, "widened": true, "champion_loss": 0.48891, "promoted": true}, "reversal_k5": {"challenger_loss": 0.3664, "challengers": 3, "chance_loss": 0.47974, "widened": true, "champion_loss": 0.3664, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27801, "challengers": 3, "chance_loss": 0.37494, "widened": true, "champion_loss": 0.2782, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19326, "challengers": 3, "chance_loss": 0.26125, "widened": true, "champion_loss": 0.19293, "promoted": false}}
- 2027-01-01 12:00 UTC: {"garch": {"alpha": 0.066, "beta": 0.9149}, "hmm": {"sd_bp": [4.66, 8.1, 19.81], "stay": [0.973, 0.894, 0.694]}}
- 2027-01-02 00:00 UTC: {"garch": {"alpha": 0.0696, "beta": 0.9135}, "hmm": {"sd_bp": [4.64, 8.26, 22.03], "stay": [0.973, 0.899, 0.658]}, "lgbm": {"challenger_loss": 0.25089, "champion_loss": 0.25089, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48828, "challengers": 1, "chance_loss": 0.61349, "widened": false, "champion_loss": 0.48524, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37771, "challengers": 3, "chance_loss": 0.49062, "widened": true, "champion_loss": 0.37735, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27907, "challengers": 3, "chance_loss": 0.3736, "widened": true, "champion_loss": 0.27912, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19798, "challengers": 3, "chance_loss": 0.26626, "widened": true, "champion_loss": 0.19717, "promoted": false}}
- 2027-01-02 12:00 UTC: {"garch": {"alpha": 0.0651, "beta": 0.9198}, "hmm": {"sd_bp": [4.7, 8.42, 23.71], "stay": [0.977, 0.902, 0.615]}}
- HMM volatility states (sd, bp per minute): [4.7, 8.42, 23.71], current probabilities: [0.36, 0.618, 0.022]
- live generator: {'versions': 60, 'latest_effective': '2027-01-02 19:50 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.309, 'l_abs': 0.699, 'l_hi': 0.774, 'l_lo': 0.662, 'b05': 0.754, 'b25': 0.608, 'b75': 0.723, 'b95': 0.649}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.2, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.2, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5]], 'cone_width': [1.971, 1.903, 2.115, 2.417, 2.762, 3.049, 3.202, 3.686, 3.667, 3.629, 4.732, 3.961, 3.653, 3.714]}
- calibration offsets (in sigma): {'05': -0.051, '10': 0.058, '25': 0.045, '40': 0.032, '50': 0.02, '60': 0.048, '75': -0.015, '90': -0.068, '95': -0.089}
