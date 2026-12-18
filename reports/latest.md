# ETH-USD 60s candle generator - report

- generated: 2026-12-18 08:50 UTC
- last closed candle: 2026-12-18 08:50 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.490 (96) | 0.491 (672) [0.475, 0.507] | 0.502 (2877) [0.489, 0.515] | 0.511 (10262) [0.503, 0.520] | 0.511 (7290) [0.501, 0.522] | 0.543 (35) | 0.500 | flat -0.019 (noise 0.027) |
| colour_clear | 0.560 (750) | 0.545 (5495) [0.541, 0.551] | 0.548 (23428) [0.542, 0.554] | 0.531 (84022) [0.526, 0.535] | 0.544 (59784) [0.541, 0.548] | 0.556 (284) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.599 (167) | 0.590 (1036) [0.566, 0.619] | 0.577 (4504) [0.566, 0.588] | 0.582 (11082) [0.574, 0.590] | 0.582 (11082) [0.574, 0.590] | 0.723 (47) | 0.500 | flat +0.012 (noise 0.028) |
| colour_next | 0.543 (1432) | 0.532 (10038) [0.526, 0.538] | 0.533 (43039) [0.529, 0.537] | 0.522 (153084) [0.519, 0.525] | 0.531 (108735) [0.528, 0.534] | 0.549 (528) | 0.500 | flat +0.004 (noise 0.007) |
| colour_path | 0.498 (20048) | 0.503 (140532) [0.500, 0.506] | 0.502 (602546) [0.501, 0.504] | 0.501 (2143176) [0.501, 0.502] | 0.502 (1522290) [0.501, 0.503] | 0.484 (7392) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.577 (52) | 0.622 (315) [0.588, 0.668] | 0.597 (1252) [0.573, 0.621] | 0.612 (2975) [0.597, 0.626] | 0.612 (2975) [0.597, 0.626] | 0.500 (4) | 0.500 | flat +0.043 (noise 0.049) |
| reversal_k13_next | 0.304 (56) | 0.313 (339) [0.292, 0.337] | 0.319 (1761) [0.301, 0.339] | 0.316 (6830) [0.307, 0.324] | 0.323 (4725) [0.313, 0.333] | 0.231 (26) | 0.078 | flat +0.027 (noise 0.033) |
| reversal_k13_now | 0.585 (41) | 0.628 (344) [0.602, 0.654] | 0.584 (1544) [0.562, 0.608] | 0.576 (5501) [0.565, 0.588] | 0.575 (4029) [0.562, 0.589] | 0.625 (16) | 0.078 | up +0.094 (noise 0.037) |
| reversal_k3_next | 0.609 (92) | 0.609 (685) [0.590, 0.628] | 0.612 (3282) [0.600, 0.627] | 0.597 (9709) [0.590, 0.604] | 0.600 (7269) [0.592, 0.609] | 0.524 (42) | 0.295 | flat -0.006 (noise 0.025) |
| reversal_k3_now | 0.880 (50) | 0.946 (460) [0.926, 0.964] | 0.935 (1933) [0.925, 0.944] | 0.935 (6331) [0.930, 0.940] | 0.933 (4568) [0.927, 0.938] | 0.913 (23) | 0.295 | flat +0.020 (noise 0.015) |
| reversal_k5_next | 0.447 (103) | 0.487 (643) [0.456, 0.520] | 0.486 (2111) [0.469, 0.506] | 0.485 (7958) [0.476, 0.495] | 0.483 (5968) [0.471, 0.494] | 0.481 (52) | 0.188 | flat +0.016 (noise 0.030) |
| reversal_k5_now | 0.780 (50) | 0.867 (391) [0.840, 0.894] | 0.827 (1708) [0.810, 0.844] | 0.820 (5889) [0.811, 0.829] | 0.813 (4278) [0.803, 0.823] | 0.809 (21) | 0.188 | up +0.067 (noise 0.030) |
| reversal_k8_next | 0.424 (59) | 0.395 (529) [0.368, 0.420] | 0.403 (2240) [0.385, 0.421] | 0.398 (8213) [0.390, 0.407] | 0.399 (6107) [0.390, 0.409] | 0.450 (20) | 0.122 | flat +0.013 (noise 0.030) |
| reversal_k8_now | 0.737 (38) | 0.737 (357) [0.706, 0.766] | 0.706 (1659) [0.690, 0.724] | 0.699 (5682) [0.687, 0.709] | 0.693 (4095) [0.681, 0.705] | 0.812 (16) | 0.122 | flat +0.043 (noise 0.033) |
| overall | 0.503 (22065) | 0.507 (154990) [0.504, 0.511] | 0.507 (664700) [0.506, 0.508] | 0.505 (2362635) [0.504, 0.506] | 0.506 (1679354) [0.505, 0.507] | 0.491 (8171) | - | flat +0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07758, 0.1156] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5326, 'levels': [{'threshold': 0.07758, 'calls_per_day': 145.3, 'win_rate': 0.6004}, {'threshold': 0.1156, 'calls_per_day': 36.6, 'win_rate': 0.6109}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43039, 'rate': 0.5329}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15057 | 0.378 | 0.532 (14974) | 0.572 (2060) | 0.776 (2576) |
| volatility: normal | 15056 | 0.384 | 0.531 (15008) | 0.587 (1550) | 0.774 (2346) |
| volatility: wild | 15057 | 0.392 | 0.534 (15021) | 0.568 (1130) | 0.763 (2221) |
| session: Asia 00-08 | 15360 | 0.383 | 0.529 (15302) | 0.570 (1685) | 0.781 (2347) |
| session: Europe 08-13 | 9350 | 0.384 | 0.539 (9314) | 0.598 (1053) | 0.779 (1505) |
| session: US 13-21 | 14880 | 0.390 | 0.535 (14830) | 0.590 (1378) | 0.747 (2438) |
| session: late 21-24 | 5580 | 0.376 | 0.526 (5557) | 0.524 (624) | 0.797 (853) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.386 | 0.391 | 0.288 | 0.288 | 0.550 | 0.258 | 0.513 | 1.281 |
| 6h | 360 | 0.382 | 0.375 | 0.280 | 0.309 | 0.550 | 0.276 | 0.489 | 1.263 |
| 24h | 1440 | 0.386 | 0.382 | 0.289 | 0.326 | 0.539 | 0.278 | 0.495 | 1.226 |
| 7d | 10080 | 0.385 | 0.380 | 0.298 | 0.336 | 0.534 | 0.267 | 0.503 | 1.259 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.333 | 0.533 | 0.267 | 0.503 | 1.220 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.386 / 0.550 / 0.900; 2: 0.350 / 0.417 / 0.917; 3: 0.384 / 0.450 / 0.883; 4: 0.382 / 0.517 / 0.950; 5: 0.372 / 0.450 / 0.967; 6: 0.413 / 0.583 / 1.000; 7: 0.363 / 0.500 / 1.000; 8: 0.352 / 0.383 / 1.000; 9: 0.353 / 0.417 / 1.000; 10: 0.396 / 0.533 / 1.000; 11: 0.373 / 0.433 / 1.000; 12: 0.371 / 0.500 / 1.000; 13: 0.338 / 0.400 / 1.000; 14: 0.365 / 0.417 / 1.000; 15: 0.383 / 0.483 / 1.000
- 6h: 1: 0.382 / 0.550 / 0.911; 2: 0.360 / 0.486 / 0.925; 3: 0.361 / 0.480 / 0.917; 4: 0.363 / 0.494 / 0.967; 5: 0.354 / 0.466 / 0.983; 6: 0.369 / 0.483 / 1.000; 7: 0.362 / 0.494 / 0.981; 8: 0.366 / 0.475 / 0.983; 9: 0.360 / 0.469 / 1.000; 10: 0.379 / 0.550 / 0.986; 11: 0.369 / 0.511 / 0.983; 12: 0.361 / 0.506 / 0.983; 13: 0.357 / 0.469 / 0.986; 14: 0.357 / 0.458 / 1.000; 15: 0.368 / 0.480 / 1.000
- 24h: 1: 0.386 / 0.539 / 0.897; 2: 0.368 / 0.503 / 0.908; 3: 0.368 / 0.486 / 0.905; 4: 0.364 / 0.483 / 0.908; 5: 0.366 / 0.489 / 0.987; 6: 0.369 / 0.497 / 1.000; 7: 0.364 / 0.491 / 0.904; 8: 0.360 / 0.472 / 0.903; 9: 0.365 / 0.487 / 1.000; 10: 0.372 / 0.509 / 0.903; 11: 0.364 / 0.494 / 0.901; 12: 0.366 / 0.497 / 0.969; 13: 0.365 / 0.506 / 0.903; 14: 0.362 / 0.488 / 1.000; 15: 0.362 / 0.485 / 1.000
- 7d: 1: 0.385 / 0.534 / 0.899; 2: 0.375 / 0.511 / 0.901; 3: 0.372 / 0.497 / 0.921; 4: 0.371 / 0.499 / 0.925; 5: 0.372 / 0.499 / 0.921; 6: 0.372 / 0.498 / 0.896; 7: 0.370 / 0.501 / 0.920; 8: 0.370 / 0.503 / 0.925; 9: 0.370 / 0.504 / 0.888; 10: 0.372 / 0.508 / 0.924; 11: 0.370 / 0.506 / 0.900; 12: 0.370 / 0.503 / 0.921; 13: 0.371 / 0.504 / 0.915; 14: 0.366 / 0.490 / 0.919; 15: 0.369 / 0.500 / 0.899
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.371 / 0.497 / 0.900; 3: 0.372 / 0.505 / 0.900; 4: 0.370 / 0.499 / 0.900; 5: 0.371 / 0.503 / 0.901; 6: 0.368 / 0.497 / 0.894; 7: 0.369 / 0.503 / 0.901; 8: 0.369 / 0.505 / 0.901; 9: 0.368 / 0.504 / 0.895; 10: 0.368 / 0.506 / 0.901; 11: 0.368 / 0.506 / 0.901; 12: 0.367 / 0.502 / 0.901; 13: 0.367 / 0.503 / 0.901; 14: 0.366 / 0.501 / 0.900; 15: 0.366 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.120 (body 0.055, range 0.184); 'price stays where it was' would score 0.163; colour right 0.433; typical miss of the close 10.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.127 (body 0.080, range 0.175); 'price stays where it was' would score 0.122; colour right 0.458; typical miss of the close 12.0 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.127 (body 0.084, range 0.169); 'price stays where it was' would score 0.128; colour right 0.488; typical miss of the close 14.8 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.124 (body 0.080, range 0.167); 'price stays where it was' would score 0.133; colour right 0.498; typical miss of the close 12.9 bp; chain ended on the right side 0.488 of 672 chains; n=10080
- 30d: match 0.124 (body 0.080, range 0.169); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.502 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.375 / 7.8; 2: 0.198 / 8.8; 3: 0.164 / 11.3; 4: 0.130 / 12.0; 5: 0.118 / 12.7; 6: 0.121 / 14.3; 7: 0.111 / 14.7; 8: 0.100 / 16.6; 9: 0.089 / 17.0; 10: 0.081 / 18.1; 11: 0.084 / 18.2; 12: 0.080 / 18.7; 13: 0.075 / 19.0; 14: 0.072 / 19.8; 15: 0.066 / 20.6

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 197564, probability skill vs chance 0.2288, widened contest next: True
  - now: threshold 0.8486, hit rate recent 0.9148 / long run 0.9345
    - 6h: 18 calls (73 a day), hit rate 0.889, chance 0.308, naive rule 0.505, lift 2.88x
    - 24h: 54 calls (54 a day), hit rate 0.907, chance 0.292, naive rule 0.501, lift 3.10x
    - 7d: 452 calls (65 a day), hit rate 0.945, chance 0.300, naive rule 0.512, lift 3.15x
    - 30d: 1937 calls (65 a day), hit rate 0.934, chance 0.300, naive rule 0.517, lift 3.11x
  - next: threshold 0.5663, hit rate recent 0.5617 / long run 0.608
    - 6h: 37 calls (150 a day), hit rate 0.514, chance 0.308, lift 1.66x
    - 24h: 106 calls (106 a day), hit rate 0.585, chance 0.292, lift 2.00x
    - 7d: 688 calls (98 a day), hit rate 0.609, chance 0.300, lift 2.03x
    - 30d: 3299 calls (110 a day), hit rate 0.611, chance 0.300, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 561, 0.513; 0.35: 533, 0.537; 0.40: 505, 0.560; 0.45: 454, 0.607; 0.50: 397, 0.662; 0.55: 348, 0.714; 0.60: 298, 0.759; 0.65: 246, 0.796; 0.70: 194, 0.834; 0.75: 147, 0.872; 0.80: 100, 0.906; 0.85: 43, 0.948; 0.90: 1, 0.919
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 597, 0.439; 0.35: 500, 0.481; 0.40: 404, 0.518; 0.45: 319, 0.551; 0.50: 228, 0.575; 0.55: 107, 0.607; 0.60: 23, 0.616; 0.65: 3, 0.662
- **K=5**: model 1797552000, labels learned 197562, probability skill vs chance 0.2208, widened contest next: False
  - now: threshold 0.6986, hit rate recent 0.8291 / long run 0.834
    - 6h: 18 calls (73 a day), hit rate 0.833, chance 0.193, naive rule 0.444, lift 4.33x
    - 24h: 51 calls (51 a day), hit rate 0.784, chance 0.190, naive rule 0.433, lift 4.12x
    - 7d: 389 calls (56 a day), hit rate 0.859, chance 0.193, naive rule 0.432, lift 4.45x
    - 30d: 1709 calls (57 a day), hit rate 0.827, chance 0.192, naive rule 0.430, lift 4.31x
  - next: threshold 0.4469, hit rate recent 0.4589 / long run 0.4852
    - 6h: 41 calls (167 a day), hit rate 0.439, chance 0.193, lift 2.28x
    - 24h: 116 calls (117 a day), hit rate 0.483, chance 0.190, lift 2.54x
    - 7d: 661 calls (94 a day), hit rate 0.492, chance 0.193, lift 2.55x
    - 30d: 2139 calls (71 a day), hit rate 0.486, chance 0.192, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 424, 0.432; 0.35: 379, 0.471; 0.40: 312, 0.535; 0.45: 250, 0.598; 0.50: 193, 0.653; 0.55: 148, 0.700; 0.60: 116, 0.739; 0.65: 87, 0.779; 0.70: 56, 0.831; 0.75: 24, 0.865; 0.80: 2, 0.907
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 341, 0.399; 0.35: 257, 0.433; 0.40: 164, 0.467; 0.45: 68, 0.494; 0.50: 17, 0.531; 0.55: 4, 0.477; 0.60: 0, 0.500
- **K=8**: model 1797379200, labels learned 197559, probability skill vs chance 0.2039, widened contest next: False
  - now: threshold 0.5875, hit rate recent 0.7743 / long run 0.7199
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.143, naive rule 0.390, lift 6.46x
    - 24h: 41 calls (41 a day), hit rate 0.756, chance 0.125, naive rule 0.353, lift 6.04x
    - 7d: 356 calls (51 a day), hit rate 0.739, chance 0.126, naive rule 0.365, lift 5.88x
    - 30d: 1652 calls (55 a day), hit rate 0.708, chance 0.125, naive rule 0.364, lift 5.68x
  - next: threshold 0.3732, hit rate recent 0.4268 / long run 0.4013
    - 6h: 17 calls (70 a day), hit rate 0.471, chance 0.143, lift 3.29x
    - 24h: 60 calls (60 a day), hit rate 0.433, chance 0.125, lift 3.46x
    - 7d: 525 calls (75 a day), hit rate 0.402, chance 0.126, lift 3.20x
    - 30d: 2226 calls (74 a day), hit rate 0.403, chance 0.125, lift 3.24x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 281, 0.409; 0.35: 227, 0.466; 0.40: 172, 0.530; 0.45: 125, 0.583; 0.50: 92, 0.631; 0.55: 72, 0.671; 0.60: 49, 0.723; 0.65: 29, 0.763; 0.70: 12, 0.778; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.363; 0.35: 96, 0.395; 0.40: 38, 0.416; 0.45: 11, 0.483; 0.50: 2, 0.552; 0.55: 0, 0.500
- **K=13**: model 1796515200, labels learned 197554, probability skill vs chance 0.1836, widened contest next: True
  - now: threshold 0.4818, hit rate recent 0.6056 / long run 0.5895
    - 6h: 12 calls (50 a day), hit rate 0.750, chance 0.096, naive rule 0.323, lift 7.84x
    - 24h: 43 calls (43 a day), hit rate 0.581, chance 0.080, naive rule 0.281, lift 7.27x
    - 7d: 343 calls (49 a day), hit rate 0.624, chance 0.082, naive rule 0.315, lift 7.57x
    - 30d: 1541 calls (51 a day), hit rate 0.585, chance 0.081, naive rule 0.312, lift 7.26x
  - next: threshold 0.3155, hit rate recent 0.2745 / long run 0.3073
    - 6h: 19 calls (79 a day), hit rate 0.211, chance 0.096, lift 2.20x
    - 24h: 67 calls (68 a day), hit rate 0.254, chance 0.080, lift 3.17x
    - 7d: 338 calls (48 a day), hit rate 0.311, chance 0.082, lift 3.77x
    - 30d: 1752 calls (58 a day), hit rate 0.318, chance 0.081, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 164, 0.401; 0.35: 116, 0.465; 0.40: 81, 0.524; 0.45: 59, 0.563; 0.50: 41, 0.600; 0.55: 26, 0.635; 0.60: 11, 0.641; 0.65: 2, 0.586
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.362; 0.40: 5, 0.376; 0.45: 1, 0.389

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 17.155 | 3.15% | 0.900 | 0.517 | 0.248 | 0.567 | 0.154 |
| 6h | 19.123 | 1.60% | 0.906 | 0.533 | 0.250 | 0.520 | 0.352 |
| 24h | 25.135 | 2.10% | 0.894 | 0.501 | 0.250 | 0.521 | 0.515 |
| 7d | 20.402 | 2.57% | 0.900 | 0.501 | 0.250 | 0.516 | 0.567 |
| 30d | 25.157 | 3.92% | 0.900 | 0.500 | 0.250 | 0.514 | 0.703 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 17.713 | 17.386 | 17.512 | 17.178 | 17.514 | 17.499 | 17.029 | 17.011 | 17.118 | 17.155 |
| 6h | 19.433 | 19.186 | 19.287 | 19.054 | 19.656 | 19.249 | 19.005 | 18.958 | 19.019 | 19.123 |
| 24h | 25.673 | 25.370 | 25.242 | 25.164 | 25.725 | 25.349 | 25.166 | 25.048 | 25.073 | 25.135 |
| 7d | 20.941 | 20.610 | 20.616 | 20.423 | 20.920 | 20.822 | 20.399 | 20.350 | 20.366 | 20.402 |
| 30d | 26.184 | 25.430 | 25.376 | 25.189 | 25.763 | 25.665 | 25.142 | 25.099 | 25.114 | 25.157 |

## Next candle

- candle starting 2026-12-18 08:50 UTC, last close 1432.28
- P(up) 0.4581, return quantiles (bp): {'05': -11.187, '10': -9.009, '25': -4.781, '40': -2.191, '50': -0.66, '60': 0.943, '75': 3.8, '90': 8.681, '95': 12.858}
- changepoint probability 0.0657, regime age 154.1 min
- agent weights: empirical 0.017, ewma 0.083, garch 0.084, har 0.197, bocpd 0.021, hmm 0.063, online_qr 0.227, lgbm 0.309

## Learning log

- 2026-12-16 00:00 UTC: {"garch": {"alpha": 0.1382, "beta": 0.7834}, "hmm": {"sd_bp": [3.98, 7.92, 26.02], "stay": [0.966, 0.94, 0.657]}, "lgbm": {"challenger_loss": 0.25073, "champion_loss": 0.25073, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47388, "challengers": 1, "chance_loss": 0.60313, "widened": false, "champion_loss": 0.47122, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36097, "challengers": 1, "chance_loss": 0.48235, "widened": false, "champion_loss": 0.3597, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27374, "challengers": 1, "chance_loss": 0.38017, "widened": false, "champion_loss": 0.27385, "promoted": true}, "reversal_k13": {"challenger_loss": 0.21083, "challengers": 1, "chance_loss": 0.29434, "widened": false, "champion_loss": 0.21003, "promoted": false}}
- 2026-12-16 12:00 UTC: {"garch": {"alpha": 0.1435, "beta": 0.7746}, "hmm": {"sd_bp": [3.89, 8.01, 26.66], "stay": [0.96, 0.948, 0.636]}}
- 2026-12-17 00:00 UTC: {"garch": {"alpha": 0.1531, "beta": 0.7477}, "hmm": {"sd_bp": [4.1, 8.12, 24.02], "stay": [0.952, 0.946, 0.747]}, "lgbm": {"challenger_loss": 0.24521, "champion_loss": 0.24527, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48358, "challengers": 1, "chance_loss": 0.6144, "widened": false, "champion_loss": 0.48045, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36662, "challengers": 1, "chance_loss": 0.48675, "widened": false, "champion_loss": 0.36468, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27536, "challengers": 1, "chance_loss": 0.38458, "widened": false, "champion_loss": 0.2749, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20229, "challengers": 1, "chance_loss": 0.28734, "widened": false, "champion_loss": 0.20102, "promoted": false}}
- 2026-12-17 12:00 UTC: {"garch": {"alpha": 0.1457, "beta": 0.7623}, "hmm": {"sd_bp": [4.63, 8.33, 23.37], "stay": [0.935, 0.937, 0.772]}}
- 2026-12-18 00:00 UTC: {"garch": {"alpha": 0.1547, "beta": 0.7475}, "hmm": {"sd_bp": [5.0, 8.85, 25.38], "stay": [0.928, 0.929, 0.771]}, "lgbm": {"challenger_loss": 0.24902, "champion_loss": 0.24894, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4894, "challengers": 1, "chance_loss": 0.61551, "widened": false, "champion_loss": 0.48626, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37677, "challengers": 3, "chance_loss": 0.48914, "widened": true, "champion_loss": 0.37733, "promoted": true}, "reversal_k8": {"challenger_loss": 0.28077, "challengers": 1, "chance_loss": 0.37677, "widened": false, "champion_loss": 0.28054, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19958, "challengers": 1, "chance_loss": 0.27674, "widened": false, "champion_loss": 0.19871, "promoted": false}}
- HMM volatility states (sd, bp per minute): [5.0, 8.85, 25.38], current probabilities: [0.205, 0.733, 0.061]
- live generator: {'versions': 60, 'latest_effective': '2026-12-18 09:00 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.426, 'l_abs': 0.739, 'l_hi': 0.774, 'l_lo': 0.747, 'b05': 0.761, 'b25': 0.658, 'b75': 0.663, 'b95': 0.733}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.2, 1.5], [1.2, 1.5], [1.3, 1.5]], 'cone_width': [1.295, 1.654, 1.567, 1.588, 393.814, 1.85, 2.062, 413.481, 2.458, 2.532, 2.446, 2.876, 4.931, 8.776]}
- calibration offsets (in sigma): {'05': 0.0345, '10': -0.021, '25': 0.0125, '40': -0.004, '50': 0.005, '60': -0.026, '75': -0.0425, '90': -0.059, '95': -0.0045}
