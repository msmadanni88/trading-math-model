# ETH-USD 60s candle generator - report

- generated: 2026-12-25 01:53 UTC
- last closed candle: 2026-12-25 01:53 UTC (staleness 0.8 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.406 (96) | 0.477 (664) [0.452, 0.500] | 0.493 (2869) [0.480, 0.506] | 0.509 (10926) [0.501, 0.518] | 0.508 (7954) [0.499, 0.518] | 0.143 (7) | 0.500 | flat -0.014 (noise 0.027) |
| colour_clear | 0.514 (764) | 0.533 (5135) [0.524, 0.543] | 0.543 (23039) [0.537, 0.549] | 0.531 (89157) [0.526, 0.535] | 0.544 (64919) [0.540, 0.547] | 0.532 (62) | 0.500 | flat -0.012 (noise 0.010) |
| colour_confident | 0.556 (151) | 0.603 (936) [0.580, 0.628] | 0.582 (4115) [0.570, 0.594] | 0.583 (12018) [0.576, 0.591] | 0.583 (12018) [0.576, 0.591] | 0.700 (10) | 0.500 | flat +0.013 (noise 0.022) |
| colour_next | 0.522 (1436) | 0.530 (9912) [0.525, 0.535] | 0.531 (42904) [0.528, 0.535] | 0.523 (162996) [0.520, 0.525] | 0.531 (118647) [0.528, 0.533] | 0.496 (113) | 0.500 | flat -0.002 (noise 0.007) |
| colour_path | 0.497 (20104) | 0.500 (138691) [0.496, 0.503] | 0.502 (600579) [0.500, 0.503] | 0.501 (2281867) [0.501, 0.502] | 0.502 (1660981) [0.501, 0.502] | 0.484 (1582) | 0.500 | flat -0.003 (noise 0.003) |
| colour_strong | 0.818 (22) | 0.617 (167) [0.556, 0.687] | 0.601 (1024) [0.575, 0.625] | 0.612 (3142) [0.598, 0.626] | 0.612 (3142) [0.598, 0.626] | 1.000 (1) | 0.500 | flat -0.005 (noise 0.047) |
| reversal_k13_next | 0.435 (46) | 0.369 (352) [0.319, 0.418] | 0.319 (1686) [0.300, 0.339] | 0.318 (7182) [0.310, 0.327] | 0.326 (5077) [0.316, 0.336] | 0.000 (4) | 0.079 | flat +0.057 (noise 0.036) |
| reversal_k13_now | 0.492 (67) | 0.590 (371) [0.541, 0.644] | 0.584 (1541) [0.560, 0.608] | 0.577 (5872) [0.567, 0.589] | 0.576 (4400) [0.564, 0.590] | 0.600 (5) | 0.079 | flat -0.038 (noise 0.036) |
| reversal_k3_next | 0.693 (88) | 0.637 (774) [0.612, 0.666] | 0.624 (3126) [0.611, 0.637] | 0.600 (10483) [0.593, 0.607] | 0.604 (8043) [0.595, 0.612] | 0.667 (3) | 0.297 | flat +0.028 (noise 0.025) |
| reversal_k3_now | 0.947 (75) | 0.941 (421) [0.924, 0.956] | 0.937 (1937) [0.927, 0.946] | 0.935 (6752) [0.931, 0.940] | 0.933 (4989) [0.928, 0.939] | 1.000 (7) | 0.296 | flat -0.005 (noise 0.016) |
| reversal_k5_next | 0.651 (63) | 0.490 (913) [0.462, 0.531] | 0.484 (2666) [0.468, 0.501] | 0.486 (8871) [0.477, 0.496] | 0.483 (6881) [0.473, 0.494] | 0.286 (7) | 0.189 | flat +0.003 (noise 0.029) |
| reversal_k5_now | 0.893 (56) | 0.833 (412) [0.801, 0.865] | 0.831 (1697) [0.812, 0.848] | 0.821 (6301) [0.812, 0.829] | 0.815 (4690) [0.805, 0.825] | 0.750 (4) | 0.189 | flat -0.035 (noise 0.025) |
| reversal_k8_next | 0.491 (53) | 0.453 (360) [0.422, 0.485] | 0.403 (2033) [0.386, 0.422] | 0.401 (8573) [0.392, 0.409] | 0.402 (6467) [0.393, 0.412] | 0.167 (6) | 0.122 | flat +0.058 (noise 0.034) |
| reversal_k8_now | 0.705 (61) | 0.742 (349) [0.687, 0.801] | 0.720 (1578) [0.699, 0.741] | 0.701 (6031) [0.690, 0.712] | 0.696 (4444) [0.685, 0.709] | 0.667 (6) | 0.123 | flat +0.005 (noise 0.038) |
| overall | 0.502 (22145) | 0.505 (153219) [0.502, 0.508] | 0.506 (662616) [0.505, 0.508] | 0.505 (2515854) [0.504, 0.505] | 0.506 (1832573) [0.505, 0.506] | 0.484 (1744) | - | flat -0.003 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07379, 0.1056] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5287, 'levels': [{'threshold': 0.07379, 'calls_per_day': 143.8, 'win_rate': 0.5865}, {'threshold': 0.1056, 'calls_per_day': 34.1, 'win_rate': 0.6049}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42904, 'rate': 0.5312}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14915 | 0.374 | 0.532 (14717) | 0.568 (1796) | 0.772 (2583) |
| volatility: normal | 14916 | 0.383 | 0.529 (14862) | 0.604 (1392) | 0.796 (2324) |
| volatility: wild | 14913 | 0.389 | 0.532 (14874) | 0.570 (1125) | 0.773 (2131) |
| session: Asia 00-08 | 14993 | 0.381 | 0.528 (14933) | 0.582 (1484) | 0.781 (2339) |
| session: Europe 08-13 | 9300 | 0.383 | 0.539 (9263) | 0.590 (941) | 0.777 (1512) |
| session: US 13-21 | 14871 | 0.385 | 0.535 (14696) | 0.593 (1354) | 0.775 (2367) |
| session: late 21-24 | 5580 | 0.375 | 0.519 (5561) | 0.524 (534) | 0.796 (820) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.369 | 0.351 | 0.235 | 0.235 | 0.533 | 0.246 | 0.491 | 1.255 |
| 6h | 360 | 0.371 | 0.362 | 0.274 | 0.310 | 0.500 | 0.241 | 0.501 | 1.282 |
| 24h | 1440 | 0.372 | 0.369 | 0.288 | 0.324 | 0.518 | 0.254 | 0.490 | 1.231 |
| 7d | 10080 | 0.373 | 0.369 | 0.294 | 0.327 | 0.529 | 0.259 | 0.487 | 1.231 |
| 30d | 43200 | 0.382 | 0.377 | 0.297 | 0.332 | 0.531 | 0.265 | 0.499 | 1.227 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.369 / 0.533 / 0.883; 2: 0.376 / 0.600 / 0.883; 3: 0.329 / 0.433 / 0.900; 4: 0.352 / 0.567 / 0.917; 5: 0.332 / 0.433 / 0.900; 6: 0.370 / 0.567 / 0.950; 7: 0.351 / 0.483 / 0.883; 8: 0.333 / 0.467 / 0.900; 9: 0.363 / 0.517 / 0.867; 10: 0.326 / 0.433 / 0.883; 11: 0.342 / 0.483 / 0.883; 12: 0.319 / 0.367 / 0.917; 13: 0.348 / 0.500 / 0.867; 14: 0.348 / 0.467 / 0.950; 15: 0.368 / 0.517 / 0.967
- 6h: 1: 0.371 / 0.500 / 0.900; 2: 0.365 / 0.517 / 0.881; 3: 0.355 / 0.458 / 0.872; 4: 0.365 / 0.483 / 0.878; 5: 0.355 / 0.464 / 0.861; 6: 0.373 / 0.536 / 0.875; 7: 0.358 / 0.472 / 0.853; 8: 0.369 / 0.539 / 0.858; 9: 0.360 / 0.483 / 0.847; 10: 0.356 / 0.475 / 0.853; 11: 0.363 / 0.486 / 0.850; 12: 0.362 / 0.469 / 0.864; 13: 0.370 / 0.517 / 0.861; 14: 0.368 / 0.506 / 0.889; 15: 0.365 / 0.472 / 0.892
- 24h: 1: 0.372 / 0.518 / 0.892; 2: 0.359 / 0.482 / 0.897; 3: 0.362 / 0.495 / 0.897; 4: 0.361 / 0.493 / 0.896; 5: 0.356 / 0.481 / 0.892; 6: 0.367 / 0.532 / 0.898; 7: 0.362 / 0.500 / 0.894; 8: 0.358 / 0.495 / 0.896; 9: 0.361 / 0.511 / 0.894; 10: 0.353 / 0.474 / 0.896; 11: 0.356 / 0.484 / 0.900; 12: 0.363 / 0.509 / 0.897; 13: 0.359 / 0.511 / 0.894; 14: 0.361 / 0.503 / 0.897; 15: 0.356 / 0.485 / 0.897
- 7d: 1: 0.373 / 0.529 / 0.890; 2: 0.358 / 0.488 / 0.899; 3: 0.361 / 0.505 / 0.899; 4: 0.358 / 0.496 / 0.900; 5: 0.360 / 0.503 / 0.900; 6: 0.360 / 0.502 / 0.929; 7: 0.359 / 0.505 / 0.899; 8: 0.357 / 0.499 / 0.900; 9: 0.358 / 0.506 / 0.927; 10: 0.356 / 0.496 / 0.900; 11: 0.356 / 0.497 / 0.900; 12: 0.357 / 0.504 / 0.900; 13: 0.356 / 0.500 / 0.901; 14: 0.358 / 0.504 / 0.905; 15: 0.356 / 0.496 / 0.908
- 30d: 1: 0.382 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.900; 3: 0.370 / 0.506 / 0.900; 4: 0.367 / 0.499 / 0.901; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.498 / 0.900; 7: 0.366 / 0.503 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.366 / 0.506 / 0.899; 10: 0.365 / 0.501 / 0.900; 11: 0.365 / 0.504 / 0.899; 12: 0.364 / 0.503 / 0.899; 13: 0.365 / 0.504 / 0.900; 14: 0.364 / 0.502 / 0.900; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.040 (body 0.019, range 0.061); 'price stays where it was' would score 0.032; colour right 0.417; typical miss of the close 16.3 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.113 (body 0.072, range 0.154); 'price stays where it was' would score 0.107; colour right 0.453; typical miss of the close 13.9 bp; chain ended on the right side 0.292 of 24 chains; n=360
- 24h: match 0.113 (body 0.073, range 0.153); 'price stays where it was' would score 0.115; colour right 0.508; typical miss of the close 13.9 bp; chain ended on the right side 0.406 of 96 chains; n=1440
- 7d: match 0.120 (body 0.079, range 0.161); 'price stays where it was' would score 0.133; colour right 0.499; typical miss of the close 13.2 bp; chain ended on the right side 0.471 of 664 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.135; colour right 0.502; typical miss of the close 14.3 bp; chain ended on the right side 0.492 of 2869 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.369 / 7.8; 2: 0.192 / 8.7; 3: 0.163 / 10.9; 4: 0.127 / 11.7; 5: 0.115 / 12.3; 6: 0.121 / 13.8; 7: 0.104 / 14.4; 8: 0.099 / 16.3; 9: 0.089 / 16.5; 10: 0.077 / 18.0; 11: 0.078 / 18.1; 12: 0.074 / 18.7; 13: 0.071 / 19.1; 14: 0.065 / 19.6; 15: 0.062 / 20.1

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 207227, probability skill vs chance 0.2322, widened contest next: False
  - now: threshold 0.8117, hit rate recent 0.9459 / long run 0.9385
    - 6h: 23 calls (93 a day), hit rate 0.913, chance 0.313, naive rule 0.537, lift 2.92x
    - 24h: 79 calls (79 a day), hit rate 0.949, chance 0.309, naive rule 0.546, lift 3.08x
    - 7d: 425 calls (61 a day), hit rate 0.941, chance 0.315, naive rule 0.553, lift 2.99x
    - 30d: 1938 calls (65 a day), hit rate 0.937, chance 0.304, naive rule 0.525, lift 3.09x
  - next: threshold 0.5866, hit rate recent 0.6895 / long run 0.6352
    - 6h: 13 calls (53 a day), hit rate 0.615, chance 0.313, lift 1.97x
    - 24h: 83 calls (83 a day), hit rate 0.699, chance 0.309, lift 2.26x
    - 7d: 774 calls (111 a day), hit rate 0.636, chance 0.315, lift 2.02x
    - 30d: 3117 calls (104 a day), hit rate 0.625, chance 0.304, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 564, 0.516; 0.35: 537, 0.541; 0.40: 509, 0.564; 0.45: 458, 0.609; 0.50: 398, 0.664; 0.55: 346, 0.718; 0.60: 297, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 145, 0.878; 0.80: 99, 0.918; 0.85: 48, 0.946; 0.90: 2, 0.939
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 607, 0.441; 0.35: 512, 0.482; 0.40: 419, 0.520; 0.45: 336, 0.555; 0.50: 246, 0.577; 0.55: 123, 0.614; 0.60: 29, 0.632; 0.65: 4, 0.700
- **K=5**: model 1797552000, labels learned 207225, probability skill vs chance 0.2265, widened contest next: False
  - now: threshold 0.7008, hit rate recent 0.8529 / long run 0.8346
    - 6h: 14 calls (57 a day), hit rate 0.714, chance 0.178, naive rule 0.412, lift 4.00x
    - 24h: 57 calls (57 a day), hit rate 0.877, chance 0.196, naive rule 0.474, lift 4.48x
    - 7d: 414 calls (59 a day), hit rate 0.833, chance 0.207, naive rule 0.480, lift 4.03x
    - 30d: 1697 calls (57 a day), hit rate 0.831, chance 0.194, naive rule 0.441, lift 4.28x
  - next: threshold 0.4669, hit rate recent 0.5527 / long run 0.488
    - 6h: 20 calls (82 a day), hit rate 0.500, chance 0.178, lift 2.80x
    - 24h: 61 calls (61 a day), hit rate 0.623, chance 0.196, lift 3.18x
    - 7d: 911 calls (130 a day), hit rate 0.485, chance 0.207, lift 2.35x
    - 30d: 2669 calls (89 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.438; 0.35: 378, 0.477; 0.40: 312, 0.538; 0.45: 251, 0.598; 0.50: 195, 0.651; 0.55: 147, 0.706; 0.60: 114, 0.746; 0.65: 85, 0.783; 0.70: 55, 0.836; 0.75: 24, 0.863; 0.80: 1, 0.951
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 353, 0.400; 0.35: 267, 0.439; 0.40: 173, 0.473; 0.45: 78, 0.500; 0.50: 20, 0.546; 0.55: 4, 0.469; 0.60: 0, 0.500
- **K=8**: model 1797984000, labels learned 207222, probability skill vs chance 0.2113, widened contest next: False
  - now: threshold 0.5678, hit rate recent 0.7226 / long run 0.7254
    - 6h: 17 calls (70 a day), hit rate 0.706, chance 0.116, naive rule 0.336, lift 6.10x
    - 24h: 61 calls (61 a day), hit rate 0.738, chance 0.131, naive rule 0.400, lift 5.63x
    - 7d: 353 calls (50 a day), hit rate 0.742, chance 0.136, naive rule 0.423, lift 5.46x
    - 30d: 1578 calls (53 a day), hit rate 0.720, chance 0.127, naive rule 0.377, lift 5.68x
  - next: threshold 0.3783, hit rate recent 0.4303 / long run 0.4199
    - 6h: 18 calls (74 a day), hit rate 0.278, chance 0.116, lift 2.40x
    - 24h: 53 calls (53 a day), hit rate 0.453, chance 0.131, lift 3.45x
    - 7d: 364 calls (52 a day), hit rate 0.448, chance 0.136, lift 3.30x
    - 30d: 2033 calls (68 a day), hit rate 0.403, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 280, 0.416; 0.35: 225, 0.471; 0.40: 168, 0.535; 0.45: 122, 0.590; 0.50: 91, 0.635; 0.55: 69, 0.681; 0.60: 48, 0.727; 0.65: 28, 0.760; 0.70: 11, 0.782; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 176, 0.361; 0.35: 97, 0.392; 0.40: 35, 0.414; 0.45: 9, 0.472; 0.50: 1, 0.524
- **K=13**: model 1798156800, labels learned 207217, probability skill vs chance 0.1838, widened contest next: True
  - now: threshold 0.4458, hit rate recent 0.5244 / long run 0.5859
    - 6h: 17 calls (71 a day), hit rate 0.529, chance 0.083, naive rule 0.320, lift 6.41x
    - 24h: 69 calls (70 a day), hit rate 0.507, chance 0.079, naive rule 0.331, lift 6.43x
    - 7d: 375 calls (54 a day), hit rate 0.589, chance 0.090, naive rule 0.389, lift 6.53x
    - 30d: 1542 calls (51 a day), hit rate 0.584, chance 0.082, naive rule 0.328, lift 7.10x
  - next: threshold 0.3143, hit rate recent 0.3774 / long run 0.3344
    - 6h: 8 calls (33 a day), hit rate 0.250, chance 0.083, lift 3.03x
    - 24h: 45 calls (45 a day), hit rate 0.378, chance 0.079, lift 4.79x
    - 7d: 353 calls (51 a day), hit rate 0.363, chance 0.090, lift 4.02x
    - 30d: 1684 calls (56 a day), hit rate 0.318, chance 0.082, lift 3.87x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 163, 0.402; 0.35: 114, 0.469; 0.40: 81, 0.519; 0.45: 59, 0.563; 0.50: 42, 0.602; 0.55: 26, 0.636; 0.60: 12, 0.655; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.314; 0.35: 22, 0.350; 0.40: 5, 0.378; 0.45: 1, 0.393

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 15.689 | 1.85% | 0.883 | 0.483 | 0.252 | 0.467 | 0.346 |
| 6h | 18.409 | 0.78% | 0.903 | 0.506 | 0.251 | 0.466 | 0.315 |
| 24h | 21.486 | 2.83% | 0.898 | 0.497 | 0.250 | 0.509 | 0.533 |
| 7d | 21.907 | 3.43% | 0.900 | 0.500 | 0.250 | 0.514 | 0.512 |
| 30d | 24.475 | 3.73% | 0.900 | 0.500 | 0.250 | 0.515 | 0.687 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 15.985 | 15.834 | 15.832 | 15.821 | 15.863 | 15.953 | 15.642 | 15.588 | 15.666 | 15.689 |
| 6h | 18.554 | 18.493 | 18.359 | 18.514 | 18.787 | 18.450 | 18.410 | 18.341 | 18.364 | 18.409 |
| 24h | 22.111 | 21.644 | 21.752 | 21.544 | 22.001 | 21.740 | 21.436 | 21.428 | 21.439 | 21.486 |
| 7d | 22.686 | 22.165 | 22.225 | 21.953 | 22.626 | 22.257 | 21.893 | 21.815 | 21.868 | 21.907 |
| 30d | 25.423 | 24.746 | 24.729 | 24.512 | 25.119 | 24.988 | 24.461 | 24.410 | 24.431 | 24.475 |

## Next candle

- candle starting 2026-12-25 01:53 UTC, last close 1568.33
- P(up) 0.4825, return quantiles (bp): {'05': -8.291, '10': -6.876, '25': -3.509, '40': -1.42, '50': -0.205, '60': 0.994, '75': 3.402, '90': 6.804, '95': 10.411}
- changepoint probability 0.0451, regime age 138.5 min
- agent weights: empirical 0.009, ewma 0.094, garch 0.069, har 0.151, bocpd 0.015, hmm 0.063, online_qr 0.278, lgbm 0.320

## Learning log

- 2026-12-23 00:00 UTC: {"garch": {"alpha": 0.2151, "beta": 0.5167}, "hmm": {"sd_bp": [5.32, 11.64, 50.42], "stay": [0.965, 0.89, 0.39]}, "lgbm": {"challenger_loss": 0.25001, "champion_loss": 0.24995, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48186, "challengers": 1, "chance_loss": 0.61069, "widened": false, "champion_loss": 0.47828, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38119, "challengers": 1, "chance_loss": 0.49434, "widened": false, "champion_loss": 0.37889, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26355, "challengers": 3, "chance_loss": 0.36149, "widened": true, "champion_loss": 0.2653, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19455, "challengers": 3, "chance_loss": 0.27392, "widened": true, "champion_loss": 0.19451, "promoted": false}}
- 2026-12-23 12:00 UTC: {"garch": {"alpha": 0.1789, "beta": 0.5624}, "hmm": {"sd_bp": [5.19, 11.24, 45.25], "stay": [0.961, 0.881, 0.415]}}
- 2026-12-24 00:00 UTC: {"garch": {"alpha": 0.171, "beta": 0.651}, "hmm": {"sd_bp": [5.34, 11.28, 40.69], "stay": [0.957, 0.873, 0.422]}, "lgbm": {"challenger_loss": 0.24819, "champion_loss": 0.24815, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48116, "challengers": 1, "chance_loss": 0.60452, "widened": false, "champion_loss": 0.47748, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3797, "challengers": 1, "chance_loss": 0.49087, "widened": false, "champion_loss": 0.37804, "promoted": false}, "reversal_k8": {"challenger_loss": 0.26932, "challengers": 1, "chance_loss": 0.36296, "widened": false, "champion_loss": 0.26809, "promoted": false}, "reversal_k13": {"challenger_loss": 0.1933, "challengers": 1, "chance_loss": 0.27059, "widened": false, "champion_loss": 0.19236, "promoted": false}}
- 2026-12-24 12:00 UTC: {"garch": {"alpha": 0.1812, "beta": 0.6255}, "hmm": {"sd_bp": [5.41, 11.49, 40.75], "stay": [0.957, 0.87, 0.428]}}
- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- HMM volatility states (sd, bp per minute): [5.56, 11.78, 33.27], current probabilities: [0.93, 0.067, 0.003]
- live generator: {'versions': 60, 'latest_effective': '2026-12-25 02:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.465, 'l_abs': 0.699, 'l_hi': 0.771, 'l_lo': 0.715, 'b05': 0.775, 'b25': 0.744, 'b75': 0.679, 'b95': 0.783}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.3, 'ahead': [[1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.5], [1.3, 1.6]], 'cone_width': [1.633, 2.128, 2.273, 2.704, 2.852, 3.48, 3.51, 4.123, 4.02, 4.397, 4.334, 4.343, 4.086, 4.411]}
- calibration offsets (in sigma): {'05': 0.096, '10': 0.022, '25': 0.05, '40': 0.058, '50': 0.04, '60': 0.012, '75': 0.02, '90': -0.052, '95': 0.014}
