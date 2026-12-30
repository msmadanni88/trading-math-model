# ETH-USD 60s candle generator - report

- generated: 2026-12-30 01:31 UTC
- last closed candle: 2026-12-30 01:30 UTC (staleness 1.9 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.542 (96) | 0.492 (670) [0.464, 0.519] | 0.494 (2869) [0.483, 0.505] | 0.509 (11404) [0.502, 0.518] | 0.509 (8432) [0.500, 0.518] | 0.333 (6) | 0.500 | flat -0.006 (noise 0.027) |
| colour_clear | 0.554 (805) | 0.543 (5353) [0.531, 0.553] | 0.541 (23060) [0.537, 0.546] | 0.532 (93011) [0.527, 0.536] | 0.544 (68773) [0.541, 0.547] | 0.462 (65) | 0.500 | flat -0.001 (noise 0.010) |
| colour_confident | 0.604 (240) | 0.601 (1504) [0.585, 0.617] | 0.588 (4474) [0.577, 0.600] | 0.585 (13222) [0.578, 0.592] | 0.585 (13222) [0.578, 0.592] | 0.679 (28) | 0.500 | flat +0.003 (noise 0.021) |
| colour_next | 0.551 (1433) | 0.538 (10032) [0.532, 0.543] | 0.531 (42897) [0.528, 0.535] | 0.523 (170157) [0.521, 0.526] | 0.531 (125808) [0.529, 0.534] | 0.467 (90) | 0.500 | flat +0.006 (noise 0.007) |
| colour_path | 0.503 (20062) | 0.502 (140448) [0.499, 0.505] | 0.502 (600481) [0.500, 0.503] | 0.501 (2382121) [0.501, 0.502] | 0.502 (1761235) [0.501, 0.502] | 0.486 (1260) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.661 (65) | 0.651 (478) [0.626, 0.674] | 0.628 (1217) [0.609, 0.645] | 0.617 (3572) [0.604, 0.629] | 0.617 (3572) [0.604, 0.629] | 0.667 (9) | 0.500 | flat +0.069 (noise 0.041) |
| reversal_k13_next | 0.421 (76) | 0.375 (392) [0.340, 0.405] | 0.325 (1706) [0.305, 0.344] | 0.320 (7479) [0.311, 0.328] | 0.328 (5374) [0.318, 0.337] | 0.250 (4) | 0.079 | flat +0.034 (noise 0.035) |
| reversal_k13_now | 0.692 (52) | 0.568 (391) [0.530, 0.612] | 0.578 (1547) [0.555, 0.600] | 0.577 (6139) [0.567, 0.588] | 0.576 (4667) [0.564, 0.590] | 0.667 (3) | 0.079 | flat -0.037 (noise 0.037) |
| reversal_k3_next | 0.614 (70) | 0.657 (493) [0.639, 0.674] | 0.626 (2909) [0.612, 0.639] | 0.601 (10782) [0.594, 0.608] | 0.605 (8342) [0.597, 0.614] | 1.000 (3) | 0.297 | flat +0.033 (noise 0.028) |
| reversal_k3_now | 0.971 (69) | 0.947 (494) [0.942, 0.955] | 0.938 (2000) [0.928, 0.946] | 0.936 (7111) [0.932, 0.941] | 0.934 (5348) [0.929, 0.939] | 0.500 (2) | 0.297 | flat +0.017 (noise 0.016) |
| reversal_k5_next | 0.559 (102) | 0.522 (523) [0.484, 0.562] | 0.488 (2680) [0.471, 0.505] | 0.487 (9220) [0.478, 0.496] | 0.485 (7230) [0.474, 0.496] | 0.200 (5) | 0.189 | flat +0.043 (noise 0.029) |
| reversal_k5_now | 0.842 (57) | 0.836 (396) [0.819, 0.854] | 0.829 (1703) [0.812, 0.844] | 0.821 (6581) [0.813, 0.829] | 0.815 (4970) [0.806, 0.825] | 0.000 (2) | 0.190 | flat +0.009 (noise 0.027) |
| reversal_k8_next | 0.449 (69) | 0.430 (421) [0.399, 0.462] | 0.408 (1992) [0.391, 0.425] | 0.401 (8882) [0.393, 0.410] | 0.403 (6776) [0.394, 0.413] | 0.250 (4) | 0.122 | flat -0.014 (noise 0.035) |
| reversal_k8_now | 0.746 (55) | 0.708 (401) [0.693, 0.722] | 0.720 (1583) [0.701, 0.738] | 0.701 (6316) [0.691, 0.712] | 0.697 (4729) [0.686, 0.709] | 0.500 (4) | 0.123 | flat -0.056 (noise 0.038) |
| overall | 0.509 (22141) | 0.507 (154661) [0.504, 0.510] | 0.506 (662367) [0.505, 0.508] | 0.505 (2626192) [0.504, 0.506] | 0.506 (1942911) [0.505, 0.507] | 0.483 (1383) | - | flat +0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08816, 0.1293] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5374, 'levels': [{'threshold': 0.08816, 'calls_per_day': 149.0, 'win_rate': 0.624}, {'threshold': 0.1293, 'calls_per_day': 37.4, 'win_rate': 0.635}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42895, 'rate': 0.5312}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14907 | 0.373 | 0.531 (14709) | 0.588 (2075) | 0.775 (2564) |
| volatility: normal | 14907 | 0.382 | 0.531 (14844) | 0.603 (1462) | 0.788 (2335) |
| volatility: wild | 14907 | 0.388 | 0.532 (14867) | 0.571 (1108) | 0.777 (2125) |
| session: Asia 00-08 | 14970 | 0.380 | 0.528 (14911) | 0.593 (1633) | 0.779 (2360) |
| session: Europe 08-13 | 9300 | 0.382 | 0.538 (9256) | 0.602 (983) | 0.768 (1488) |
| session: US 13-21 | 14871 | 0.384 | 0.537 (14687) | 0.596 (1417) | 0.792 (2351) |
| session: late 21-24 | 5580 | 0.374 | 0.515 (5566) | 0.538 (612) | 0.770 (825) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.376 | 0.412 | 0.316 | 0.316 | 0.483 | 0.255 | 0.498 | 0.880 |
| 6h | 360 | 0.389 | 0.379 | 0.303 | 0.339 | 0.546 | 0.279 | 0.500 | 1.122 |
| 24h | 1440 | 0.388 | 0.383 | 0.300 | 0.331 | 0.545 | 0.275 | 0.502 | 1.100 |
| 7d | 10080 | 0.378 | 0.371 | 0.284 | 0.317 | 0.538 | 0.267 | 0.490 | 1.229 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.215 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.376 / 0.483 / 0.900; 2: 0.406 / 0.533 / 0.983; 3: 0.417 / 0.583 / 0.950; 4: 0.388 / 0.483 / 1.000; 5: 0.380 / 0.500 / 1.000; 6: 0.383 / 0.467 / 0.950; 7: 0.401 / 0.533 / 1.000; 8: 0.371 / 0.500 / 0.700; 9: 0.394 / 0.500 / 0.817; 10: 0.388 / 0.533 / 0.667; 11: 0.372 / 0.467 / 0.683; 12: 0.383 / 0.517 / 0.633; 13: 0.390 / 0.483 / 0.617; 14: 0.376 / 0.483 / 0.567; 15: 0.396 / 0.550 / 0.583
- 6h: 1: 0.389 / 0.546 / 0.889; 2: 0.374 / 0.482 / 0.958; 3: 0.385 / 0.532 / 0.933; 4: 0.369 / 0.499 / 0.969; 5: 0.374 / 0.490 / 0.972; 6: 0.374 / 0.515 / 0.950; 7: 0.378 / 0.499 / 0.964; 8: 0.361 / 0.457 / 0.778; 9: 0.369 / 0.493 / 0.892; 10: 0.372 / 0.479 / 0.778; 11: 0.369 / 0.487 / 0.794; 12: 0.371 / 0.496 / 0.789; 13: 0.384 / 0.513 / 0.778; 14: 0.380 / 0.518 / 0.781; 15: 0.375 / 0.507 / 0.794
- 24h: 1: 0.388 / 0.545 / 0.899; 2: 0.369 / 0.478 / 0.933; 3: 0.378 / 0.520 / 0.919; 4: 0.368 / 0.475 / 0.918; 5: 0.370 / 0.501 / 0.919; 6: 0.369 / 0.494 / 0.919; 7: 0.370 / 0.497 / 0.912; 8: 0.373 / 0.515 / 0.887; 9: 0.376 / 0.515 / 0.910; 10: 0.365 / 0.486 / 0.885; 11: 0.371 / 0.504 / 0.885; 12: 0.369 / 0.506 / 0.887; 13: 0.376 / 0.520 / 0.884; 14: 0.375 / 0.527 / 0.890; 15: 0.364 / 0.485 / 0.897
- 7d: 1: 0.378 / 0.538 / 0.895; 2: 0.360 / 0.484 / 0.899; 3: 0.365 / 0.511 / 0.900; 4: 0.359 / 0.488 / 0.900; 5: 0.362 / 0.506 / 0.899; 6: 0.364 / 0.512 / 0.900; 7: 0.360 / 0.500 / 0.899; 8: 0.359 / 0.507 / 0.898; 9: 0.360 / 0.502 / 0.901; 10: 0.356 / 0.493 / 0.899; 11: 0.360 / 0.502 / 0.900; 12: 0.360 / 0.506 / 0.900; 13: 0.359 / 0.506 / 0.901; 14: 0.362 / 0.510 / 0.901; 15: 0.357 / 0.495 / 0.902
- 30d: 1: 0.381 / 0.531 / 0.894; 2: 0.367 / 0.497 / 0.900; 3: 0.369 / 0.504 / 0.900; 4: 0.366 / 0.497 / 0.900; 5: 0.368 / 0.501 / 0.900; 6: 0.367 / 0.500 / 0.900; 7: 0.365 / 0.501 / 0.900; 8: 0.365 / 0.503 / 0.899; 9: 0.366 / 0.506 / 0.900; 10: 0.364 / 0.500 / 0.899; 11: 0.365 / 0.504 / 0.900; 12: 0.365 / 0.504 / 0.900; 13: 0.365 / 0.505 / 0.900; 14: 0.364 / 0.503 / 0.900; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.074 (body 0.038, range 0.111); 'price stays where it was' would score 0.069; colour right 0.467; typical miss of the close 15.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.142 (body 0.090, range 0.194); 'price stays where it was' would score 0.167; colour right 0.496; typical miss of the close 8.5 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.130 (body 0.085, range 0.175); 'price stays where it was' would score 0.145; colour right 0.522; typical miss of the close 10.4 bp; chain ended on the right side 0.521 of 96 chains; n=1440
- 7d: match 0.123 (body 0.081, range 0.166); 'price stays where it was' would score 0.129; colour right 0.508; typical miss of the close 10.7 bp; chain ended on the right side 0.490 of 670 chains; n=10080
- 30d: match 0.120 (body 0.077, range 0.163); 'price stays where it was' would score 0.133; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.494 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.368 / 7.7; 2: 0.191 / 8.5; 3: 0.159 / 10.6; 4: 0.131 / 11.4; 5: 0.119 / 12.2; 6: 0.121 / 13.7; 7: 0.101 / 14.4; 8: 0.097 / 16.0; 9: 0.090 / 16.5; 10: 0.077 / 17.6; 11: 0.078 / 18.1; 12: 0.073 / 18.6; 13: 0.068 / 19.0; 14: 0.064 / 19.5; 15: 0.061 / 20.3

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 214404, probability skill vs chance 0.2426, widened contest next: False
  - now: threshold 0.8443, hit rate recent 0.9464 / long run 0.9409
    - 6h: 20 calls (81 a day), hit rate 0.950, chance 0.291, naive rule 0.505, lift 3.27x
    - 24h: 69 calls (69 a day), hit rate 0.957, chance 0.298, naive rule 0.515, lift 3.20x
    - 7d: 492 calls (70 a day), hit rate 0.945, chance 0.302, naive rule 0.529, lift 3.13x
    - 30d: 1998 calls (67 a day), hit rate 0.937, chance 0.303, naive rule 0.525, lift 3.09x
  - next: threshold 0.5913, hit rate recent 0.6346 / long run 0.6398
    - 6h: 15 calls (61 a day), hit rate 0.667, chance 0.291, lift 2.29x
    - 24h: 73 calls (73 a day), hit rate 0.630, chance 0.298, lift 2.11x
    - 7d: 488 calls (70 a day), hit rate 0.664, chance 0.302, lift 2.20x
    - 30d: 2906 calls (97 a day), hit rate 0.626, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.515; 0.35: 536, 0.540; 0.40: 509, 0.562; 0.45: 459, 0.605; 0.50: 398, 0.660; 0.55: 344, 0.716; 0.60: 296, 0.762; 0.65: 247, 0.801; 0.70: 192, 0.841; 0.75: 143, 0.879; 0.80: 98, 0.917; 0.85: 51, 0.946; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 611, 0.438; 0.35: 518, 0.478; 0.40: 428, 0.515; 0.45: 346, 0.548; 0.50: 257, 0.571; 0.55: 136, 0.606; 0.60: 35, 0.634; 0.65: 5, 0.713
- **K=5**: model 1798416000, labels learned 214402, probability skill vs chance 0.2341, widened contest next: False
  - now: threshold 0.7003, hit rate recent 0.7993 / long run 0.8285
    - 6h: 17 calls (70 a day), hit rate 0.706, chance 0.170, naive rule 0.380, lift 4.14x
    - 24h: 55 calls (55 a day), hit rate 0.818, chance 0.187, naive rule 0.421, lift 4.37x
    - 7d: 396 calls (57 a day), hit rate 0.831, chance 0.193, naive rule 0.449, lift 4.31x
    - 30d: 1701 calls (57 a day), hit rate 0.828, chance 0.193, naive rule 0.440, lift 4.29x
  - next: threshold 0.4744, hit rate recent 0.5483 / long run 0.5014
    - 6h: 20 calls (82 a day), hit rate 0.550, chance 0.170, lift 3.23x
    - 24h: 102 calls (103 a day), hit rate 0.549, chance 0.187, lift 2.93x
    - 7d: 519 calls (74 a day), hit rate 0.522, chance 0.193, lift 2.71x
    - 30d: 2680 calls (89 a day), hit rate 0.488, chance 0.193, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.438; 0.35: 378, 0.475; 0.40: 314, 0.532; 0.45: 252, 0.594; 0.50: 196, 0.649; 0.55: 147, 0.703; 0.60: 113, 0.745; 0.65: 84, 0.781; 0.70: 55, 0.832; 0.75: 25, 0.858; 0.80: 2, 0.977
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.398; 0.35: 270, 0.435; 0.40: 179, 0.467; 0.45: 85, 0.499; 0.50: 24, 0.550; 0.55: 4, 0.479; 0.60: 0, 0.500
- **K=8**: model 1798588800, labels learned 214399, probability skill vs chance 0.2207, widened contest next: False
  - now: threshold 0.5874, hit rate recent 0.7136 / long run 0.7186
    - 6h: 17 calls (70 a day), hit rate 0.647, chance 0.146, naive rule 0.376, lift 4.43x
    - 24h: 56 calls (56 a day), hit rate 0.732, chance 0.136, naive rule 0.383, lift 5.38x
    - 7d: 402 calls (57 a day), hit rate 0.706, chance 0.126, naive rule 0.382, lift 5.59x
    - 30d: 1583 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.376, lift 5.68x
  - next: threshold 0.3809, hit rate recent 0.458 / long run 0.4244
    - 6h: 16 calls (66 a day), hit rate 0.438, chance 0.146, lift 2.99x
    - 24h: 71 calls (72 a day), hit rate 0.451, chance 0.136, lift 3.31x
    - 7d: 419 calls (60 a day), hit rate 0.430, chance 0.126, lift 3.40x
    - 30d: 1994 calls (66 a day), hit rate 0.408, chance 0.127, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.470; 0.40: 168, 0.536; 0.45: 122, 0.591; 0.50: 91, 0.634; 0.55: 68, 0.681; 0.60: 47, 0.729; 0.65: 28, 0.757; 0.70: 11, 0.771; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 182, 0.359; 0.35: 101, 0.393; 0.40: 35, 0.417; 0.45: 8, 0.460; 0.50: 1, 0.393
- **K=13**: model 1798416000, labels learned 214394, probability skill vs chance 0.2099, widened contest next: False
  - now: threshold 0.4772, hit rate recent 0.6474 / long run 0.5856
    - 6h: 14 calls (59 a day), hit rate 0.643, chance 0.087, naive rule 0.330, lift 7.37x
    - 24h: 53 calls (54 a day), hit rate 0.679, chance 0.083, naive rule 0.336, lift 8.16x
    - 7d: 392 calls (56 a day), hit rate 0.569, chance 0.079, naive rule 0.331, lift 7.18x
    - 30d: 1547 calls (52 a day), hit rate 0.578, chance 0.082, naive rule 0.327, lift 7.06x
  - next: threshold 0.3021, hit rate recent 0.4091 / long run 0.3482
    - 6h: 14 calls (59 a day), hit rate 0.357, chance 0.087, lift 4.10x
    - 24h: 77 calls (78 a day), hit rate 0.416, chance 0.083, lift 4.99x
    - 7d: 393 calls (56 a day), hit rate 0.377, chance 0.079, lift 4.76x
    - 30d: 1708 calls (57 a day), hit rate 0.325, chance 0.082, lift 3.97x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.398; 0.35: 114, 0.469; 0.40: 82, 0.519; 0.45: 60, 0.560; 0.50: 42, 0.593; 0.55: 27, 0.627; 0.60: 13, 0.638; 0.65: 3, 0.680; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 66, 0.320; 0.35: 22, 0.351; 0.40: 5, 0.353; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.212 | 0.92% | 0.917 | 0.383 | 0.249 | 0.583 | 0.265 |
| 6h | 13.629 | 1.86% | 0.903 | 0.514 | 0.250 | 0.513 | 0.285 |
| 24h | 16.793 | 2.06% | 0.905 | 0.492 | 0.250 | 0.520 | 0.548 |
| 7d | 17.305 | 2.61% | 0.899 | 0.499 | 0.250 | 0.514 | 0.499 |
| 30d | 24.017 | 3.43% | 0.899 | 0.500 | 0.250 | 0.514 | 0.690 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.353 | 15.281 | 15.310 | 15.245 | 15.291 | 15.457 | 15.271 | 15.294 | 15.247 | 15.212 |
| 6h | 13.888 | 13.699 | 13.638 | 13.686 | 13.823 | 13.660 | 13.574 | 13.624 | 13.595 | 13.629 |
| 24h | 17.147 | 16.912 | 16.843 | 16.800 | 17.049 | 16.951 | 16.789 | 16.750 | 16.762 | 16.793 |
| 7d | 17.769 | 17.456 | 17.461 | 17.336 | 17.760 | 17.573 | 17.290 | 17.260 | 17.275 | 17.305 |
| 30d | 24.870 | 24.272 | 24.263 | 24.050 | 24.633 | 24.522 | 24.005 | 23.954 | 23.974 | 24.017 |

## Next candle

- candle starting 2026-12-30 01:30 UTC, last close 1541.21
- P(up) 0.5042, return quantiles (bp): {'05': -9.898, '10': -7.868, '25': -4.474, '40': -1.79, '50': 0.081, '60': 1.56, '75': 4.125, '90': 8.358, '95': 11.504}
- changepoint probability 0.0597, regime age 178.4 min
- agent weights: empirical 0.019, ewma 0.095, garch 0.149, har 0.164, bocpd 0.033, hmm 0.081, online_qr 0.240, lgbm 0.221

## Learning log

- 2026-12-28 00:00 UTC: {"garch": {"alpha": 0.0848, "beta": 0.8931}, "hmm": {"sd_bp": [4.1, 8.08, 24.39], "stay": [0.961, 0.865, 0.349]}, "lgbm": {"challenger_loss": 0.24422, "champion_loss": 0.24406, "promoted": false}, "reversal_k3": {"challenger_loss": 0.49092, "challengers": 1, "chance_loss": 0.61695, "widened": false, "champion_loss": 0.48962, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37565, "challengers": 3, "chance_loss": 0.48656, "widened": true, "champion_loss": 0.37625, "promoted": true}, "reversal_k8": {"challenger_loss": 0.27865, "challengers": 3, "chance_loss": 0.37093, "widened": true, "champion_loss": 0.27956, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19351, "challengers": 3, "chance_loss": 0.26257, "widened": true, "champion_loss": 0.1943, "promoted": true}}
- 2026-12-28 12:00 UTC: {"garch": {"alpha": 0.0897, "beta": 0.8869}, "hmm": {"sd_bp": [3.97, 7.52, 22.46], "stay": [0.965, 0.883, 0.457]}}
- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.79, 6.91, 21.3], current probabilities: [0.14, 0.841, 0.019]
- live generator: {'versions': 60, 'latest_effective': '2026-12-30 01:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.606, 'l_abs': 0.655, 'l_hi': 0.786, 'l_lo': 0.71, 'b05': 0.775, 'b25': 0.578, 'b75': 0.757, 'b95': 0.714}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.5, 1.6], [1.5, 1.6], [1.5, 1.6], [1.5, 1.6], [1.5, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6], [1.5, 1.6], [1.4, 1.6], [1.5, 1.6], [1.5, 1.6], [1.5, 1.6], [1.5, 1.6]], 'cone_width': [1.676, 1.788, 2.287, 2.562, 2.544, 4.027, 5.483, 3.263, 5.914, 5.512, 5.543, 5.78, 5.661, 5.312]}
- calibration offsets (in sigma): {'05': -0.0055, '10': -0.011, '25': -0.0275, '40': 0.036, '50': 0.095, '60': 0.084, '75': 0.0675, '90': 0.051, '95': 0.0355}
