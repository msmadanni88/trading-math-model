# ETH-USD 60s candle generator - report

- generated: 2026-12-10 20:17 UTC
- last closed candle: 2026-12-10 20:17 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: colour_clear 0.532 in the last 7 days, -0.022 against the 7 before
- WIN RATE FALLING: reversal_k13_now 0.503 in the last 7 days, -0.093 against the 7 before
- WIN RATE FALLING: reversal_k3_now 0.912 in the last 7 days, -0.042 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.442 (95) | 0.495 (671) [0.466, 0.528] | 0.507 (2876) [0.493, 0.522] | 0.512 (9494) [0.503, 0.522] | 0.513 (6522) [0.502, 0.524] | 0.531 (81) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.539 (738) | 0.532 (5356) [0.525, 0.539] | 0.545 (23572) [0.539, 0.551] | 0.529 (77722) [0.525, 0.534] | 0.544 (53484) [0.540, 0.548] | 0.571 (688) | 0.500 | down -0.022 (noise 0.010) |
| colour_confident | 0.548 (126) | 0.551 (740) [0.522, 0.580] | 0.561 (4354) [0.550, 0.571] | 0.580 (9949) [0.572, 0.588] | 0.580 (9949) [0.572, 0.588] | 0.667 (75) | 0.500 | flat -0.017 (noise 0.023) |
| colour_next | 0.518 (1433) | 0.527 (10047) [0.517, 0.538] | 0.532 (43050) [0.527, 0.536] | 0.521 (141610) [0.518, 0.524] | 0.531 (97261) [0.528, 0.534] | 0.520 (1214) | 0.500 | flat -0.010 (noise 0.009) |
| colour_path | 0.504 (20062) | 0.503 (140658) [0.500, 0.505] | 0.502 (602700) [0.501, 0.504] | 0.501 (1982540) [0.501, 0.502] | 0.502 (1361654) [0.501, 0.503] | 0.499 (16996) | 0.500 | flat +0.000 (noise 0.002) |
| colour_strong | 0.579 (38) | 0.595 (163) [0.550, 0.647] | 0.587 (1146) [0.563, 0.611] | 0.612 (2639) [0.596, 0.626] | 0.612 (2639) [0.596, 0.626] | 0.562 (16) | 0.500 | flat +0.005 (noise 0.048) |
| reversal_k13_next | 0.267 (60) | 0.270 (437) [0.255, 0.285] | 0.320 (1875) [0.301, 0.339] | 0.315 (6426) [0.306, 0.324] | 0.322 (4321) [0.312, 0.333] | 0.400 (55) | 0.078 | flat -0.057 (noise 0.031) |
| reversal_k13_now | 0.510 (51) | 0.503 (370) [0.469, 0.531] | 0.572 (1557) [0.548, 0.596] | 0.572 (5115) [0.561, 0.584] | 0.569 (3643) [0.555, 0.584] | 0.684 (38) | 0.078 | down -0.093 (noise 0.036) |
| reversal_k3_next | 0.566 (106) | 0.609 (768) [0.584, 0.639] | 0.611 (2878) [0.595, 0.627] | 0.595 (8883) [0.587, 0.603] | 0.598 (6443) [0.589, 0.608] | 0.626 (123) | 0.295 | flat -0.038 (noise 0.026) |
| reversal_k3_now | 0.889 (72) | 0.912 (510) [0.892, 0.928] | 0.930 (1819) [0.921, 0.939] | 0.934 (5782) [0.929, 0.939] | 0.931 (4019) [0.925, 0.936] | 0.944 (72) | 0.295 | down -0.042 (noise 0.016) |
| reversal_k5_next | 0.405 (79) | 0.462 (459) [0.429, 0.503] | 0.486 (1896) [0.465, 0.508] | 0.485 (7234) [0.476, 0.496] | 0.482 (5244) [0.470, 0.495] | 0.514 (72) | 0.187 | flat -0.036 (noise 0.032) |
| reversal_k5_now | 0.735 (68) | 0.786 (397) [0.747, 0.828] | 0.796 (1757) [0.779, 0.813] | 0.816 (5423) [0.807, 0.825] | 0.807 (3812) [0.796, 0.818] | 0.846 (65) | 0.188 | flat -0.059 (noise 0.030) |
| reversal_k8_next | 0.330 (88) | 0.367 (515) [0.342, 0.399] | 0.405 (2176) [0.387, 0.425] | 0.398 (7608) [0.389, 0.407] | 0.399 (5502) [0.388, 0.410] | 0.471 (68) | 0.122 | flat -0.059 (noise 0.031) |
| reversal_k8_now | 0.640 (50) | 0.683 (375) [0.658, 0.705] | 0.686 (1687) [0.668, 0.706] | 0.696 (5269) [0.685, 0.707] | 0.688 (3682) [0.675, 0.701] | 0.771 (48) | 0.122 | flat -0.037 (noise 0.033) |
| overall | 0.505 (22164) | 0.506 (155207) [0.504, 0.508] | 0.506 (664271) [0.505, 0.508] | 0.505 (2185384) [0.504, 0.505] | 0.506 (1502103) [0.505, 0.506] | 0.505 (18832) | - | flat -0.001 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07701, 0.1101] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5272, 'levels': [{'threshold': 0.07701, 'calls_per_day': 137.7, 'win_rate': 0.5657}, {'threshold': 0.1101, 'calls_per_day': 33.0, 'win_rate': 0.5474}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43052, 'rate': 0.5315}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15286 | 0.377 | 0.529 (15210) | 0.560 (1834) | 0.747 (2593) |
| volatility: normal | 15285 | 0.384 | 0.533 (15237) | 0.573 (1496) | 0.760 (2329) |
| volatility: wild | 15286 | 0.392 | 0.532 (15253) | 0.557 (1149) | 0.757 (2304) |
| session: Asia 00-08 | 15360 | 0.381 | 0.525 (15306) | 0.546 (1615) | 0.753 (2387) |
| session: Europe 08-13 | 9600 | 0.382 | 0.535 (9559) | 0.590 (978) | 0.776 (1543) |
| session: US 13-21 | 15317 | 0.391 | 0.534 (15274) | 0.587 (1306) | 0.744 (2409) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5561) | 0.515 (580) | 0.752 (887) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.375 | 0.386 | 0.276 | 0.276 | 0.567 | 0.239 | 0.511 | 1.097 |
| 6h | 360 | 0.399 | 0.394 | 0.316 | 0.366 | 0.552 | 0.275 | 0.523 | 1.013 |
| 24h | 1440 | 0.384 | 0.383 | 0.289 | 0.335 | 0.518 | 0.259 | 0.509 | 1.112 |
| 7d | 10080 | 0.385 | 0.383 | 0.302 | 0.338 | 0.528 | 0.262 | 0.509 | 1.225 |
| 30d | 43200 | 0.384 | 0.378 | 0.298 | 0.332 | 0.531 | 0.267 | 0.501 | 1.202 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.375 / 0.567 / 0.833; 2: 0.355 / 0.483 / 1.000; 3: 0.367 / 0.483 / 1.000; 4: 0.343 / 0.467 / 0.967; 5: 0.366 / 0.483 / 0.917; 6: 0.349 / 0.467 / 0.950; 7: 0.380 / 0.500 / 0.433; 8: 0.374 / 0.567 / 0.983; 9: 0.363 / 0.450 / 0.550; 10: 0.355 / 0.467 / 1.000; 11: 0.404 / 0.567 / 0.883; 12: 0.329 / 0.383 / 0.967; 13: 0.362 / 0.467 / 0.950; 14: 0.373 / 0.433 / 0.950; 15: 0.368 / 0.500 / 0.950
- 6h: 1: 0.399 / 0.552 / 0.897; 2: 0.387 / 0.504 / 1.000; 3: 0.384 / 0.504 / 1.000; 4: 0.375 / 0.479 / 0.989; 5: 0.384 / 0.493 / 0.953; 6: 0.378 / 0.501 / 0.969; 7: 0.397 / 0.515 / 0.511; 8: 0.381 / 0.504 / 0.972; 9: 0.385 / 0.482 / 0.600; 10: 0.378 / 0.504 / 1.000; 11: 0.397 / 0.515 / 0.897; 12: 0.373 / 0.490 / 0.956; 13: 0.386 / 0.515 / 0.944; 14: 0.393 / 0.499 / 0.958; 15: 0.385 / 0.496 / 0.917
- 24h: 1: 0.384 / 0.518 / 0.907; 2: 0.377 / 0.503 / 0.926; 3: 0.377 / 0.493 / 0.944; 4: 0.371 / 0.494 / 0.943; 5: 0.374 / 0.500 / 0.934; 6: 0.373 / 0.505 / 0.938; 7: 0.376 / 0.510 / 0.724; 8: 0.374 / 0.505 / 0.947; 9: 0.374 / 0.502 / 0.772; 10: 0.373 / 0.502 / 0.952; 11: 0.376 / 0.497 / 0.926; 12: 0.368 / 0.481 / 0.967; 13: 0.370 / 0.496 / 0.956; 14: 0.376 / 0.511 / 0.966; 15: 0.374 / 0.502 / 0.935
- 7d: 1: 0.385 / 0.528 / 0.896; 2: 0.374 / 0.499 / 0.912; 3: 0.375 / 0.506 / 0.943; 4: 0.372 / 0.499 / 0.944; 5: 0.373 / 0.502 / 0.944; 6: 0.370 / 0.499 / 0.913; 7: 0.370 / 0.498 / 0.878; 8: 0.371 / 0.501 / 0.898; 9: 0.371 / 0.503 / 0.936; 10: 0.369 / 0.501 / 0.931; 11: 0.370 / 0.506 / 0.897; 12: 0.370 / 0.505 / 0.894; 13: 0.370 / 0.506 / 0.895; 14: 0.370 / 0.506 / 0.896; 15: 0.371 / 0.506 / 0.892
- 30d: 1: 0.384 / 0.531 / 0.897; 2: 0.369 / 0.492 / 0.900; 3: 0.373 / 0.510 / 0.901; 4: 0.369 / 0.498 / 0.901; 5: 0.371 / 0.503 / 0.901; 6: 0.368 / 0.499 / 0.901; 7: 0.369 / 0.504 / 0.894; 8: 0.369 / 0.508 / 0.901; 9: 0.367 / 0.500 / 0.896; 10: 0.368 / 0.505 / 0.901; 11: 0.368 / 0.507 / 0.900; 12: 0.367 / 0.503 / 0.901; 13: 0.366 / 0.502 / 0.901; 14: 0.366 / 0.504 / 0.901; 15: 0.365 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.105 (body 0.049, range 0.161); 'price stays where it was' would score 0.176; colour right 0.500; typical miss of the close 16.9 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.143 (body 0.092, range 0.195); 'price stays where it was' would score 0.148; colour right 0.535; typical miss of the close 15.4 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.133 (body 0.087, range 0.179); 'price stays where it was' would score 0.146; colour right 0.505; typical miss of the close 14.2 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.118 (body 0.075, range 0.161); 'price stays where it was' would score 0.130; colour right 0.508; typical miss of the close 21.5 bp; chain ended on the right side 0.507 of 671 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.135; colour right 0.504; typical miss of the close 14.7 bp; chain ended on the right side 0.509 of 2876 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.374 / 7.9; 2: 0.200 / 9.0; 3: 0.164 / 11.4; 4: 0.133 / 12.1; 5: 0.121 / 12.7; 6: 0.119 / 14.5; 7: 0.112 / 14.8; 8: 0.100 / 16.7; 9: 0.088 / 17.5; 10: 0.083 / 18.4; 11: 0.084 / 18.8; 12: 0.080 / 19.3; 13: 0.075 / 19.7; 14: 0.072 / 20.5; 15: 0.066 / 20.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 186731, probability skill vs chance 0.2297, widened contest next: False
  - now: threshold 0.8224, hit rate recent 0.9258 / long run 0.9257
    - 6h: 18 calls (73 a day), hit rate 0.889, chance 0.272, naive rule 0.464, lift 3.27x
    - 24h: 81 calls (81 a day), hit rate 0.951, chance 0.305, naive rule 0.512, lift 3.11x
    - 7d: 538 calls (77 a day), hit rate 0.924, chance 0.300, naive rule 0.517, lift 3.08x
    - 30d: 1838 calls (61 a day), hit rate 0.930, chance 0.297, naive rule 0.514, lift 3.14x
  - next: threshold 0.5692, hit rate recent 0.5938 / long run 0.6108
    - 6h: 35 calls (142 a day), hit rate 0.514, chance 0.272, lift 1.89x
    - 24h: 137 calls (137 a day), hit rate 0.628, chance 0.305, lift 2.06x
    - 7d: 815 calls (116 a day), hit rate 0.613, chance 0.300, lift 2.04x
    - 30d: 2958 calls (99 a day), hit rate 0.612, chance 0.297, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.509; 0.35: 531, 0.533; 0.40: 497, 0.562; 0.45: 442, 0.614; 0.50: 386, 0.667; 0.55: 337, 0.716; 0.60: 288, 0.763; 0.65: 238, 0.796; 0.70: 187, 0.829; 0.75: 144, 0.866; 0.80: 96, 0.905; 0.85: 38, 0.947; 0.90: 1, 0.902
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 586, 0.441; 0.35: 491, 0.480; 0.40: 388, 0.520; 0.45: 301, 0.553; 0.50: 204, 0.579; 0.55: 87, 0.611; 0.60: 14, 0.644; 0.65: 1, 0.737
- **K=5**: model 1796688000, labels learned 186729, probability skill vs chance 0.2162, widened contest next: False
  - now: threshold 0.6911, hit rate recent 0.8282 / long run 0.8044
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.183, naive rule 0.403, lift 5.08x
    - 24h: 74 calls (74 a day), hit rate 0.838, chance 0.188, naive rule 0.424, lift 4.46x
    - 7d: 423 calls (60 a day), hit rate 0.799, chance 0.187, naive rule 0.422, lift 4.27x
    - 30d: 1765 calls (59 a day), hit rate 0.796, chance 0.189, naive rule 0.424, lift 4.20x
  - next: threshold 0.4609, hit rate recent 0.4698 / long run 0.4826
    - 6h: 14 calls (57 a day), hit rate 0.214, chance 0.183, lift 1.17x
    - 24h: 84 calls (84 a day), hit rate 0.512, chance 0.188, lift 2.73x
    - 7d: 463 calls (66 a day), hit rate 0.477, chance 0.187, lift 2.55x
    - 30d: 1918 calls (64 a day), hit rate 0.485, chance 0.189, lift 2.56x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.428; 0.35: 374, 0.470; 0.40: 304, 0.536; 0.45: 243, 0.599; 0.50: 189, 0.647; 0.55: 147, 0.682; 0.60: 116, 0.723; 0.65: 88, 0.761; 0.70: 56, 0.805; 0.75: 24, 0.848; 0.80: 2, 0.911
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 331, 0.402; 0.35: 250, 0.430; 0.40: 160, 0.459; 0.45: 64, 0.490; 0.50: 12, 0.558; 0.55: 1, 0.529
- **K=8**: model 1796601600, labels learned 186726, probability skill vs chance 0.2174, widened contest next: False
  - now: threshold 0.5926, hit rate recent 0.7383 / long run 0.6988
    - 6h: 13 calls (53 a day), hit rate 0.923, chance 0.117, naive rule 0.343, lift 7.88x
    - 24h: 52 calls (52 a day), hit rate 0.769, chance 0.132, naive rule 0.388, lift 5.84x
    - 7d: 372 calls (53 a day), hit rate 0.702, chance 0.123, naive rule 0.357, lift 5.71x
    - 30d: 1687 calls (56 a day), hit rate 0.686, chance 0.124, naive rule 0.360, lift 5.53x
  - next: threshold 0.3817, hit rate recent 0.4182 / long run 0.3966
    - 6h: 16 calls (66 a day), hit rate 0.250, chance 0.117, lift 2.13x
    - 24h: 80 calls (81 a day), hit rate 0.425, chance 0.132, lift 3.22x
    - 7d: 517 calls (74 a day), hit rate 0.381, chance 0.123, lift 3.10x
    - 30d: 2183 calls (73 a day), hit rate 0.407, chance 0.124, lift 3.28x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 275, 0.414; 0.35: 221, 0.470; 0.40: 168, 0.526; 0.45: 122, 0.577; 0.50: 91, 0.623; 0.55: 70, 0.661; 0.60: 48, 0.708; 0.65: 27, 0.755; 0.70: 10, 0.783; 0.75: 0, 0.727
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.368; 0.35: 93, 0.401; 0.40: 39, 0.430; 0.45: 11, 0.498; 0.50: 2, 0.603; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 186721, probability skill vs chance 0.1938, widened contest next: False
  - now: threshold 0.4828, hit rate recent 0.6146 / long run 0.5621
    - 6h: 9 calls (38 a day), hit rate 0.889, chance 0.083, naive rule 0.320, lift 10.76x
    - 24h: 43 calls (43 a day), hit rate 0.698, chance 0.084, naive rule 0.343, lift 8.35x
    - 7d: 356 calls (51 a day), hit rate 0.542, chance 0.077, naive rule 0.299, lift 7.00x
    - 30d: 1554 calls (52 a day), hit rate 0.573, chance 0.080, naive rule 0.309, lift 7.18x
  - next: threshold 0.3143, hit rate recent 0.3358 / long run 0.3085
    - 6h: 16 calls (67 a day), hit rate 0.188, chance 0.083, lift 2.27x
    - 24h: 60 calls (61 a day), hit rate 0.367, chance 0.084, lift 4.39x
    - 7d: 420 calls (60 a day), hit rate 0.283, chance 0.077, lift 3.66x
    - 30d: 1870 calls (62 a day), hit rate 0.320, chance 0.080, lift 4.00x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 157, 0.404; 0.35: 112, 0.461; 0.40: 78, 0.518; 0.45: 56, 0.567; 0.50: 39, 0.592; 0.55: 23, 0.630; 0.60: 9, 0.649; 0.65: 1, 0.558
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 62, 0.324; 0.35: 20, 0.377; 0.40: 4, 0.424; 0.45: 0, 0.417

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 22.808 | -0.31% | 0.867 | 0.483 | 0.250 | 0.533 | 0.023 |
| 6h | 27.898 | 1.53% | 0.889 | 0.469 | 0.251 | 0.493 | 0.611 |
| 24h | 24.362 | 2.33% | 0.906 | 0.497 | 0.250 | 0.507 | 0.442 |
| 7d | 35.134 | 3.95% | 0.900 | 0.501 | 0.250 | 0.514 | 0.708 |
| 30d | 25.784 | 4.28% | 0.900 | 0.500 | 0.250 | 0.512 | 0.710 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 22.737 | 22.893 | 22.699 | 22.732 | 23.410 | 22.641 | 22.980 | 22.790 | 22.765 | 22.808 |
| 6h | 28.333 | 27.833 | 28.017 | 27.842 | 28.198 | 28.035 | 27.897 | 27.862 | 27.829 | 27.898 |
| 24h | 24.943 | 24.484 | 24.449 | 24.400 | 24.781 | 24.562 | 24.387 | 24.327 | 24.319 | 24.362 |
| 7d | 36.578 | 35.504 | 35.442 | 35.187 | 35.974 | 36.070 | 35.114 | 35.052 | 35.071 | 35.134 |
| 30d | 26.938 | 26.054 | 25.991 | 25.821 | 26.384 | 26.266 | 25.767 | 25.727 | 25.741 | 25.784 |

## Next candle

- candle starting 2026-12-10 20:17 UTC, last close 1470.49
- P(up) 0.5137, return quantiles (bp): {'05': -12.3, '10': -8.779, '25': -4.281, '40': -1.612, '50': 0.251, '60': 2.275, '75': 5.241, '90': 10.038, '95': 12.18}
- changepoint probability 0.1075, regime age 145.1 min
- agent weights: empirical 0.015, ewma 0.158, garch 0.130, har 0.152, bocpd 0.023, hmm 0.084, online_qr 0.183, lgbm 0.256

## Learning log

- 2026-12-08 12:00 UTC: {"garch": {"alpha": 0.101, "beta": 0.8845}, "hmm": {"sd_bp": [8.8, 19.48, 71.19], "stay": [0.962, 0.918, 0.809]}}
- 2026-12-09 00:00 UTC: {"garch": {"alpha": 0.0837, "beta": 0.9074}, "hmm": {"sd_bp": [8.22, 19.22, 73.16], "stay": [0.965, 0.923, 0.824]}, "lgbm": {"challenger_loss": 0.25138, "champion_loss": 0.25141, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47941, "challengers": 3, "chance_loss": 0.61157, "widened": true, "champion_loss": 0.47924, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36622, "challengers": 3, "chance_loss": 0.47934, "widened": true, "champion_loss": 0.36608, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26992, "challengers": 3, "chance_loss": 0.36797, "widened": true, "champion_loss": 0.26983, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20421, "challengers": 3, "chance_loss": 0.27716, "widened": true, "champion_loss": 0.20299, "promoted": false}}
- 2026-12-09 12:00 UTC: {"garch": {"alpha": 0.0895, "beta": 0.8892}, "hmm": {"sd_bp": [7.64, 17.04, 49.02], "stay": [0.962, 0.901, 0.818]}}
- 2026-12-10 00:00 UTC: {"garch": {"alpha": 0.0738, "beta": 0.8835}, "hmm": {"sd_bp": [7.22, 15.19, 47.11], "stay": [0.953, 0.903, 0.516]}, "lgbm": {"challenger_loss": 0.24647, "champion_loss": 0.24653, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48422, "challengers": 3, "chance_loss": 0.61232, "widened": true, "champion_loss": 0.48455, "promoted": true}, "reversal_k5": {"challenger_loss": 0.36734, "challengers": 3, "chance_loss": 0.47205, "widened": true, "champion_loss": 0.36656, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27871, "challengers": 3, "chance_loss": 0.36796, "widened": true, "champion_loss": 0.27779, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19589, "challengers": 3, "chance_loss": 0.25896, "widened": true, "champion_loss": 0.19527, "promoted": false}}
- 2026-12-10 12:00 UTC: {"garch": {"alpha": 0.0812, "beta": 0.874}, "hmm": {"sd_bp": [6.89, 14.49, 44.9], "stay": [0.956, 0.898, 0.529]}}
- HMM volatility states (sd, bp per minute): [6.89, 14.49, 44.9], current probabilities: [0.944, 0.054, 0.001]
- live generator: {'versions': 60, 'latest_effective': '2026-12-10 20:25 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.399, 'l_abs': 0.677, 'l_hi': 0.773, 'l_lo': 0.699, 'b05': 0.766, 'b25': 0.743, 'b75': 0.612, 'b95': 0.74}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.4, 1.5], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.4, 1.4], [1.3, 1.4], [1.3, 1.4], [1.4, 1.5], [1.3, 1.4], [1.4, 1.4], [1.3, 1.4]], 'cone_width': [1.383, 0.778, 0.799, 1.071, 1.13, 437.447, 1.185, 156.118, 1.33, 3.8, 1.751, 2.231, 1.899, 3.449]}
- calibration offsets (in sigma): {'05': 0.018, '10': 0.046, '25': 0.03, '40': -0.006, '50': 0.03, '60': 0.056, '75': 0.06, '90': 0.054, '95': -0.038}
