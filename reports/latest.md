# ETH-USD 60s candle generator - report

- generated: 2026-12-27 15:36 UTC
- last closed candle: 2026-12-27 15:36 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.468 (94) | 0.475 (669) [0.451, 0.500] | 0.494 (2868) [0.481, 0.506] | 0.509 (11116) [0.501, 0.518] | 0.508 (8144) [0.499, 0.518] | 0.548 (62) | 0.500 | flat -0.022 (noise 0.027) |
| colour_clear | 0.548 (742) | 0.532 (5280) [0.523, 0.541] | 0.541 (22972) [0.537, 0.546] | 0.531 (90673) [0.527, 0.535] | 0.544 (66435) [0.540, 0.547] | 0.567 (519) | 0.500 | flat -0.017 (noise 0.010) |
| colour_confident | 0.611 (244) | 0.604 (1026) [0.583, 0.627] | 0.585 (4152) [0.573, 0.597] | 0.584 (12414) [0.577, 0.592] | 0.584 (12414) [0.577, 0.592] | 0.657 (204) | 0.500 | flat +0.002 (noise 0.022) |
| colour_next | 0.533 (1431) | 0.528 (10040) [0.524, 0.532] | 0.530 (42902) [0.527, 0.534] | 0.523 (165859) [0.520, 0.526] | 0.531 (121510) [0.528, 0.533] | 0.542 (932) | 0.500 | flat -0.009 (noise 0.007) |
| colour_path | 0.498 (20034) | 0.500 (140560) [0.498, 0.502] | 0.502 (600551) [0.500, 0.503] | 0.501 (2321949) [0.501, 0.502] | 0.501 (1701063) [0.501, 0.502] | 0.512 (13048) | 0.500 | flat -0.002 (noise 0.003) |
| colour_strong | 0.628 (86) | 0.641 (217) [0.596, 0.697] | 0.616 (1058) [0.596, 0.637] | 0.614 (3278) [0.600, 0.627] | 0.614 (3278) [0.600, 0.627] | 0.708 (106) | 0.500 | flat +0.022 (noise 0.043) |
| reversal_k13_next | 0.271 (48) | 0.335 (331) [0.289, 0.387] | 0.319 (1654) [0.300, 0.340] | 0.318 (7272) [0.309, 0.326] | 0.325 (5167) [0.316, 0.335] | 0.390 (41) | 0.079 | flat -0.012 (noise 0.037) |
| reversal_k13_now | 0.527 (55) | 0.570 (395) [0.524, 0.623] | 0.577 (1559) [0.555, 0.599] | 0.576 (5986) [0.566, 0.587] | 0.575 (4514) [0.563, 0.588] | 0.679 (28) | 0.079 | flat -0.044 (noise 0.037) |
| reversal_k3_next | 0.636 (44) | 0.645 (664) [0.622, 0.671] | 0.628 (2966) [0.615, 0.641] | 0.601 (10580) [0.593, 0.608] | 0.604 (8140) [0.596, 0.613] | 0.600 (40) | 0.297 | flat +0.028 (noise 0.026) |
| reversal_k3_now | 0.935 (77) | 0.937 (475) [0.922, 0.949] | 0.937 (1980) [0.928, 0.946] | 0.935 (6912) [0.931, 0.940] | 0.933 (5149) [0.928, 0.939] | 0.962 (52) | 0.297 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.458 (48) | 0.476 (798) [0.449, 0.517] | 0.484 (2646) [0.469, 0.501] | 0.486 (8976) [0.477, 0.495] | 0.483 (6986) [0.473, 0.494] | 0.487 (39) | 0.190 | flat -0.033 (noise 0.026) |
| reversal_k5_now | 0.811 (53) | 0.835 (407) [0.812, 0.859] | 0.831 (1671) [0.814, 0.847] | 0.821 (6414) [0.812, 0.829] | 0.815 (4803) [0.806, 0.825] | 0.800 (40) | 0.190 | flat -0.019 (noise 0.026) |
| reversal_k8_next | 0.396 (53) | 0.419 (365) [0.396, 0.446] | 0.406 (1982) [0.389, 0.423] | 0.400 (8677) [0.392, 0.409] | 0.402 (6571) [0.393, 0.412] | 0.388 (49) | 0.122 | flat -0.014 (noise 0.034) |
| reversal_k8_now | 0.653 (49) | 0.721 (376) [0.673, 0.777] | 0.717 (1574) [0.697, 0.739] | 0.701 (6142) [0.690, 0.711] | 0.696 (4555) [0.685, 0.708] | 0.773 (44) | 0.123 | flat -0.042 (noise 0.035) |
| overall | 0.502 (21986) | 0.504 (155080) [0.502, 0.506] | 0.506 (662353) [0.505, 0.508] | 0.505 (2559883) [0.504, 0.505] | 0.506 (1876602) [0.505, 0.506] | 0.517 (14375) | - | flat -0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07639, 0.1093] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5302, 'levels': [{'threshold': 0.07639, 'calls_per_day': 151.1, 'win_rate': 0.6139}, {'threshold': 0.1093, 'calls_per_day': 40.0, 'win_rate': 0.6726}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5304}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15189 | 0.373 | 0.532 (14989) | 0.580 (2001) | 0.777 (2588) |
| volatility: normal | 15190 | 0.382 | 0.530 (15128) | 0.607 (1421) | 0.788 (2429) |
| volatility: wild | 15188 | 0.388 | 0.533 (15148) | 0.572 (1125) | 0.770 (2157) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.591 (1610) | 0.784 (2422) |
| session: Europe 08-13 | 9600 | 0.383 | 0.540 (9555) | 0.603 (987) | 0.771 (1557) |
| session: US 13-21 | 15027 | 0.384 | 0.536 (14846) | 0.594 (1388) | 0.777 (2383) |
| session: late 21-24 | 5580 | 0.374 | 0.518 (5564) | 0.528 (562) | 0.781 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.393 | 0.391 | 0.317 | 0.317 | 0.567 | 0.289 | 0.496 | 1.711 |
| 6h | 360 | 0.378 | 0.379 | 0.275 | 0.307 | 0.529 | 0.270 | 0.486 | 1.129 |
| 24h | 1440 | 0.375 | 0.371 | 0.275 | 0.308 | 0.535 | 0.265 | 0.486 | 1.179 |
| 7d | 10080 | 0.376 | 0.372 | 0.281 | 0.315 | 0.529 | 0.262 | 0.490 | 1.251 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.530 | 0.264 | 0.497 | 1.238 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.393 / 0.567 / 0.950; 2: 0.330 / 0.450 / 1.000; 3: 0.376 / 0.533 / 0.983; 4: 0.368 / 0.500 / 1.000; 5: 0.360 / 0.467 / 0.983; 6: 0.376 / 0.633 / 0.983; 7: 0.354 / 0.483 / 1.000; 8: 0.372 / 0.567 / 0.983; 9: 0.353 / 0.517 / 0.983; 10: 0.369 / 0.533 / 1.000; 11: 0.348 / 0.500 / 0.983; 12: 0.358 / 0.467 / 0.967; 13: 0.353 / 0.500 / 0.967; 14: 0.356 / 0.483 / 0.950; 15: 0.340 / 0.533 / 0.950
- 6h: 1: 0.378 / 0.529 / 0.900; 2: 0.358 / 0.513 / 0.936; 3: 0.364 / 0.501 / 0.956; 4: 0.360 / 0.504 / 0.953; 5: 0.347 / 0.462 / 0.928; 6: 0.358 / 0.507 / 0.883; 7: 0.355 / 0.501 / 0.894; 8: 0.361 / 0.526 / 0.858; 9: 0.357 / 0.524 / 0.875; 10: 0.357 / 0.507 / 0.861; 11: 0.357 / 0.493 / 0.853; 12: 0.352 / 0.468 / 0.839; 13: 0.350 / 0.485 / 0.842; 14: 0.349 / 0.482 / 0.817; 15: 0.361 / 0.560 / 0.828
- 24h: 1: 0.375 / 0.535 / 0.887; 2: 0.360 / 0.505 / 0.910; 3: 0.364 / 0.527 / 0.911; 4: 0.359 / 0.506 / 0.907; 5: 0.357 / 0.507 / 0.907; 6: 0.360 / 0.518 / 0.897; 7: 0.358 / 0.510 / 0.894; 8: 0.357 / 0.527 / 0.894; 9: 0.354 / 0.512 / 0.901; 10: 0.353 / 0.499 / 0.897; 11: 0.357 / 0.509 / 0.894; 12: 0.360 / 0.505 / 0.892; 13: 0.352 / 0.493 / 0.892; 14: 0.356 / 0.489 / 0.891; 15: 0.356 / 0.516 / 0.891
- 7d: 1: 0.376 / 0.529 / 0.892; 2: 0.360 / 0.487 / 0.900; 3: 0.365 / 0.512 / 0.900; 4: 0.360 / 0.491 / 0.901; 5: 0.362 / 0.501 / 0.900; 6: 0.364 / 0.509 / 0.900; 7: 0.362 / 0.502 / 0.900; 8: 0.359 / 0.502 / 0.899; 9: 0.359 / 0.500 / 0.900; 10: 0.357 / 0.493 / 0.899; 11: 0.359 / 0.497 / 0.899; 12: 0.360 / 0.503 / 0.899; 13: 0.358 / 0.502 / 0.900; 14: 0.360 / 0.505 / 0.900; 15: 0.359 / 0.502 / 0.900
- 30d: 1: 0.381 / 0.530 / 0.895; 2: 0.367 / 0.496 / 0.900; 3: 0.369 / 0.507 / 0.901; 4: 0.365 / 0.498 / 0.900; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.501 / 0.900; 7: 0.365 / 0.502 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.365 / 0.506 / 0.901; 10: 0.364 / 0.501 / 0.900; 11: 0.364 / 0.504 / 0.900; 12: 0.363 / 0.502 / 0.900; 13: 0.364 / 0.505 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.363 / 0.500 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.184 (body 0.115, range 0.253); 'price stays where it was' would score 0.205; colour right 0.517; typical miss of the close 7.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.142 (body 0.095, range 0.190); 'price stays where it was' would score 0.147; colour right 0.504; typical miss of the close 8.6 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.125 (body 0.082, range 0.169); 'price stays where it was' would score 0.133; colour right 0.514; typical miss of the close 7.6 bp; chain ended on the right side 0.495 of 95 chains; n=1440
- 7d: match 0.124 (body 0.081, range 0.167); 'price stays where it was' would score 0.132; colour right 0.500; typical miss of the close 11.4 bp; chain ended on the right side 0.484 of 670 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.9 bp; chain ended on the right side 0.496 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.192 / 8.3; 3: 0.161 / 10.4; 4: 0.130 / 11.2; 5: 0.118 / 11.8; 6: 0.122 / 13.4; 7: 0.102 / 14.1; 8: 0.098 / 15.9; 9: 0.090 / 16.2; 10: 0.077 / 17.5; 11: 0.078 / 17.7; 12: 0.074 / 18.3; 13: 0.069 / 18.8; 14: 0.063 / 19.2; 15: 0.061 / 19.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 210930, probability skill vs chance 0.2299, widened contest next: False
  - now: threshold 0.8418, hit rate recent 0.9429 / long run 0.9394
    - 6h: 18 calls (73 a day), hit rate 0.944, chance 0.310, naive rule 0.528, lift 3.05x
    - 24h: 73 calls (73 a day), hit rate 0.932, chance 0.311, naive rule 0.531, lift 3.00x
    - 7d: 486 calls (69 a day), hit rate 0.940, chance 0.304, naive rule 0.532, lift 3.10x
    - 30d: 1991 calls (66 a day), hit rate 0.938, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5883, hit rate recent 0.6223 / long run 0.6373
    - 6h: 16 calls (65 a day), hit rate 0.500, chance 0.310, lift 1.61x
    - 24h: 55 calls (55 a day), hit rate 0.582, chance 0.311, lift 1.87x
    - 7d: 614 calls (88 a day), hit rate 0.640, chance 0.304, lift 2.11x
    - 30d: 2940 calls (98 a day), hit rate 0.626, chance 0.303, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 535, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.608; 0.50: 397, 0.663; 0.55: 344, 0.717; 0.60: 296, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.842; 0.75: 144, 0.879; 0.80: 98, 0.916; 0.85: 49, 0.948; 0.90: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 609, 0.440; 0.35: 515, 0.481; 0.40: 423, 0.518; 0.45: 339, 0.552; 0.50: 250, 0.574; 0.55: 128, 0.610; 0.60: 31, 0.635; 0.65: 4, 0.707
- **K=5**: model 1797552000, labels learned 210928, probability skill vs chance 0.2213, widened contest next: False
  - now: threshold 0.701, hit rate recent 0.8167 / long run 0.8322
    - 6h: 15 calls (61 a day), hit rate 0.800, chance 0.183, naive rule 0.416, lift 4.38x
    - 24h: 52 calls (52 a day), hit rate 0.769, chance 0.184, naive rule 0.422, lift 4.19x
    - 7d: 412 calls (59 a day), hit rate 0.828, chance 0.195, naive rule 0.453, lift 4.24x
    - 30d: 1674 calls (56 a day), hit rate 0.830, chance 0.194, naive rule 0.443, lift 4.27x
  - next: threshold 0.4738, hit rate recent 0.4876 / long run 0.4867
    - 6h: 12 calls (49 a day), hit rate 0.417, chance 0.183, lift 2.28x
    - 24h: 58 calls (58 a day), hit rate 0.483, chance 0.184, lift 2.63x
    - 7d: 719 calls (103 a day), hit rate 0.477, chance 0.195, lift 2.44x
    - 30d: 2651 calls (88 a day), hit rate 0.485, chance 0.194, lift 2.50x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 420, 0.439; 0.35: 377, 0.478; 0.40: 312, 0.538; 0.45: 251, 0.598; 0.50: 195, 0.650; 0.55: 146, 0.703; 0.60: 112, 0.745; 0.65: 83, 0.782; 0.70: 54, 0.835; 0.75: 24, 0.866; 0.80: 1, 0.971
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 357, 0.399; 0.35: 269, 0.437; 0.40: 174, 0.472; 0.45: 80, 0.498; 0.50: 21, 0.554; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1798329600, labels learned 210925, probability skill vs chance 0.2068, widened contest next: False
  - now: threshold 0.5763, hit rate recent 0.7259 / long run 0.7225
    - 6h: 16 calls (66 a day), hit rate 0.750, chance 0.124, naive rule 0.393, lift 6.03x
    - 24h: 56 calls (56 a day), hit rate 0.732, chance 0.117, naive rule 0.352, lift 6.23x
    - 7d: 390 calls (56 a day), hit rate 0.715, chance 0.123, naive rule 0.380, lift 5.80x
    - 30d: 1579 calls (53 a day), hit rate 0.722, chance 0.127, naive rule 0.379, lift 5.70x
  - next: threshold 0.3828, hit rate recent 0.3965 / long run 0.4143
    - 6h: 16 calls (66 a day), hit rate 0.438, chance 0.124, lift 3.52x
    - 24h: 69 calls (69 a day), hit rate 0.348, chance 0.117, lift 2.96x
    - 7d: 383 calls (55 a day), hit rate 0.413, chance 0.123, lift 3.35x
    - 30d: 1987 calls (66 a day), hit rate 0.407, chance 0.127, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.418; 0.35: 224, 0.472; 0.40: 166, 0.535; 0.45: 121, 0.591; 0.50: 91, 0.634; 0.55: 68, 0.682; 0.60: 47, 0.733; 0.65: 28, 0.767; 0.70: 11, 0.791; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 178, 0.362; 0.35: 98, 0.393; 0.40: 34, 0.417; 0.45: 8, 0.478; 0.50: 1, 0.500
- **K=13**: model 1798156800, labels learned 210920, probability skill vs chance 0.1845, widened contest next: False
  - now: threshold 0.4778, hit rate recent 0.5906 / long run 0.5804
    - 6h: 10 calls (42 a day), hit rate 0.800, chance 0.078, naive rule 0.378, lift 10.22x
    - 24h: 43 calls (43 a day), hit rate 0.628, chance 0.074, naive rule 0.306, lift 8.48x
    - 7d: 391 calls (56 a day), hit rate 0.568, chance 0.078, naive rule 0.328, lift 7.28x
    - 30d: 1549 calls (52 a day), hit rate 0.580, chance 0.082, naive rule 0.328, lift 7.10x
  - next: threshold 0.2974, hit rate recent 0.3624 / long run 0.3341
    - 6h: 15 calls (63 a day), hit rate 0.467, chance 0.078, lift 5.96x
    - 24h: 61 calls (62 a day), hit rate 0.377, chance 0.074, lift 5.09x
    - 7d: 345 calls (49 a day), hit rate 0.333, chance 0.078, lift 4.28x
    - 30d: 1661 calls (55 a day), hit rate 0.321, chance 0.082, lift 3.94x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.399; 0.35: 113, 0.465; 0.40: 81, 0.515; 0.45: 60, 0.561; 0.50: 42, 0.596; 0.55: 27, 0.635; 0.60: 13, 0.660; 0.65: 3, 0.674; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.317; 0.35: 22, 0.349; 0.40: 5, 0.356; 0.45: 1, 0.345

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.993 | 3.59% | 0.933 | 0.550 | 0.250 | 0.567 | 0.383 |
| 6h | 16.748 | 3.42% | 0.897 | 0.533 | 0.249 | 0.538 | 0.320 |
| 24h | 12.614 | 2.15% | 0.883 | 0.503 | 0.250 | 0.523 | 0.384 |
| 7d | 19.308 | 2.83% | 0.898 | 0.500 | 0.250 | 0.515 | 0.532 |
| 30d | 23.878 | 3.55% | 0.900 | 0.500 | 0.250 | 0.516 | 0.688 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.589 | 16.519 | 16.098 | 15.938 | 16.458 | 16.023 | 16.059 | 15.932 | 15.968 | 15.993 |
| 6h | 17.341 | 17.098 | 16.924 | 16.804 | 17.381 | 16.916 | 16.715 | 16.676 | 16.722 | 16.748 |
| 24h | 12.891 | 12.756 | 12.711 | 12.640 | 12.999 | 13.029 | 12.582 | 12.580 | 12.586 | 12.614 |
| 7d | 19.871 | 19.492 | 19.514 | 19.364 | 19.839 | 19.623 | 19.300 | 19.268 | 19.280 | 19.308 |
| 30d | 24.756 | 24.143 | 24.126 | 23.916 | 24.513 | 24.392 | 23.865 | 23.816 | 23.836 | 23.878 |

## Next candle

- candle starting 2026-12-27 15:36 UTC, last close 1595.83
- P(up) 0.5439, return quantiles (bp): {'05': -8.287, '10': -5.655, '25': -2.455, '40': -0.578, '50': 0.428, '60': 1.317, '75': 3.018, '90': 5.625, '95': 8.133}
- changepoint probability 0.0842, regime age 42.6 min
- agent weights: empirical 0.007, ewma 0.031, garch 0.076, har 0.167, bocpd 0.005, hmm 0.021, online_qr 0.323, lgbm 0.369

## Learning log

- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- 2026-12-27 12:00 UTC: {"garch": {"alpha": 0.0518, "beta": 0.937}, "hmm": {"sd_bp": [4.36, 9.08, 25.24], "stay": [0.962, 0.844, 0.29]}}
- HMM volatility states (sd, bp per minute): [4.36, 9.08, 25.24], current probabilities: [0.962, 0.035, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-27 15:45 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.452, 'l_abs': 0.697, 'l_hi': 0.735, 'l_lo': 0.693, 'b05': 0.753, 'b25': 0.741, 'b75': 0.662, 'b95': 0.745}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6]], 'cone_width': [1.303, 1.506, 1.777, 2.337, 2.892, 3.068, 3.632, 3.423, 3.917, 4.035, 4.574, 4.493, 5.061, 4.943]}
- calibration offsets (in sigma): {'05': -0.0225, '10': 0.025, '25': 0.0475, '40': 0.04, '50': 0.065, '60': 0.04, '75': 0.0225, '90': -0.035, '95': 0.0125}
