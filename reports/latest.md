# ETH-USD 60s candle generator - report

- generated: 2026-12-13 23:27 UTC
- last closed candle: 2026-12-13 23:27 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- WIN RATE FALLING: colour_path 0.500 in the last 7 days, -0.004 against the 7 before
- WIN RATE FALLING: overall 0.504 in the last 7 days, -0.004 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.489 (671) [0.466, 0.512] | 0.507 (2877) [0.494, 0.522] | 0.512 (9782) [0.503, 0.522] | 0.512 (6810) [0.501, 0.524] | 0.473 (93) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.548 (775) | 0.544 (5456) [0.535, 0.553] | 0.547 (23564) [0.541, 0.553] | 0.530 (80118) [0.525, 0.534] | 0.544 (55880) [0.541, 0.548] | 0.552 (746) | 0.500 | flat +0.008 (noise 0.010) |
| colour_confident | 0.577 (239) | 0.584 (910) [0.559, 0.611] | 0.566 (4589) [0.555, 0.577] | 0.580 (10414) [0.572, 0.588] | 0.580 (10414) [0.572, 0.588] | 0.674 (144) | 0.500 | flat +0.035 (noise 0.023) |
| colour_next | 0.530 (1435) | 0.527 (10046) [0.519, 0.539] | 0.532 (43051) [0.528, 0.536] | 0.521 (145919) [0.518, 0.524] | 0.531 (101570) [0.528, 0.533] | 0.553 (1396) | 0.500 | flat +0.000 (noise 0.007) |
| colour_path | 0.500 (20090) | 0.500 (140644) [0.499, 0.502] | 0.502 (602714) [0.501, 0.503] | 0.501 (2042866) [0.501, 0.502] | 0.502 (1421980) [0.501, 0.502] | 0.511 (19544) | 0.500 | down -0.004 (noise 0.002) |
| colour_strong | 0.610 (82) | 0.603 (234) [0.577, 0.636] | 0.588 (1251) [0.566, 0.610] | 0.611 (2775) [0.596, 0.625] | 0.611 (2775) [0.596, 0.625] | 0.761 (46) | 0.500 | flat -0.025 (noise 0.045) |
| reversal_k13_next | 0.302 (43) | 0.291 (437) [0.263, 0.321] | 0.316 (1838) [0.298, 0.336] | 0.315 (6598) [0.307, 0.324] | 0.323 (4493) [0.313, 0.334] | 0.355 (31) | 0.078 | flat -0.023 (noise 0.031) |
| reversal_k13_now | 0.643 (56) | 0.567 (346) [0.518, 0.611] | 0.577 (1565) [0.552, 0.602] | 0.575 (5265) [0.563, 0.586] | 0.572 (3793) [0.558, 0.586] | 0.636 (55) | 0.078 | flat +0.002 (noise 0.041) |
| reversal_k3_next | 0.615 (65) | 0.601 (805) [0.580, 0.622] | 0.612 (3032) [0.597, 0.626] | 0.596 (9193) [0.588, 0.603] | 0.599 (6753) [0.590, 0.609] | 0.596 (99) | 0.295 | flat -0.043 (noise 0.026) |
| reversal_k3_now | 0.951 (81) | 0.930 (554) [0.913, 0.945] | 0.935 (1883) [0.926, 0.944] | 0.935 (6029) [0.930, 0.940] | 0.932 (4266) [0.926, 0.938] | 0.952 (62) | 0.295 | flat -0.013 (noise 0.018) |
| reversal_k5_next | 0.479 (71) | 0.464 (500) [0.431, 0.502] | 0.483 (1938) [0.463, 0.505] | 0.484 (7469) [0.474, 0.494] | 0.481 (5479) [0.469, 0.494] | 0.519 (77) | 0.187 | flat -0.014 (noise 0.031) |
| reversal_k5_now | 0.886 (70) | 0.809 (441) [0.768, 0.847] | 0.809 (1768) [0.792, 0.826] | 0.817 (5630) [0.809, 0.826] | 0.809 (4019) [0.799, 0.820] | 0.841 (63) | 0.188 | flat -0.018 (noise 0.030) |
| reversal_k8_next | 0.379 (66) | 0.375 (528) [0.340, 0.411] | 0.399 (2194) [0.380, 0.418] | 0.398 (7832) [0.388, 0.406] | 0.398 (5726) [0.388, 0.409] | 0.406 (64) | 0.122 | flat -0.024 (noise 0.031) |
| reversal_k8_now | 0.714 (63) | 0.687 (374) [0.659, 0.712] | 0.688 (1698) [0.668, 0.707] | 0.696 (5438) [0.684, 0.706] | 0.688 (3851) [0.676, 0.701] | 0.724 (58) | 0.122 | flat -0.033 (noise 0.033) |
| overall | 0.505 (22136) | 0.504 (155346) [0.504, 0.505] | 0.506 (664558) [0.505, 0.507] | 0.505 (2252021) [0.504, 0.505] | 0.506 (1568740) [0.505, 0.506] | 0.516 (21542) | - | down -0.004 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07794, 0.1123] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5307, 'levels': [{'threshold': 0.07794, 'calls_per_day': 145.0, 'win_rate': 0.6016}, {'threshold': 0.1123, 'calls_per_day': 37.0, 'win_rate': 0.6154}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43044, 'rate': 0.533}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15349 | 0.377 | 0.531 (15265) | 0.568 (2036) | 0.762 (2624) |
| volatility: normal | 15349 | 0.385 | 0.536 (15301) | 0.581 (1578) | 0.766 (2425) |
| volatility: wild | 15349 | 0.391 | 0.532 (15316) | 0.556 (1194) | 0.756 (2311) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15307) | 0.559 (1664) | 0.769 (2364) |
| session: Europe 08-13 | 9600 | 0.381 | 0.536 (9559) | 0.590 (1038) | 0.765 (1547) |
| session: US 13-21 | 15360 | 0.391 | 0.537 (15311) | 0.587 (1446) | 0.745 (2523) |
| session: late 21-24 | 5727 | 0.378 | 0.528 (5705) | 0.523 (660) | 0.780 (926) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.398 | 0.395 | 0.273 | 0.273 | 0.567 | 0.283 | 0.513 | 1.329 |
| 6h | 360 | 0.373 | 0.363 | 0.271 | 0.309 | 0.545 | 0.257 | 0.489 | 1.292 |
| 24h | 1440 | 0.381 | 0.370 | 0.281 | 0.315 | 0.551 | 0.270 | 0.492 | 1.301 |
| 7d | 10080 | 0.386 | 0.382 | 0.298 | 0.337 | 0.532 | 0.265 | 0.508 | 1.264 |
| 30d | 43200 | 0.385 | 0.378 | 0.297 | 0.333 | 0.533 | 0.267 | 0.502 | 1.213 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.398 / 0.567 / 0.900; 2: 0.379 / 0.533 / 1.000; 3: 0.374 / 0.500 / 0.783; 4: 0.376 / 0.467 / 0.967; 5: 0.353 / 0.433 / 0.633; 6: 0.379 / 0.517 / 0.750; 7: 0.401 / 0.617 / 0.983; 8: 0.367 / 0.517 / 0.983; 9: 0.347 / 0.417 / 1.000; 10: 0.395 / 0.550 / 0.950; 11: 0.415 / 0.583 / 1.000; 12: 0.372 / 0.517 / 0.717; 13: 0.373 / 0.483 / 0.917; 14: 0.362 / 0.450 / 0.867; 15: 0.367 / 0.433 / 1.000
- 6h: 1: 0.373 / 0.545 / 0.906; 2: 0.367 / 0.539 / 1.000; 3: 0.357 / 0.500 / 0.803; 4: 0.365 / 0.508 / 0.964; 5: 0.358 / 0.486 / 0.689; 6: 0.359 / 0.497 / 0.769; 7: 0.368 / 0.517 / 0.983; 8: 0.358 / 0.511 / 0.969; 9: 0.360 / 0.503 / 1.000; 10: 0.365 / 0.511 / 0.956; 11: 0.366 / 0.500 / 1.000; 12: 0.360 / 0.531 / 0.822; 13: 0.357 / 0.472 / 0.928; 14: 0.354 / 0.480 / 0.886; 15: 0.364 / 0.492 / 1.000
- 24h: 1: 0.381 / 0.551 / 0.909; 2: 0.369 / 0.536 / 1.000; 3: 0.367 / 0.512 / 0.872; 4: 0.366 / 0.523 / 0.972; 5: 0.365 / 0.503 / 0.801; 6: 0.367 / 0.511 / 0.855; 7: 0.360 / 0.502 / 0.941; 8: 0.362 / 0.519 / 0.978; 9: 0.360 / 0.505 / 0.862; 10: 0.363 / 0.515 / 0.964; 11: 0.364 / 0.522 / 0.941; 12: 0.356 / 0.495 / 0.872; 13: 0.359 / 0.493 / 0.914; 14: 0.354 / 0.486 / 0.915; 15: 0.361 / 0.515 / 1.000
- 7d: 1: 0.386 / 0.532 / 0.898; 2: 0.373 / 0.499 / 0.899; 3: 0.374 / 0.505 / 0.894; 4: 0.371 / 0.499 / 0.904; 5: 0.373 / 0.502 / 0.884; 6: 0.373 / 0.505 / 0.892; 7: 0.372 / 0.505 / 0.906; 8: 0.370 / 0.498 / 0.905; 9: 0.370 / 0.506 / 0.901; 10: 0.370 / 0.501 / 0.903; 11: 0.373 / 0.510 / 0.905; 12: 0.368 / 0.493 / 0.906; 13: 0.369 / 0.499 / 0.910; 14: 0.368 / 0.496 / 0.907; 15: 0.371 / 0.508 / 0.909
- 30d: 1: 0.385 / 0.533 / 0.898; 2: 0.370 / 0.494 / 0.899; 3: 0.373 / 0.509 / 0.898; 4: 0.369 / 0.499 / 0.901; 5: 0.371 / 0.504 / 0.896; 6: 0.368 / 0.499 / 0.898; 7: 0.369 / 0.505 / 0.901; 8: 0.369 / 0.506 / 0.901; 9: 0.367 / 0.502 / 0.898; 10: 0.368 / 0.506 / 0.901; 11: 0.368 / 0.507 / 0.901; 12: 0.367 / 0.502 / 0.899; 13: 0.366 / 0.502 / 0.901; 14: 0.366 / 0.502 / 0.900; 15: 0.366 / 0.501 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.143 (body 0.096, range 0.190); 'price stays where it was' would score 0.077; colour right 0.417; typical miss of the close 8.8 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.121 (body 0.077, range 0.166); 'price stays where it was' would score 0.111; colour right 0.453; typical miss of the close 8.4 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.124 (body 0.084, range 0.165); 'price stays where it was' would score 0.137; colour right 0.493; typical miss of the close 9.4 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.126 (body 0.081, range 0.170); 'price stays where it was' would score 0.141; colour right 0.502; typical miss of the close 13.1 bp; chain ended on the right side 0.489 of 671 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.137; colour right 0.503; typical miss of the close 14.5 bp; chain ended on the right side 0.506 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.8; 2: 0.201 / 8.8; 3: 0.165 / 11.2; 4: 0.133 / 11.8; 5: 0.122 / 12.5; 6: 0.122 / 14.4; 7: 0.113 / 14.7; 8: 0.101 / 16.7; 9: 0.089 / 17.3; 10: 0.082 / 18.3; 11: 0.082 / 18.5; 12: 0.080 / 19.1; 13: 0.074 / 19.1; 14: 0.072 / 20.0; 15: 0.065 / 20.7

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 191241, probability skill vs chance 0.2381, widened contest next: False
  - now: threshold 0.8436, hit rate recent 0.9529 / long run 0.936
    - 6h: 21 calls (85 a day), hit rate 0.952, chance 0.306, naive rule 0.563, lift 3.12x
    - 24h: 62 calls (62 a day), hit rate 0.952, chance 0.307, naive rule 0.547, lift 3.10x
    - 7d: 533 calls (76 a day), hit rate 0.932, chance 0.302, naive rule 0.517, lift 3.09x
    - 30d: 1889 calls (63 a day), hit rate 0.935, chance 0.299, naive rule 0.517, lift 3.13x
  - next: threshold 0.5647, hit rate recent 0.6339 / long run 0.6097
    - 6h: 24 calls (97 a day), hit rate 0.625, chance 0.306, lift 2.04x
    - 24h: 99 calls (99 a day), hit rate 0.596, chance 0.307, lift 1.94x
    - 7d: 776 calls (111 a day), hit rate 0.603, chance 0.302, lift 2.00x
    - 30d: 3090 calls (103 a day), hit rate 0.610, chance 0.299, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 532, 0.536; 0.40: 500, 0.562; 0.45: 448, 0.611; 0.50: 392, 0.665; 0.55: 342, 0.715; 0.60: 293, 0.763; 0.65: 241, 0.796; 0.70: 190, 0.830; 0.75: 145, 0.869; 0.80: 98, 0.907; 0.85: 40, 0.953; 0.90: 1, 0.892
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 589, 0.440; 0.35: 494, 0.480; 0.40: 393, 0.521; 0.45: 307, 0.554; 0.50: 214, 0.580; 0.55: 95, 0.605; 0.60: 18, 0.620; 0.65: 2, 0.719
- **K=5**: model 1797033600, labels learned 191239, probability skill vs chance 0.2206, widened contest next: False
  - now: threshold 0.7002, hit rate recent 0.8573 / long run 0.8199
    - 6h: 18 calls (73 a day), hit rate 0.944, chance 0.222, naive rule 0.517, lift 4.25x
    - 24h: 63 calls (63 a day), hit rate 0.841, chance 0.202, naive rule 0.486, lift 4.17x
    - 7d: 449 calls (64 a day), hit rate 0.808, chance 0.190, naive rule 0.427, lift 4.26x
    - 30d: 1762 calls (59 a day), hit rate 0.814, chance 0.191, naive rule 0.429, lift 4.27x
  - next: threshold 0.4426, hit rate recent 0.5276 / long run 0.4763
    - 6h: 18 calls (73 a day), hit rate 0.611, chance 0.222, lift 2.75x
    - 24h: 81 calls (81 a day), hit rate 0.519, chance 0.202, lift 2.57x
    - 7d: 524 calls (75 a day), hit rate 0.464, chance 0.190, lift 2.44x
    - 30d: 1940 calls (65 a day), hit rate 0.484, chance 0.191, lift 2.53x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.432; 0.35: 377, 0.472; 0.40: 307, 0.537; 0.45: 246, 0.599; 0.50: 191, 0.649; 0.55: 148, 0.690; 0.60: 116, 0.731; 0.65: 89, 0.771; 0.70: 57, 0.821; 0.75: 24, 0.855; 0.80: 2, 0.900
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 334, 0.402; 0.35: 251, 0.431; 0.40: 160, 0.462; 0.45: 65, 0.490; 0.50: 14, 0.541; 0.55: 2, 0.478
- **K=8**: model 1796601600, labels learned 191236, probability skill vs chance 0.206, widened contest next: False
  - now: threshold 0.593, hit rate recent 0.7348 / long run 0.6971
    - 6h: 16 calls (66 a day), hit rate 0.812, chance 0.130, naive rule 0.426, lift 6.25x
    - 24h: 58 calls (58 a day), hit rate 0.724, chance 0.121, naive rule 0.400, lift 5.97x
    - 7d: 378 calls (54 a day), hit rate 0.688, chance 0.122, naive rule 0.359, lift 5.63x
    - 30d: 1694 calls (56 a day), hit rate 0.692, chance 0.124, naive rule 0.363, lift 5.58x
  - next: threshold 0.3598, hit rate recent 0.3963 / long run 0.3866
    - 6h: 18 calls (74 a day), hit rate 0.444, chance 0.130, lift 3.42x
    - 24h: 67 calls (67 a day), hit rate 0.388, chance 0.121, lift 3.20x
    - 7d: 529 calls (76 a day), hit rate 0.380, chance 0.122, lift 3.11x
    - 30d: 2203 calls (73 a day), hit rate 0.400, chance 0.124, lift 3.23x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.411; 0.35: 224, 0.467; 0.40: 170, 0.527; 0.45: 123, 0.579; 0.50: 92, 0.625; 0.55: 71, 0.664; 0.60: 49, 0.713; 0.65: 28, 0.759; 0.70: 11, 0.772; 0.75: 0, 0.643
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 166, 0.364; 0.35: 94, 0.397; 0.40: 39, 0.419; 0.45: 11, 0.498; 0.50: 2, 0.576; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 191231, probability skill vs chance 0.1936, widened contest next: False
  - now: threshold 0.482, hit rate recent 0.6404 / long run 0.5801
    - 6h: 14 calls (58 a day), hit rate 0.714, chance 0.101, naive rule 0.472, lift 7.04x
    - 24h: 55 calls (56 a day), hit rate 0.636, chance 0.077, naive rule 0.353, lift 8.24x
    - 7d: 344 calls (49 a day), hit rate 0.584, chance 0.079, naive rule 0.304, lift 7.43x
    - 30d: 1562 calls (52 a day), hit rate 0.581, chance 0.080, naive rule 0.310, lift 7.27x
  - next: threshold 0.3217, hit rate recent 0.3359 / long run 0.3095
    - 6h: 9 calls (38 a day), hit rate 0.556, chance 0.101, lift 5.48x
    - 24h: 31 calls (31 a day), hit rate 0.355, chance 0.077, lift 4.60x
    - 7d: 404 calls (58 a day), hit rate 0.302, chance 0.079, lift 3.84x
    - 30d: 1817 calls (61 a day), hit rate 0.318, chance 0.080, lift 3.98x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.402; 0.35: 115, 0.461; 0.40: 80, 0.520; 0.45: 57, 0.566; 0.50: 40, 0.599; 0.55: 25, 0.636; 0.60: 10, 0.641; 0.65: 2, 0.551
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.319; 0.35: 21, 0.371; 0.40: 4, 0.385; 0.45: 0, 0.357

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 18.570 | 4.16% | 0.883 | 0.500 | 0.247 | 0.517 | 0.480 |
| 6h | 13.181 | 1.88% | 0.900 | 0.517 | 0.249 | 0.508 | 0.431 |
| 24h | 13.885 | 2.30% | 0.897 | 0.498 | 0.249 | 0.522 | 0.425 |
| 7d | 21.664 | 2.60% | 0.900 | 0.499 | 0.250 | 0.520 | 0.603 |
| 30d | 25.404 | 4.17% | 0.900 | 0.500 | 0.250 | 0.512 | 0.711 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 19.377 | 19.260 | 19.106 | 18.744 | 20.152 | 18.982 | 18.363 | 18.435 | 18.521 | 18.570 |
| 6h | 13.433 | 13.361 | 13.343 | 13.279 | 13.782 | 13.586 | 13.112 | 13.124 | 13.154 | 13.181 |
| 24h | 14.211 | 14.182 | 14.089 | 13.925 | 14.443 | 14.265 | 13.857 | 13.837 | 13.859 | 13.885 |
| 7d | 22.242 | 21.863 | 21.861 | 21.694 | 22.206 | 22.170 | 21.654 | 21.611 | 21.627 | 21.664 |
| 30d | 26.510 | 25.667 | 25.611 | 25.435 | 26.006 | 25.909 | 25.386 | 25.347 | 25.361 | 25.404 |

## Next candle

- candle starting 2026-12-13 23:27 UTC, last close 1473.34
- P(up) 0.4863, return quantiles (bp): {'05': -9.322, '10': -6.407, '25': -3.555, '40': -1.441, '50': -0.207, '60': 1.34, '75': 3.859, '90': 7.186, '95': 9.934}
- changepoint probability 0.185, regime age 18.1 min
- agent weights: empirical 0.014, ewma 0.032, garch 0.040, har 0.139, bocpd 0.004, hmm 0.010, online_qr 0.374, lgbm 0.388

## Learning log

- 2026-12-11 12:00 UTC: {"garch": {"alpha": 0.0804, "beta": 0.8737}, "hmm": {"sd_bp": [6.71, 13.34, 36.71], "stay": [0.961, 0.891, 0.664]}}
- 2026-12-12 00:00 UTC: {"garch": {"alpha": 0.0853, "beta": 0.8708}, "hmm": {"sd_bp": [6.5, 12.79, 35.95], "stay": [0.966, 0.894, 0.679]}, "lgbm": {"challenger_loss": 0.25136, "champion_loss": 0.25135, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48706, "challengers": 1, "chance_loss": 0.60819, "widened": false, "champion_loss": 0.48382, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37204, "challengers": 3, "chance_loss": 0.47932, "widened": true, "champion_loss": 0.37226, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2778, "challengers": 1, "chance_loss": 0.371, "widened": false, "champion_loss": 0.27568, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19793, "challengers": 1, "chance_loss": 0.27164, "widened": false, "champion_loss": 0.19636, "promoted": false}}
- 2026-12-12 12:00 UTC: {"garch": {"alpha": 0.0863, "beta": 0.8842}, "hmm": {"sd_bp": [5.81, 11.93, 34.33], "stay": [0.963, 0.903, 0.688]}}
- 2026-12-13 00:00 UTC: {"garch": {"alpha": 0.0847, "beta": 0.8968}, "hmm": {"sd_bp": [4.93, 10.43, 32.08], "stay": [0.96, 0.92, 0.722]}, "lgbm": {"challenger_loss": 0.25014, "champion_loss": 0.25015, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48939, "challengers": 1, "chance_loss": 0.61268, "widened": false, "champion_loss": 0.48578, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38019, "challengers": 1, "chance_loss": 0.48776, "widened": false, "champion_loss": 0.37767, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28587, "challengers": 1, "chance_loss": 0.37372, "widened": false, "champion_loss": 0.28469, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20915, "challengers": 1, "chance_loss": 0.28395, "widened": false, "champion_loss": 0.20869, "promoted": false}}
- 2026-12-13 12:00 UTC: {"garch": {"alpha": 0.0741, "beta": 0.9}, "hmm": {"sd_bp": [4.26, 9.16, 26.79], "stay": [0.963, 0.941, 0.81]}}
- HMM volatility states (sd, bp per minute): [4.26, 9.16, 26.79], current probabilities: [0.855, 0.143, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-13 23:35 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.504, 'l_abs': 0.685, 'l_hi': 0.706, 'l_lo': 0.632, 'b05': 0.708, 'b25': 0.775, 'b75': 0.608, 'b95': 0.754}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.4, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [2.374, 7.458, 0.956, 55.076, 15.516, 1.042, 1.139, 23.822, 1.561, 1.191, 12.188, 2.618, 5.163, 5.249]}
- calibration offsets (in sigma): {'05': 0.023, '10': 0.086, '25': 0.005, '40': -0.016, '50': -0.02, '60': -0.004, '75': 0.015, '90': -0.046, '95': -0.043}
