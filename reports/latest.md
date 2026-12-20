# ETH-USD 60s candle generator - report

- generated: 2026-12-20 22:53 UTC
- last closed candle: 2026-12-20 22:53 UTC (staleness 0.6 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- none: on track

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.494 (89) | 0.498 (665) [0.486, 0.510] | 0.501 (2870) [0.488, 0.513] | 0.511 (10447) [0.503, 0.520] | 0.511 (7475) [0.501, 0.522] | 0.467 (90) | 0.500 | flat +0.009 (noise 0.027) |
| colour_clear | 0.557 (614) | 0.549 (5275) [0.544, 0.554] | 0.548 (23166) [0.542, 0.553] | 0.531 (85393) [0.527, 0.535] | 0.545 (61155) [0.541, 0.548] | 0.524 (674) | 0.500 | flat +0.005 (noise 0.010) |
| colour_confident | 0.610 (146) | 0.603 (974) [0.581, 0.628] | 0.576 (4478) [0.566, 0.587] | 0.582 (11388) [0.575, 0.590] | 0.582 (11388) [0.575, 0.590] | 0.692 (65) | 0.500 | flat +0.019 (noise 0.023) |
| colour_next | 0.538 (1302) | 0.537 (9900) [0.532, 0.542] | 0.533 (42905) [0.529, 0.537] | 0.522 (155819) [0.519, 0.525] | 0.531 (111470) [0.529, 0.534] | 0.525 (1372) | 0.500 | flat +0.010 (noise 0.007) |
| colour_path | 0.504 (18151) | 0.502 (138523) [0.498, 0.506] | 0.502 (600593) [0.501, 0.503] | 0.501 (2181389) [0.501, 0.502] | 0.502 (1560503) [0.501, 0.502] | 0.507 (19208) | 0.500 | flat +0.001 (noise 0.003) |
| colour_strong | 0.627 (59) | 0.619 (286) [0.574, 0.667] | 0.591 (1248) [0.568, 0.614] | 0.612 (3061) [0.597, 0.625] | 0.612 (3061) [0.597, 0.625] | 1.000 (4) | 0.500 | flat +0.016 (noise 0.043) |
| reversal_k13_next | 0.356 (45) | 0.347 (343) [0.310, 0.387] | 0.327 (1694) [0.307, 0.347] | 0.317 (6941) [0.308, 0.325] | 0.324 (4836) [0.315, 0.335] | 0.441 (34) | 0.079 | flat +0.056 (noise 0.034) |
| reversal_k13_now | 0.628 (43) | 0.614 (326) [0.589, 0.643] | 0.589 (1507) [0.565, 0.612] | 0.577 (5591) [0.566, 0.588] | 0.575 (4119) [0.562, 0.589] | 0.729 (48) | 0.079 | flat +0.047 (noise 0.038) |
| reversal_k3_next | 0.688 (96) | 0.617 (723) [0.592, 0.643] | 0.615 (3348) [0.602, 0.629] | 0.598 (9916) [0.590, 0.605] | 0.601 (7476) [0.592, 0.610] | 0.655 (113) | 0.296 | flat +0.016 (noise 0.025) |
| reversal_k3_now | 0.977 (44) | 0.944 (408) [0.922, 0.965] | 0.936 (1916) [0.927, 0.945] | 0.935 (6437) [0.930, 0.940] | 0.933 (4674) [0.927, 0.939] | 0.930 (57) | 0.296 | flat +0.014 (noise 0.016) |
| reversal_k5_next | 0.540 (100) | 0.509 (709) [0.484, 0.533] | 0.493 (2222) [0.474, 0.511] | 0.486 (8178) [0.477, 0.496] | 0.484 (6188) [0.473, 0.495] | 0.500 (176) | 0.189 | flat +0.045 (noise 0.029) |
| reversal_k5_now | 0.881 (59) | 0.854 (377) [0.817, 0.891] | 0.828 (1704) [0.811, 0.845] | 0.820 (6007) [0.811, 0.829] | 0.813 (4396) [0.803, 0.823] | 0.873 (55) | 0.189 | flat +0.045 (noise 0.032) |
| reversal_k8_next | 0.477 (44) | 0.433 (480) [0.410, 0.463] | 0.408 (2163) [0.389, 0.427] | 0.400 (8312) [0.391, 0.408] | 0.401 (6206) [0.391, 0.411] | 0.463 (41) | 0.122 | flat +0.058 (noise 0.031) |
| reversal_k8_now | 0.829 (41) | 0.762 (328) [0.736, 0.790] | 0.711 (1607) [0.692, 0.730] | 0.699 (5766) [0.688, 0.710] | 0.694 (4179) [0.682, 0.706] | 0.891 (46) | 0.123 | up +0.075 (noise 0.034) |
| overall | 0.510 (20014) | 0.507 (152782) [0.503, 0.511] | 0.507 (662529) [0.505, 0.508] | 0.505 (2404803) [0.504, 0.506] | 0.506 (1721522) [0.505, 0.507] | 0.512 (21240) | - | flat +0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07575, 0.1155] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5343, 'levels': [{'threshold': 0.07575, 'calls_per_day': 140.7, 'win_rate': 0.5968}, {'threshold': 0.1155, 'calls_per_day': 35.4, 'win_rate': 0.5913}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42904, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15335 | 0.375 | 0.532 (15135) | 0.574 (2033) | 0.779 (2639) |
| volatility: normal | 15335 | 0.384 | 0.531 (15282) | 0.587 (1510) | 0.775 (2383) |
| volatility: wild | 15334 | 0.390 | 0.535 (15296) | 0.574 (1151) | 0.778 (2187) |
| session: Asia 00-08 | 15360 | 0.382 | 0.528 (15299) | 0.572 (1618) | 0.789 (2351) |
| session: Europe 08-13 | 9600 | 0.385 | 0.541 (9565) | 0.596 (1059) | 0.780 (1543) |
| session: US 13-21 | 15351 | 0.386 | 0.536 (15177) | 0.593 (1437) | 0.757 (2446) |
| session: late 21-24 | 5693 | 0.376 | 0.525 (5672) | 0.524 (580) | 0.800 (869) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.382 | 0.382 | 0.311 | 0.311 | 0.567 | 0.294 | 0.469 | 1.192 |
| 6h | 360 | 0.374 | 0.374 | 0.274 | 0.319 | 0.517 | 0.255 | 0.492 | 1.116 |
| 24h | 1440 | 0.373 | 0.369 | 0.269 | 0.310 | 0.523 | 0.263 | 0.482 | 1.077 |
| 7d | 10080 | 0.380 | 0.375 | 0.304 | 0.339 | 0.534 | 0.265 | 0.495 | 1.254 |
| 30d | 43200 | 0.383 | 0.377 | 0.297 | 0.332 | 0.533 | 0.265 | 0.500 | 1.230 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.382 / 0.567 / 0.917; 2: 0.334 / 0.417 / 0.833; 3: 0.358 / 0.467 / 0.783; 4: 0.340 / 0.483 / 0.800; 5: 0.361 / 0.550 / 0.767; 6: 0.368 / 0.467 / 0.750; 7: 0.350 / 0.483 / 0.767; 8: 0.344 / 0.483 / 0.783; 9: 0.373 / 0.567 / 0.783; 10: 0.355 / 0.500 / 0.750; 11: 0.375 / 0.567 / 0.767; 12: 0.361 / 0.583 / 0.767; 13: 0.321 / 0.433 / 0.783; 14: 0.343 / 0.533 / 0.800; 15: 0.331 / 0.433 / 0.783
- 6h: 1: 0.374 / 0.517 / 0.911; 2: 0.356 / 0.472 / 0.864; 3: 0.372 / 0.528 / 0.858; 4: 0.355 / 0.481 / 0.861; 5: 0.359 / 0.489 / 0.858; 6: 0.362 / 0.447 / 0.861; 7: 0.371 / 0.533 / 0.858; 8: 0.361 / 0.494 / 0.847; 9: 0.371 / 0.539 / 0.847; 10: 0.355 / 0.492 / 0.831; 11: 0.360 / 0.528 / 0.828; 12: 0.361 / 0.519 / 0.833; 13: 0.364 / 0.531 / 0.847; 14: 0.362 / 0.528 / 0.872; 15: 0.358 / 0.472 / 0.850
- 24h: 1: 0.373 / 0.523 / 0.901; 2: 0.352 / 0.477 / 0.915; 3: 0.365 / 0.516 / 0.916; 4: 0.354 / 0.483 / 0.912; 5: 0.362 / 0.511 / 0.912; 6: 0.357 / 0.486 / 0.956; 7: 0.357 / 0.516 / 0.912; 8: 0.361 / 0.512 / 0.911; 9: 0.363 / 0.532 / 0.949; 10: 0.358 / 0.514 / 0.907; 11: 0.360 / 0.507 / 0.901; 12: 0.358 / 0.514 / 0.901; 13: 0.360 / 0.514 / 0.899; 14: 0.358 / 0.511 / 0.901; 15: 0.355 / 0.497 / 0.899
- 7d: 1: 0.380 / 0.534 / 0.896; 2: 0.367 / 0.503 / 0.902; 3: 0.366 / 0.496 / 0.906; 4: 0.364 / 0.496 / 0.895; 5: 0.366 / 0.501 / 0.914; 6: 0.365 / 0.495 / 0.908; 7: 0.364 / 0.502 / 0.895; 8: 0.365 / 0.507 / 0.895; 9: 0.365 / 0.507 / 0.909; 10: 0.365 / 0.505 / 0.895; 11: 0.362 / 0.500 / 0.893; 12: 0.365 / 0.509 / 0.904; 13: 0.365 / 0.507 / 0.896; 14: 0.362 / 0.496 / 0.900; 15: 0.363 / 0.494 / 0.899
- 30d: 1: 0.383 / 0.533 / 0.897; 2: 0.368 / 0.495 / 0.900; 3: 0.370 / 0.505 / 0.901; 4: 0.367 / 0.499 / 0.900; 5: 0.369 / 0.502 / 0.900; 6: 0.366 / 0.497 / 0.900; 7: 0.366 / 0.504 / 0.900; 8: 0.366 / 0.505 / 0.900; 9: 0.366 / 0.505 / 0.900; 10: 0.366 / 0.505 / 0.900; 11: 0.366 / 0.506 / 0.899; 12: 0.365 / 0.503 / 0.899; 13: 0.364 / 0.503 / 0.899; 14: 0.363 / 0.500 / 0.899; 15: 0.364 / 0.500 / 0.899

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.088 (body 0.048, range 0.129); 'price stays where it was' would score 0.084; colour right 0.433; typical miss of the close 15.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.124 (body 0.076, range 0.173); 'price stays where it was' would score 0.133; colour right 0.489; typical miss of the close 11.0 bp; chain ended on the right side 0.500 of 24 chains; n=360
- 24h: match 0.111 (body 0.073, range 0.149); 'price stays where it was' would score 0.129; colour right 0.500; typical miss of the close 12.3 bp; chain ended on the right side 0.474 of 95 chains; n=1440
- 7d: match 0.120 (body 0.077, range 0.163); 'price stays where it was' would score 0.130; colour right 0.502; typical miss of the close 14.2 bp; chain ended on the right side 0.498 of 664 chains; n=10080
- 30d: match 0.123 (body 0.079, range 0.166); 'price stays where it was' would score 0.136; colour right 0.502; typical miss of the close 14.2 bp; chain ended on the right side 0.497 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.371 / 7.8; 2: 0.196 / 8.7; 3: 0.162 / 10.8; 4: 0.129 / 11.7; 5: 0.117 / 12.4; 6: 0.120 / 14.0; 7: 0.107 / 14.5; 8: 0.100 / 16.1; 9: 0.089 / 16.5; 10: 0.080 / 18.1; 11: 0.082 / 17.9; 12: 0.078 / 18.5; 13: 0.074 / 18.8; 14: 0.069 / 19.6; 15: 0.064 / 20.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 201287, probability skill vs chance 0.2636, widened contest next: False
  - now: threshold 0.8462, hit rate recent 0.9434 / long run 0.9377
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.289, naive rule 0.527, lift 3.22x
    - 24h: 59 calls (59 a day), hit rate 0.932, chance 0.311, naive rule 0.547, lift 3.00x
    - 7d: 405 calls (58 a day), hit rate 0.941, chance 0.312, naive rule 0.542, lift 3.01x
    - 30d: 1910 calls (64 a day), hit rate 0.936, chance 0.304, naive rule 0.526, lift 3.08x
  - next: threshold 0.5638, hit rate recent 0.6514 / long run 0.6256
    - 6h: 18 calls (73 a day), hit rate 0.722, chance 0.289, lift 2.50x
    - 24h: 118 calls (118 a day), hit rate 0.653, chance 0.311, lift 2.10x
    - 7d: 737 calls (105 a day), hit rate 0.626, chance 0.312, lift 2.00x
    - 30d: 3305 calls (110 a day), hit rate 0.619, chance 0.304, lift 2.04x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 562, 0.518; 0.35: 535, 0.542; 0.40: 506, 0.566; 0.45: 455, 0.613; 0.50: 395, 0.667; 0.55: 344, 0.719; 0.60: 296, 0.763; 0.65: 244, 0.800; 0.70: 191, 0.838; 0.75: 144, 0.877; 0.80: 98, 0.912; 0.85: 44, 0.950; 0.90: 1, 0.930
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 604, 0.440; 0.35: 508, 0.483; 0.40: 410, 0.523; 0.45: 326, 0.557; 0.50: 234, 0.581; 0.55: 111, 0.616; 0.60: 25, 0.624; 0.65: 3, 0.686
- **K=5**: model 1797552000, labels learned 201285, probability skill vs chance 0.2511, widened contest next: False
  - now: threshold 0.6935, hit rate recent 0.8595 / long run 0.8365
    - 6h: 18 calls (73 a day), hit rate 0.833, chance 0.198, naive rule 0.462, lift 4.20x
    - 24h: 57 calls (57 a day), hit rate 0.877, chance 0.202, naive rule 0.457, lift 4.33x
    - 7d: 371 calls (53 a day), hit rate 0.860, chance 0.203, naive rule 0.466, lift 4.23x
    - 30d: 1696 calls (57 a day), hit rate 0.830, chance 0.194, naive rule 0.441, lift 4.27x
  - next: threshold 0.3937, hit rate recent 0.5302 / long run 0.5004
    - 6h: 48 calls (196 a day), hit rate 0.562, chance 0.198, lift 2.84x
    - 24h: 184 calls (185 a day), hit rate 0.500, chance 0.202, lift 2.47x
    - 7d: 809 calls (116 a day), hit rate 0.506, chance 0.203, lift 2.49x
    - 30d: 2352 calls (78 a day), hit rate 0.493, chance 0.194, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.439; 0.35: 378, 0.477; 0.40: 311, 0.540; 0.45: 250, 0.601; 0.50: 192, 0.652; 0.55: 146, 0.703; 0.60: 114, 0.743; 0.65: 86, 0.782; 0.70: 55, 0.834; 0.75: 24, 0.865; 0.80: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 347, 0.403; 0.35: 262, 0.441; 0.40: 167, 0.477; 0.45: 71, 0.504; 0.50: 18, 0.545; 0.55: 4, 0.472; 0.60: 0, 0.500
- **K=8**: model 1797638400, labels learned 201282, probability skill vs chance 0.2379, widened contest next: False
  - now: threshold 0.5718, hit rate recent 0.8412 / long run 0.7359
    - 6h: 14 calls (58 a day), hit rate 0.929, chance 0.137, naive rule 0.453, lift 6.77x
    - 24h: 49 calls (49 a day), hit rate 0.898, chance 0.129, naive rule 0.397, lift 6.94x
    - 7d: 318 calls (45 a day), hit rate 0.789, chance 0.138, naive rule 0.416, lift 5.70x
    - 30d: 1596 calls (53 a day), hit rate 0.716, chance 0.128, naive rule 0.379, lift 5.61x
  - next: threshold 0.3805, hit rate recent 0.4717 / long run 0.4187
    - 6h: 9 calls (37 a day), hit rate 0.556, chance 0.137, lift 4.05x
    - 24h: 43 calls (43 a day), hit rate 0.465, chance 0.129, lift 3.60x
    - 7d: 459 calls (66 a day), hit rate 0.438, chance 0.138, lift 3.16x
    - 30d: 2121 calls (71 a day), hit rate 0.410, chance 0.128, lift 3.21x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.420; 0.35: 225, 0.474; 0.40: 168, 0.535; 0.45: 122, 0.589; 0.50: 91, 0.636; 0.55: 70, 0.677; 0.60: 48, 0.726; 0.65: 28, 0.764; 0.70: 12, 0.783; 0.75: 0, 0.714
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 172, 0.365; 0.35: 94, 0.400; 0.40: 36, 0.425; 0.45: 10, 0.485; 0.50: 2, 0.529; 0.55: 0, 0.600
- **K=13**: model 1796515200, labels learned 201277, probability skill vs chance 0.2237, widened contest next: False
  - now: threshold 0.4754, hit rate recent 0.6768 / long run 0.6009
    - 6h: 14 calls (58 a day), hit rate 0.786, chance 0.088, naive rule 0.460, lift 8.89x
    - 24h: 51 calls (52 a day), hit rate 0.745, chance 0.081, naive rule 0.365, lift 9.15x
    - 7d: 321 calls (46 a day), hit rate 0.629, chance 0.093, naive rule 0.380, lift 6.77x
    - 30d: 1512 calls (50 a day), hit rate 0.593, chance 0.083, naive rule 0.331, lift 7.14x
  - next: threshold 0.3188, hit rate recent 0.4085 / long run 0.333
    - 6h: 6 calls (25 a day), hit rate 0.500, chance 0.088, lift 5.66x
    - 24h: 34 calls (34 a day), hit rate 0.441, chance 0.081, lift 5.42x
    - 7d: 346 calls (50 a day), hit rate 0.355, chance 0.093, lift 3.83x
    - 30d: 1671 calls (56 a day), hit rate 0.329, chance 0.083, lift 3.96x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 162, 0.406; 0.35: 114, 0.472; 0.40: 80, 0.531; 0.45: 59, 0.570; 0.50: 41, 0.605; 0.55: 26, 0.648; 0.60: 12, 0.657; 0.65: 3, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 63, 0.321; 0.35: 22, 0.365; 0.40: 5, 0.392; 0.45: 1, 0.435

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 27.814 | 5.11% | 0.933 | 0.467 | 0.250 | 0.517 | 0.460 |
| 6h | 19.448 | 2.62% | 0.917 | 0.506 | 0.250 | 0.500 | 0.373 |
| 24h | 19.657 | 3.08% | 0.897 | 0.463 | 0.250 | 0.516 | 0.386 |
| 7d | 23.027 | 3.07% | 0.901 | 0.501 | 0.250 | 0.511 | 0.507 |
| 30d | 24.802 | 3.99% | 0.901 | 0.500 | 0.250 | 0.515 | 0.691 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 29.311 | 29.575 | 27.964 | 28.296 | 29.750 | 27.812 | 28.057 | 28.054 | 27.931 | 27.814 |
| 6h | 19.971 | 19.933 | 19.524 | 19.762 | 20.661 | 19.653 | 19.555 | 19.485 | 19.508 | 19.448 |
| 24h | 20.281 | 20.018 | 19.826 | 19.719 | 20.717 | 19.937 | 19.695 | 19.561 | 19.595 | 19.657 |
| 7d | 23.757 | 23.320 | 23.317 | 23.053 | 23.778 | 23.403 | 23.028 | 22.938 | 22.986 | 23.027 |
| 30d | 25.834 | 25.097 | 25.045 | 24.835 | 25.467 | 25.331 | 24.790 | 24.736 | 24.760 | 24.802 |

## Next candle

- candle starting 2026-12-20 22:53 UTC, last close 1521.83
- P(up) 0.4894, return quantiles (bp): {'05': -19.433, '10': -13.555, '25': -7.287, '40': -3.114, '50': -0.244, '60': 2.142, '75': 6.392, '90': 12.58, '95': 17.272}
- changepoint probability 0.0764, regime age 23.2 min
- agent weights: empirical 0.004, ewma 0.016, garch 0.115, har 0.167, bocpd 0.003, hmm 0.075, online_qr 0.180, lgbm 0.440

## Learning log

- 2026-12-18 12:00 UTC: {"garch": {"alpha": 0.1455, "beta": 0.7557}, "hmm": {"sd_bp": [5.6, 9.53, 26.86], "stay": [0.937, 0.913, 0.74]}}
- 2026-12-19 00:00 UTC: {"garch": {"alpha": 0.1618, "beta": 0.7525}, "hmm": {"sd_bp": [6.12, 11.03, 32.13], "stay": [0.954, 0.901, 0.689]}, "lgbm": {"challenger_loss": 0.24684, "champion_loss": 0.2468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48577, "challengers": 1, "chance_loss": 0.61297, "widened": false, "champion_loss": 0.48261, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37451, "challengers": 3, "chance_loss": 0.48814, "widened": true, "champion_loss": 0.3744, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27687, "challengers": 1, "chance_loss": 0.37271, "widened": false, "champion_loss": 0.2775, "promoted": true}, "reversal_k13": {"challenger_loss": 0.20615, "challengers": 1, "chance_loss": 0.2886, "widened": false, "champion_loss": 0.20457, "promoted": false}}
- 2026-12-19 12:00 UTC: {"garch": {"alpha": 0.1638, "beta": 0.7526}, "hmm": {"sd_bp": [6.28, 12.27, 39.22], "stay": [0.967, 0.906, 0.52]}}
- 2026-12-20 00:00 UTC: {"garch": {"alpha": 0.1774, "beta": 0.6828}, "hmm": {"sd_bp": [5.88, 12.4, 46.87], "stay": [0.969, 0.908, 0.393]}, "lgbm": {"challenger_loss": 0.22442, "champion_loss": 0.22444, "promoted": true}, "reversal_k3": {"challenger_loss": 0.49601, "challengers": 1, "chance_loss": 0.64761, "widened": false, "champion_loss": 0.49036, "promoted": false}, "reversal_k5": {"challenger_loss": 0.39695, "challengers": 1, "chance_loss": 0.54584, "widened": false, "champion_loss": 0.39564, "promoted": false}, "reversal_k8": {"challenger_loss": 0.32306, "challengers": 1, "chance_loss": 0.45914, "widened": false, "champion_loss": 0.32301, "promoted": false}, "reversal_k13": {"challenger_loss": 0.2558, "challengers": 1, "chance_loss": 0.37374, "widened": false, "champion_loss": 0.2554, "promoted": false}}
- 2026-12-20 12:00 UTC: {"garch": {"alpha": 0.1737, "beta": 0.6988}, "hmm": {"sd_bp": [5.69, 12.6, 48.46], "stay": [0.972, 0.903, 0.362]}}
- HMM volatility states (sd, bp per minute): [5.69, 12.6, 48.46], current probabilities: [0.285, 0.705, 0.01]
- live generator: {'versions': 60, 'latest_effective': '2026-12-20 23:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.254, 'l_abs': 0.558, 'l_hi': 0.599, 'l_lo': 0.585, 'b05': 0.576, 'b25': 0.56, 'b75': 0.542, 'b95': 0.576}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.2, 'ahead': [[1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.3, 1.4], [1.2, 1.4]], 'cone_width': [1.734, 2.045, 2.563, 2.814, 3.215, 3.212, 3.581, 4.206, 4.443, 5.058, 5.4, 5.632, 5.856, 6.45]}
- calibration offsets (in sigma): {'05': 0.086, '10': 0.112, '25': 0.01, '40': -0.042, '50': -0.02, '60': -0.038, '75': -0.07, '90': -0.132, '95': -0.106}
