# ETH-USD 60s candle generator - report

- generated: 2026-12-31 02:53 UTC
- last closed candle: 2026-12-31 02:53 UTC (staleness 0.1 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.510 (96) | 0.498 (670) [0.469, 0.522] | 0.495 (2869) [0.484, 0.507] | 0.509 (11500) [0.501, 0.518] | 0.509 (8528) [0.500, 0.518] | 0.545 (11) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.534 (784) | 0.545 (5402) [0.535, 0.554] | 0.542 (23025) [0.537, 0.546] | 0.532 (93795) [0.528, 0.536] | 0.544 (69557) [0.541, 0.547] | 0.494 (83) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.641 (209) | 0.601 (1564) [0.584, 0.617] | 0.592 (4494) [0.580, 0.604] | 0.586 (13431) [0.579, 0.593] | 0.586 (13431) [0.579, 0.593] | 0.600 (10) | 0.500 | flat -0.008 (noise 0.020) |
| colour_next | 0.526 (1436) | 0.536 (10033) [0.530, 0.543] | 0.531 (42896) [0.528, 0.535] | 0.523 (171593) [0.521, 0.526] | 0.531 (127244) [0.529, 0.534] | 0.512 (172) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.505 (20104) | 0.502 (140462) [0.499, 0.505] | 0.502 (600467) [0.501, 0.503] | 0.501 (2402225) [0.501, 0.502] | 0.502 (1781339) [0.501, 0.502] | 0.505 (2408) | 0.500 | flat +0.002 (noise 0.003) |
| colour_strong | 0.657 (67) | 0.657 (519) [0.639, 0.679] | 0.627 (1230) [0.607, 0.644] | 0.618 (3639) [0.605, 0.630] | 0.618 (3639) [0.605, 0.630] | 0.667 (3) | 0.500 | flat +0.073 (noise 0.041) |
| reversal_k13_next | 0.333 (78) | 0.363 (421) [0.330, 0.395] | 0.329 (1718) [0.310, 0.347] | 0.320 (7557) [0.311, 0.329] | 0.328 (5452) [0.319, 0.338] | 0.250 (4) | 0.079 | flat +0.013 (noise 0.034) |
| reversal_k13_now | 0.593 (54) | 0.564 (388) [0.529, 0.606] | 0.578 (1550) [0.556, 0.600] | 0.577 (6193) [0.568, 0.588] | 0.576 (4721) [0.565, 0.589] | 0.500 (4) | 0.079 | flat -0.044 (noise 0.036) |
| reversal_k3_next | 0.714 (56) | 0.664 (443) [0.640, 0.686] | 0.626 (2877) [0.613, 0.639] | 0.602 (10838) [0.595, 0.609] | 0.606 (8398) [0.597, 0.614] | 0.400 (5) | 0.297 | flat +0.036 (noise 0.028) |
| reversal_k3_now | 0.909 (55) | 0.943 (489) [0.933, 0.952] | 0.937 (1994) [0.928, 0.945] | 0.936 (7166) [0.932, 0.940] | 0.934 (5403) [0.929, 0.939] | 0.800 (5) | 0.297 | flat +0.011 (noise 0.017) |
| reversal_k5_next | 0.574 (61) | 0.539 (473) [0.497, 0.576] | 0.491 (2657) [0.473, 0.509] | 0.487 (9281) [0.479, 0.497] | 0.486 (7291) [0.475, 0.497] | 0.400 (5) | 0.189 | up +0.065 (noise 0.028) |
| reversal_k5_now | 0.824 (51) | 0.835 (387) [0.817, 0.854] | 0.828 (1706) [0.812, 0.844] | 0.821 (6632) [0.813, 0.829] | 0.815 (5021) [0.806, 0.825] | 0.500 (4) | 0.189 | flat +0.017 (noise 0.027) |
| reversal_k8_next | 0.426 (68) | 0.433 (430) [0.402, 0.463] | 0.409 (1989) [0.392, 0.426] | 0.402 (8950) [0.393, 0.410] | 0.403 (6844) [0.394, 0.413] | 0.333 (3) | 0.122 | flat -0.010 (noise 0.035) |
| reversal_k8_now | 0.679 (53) | 0.704 (399) [0.688, 0.719] | 0.721 (1581) [0.704, 0.739] | 0.701 (6369) [0.691, 0.712] | 0.697 (4782) [0.686, 0.709] | 0.333 (3) | 0.123 | flat -0.044 (noise 0.036) |
| overall | 0.508 (22112) | 0.507 (154595) [0.504, 0.510] | 0.506 (662304) [0.505, 0.508] | 0.505 (2648304) [0.504, 0.506] | 0.506 (1965023) [0.505, 0.507] | 0.505 (2624) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.09179, 0.1348] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5366, 'levels': [{'threshold': 0.09179, 'calls_per_day': 147.3, 'win_rate': 0.6293}, {'threshold': 0.1348, 'calls_per_day': 37.5, 'win_rate': 0.6591}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42894, 'rate': 0.5311}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14935 | 0.373 | 0.532 (14738) | 0.590 (2105) | 0.773 (2569) |
| volatility: normal | 14934 | 0.382 | 0.530 (14872) | 0.606 (1489) | 0.783 (2346) |
| volatility: wild | 14935 | 0.388 | 0.532 (14895) | 0.571 (1099) | 0.775 (2146) |
| session: Asia 00-08 | 15053 | 0.380 | 0.527 (14994) | 0.595 (1616) | 0.774 (2347) |
| session: Europe 08-13 | 9300 | 0.383 | 0.539 (9256) | 0.607 (1017) | 0.768 (1480) |
| session: US 13-21 | 14871 | 0.385 | 0.537 (14690) | 0.598 (1436) | 0.791 (2393) |
| session: late 21-24 | 5580 | 0.373 | 0.514 (5565) | 0.538 (624) | 0.762 (841) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.373 | 0.372 | 0.301 | 0.301 | 0.550 | 0.252 | 0.493 | 1.831 |
| 6h | 360 | 0.374 | 0.374 | 0.303 | 0.320 | 0.520 | 0.257 | 0.490 | 1.376 |
| 24h | 1440 | 0.383 | 0.374 | 0.301 | 0.327 | 0.529 | 0.269 | 0.497 | 1.264 |
| 7d | 10080 | 0.379 | 0.371 | 0.286 | 0.317 | 0.536 | 0.267 | 0.490 | 1.211 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.330 | 0.531 | 0.264 | 0.498 | 1.223 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.373 / 0.550 / 0.967; 2: 0.347 / 0.483 / 0.933; 3: 0.348 / 0.517 / 0.983; 4: 0.345 / 0.500 / 1.000; 5: 0.333 / 0.467 / 1.000; 6: 0.339 / 0.533 / 1.000; 7: 0.353 / 0.517 / 1.000; 8: 0.339 / 0.500 / 1.000; 9: 0.331 / 0.433 / 1.000; 10: 0.360 / 0.600 / 1.000; 11: 0.329 / 0.417 / 1.000; 12: 0.329 / 0.433 / 1.000; 13: 0.367 / 0.600 / 1.000; 14: 0.328 / 0.517 / 1.000; 15: 0.346 / 0.550 / 1.000
- 6h: 1: 0.374 / 0.520 / 0.900; 2: 0.349 / 0.458 / 0.872; 3: 0.362 / 0.514 / 0.917; 4: 0.354 / 0.492 / 0.906; 5: 0.357 / 0.500 / 0.908; 6: 0.354 / 0.508 / 0.897; 7: 0.369 / 0.545 / 0.881; 8: 0.360 / 0.528 / 0.875; 9: 0.346 / 0.450 / 0.869; 10: 0.370 / 0.564 / 0.861; 11: 0.356 / 0.497 / 0.878; 12: 0.362 / 0.511 / 0.883; 13: 0.363 / 0.506 / 0.875; 14: 0.356 / 0.528 / 0.867; 15: 0.359 / 0.514 / 0.867
- 24h: 1: 0.383 / 0.529 / 0.907; 2: 0.367 / 0.503 / 0.903; 3: 0.372 / 0.513 / 0.907; 4: 0.366 / 0.511 / 0.906; 5: 0.366 / 0.500 / 0.909; 6: 0.365 / 0.504 / 0.906; 7: 0.367 / 0.502 / 0.913; 8: 0.368 / 0.522 / 0.922; 9: 0.355 / 0.481 / 0.903; 10: 0.369 / 0.521 / 0.916; 11: 0.365 / 0.504 / 0.914; 12: 0.367 / 0.520 / 0.912; 13: 0.360 / 0.503 / 0.908; 14: 0.363 / 0.515 / 0.908; 15: 0.361 / 0.501 / 0.904
- 7d: 1: 0.379 / 0.536 / 0.896; 2: 0.360 / 0.488 / 0.900; 3: 0.366 / 0.511 / 0.901; 4: 0.359 / 0.488 / 0.900; 5: 0.361 / 0.500 / 0.900; 6: 0.363 / 0.510 / 0.900; 7: 0.361 / 0.500 / 0.900; 8: 0.361 / 0.513 / 0.900; 9: 0.359 / 0.500 / 0.900; 10: 0.357 / 0.496 / 0.899; 11: 0.360 / 0.503 / 0.900; 12: 0.361 / 0.509 / 0.899; 13: 0.359 / 0.507 / 0.898; 14: 0.360 / 0.509 / 0.898; 15: 0.357 / 0.500 / 0.898
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.497 / 0.901; 3: 0.369 / 0.504 / 0.901; 4: 0.366 / 0.497 / 0.901; 5: 0.368 / 0.501 / 0.901; 6: 0.367 / 0.500 / 0.899; 7: 0.365 / 0.501 / 0.899; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.506 / 0.900; 10: 0.365 / 0.501 / 0.900; 11: 0.365 / 0.505 / 0.900; 12: 0.365 / 0.504 / 0.900; 13: 0.365 / 0.506 / 0.899; 14: 0.364 / 0.504 / 0.899; 15: 0.364 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.158 (body 0.109, range 0.208); 'price stays where it was' would score 0.119; colour right 0.467; typical miss of the close 13.4 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.118 (body 0.074, range 0.162); 'price stays where it was' would score 0.111; colour right 0.520; typical miss of the close 21.0 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.132 (body 0.089, range 0.174); 'price stays where it was' would score 0.128; colour right 0.518; typical miss of the close 13.2 bp; chain ended on the right side 0.521 of 96 chains; n=1440
- 7d: match 0.125 (body 0.082, range 0.168); 'price stays where it was' would score 0.128; colour right 0.512; typical miss of the close 10.7 bp; chain ended on the right side 0.504 of 670 chains; n=10080
- 30d: match 0.121 (body 0.078, range 0.164); 'price stays where it was' would score 0.133; colour right 0.506; typical miss of the close 14.1 bp; chain ended on the right side 0.496 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.190 / 8.5; 3: 0.160 / 10.5; 4: 0.134 / 11.2; 5: 0.121 / 12.2; 6: 0.121 / 13.6; 7: 0.102 / 14.2; 8: 0.098 / 15.9; 9: 0.090 / 16.4; 10: 0.078 / 17.6; 11: 0.078 / 17.9; 12: 0.075 / 18.5; 13: 0.069 / 19.0; 14: 0.066 / 19.5; 15: 0.062 / 20.2

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 215927, probability skill vs chance 0.2307, widened contest next: False
  - now: threshold 0.844, hit rate recent 0.921 / long run 0.9384
    - 6h: 18 calls (73 a day), hit rate 0.833, chance 0.292, naive rule 0.555, lift 2.86x
    - 24h: 56 calls (56 a day), hit rate 0.911, chance 0.291, naive rule 0.501, lift 3.13x
    - 7d: 487 calls (70 a day), hit rate 0.943, chance 0.302, naive rule 0.528, lift 3.12x
    - 30d: 1993 calls (66 a day), hit rate 0.936, chance 0.303, naive rule 0.524, lift 3.09x
  - next: threshold 0.592, hit rate recent 0.6473 / long run 0.6426
    - 6h: 7 calls (28 a day), hit rate 0.571, chance 0.292, lift 1.96x
    - 24h: 56 calls (56 a day), hit rate 0.661, chance 0.291, lift 2.27x
    - 7d: 435 calls (62 a day), hit rate 0.662, chance 0.302, lift 2.19x
    - 30d: 2872 calls (96 a day), hit rate 0.625, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.515; 0.35: 536, 0.539; 0.40: 509, 0.562; 0.45: 460, 0.604; 0.50: 398, 0.659; 0.55: 344, 0.715; 0.60: 296, 0.761; 0.65: 246, 0.800; 0.70: 191, 0.840; 0.75: 141, 0.879; 0.80: 98, 0.917; 0.85: 51, 0.945; 0.90: 2, 0.946
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 612, 0.437; 0.35: 519, 0.478; 0.40: 429, 0.514; 0.45: 347, 0.546; 0.50: 258, 0.569; 0.55: 138, 0.603; 0.60: 36, 0.635; 0.65: 5, 0.712
- **K=5**: model 1798416000, labels learned 215925, probability skill vs chance 0.232, widened contest next: False
  - now: threshold 0.6999, hit rate recent 0.8202 / long run 0.8287
    - 6h: 16 calls (65 a day), hit rate 0.812, chance 0.166, naive rule 0.440, lift 4.90x
    - 24h: 51 calls (51 a day), hit rate 0.824, chance 0.174, naive rule 0.408, lift 4.74x
    - 7d: 384 calls (55 a day), hit rate 0.831, chance 0.189, naive rule 0.443, lift 4.39x
    - 30d: 1704 calls (57 a day), hit rate 0.827, chance 0.193, naive rule 0.440, lift 4.29x
  - next: threshold 0.4712, hit rate recent 0.5598 / long run 0.5098
    - 6h: 8 calls (33 a day), hit rate 0.500, chance 0.166, lift 3.02x
    - 24h: 58 calls (58 a day), hit rate 0.586, chance 0.174, lift 3.37x
    - 7d: 463 calls (66 a day), hit rate 0.536, chance 0.189, lift 2.83x
    - 30d: 2654 calls (88 a day), hit rate 0.491, chance 0.193, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 419, 0.439; 0.35: 377, 0.475; 0.40: 314, 0.532; 0.45: 252, 0.594; 0.50: 195, 0.650; 0.55: 145, 0.705; 0.60: 113, 0.746; 0.65: 83, 0.786; 0.70: 55, 0.832; 0.75: 24, 0.858; 0.80: 2, 0.962
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 358, 0.399; 0.35: 271, 0.435; 0.40: 179, 0.468; 0.45: 86, 0.502; 0.50: 24, 0.554; 0.55: 4, 0.484; 0.60: 0, 0.571
- **K=8**: model 1798588800, labels learned 215922, probability skill vs chance 0.215, widened contest next: True
  - now: threshold 0.5887, hit rate recent 0.6793 / long run 0.7147
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.116, naive rule 0.393, lift 4.32x
    - 24h: 50 calls (50 a day), hit rate 0.680, chance 0.118, naive rule 0.345, lift 5.77x
    - 7d: 393 calls (56 a day), hit rate 0.707, chance 0.126, naive rule 0.377, lift 5.64x
    - 30d: 1577 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.376, lift 5.69x
  - next: threshold 0.38, hit rate recent 0.4462 / long run 0.4254
    - 6h: 7 calls (29 a day), hit rate 0.429, chance 0.116, lift 3.70x
    - 24h: 65 calls (65 a day), hit rate 0.431, chance 0.118, lift 3.66x
    - 7d: 425 calls (61 a day), hit rate 0.431, chance 0.126, lift 3.43x
    - 30d: 1987 calls (66 a day), hit rate 0.409, chance 0.127, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 224, 0.471; 0.40: 166, 0.537; 0.45: 121, 0.591; 0.50: 90, 0.634; 0.55: 67, 0.682; 0.60: 47, 0.730; 0.65: 28, 0.755; 0.70: 11, 0.766; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 183, 0.360; 0.35: 102, 0.395; 0.40: 35, 0.418; 0.45: 8, 0.457; 0.50: 1, 0.407
- **K=13**: model 1798416000, labels learned 215917, probability skill vs chance 0.1932, widened contest next: False
  - now: threshold 0.4608, hit rate recent 0.5975 / long run 0.5851
    - 6h: 14 calls (58 a day), hit rate 0.500, chance 0.070, naive rule 0.329, lift 7.19x
    - 24h: 52 calls (53 a day), hit rate 0.596, chance 0.072, naive rule 0.292, lift 8.29x
    - 7d: 385 calls (55 a day), hit rate 0.566, chance 0.078, naive rule 0.321, lift 7.26x
    - 30d: 1548 calls (52 a day), hit rate 0.577, chance 0.082, naive rule 0.326, lift 7.08x
  - next: threshold 0.3068, hit rate recent 0.3602 / long run 0.3466
    - 6h: 10 calls (42 a day), hit rate 0.500, chance 0.070, lift 7.19x
    - 24h: 74 calls (75 a day), hit rate 0.338, chance 0.072, lift 4.70x
    - 7d: 419 calls (60 a day), hit rate 0.358, chance 0.078, lift 4.59x
    - 30d: 1713 calls (57 a day), hit rate 0.327, chance 0.082, lift 4.02x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.396; 0.35: 113, 0.468; 0.40: 82, 0.517; 0.45: 60, 0.559; 0.50: 43, 0.592; 0.55: 27, 0.622; 0.60: 13, 0.634; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 66, 0.320; 0.35: 22, 0.353; 0.40: 5, 0.358; 0.45: 1, 0.333

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 21.044 | -2.56% | 0.933 | 0.600 | 0.251 | 0.517 | 0.114 |
| 6h | 29.489 | 3.42% | 0.878 | 0.531 | 0.251 | 0.489 | 0.426 |
| 24h | 21.573 | 2.60% | 0.903 | 0.513 | 0.250 | 0.493 | 0.525 |
| 7d | 17.609 | 2.50% | 0.899 | 0.500 | 0.250 | 0.508 | 0.517 |
| 30d | 24.013 | 3.42% | 0.900 | 0.500 | 0.250 | 0.514 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 20.518 | 21.480 | 21.020 | 20.935 | 21.441 | 21.009 | 21.261 | 21.049 | 21.035 | 21.044 |
| 6h | 30.533 | 29.796 | 29.830 | 29.479 | 30.384 | 30.261 | 29.563 | 29.635 | 29.508 | 29.489 |
| 24h | 22.148 | 21.751 | 21.693 | 21.603 | 22.142 | 21.887 | 21.549 | 21.611 | 21.547 | 21.573 |
| 7d | 18.061 | 17.769 | 17.749 | 17.636 | 18.054 | 17.884 | 17.591 | 17.582 | 17.579 | 17.609 |
| 30d | 24.864 | 24.266 | 24.254 | 24.045 | 24.633 | 24.514 | 23.999 | 23.952 | 23.970 | 24.013 |

## Next candle

- candle starting 2026-12-31 02:53 UTC, last close 1649.47
- P(up) 0.531, return quantiles (bp): {'05': -11.956, '10': -9.479, '25': -3.86, '40': -1.259, '50': 0.546, '60': 2.464, '75': 5.402, '90': 11.108, '95': 15.38}
- changepoint probability 0.0414, regime age 69.6 min
- agent weights: empirical 0.005, ewma 0.094, garch 0.100, har 0.270, bocpd 0.008, hmm 0.018, online_qr 0.293, lgbm 0.211

## Learning log

- 2026-12-29 00:00 UTC: {"garch": {"alpha": 0.0834, "beta": 0.885}, "hmm": {"sd_bp": [3.86, 7.04, 21.06], "stay": [0.964, 0.897, 0.415]}, "lgbm": {"challenger_loss": 0.25016, "champion_loss": 0.24994, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48684, "challengers": 1, "chance_loss": 0.61061, "widened": false, "champion_loss": 0.48306, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37127, "challengers": 1, "chance_loss": 0.48372, "widened": false, "champion_loss": 0.36947, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27758, "challengers": 1, "chance_loss": 0.36875, "widened": false, "champion_loss": 0.27697, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20469, "challengers": 1, "chance_loss": 0.27867, "widened": false, "champion_loss": 0.20444, "promoted": false}}
- 2026-12-29 12:00 UTC: {"garch": {"alpha": 0.0814, "beta": 0.8873}, "hmm": {"sd_bp": [3.79, 6.95, 20.98], "stay": [0.964, 0.904, 0.401]}}
- 2026-12-30 00:00 UTC: {"garch": {"alpha": 0.082, "beta": 0.8864}, "hmm": {"sd_bp": [3.79, 6.91, 21.3], "stay": [0.962, 0.911, 0.427]}, "lgbm": {"challenger_loss": 0.25079, "champion_loss": 0.2507, "promoted": false}, "reversal_k3": {"challenger_loss": 0.47537, "challengers": 1, "chance_loss": 0.60644, "widened": false, "champion_loss": 0.47118, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3613, "challengers": 1, "chance_loss": 0.48186, "widened": false, "champion_loss": 0.35955, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27806, "challengers": 1, "chance_loss": 0.38382, "widened": false, "champion_loss": 0.27835, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20382, "challengers": 1, "chance_loss": 0.28853, "widened": false, "champion_loss": 0.20304, "promoted": false}}
- 2026-12-30 12:00 UTC: {"garch": {"alpha": 0.0902, "beta": 0.8664}, "hmm": {"sd_bp": [3.82, 6.8, 19.82], "stay": [0.958, 0.909, 0.472]}}
- 2026-12-31 00:00 UTC: {"garch": {"alpha": 0.0906, "beta": 0.8687}, "hmm": {"sd_bp": [3.94, 7.03, 19.84], "stay": [0.954, 0.912, 0.539]}, "lgbm": {"challenger_loss": 0.25429, "champion_loss": 0.25423, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4806, "challengers": 1, "chance_loss": 0.60908, "widened": false, "champion_loss": 0.47754, "promoted": false}, "reversal_k5": {"challenger_loss": 0.35711, "challengers": 1, "chance_loss": 0.47616, "widened": false, "champion_loss": 0.3554, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27899, "challengers": 1, "chance_loss": 0.38416, "widened": false, "champion_loss": 0.27776, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19254, "challengers": 1, "chance_loss": 0.27321, "widened": false, "champion_loss": 0.19124, "promoted": false}}
- HMM volatility states (sd, bp per minute): [3.94, 7.03, 19.84], current probabilities: [0.03, 0.916, 0.054]
- live generator: {'versions': 60, 'latest_effective': '2026-12-31 03:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.542, 'l_abs': 0.651, 'l_hi': 0.766, 'l_lo': 0.728, 'b05': 0.763, 'b25': 0.651, 'b75': 0.718, 'b95': 0.783}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.478, 1.577, 1.899, 2.127, 2.529, 2.793, 2.817, 3.309, 3.637, 3.747, 4.164, 4.611, 4.892, 5.176]}
- calibration offsets (in sigma): {'05': 0.066, '10': 0.042, '25': 0.11, '40': 0.078, '50': 0.08, '60': 0.082, '75': 0.04, '90': 0.058, '95': 0.064}
