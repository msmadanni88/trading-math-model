# ETH-USD 60s candle generator - report

- generated: 2026-12-07 04:20 UTC
- last closed candle: 2026-12-07 04:20 UTC (staleness 0.3 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_clear 0.534 in the last 7 days, -0.027 against the 7 before
- WIN RATE FALLING: colour_next 0.525 in the last 7 days, -0.017 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.479 (96) | 0.498 (672) [0.475, 0.530] | 0.516 (2877) [0.501, 0.531] | 0.513 (9207) [0.504, 0.523] | 0.514 (6235) [0.503, 0.527] | 0.412 (17) | 0.500 | flat -0.007 (noise 0.027) |
| colour_clear | 0.537 (748) | 0.534 (5459) [0.526, 0.543] | 0.546 (23556) [0.540, 0.552] | 0.529 (75410) [0.524, 0.534] | 0.544 (51172) [0.540, 0.548] | 0.547 (159) | 0.500 | down -0.027 (noise 0.009) |
| colour_confident | 0.617 (81) | 0.550 (837) [0.526, 0.573] | 0.562 (4598) [0.551, 0.572] | 0.580 (9585) [0.572, 0.589] | 0.580 (9585) [0.572, 0.589] | 0.417 (12) | 0.500 | flat -0.017 (noise 0.022) |
| colour_next | 0.518 (1435) | 0.525 (10048) [0.520, 0.530] | 0.532 (42977) [0.529, 0.537] | 0.521 (137308) [0.518, 0.524] | 0.531 (92959) [0.528, 0.534] | 0.542 (260) | 0.500 | down -0.017 (noise 0.007) |
| colour_path | 0.500 (20090) | 0.504 (140672) [0.502, 0.506] | 0.502 (601678) [0.501, 0.504] | 0.501 (1922312) [0.501, 0.502] | 0.502 (1301426) [0.501, 0.503] | 0.486 (3640) | 0.500 | flat +0.002 (noise 0.002) |
| colour_strong | 0.800 (15) | 0.632 (201) [0.581, 0.676] | 0.595 (1253) [0.571, 0.619] | 0.613 (2556) [0.596, 0.628] | 0.613 (2556) [0.596, 0.628] | 0.000 (1) | 0.500 | up +0.096 (noise 0.043) |
| reversal_k13_next | 0.250 (64) | 0.292 (452) [0.260, 0.322] | 0.324 (1910) [0.306, 0.342] | 0.317 (6225) [0.307, 0.326] | 0.325 (4120) [0.315, 0.336] | 0.364 (11) | 0.078 | flat -0.049 (noise 0.033) |
| reversal_k13_now | 0.526 (57) | 0.544 (384) [0.500, 0.581] | 0.576 (1564) [0.554, 0.600] | 0.575 (4976) [0.563, 0.587] | 0.572 (3504) [0.557, 0.588] | 0.800 (5) | 0.078 | flat -0.071 (noise 0.042) |
| reversal_k3_next | 0.577 (130) | 0.634 (645) [0.600, 0.672] | 0.613 (2674) [0.598, 0.629] | 0.595 (8518) [0.587, 0.603] | 0.598 (6078) [0.589, 0.609] | 0.630 (27) | 0.295 | flat +0.031 (noise 0.027) |
| reversal_k3_now | 0.929 (85) | 0.933 (449) [0.908, 0.951] | 0.933 (1771) [0.924, 0.942] | 0.935 (5560) [0.930, 0.940] | 0.932 (3797) [0.926, 0.938] | 1.000 (10) | 0.295 | flat -0.005 (noise 0.017) |
| reversal_k5_next | 0.547 (53) | 0.485 (482) [0.451, 0.531] | 0.493 (1866) [0.472, 0.515] | 0.486 (7022) [0.476, 0.497] | 0.483 (5032) [0.471, 0.497] | 0.538 (13) | 0.187 | flat +0.004 (noise 0.032) |
| reversal_k5_now | 0.857 (56) | 0.826 (367) [0.794, 0.856] | 0.798 (1722) [0.780, 0.817] | 0.819 (5245) [0.810, 0.827] | 0.810 (3634) [0.799, 0.821] | 0.800 (5) | 0.188 | flat -0.007 (noise 0.027) |
| reversal_k8_next | 0.365 (63) | 0.388 (477) [0.363, 0.423] | 0.408 (2149) [0.391, 0.427] | 0.399 (7367) [0.390, 0.408] | 0.400 (5261) [0.390, 0.411] | 0.500 (16) | 0.122 | flat -0.021 (noise 0.034) |
| reversal_k8_now | 0.727 (55) | 0.712 (386) [0.679, 0.752] | 0.687 (1688) [0.669, 0.707] | 0.697 (5119) [0.685, 0.708] | 0.689 (3532) [0.676, 0.703] | 0.833 (6) | 0.122 | flat +0.004 (noise 0.035) |
| overall | 0.504 (22184) | 0.507 (155034) [0.505, 0.509] | 0.507 (662876) [0.505, 0.508] | 0.505 (2118859) [0.504, 0.505] | 0.506 (1435578) [0.505, 0.507] | 0.492 (4010) | - | flat +0.000 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.08548, 0.1241] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5247, 'levels': [{'threshold': 0.08548, 'calls_per_day': 141.8, 'win_rate': 0.5502}, {'threshold': 0.1241, 'calls_per_day': 35.0, 'win_rate': 0.6138}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42979, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14967 | 0.369 | 0.533 (14817) | 0.560 (2050) | 0.748 (2500) |
| volatility: normal | 14966 | 0.384 | 0.533 (14922) | 0.565 (1539) | 0.767 (2286) |
| volatility: wild | 14967 | 0.390 | 0.533 (14934) | 0.568 (1117) | 0.754 (2209) |
| session: Asia 00-08 | 15140 | 0.378 | 0.528 (15055) | 0.547 (1706) | 0.760 (2287) |
| session: Europe 08-13 | 9300 | 0.376 | 0.536 (9241) | 0.582 (1056) | 0.777 (1506) |
| session: US 13-21 | 14880 | 0.388 | 0.538 (14820) | 0.597 (1324) | 0.738 (2314) |
| session: late 21-24 | 5580 | 0.378 | 0.531 (5557) | 0.505 (620) | 0.757 (888) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.432 | 0.409 | 0.342 | 0.342 | 0.583 | 0.318 | 0.546 | 1.504 |
| 6h | 360 | 0.404 | 0.396 | 0.313 | 0.371 | 0.533 | 0.294 | 0.515 | 1.153 |
| 24h | 1440 | 0.384 | 0.377 | 0.301 | 0.336 | 0.524 | 0.270 | 0.499 | 1.173 |
| 7d | 10080 | 0.382 | 0.380 | 0.301 | 0.335 | 0.526 | 0.262 | 0.502 | 1.282 |
| 30d | 43200 | 0.381 | 0.374 | 0.294 | 0.327 | 0.533 | 0.268 | 0.493 | 1.226 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.432 / 0.583 / 0.917; 2: 0.365 / 0.433 / 0.933; 3: 0.388 / 0.467 / 0.967; 4: 0.383 / 0.483 / 0.967; 5: 0.400 / 0.550 / 0.983; 6: 0.405 / 0.533 / 1.000; 7: 0.384 / 0.450 / 1.000; 8: 0.382 / 0.467 / 0.983; 9: 0.388 / 0.467 / 1.000; 10: 0.371 / 0.450 / 1.000; 11: 0.364 / 0.433 / 0.983; 12: 0.387 / 0.483 / 1.000; 13: 0.418 / 0.533 / 1.000; 14: 0.418 / 0.567 / 1.000; 15: 0.404 / 0.567 / 1.000
- 6h: 1: 0.404 / 0.533 / 0.892; 2: 0.372 / 0.464 / 0.911; 3: 0.379 / 0.489 / 0.897; 4: 0.370 / 0.472 / 0.878; 5: 0.388 / 0.511 / 0.867; 6: 0.380 / 0.478 / 0.894; 7: 0.383 / 0.500 / 0.903; 8: 0.378 / 0.506 / 0.933; 9: 0.376 / 0.483 / 1.000; 10: 0.372 / 0.486 / 0.872; 11: 0.389 / 0.539 / 0.867; 12: 0.366 / 0.456 / 1.000; 13: 0.377 / 0.503 / 1.000; 14: 0.370 / 0.464 / 1.000; 15: 0.364 / 0.472 / 1.000
- 24h: 1: 0.384 / 0.524 / 0.899; 2: 0.364 / 0.479 / 0.906; 3: 0.371 / 0.508 / 0.940; 4: 0.363 / 0.490 / 0.942; 5: 0.371 / 0.510 / 0.947; 6: 0.362 / 0.487 / 0.905; 7: 0.368 / 0.515 / 0.905; 8: 0.367 / 0.515 / 0.983; 9: 0.370 / 0.510 / 1.000; 10: 0.359 / 0.489 / 0.905; 11: 0.362 / 0.508 / 0.903; 12: 0.364 / 0.498 / 1.000; 13: 0.367 / 0.510 / 1.000; 14: 0.360 / 0.481 / 1.000; 15: 0.361 / 0.486 / 1.000
- 7d: 1: 0.382 / 0.526 / 0.893; 2: 0.371 / 0.502 / 0.900; 3: 0.371 / 0.503 / 0.900; 4: 0.371 / 0.507 / 0.900; 5: 0.371 / 0.500 / 0.900; 6: 0.366 / 0.490 / 0.900; 7: 0.366 / 0.496 / 0.901; 8: 0.366 / 0.501 / 0.901; 9: 0.369 / 0.510 / 0.893; 10: 0.367 / 0.505 / 0.901; 11: 0.368 / 0.509 / 0.901; 12: 0.366 / 0.506 / 0.891; 13: 0.368 / 0.513 / 0.895; 14: 0.368 / 0.510 / 0.896; 15: 0.365 / 0.498 / 0.893
- 30d: 1: 0.381 / 0.533 / 0.898; 2: 0.365 / 0.491 / 0.900; 3: 0.370 / 0.511 / 0.900; 4: 0.365 / 0.498 / 0.900; 5: 0.367 / 0.503 / 0.900; 6: 0.363 / 0.496 / 0.900; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.508 / 0.900; 9: 0.363 / 0.501 / 0.898; 10: 0.364 / 0.506 / 0.900; 11: 0.365 / 0.508 / 0.900; 12: 0.363 / 0.504 / 0.898; 13: 0.363 / 0.502 / 0.899; 14: 0.362 / 0.503 / 0.899; 15: 0.361 / 0.499 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.170 (body 0.124, range 0.216); 'price stays where it was' would score 0.164; colour right 0.533; typical miss of the close 16.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.108 (body 0.074, range 0.142); 'price stays where it was' would score 0.116; colour right 0.522; typical miss of the close 25.7 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.107 (body 0.071, range 0.143); 'price stays where it was' would score 0.114; colour right 0.522; typical miss of the close 23.0 bp; chain ended on the right side 0.510 of 96 chains; n=1440
- 7d: match 0.109 (body 0.068, range 0.149); 'price stays where it was' would score 0.129; colour right 0.511; typical miss of the close 22.0 bp; chain ended on the right side 0.496 of 672 chains; n=10080
- 30d: match 0.124 (body 0.081, range 0.167); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.5 bp; chain ended on the right side 0.514 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.2; 2: 0.203 / 8.2; 3: 0.167 / 10.2; 4: 0.134 / 11.0; 5: 0.118 / 12.1; 6: 0.116 / 13.3; 7: 0.110 / 13.7; 8: 0.101 / 15.2; 9: 0.087 / 16.0; 10: 0.084 / 16.5; 11: 0.083 / 17.0; 12: 0.079 / 17.5; 13: 0.073 / 18.3; 14: 0.068 / 18.4; 15: 0.065 / 18.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796342400, labels learned 181454, probability skill vs chance 0.2438, widened contest next: False
  - now: threshold 0.8183, hit rate recent 0.9472 / long run 0.9353
    - 6h: 17 calls (69 a day), hit rate 0.941, chance 0.255, naive rule 0.424, lift 3.69x
    - 24h: 80 calls (80 a day), hit rate 0.950, chance 0.297, naive rule 0.519, lift 3.20x
    - 7d: 448 calls (64 a day), hit rate 0.933, chance 0.293, naive rule 0.509, lift 3.18x
    - 30d: 1776 calls (59 a day), hit rate 0.933, chance 0.296, naive rule 0.512, lift 3.15x
  - next: threshold 0.5477, hit rate recent 0.6127 / long run 0.623
    - 6h: 37 calls (150 a day), hit rate 0.622, chance 0.255, lift 2.44x
    - 24h: 138 calls (138 a day), hit rate 0.609, chance 0.297, lift 2.05x
    - 7d: 658 calls (94 a day), hit rate 0.632, chance 0.293, lift 2.16x
    - 30d: 2687 calls (90 a day), hit rate 0.613, chance 0.296, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 558, 0.507; 0.35: 530, 0.532; 0.40: 492, 0.566; 0.45: 434, 0.621; 0.50: 380, 0.672; 0.55: 333, 0.718; 0.60: 283, 0.763; 0.65: 235, 0.794; 0.70: 185, 0.828; 0.75: 144, 0.865; 0.80: 96, 0.904; 0.85: 38, 0.948; 0.90: 2, 0.929
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 584, 0.439; 0.35: 489, 0.478; 0.40: 384, 0.520; 0.45: 294, 0.555; 0.50: 195, 0.581; 0.55: 81, 0.609; 0.60: 10, 0.654; 0.65: 1, 0.647
- **K=5**: model 1795824000, labels learned 181452, probability skill vs chance 0.2217, widened contest next: False
  - now: threshold 0.684, hit rate recent 0.8509 / long run 0.8213
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.187, naive rule 0.393, lift 4.28x
    - 24h: 52 calls (52 a day), hit rate 0.885, chance 0.196, naive rule 0.436, lift 4.52x
    - 7d: 362 calls (52 a day), hit rate 0.826, chance 0.187, naive rule 0.417, lift 4.43x
    - 30d: 1722 calls (57 a day), hit rate 0.799, chance 0.190, naive rule 0.423, lift 4.21x
  - next: threshold 0.4533, hit rate recent 0.5273 / long run 0.4909
    - 6h: 16 calls (65 a day), hit rate 0.562, chance 0.187, lift 3.01x
    - 24h: 60 calls (60 a day), hit rate 0.567, chance 0.196, lift 2.89x
    - 7d: 479 calls (68 a day), hit rate 0.482, chance 0.187, lift 2.59x
    - 30d: 1865 calls (62 a day), hit rate 0.494, chance 0.190, lift 2.60x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.429; 0.35: 372, 0.472; 0.40: 302, 0.539; 0.45: 241, 0.601; 0.50: 189, 0.646; 0.55: 148, 0.682; 0.60: 116, 0.728; 0.65: 86, 0.765; 0.70: 55, 0.809; 0.75: 25, 0.840; 0.80: 3, 0.870
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 329, 0.401; 0.35: 248, 0.432; 0.40: 159, 0.461; 0.45: 62, 0.498; 0.50: 10, 0.581; 0.55: 1, 0.542
- **K=8**: model 1796601600, labels learned 181449, probability skill vs chance 0.2028, widened contest next: False
  - now: threshold 0.5927, hit rate recent 0.7377 / long run 0.7037
    - 6h: 10 calls (41 a day), hit rate 0.800, chance 0.129, naive rule 0.340, lift 6.22x
    - 24h: 53 calls (53 a day), hit rate 0.774, chance 0.124, naive rule 0.347, lift 6.25x
    - 7d: 381 calls (54 a day), hit rate 0.717, chance 0.123, naive rule 0.353, lift 5.84x
    - 30d: 1689 calls (56 a day), hit rate 0.689, chance 0.124, naive rule 0.358, lift 5.54x
  - next: threshold 0.3689, hit rate recent 0.3905 / long run 0.4009
    - 6h: 19 calls (78 a day), hit rate 0.526, chance 0.129, lift 4.09x
    - 24h: 67 calls (67 a day), hit rate 0.403, chance 0.124, lift 3.26x
    - 7d: 484 calls (69 a day), hit rate 0.390, chance 0.123, lift 3.18x
    - 30d: 2155 calls (72 a day), hit rate 0.408, chance 0.124, lift 3.29x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 272, 0.416; 0.35: 216, 0.474; 0.40: 166, 0.527; 0.45: 121, 0.575; 0.50: 91, 0.624; 0.55: 69, 0.665; 0.60: 47, 0.714; 0.65: 26, 0.766; 0.70: 9, 0.805; 0.75: 0, 0.769
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.368; 0.35: 91, 0.399; 0.40: 38, 0.434; 0.45: 10, 0.486; 0.50: 2, 0.608; 0.55: 0, 0.333
- **K=13**: model 1796515200, labels learned 181444, probability skill vs chance 0.1821, widened contest next: True
  - now: threshold 0.4811, hit rate recent 0.5515 / long run 0.5705
    - 6h: 8 calls (33 a day), hit rate 0.625, chance 0.091, naive rule 0.330, lift 6.85x
    - 24h: 52 calls (53 a day), hit rate 0.615, chance 0.088, naive rule 0.332, lift 6.96x
    - 7d: 381 calls (55 a day), hit rate 0.546, chance 0.079, naive rule 0.299, lift 6.95x
    - 30d: 1562 calls (52 a day), hit rate 0.577, chance 0.080, naive rule 0.307, lift 7.21x
  - next: threshold 0.302, hit rate recent 0.2786 / long run 0.3139
    - 6h: 13 calls (54 a day), hit rate 0.385, chance 0.091, lift 4.21x
    - 24h: 67 calls (68 a day), hit rate 0.299, chance 0.088, lift 3.38x
    - 7d: 454 calls (65 a day), hit rate 0.297, chance 0.079, lift 3.79x
    - 30d: 1911 calls (64 a day), hit rate 0.324, chance 0.080, lift 4.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 153, 0.410; 0.35: 110, 0.465; 0.40: 76, 0.521; 0.45: 54, 0.575; 0.50: 38, 0.605; 0.55: 23, 0.641; 0.60: 10, 0.648; 0.65: 1, 0.488
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 60, 0.333; 0.35: 18, 0.379; 0.40: 3, 0.412

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 26.890 | -0.09% | 0.917 | 0.617 | 0.247 | 0.567 | 0.075 |
| 6h | 33.809 | 1.33% | 0.894 | 0.467 | 0.250 | 0.517 | 0.463 |
| 24h | 31.897 | 3.36% | 0.900 | 0.498 | 0.250 | 0.513 | 0.444 |
| 7d | 34.564 | 4.67% | 0.899 | 0.500 | 0.250 | 0.516 | 0.736 |
| 30d | 24.467 | 4.71% | 0.900 | 0.500 | 0.250 | 0.511 | 0.723 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 26.865 | 26.990 | 27.073 | 26.922 | 27.784 | 27.877 | 26.772 | 26.510 | 26.723 | 26.890 |
| 6h | 34.266 | 34.171 | 34.111 | 33.797 | 34.998 | 34.576 | 33.789 | 33.673 | 33.733 | 33.809 |
| 24h | 33.005 | 32.154 | 32.288 | 31.933 | 33.009 | 32.799 | 31.857 | 31.771 | 31.838 | 31.897 |
| 7d | 36.258 | 34.963 | 34.896 | 34.600 | 35.348 | 35.511 | 34.535 | 34.485 | 34.498 | 34.564 |
| 30d | 25.675 | 24.725 | 24.664 | 24.522 | 25.032 | 24.946 | 24.446 | 24.409 | 24.425 | 24.467 |

## Next candle

- candle starting 2026-12-07 04:20 UTC, last close 1469.42
- P(up) 0.4778, return quantiles (bp): {'05': -15.508, '10': -12.03, '25': -6.963, '40': -2.884, '50': -0.575, '60': 2.067, '75': 6.579, '90': 13.547, '95': 18.176}
- changepoint probability 0.0668, regime age 66.7 min
- agent weights: empirical 0.023, ewma 0.088, garch 0.075, har 0.200, bocpd 0.008, hmm 0.016, online_qr 0.238, lgbm 0.353

## Learning log

- 2026-12-05 00:00 UTC: {"garch": {"alpha": 0.1091, "beta": 0.8848}, "hmm": {"sd_bp": [5.6, 12.95, 54.4], "stay": [0.982, 0.962, 0.835]}, "lgbm": {"challenger_loss": 0.2591, "champion_loss": 0.25916, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4706, "challengers": 1, "chance_loss": 0.60324, "widened": false, "champion_loss": 0.46813, "promoted": false}, "reversal_k5": {"challenger_loss": 0.36641, "challengers": 1, "chance_loss": 0.47387, "widened": false, "champion_loss": 0.36529, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28408, "challengers": 1, "chance_loss": 0.37812, "widened": false, "champion_loss": 0.28388, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1973, "challengers": 3, "chance_loss": 0.26622, "widened": true, "champion_loss": 0.19701, "promoted": false}}
- 2026-12-05 12:00 UTC: {"garch": {"alpha": 0.1116, "beta": 0.8827}, "hmm": {"sd_bp": [5.66, 14.01, 54.38], "stay": [0.982, 0.966, 0.855]}}
- 2026-12-06 00:00 UTC: {"garch": {"alpha": 0.1077, "beta": 0.8877}, "hmm": {"sd_bp": [5.7, 14.55, 50.8], "stay": [0.983, 0.967, 0.879]}, "lgbm": {"challenger_loss": 0.24909, "champion_loss": 0.24913, "promoted": true}, "reversal_k3": {"challenger_loss": 0.47609, "challengers": 1, "chance_loss": 0.60895, "widened": false, "champion_loss": 0.47196, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37135, "challengers": 1, "chance_loss": 0.47985, "widened": false, "champion_loss": 0.37005, "promoted": false}, "reversal_k8": {"challenger_loss": 0.2792, "challengers": 3, "chance_loss": 0.37238, "widened": true, "champion_loss": 0.27968, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19025, "challengers": 3, "chance_loss": 0.26492, "widened": true, "champion_loss": 0.19143, "promoted": true}}
- 2026-12-06 12:00 UTC: {"garch": {"alpha": 0.0952, "beta": 0.9005}, "hmm": {"sd_bp": [5.75, 14.31, 49.58], "stay": [0.97, 0.968, 0.886]}}
- 2026-12-07 00:00 UTC: {"garch": {"alpha": 0.1129, "beta": 0.8742}, "hmm": {"sd_bp": [7.17, 15.3, 51.57], "stay": [0.955, 0.957, 0.876]}, "lgbm": {"challenger_loss": 0.24183, "champion_loss": 0.24183, "promoted": true}, "reversal_k3": {"challenger_loss": 0.4846, "challengers": 1, "chance_loss": 0.61188, "widened": false, "champion_loss": 0.48168, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3736, "challengers": 1, "chance_loss": 0.48437, "widened": false, "champion_loss": 0.3729, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27803, "challengers": 3, "chance_loss": 0.37001, "widened": true, "champion_loss": 0.2781, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19658, "challengers": 3, "chance_loss": 0.26914, "widened": true, "champion_loss": 0.19644, "promoted": false}}
- HMM volatility states (sd, bp per minute): [7.17, 15.3, 51.57], current probabilities: [0.208, 0.783, 0.009]
- live generator: {'versions': 60, 'latest_effective': '2026-12-07 04:30 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.489, 'l_abs': 0.743, 'l_hi': 0.789, 'l_lo': 0.762, 'b05': 0.775, 'b25': 0.756, 'b75': 0.652, 'b95': 0.771}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [1.49, 1.792, 2.158, 2.417, 2.401, 2.599, 2.897, 15.25, 3.252, 3.557, 24.397, 11.433, 10.757, 18.766]}
- calibration offsets (in sigma): {'05': 0.1295, '10': 0.069, '25': -0.0025, '40': 0.006, '50': 0.005, '60': 0.014, '75': 0.0425, '90': 0.021, '95': 0.0105}
