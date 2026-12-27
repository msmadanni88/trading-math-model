# ETH-USD 60s candle generator - report

- generated: 2026-12-27 01:57 UTC
- last closed candle: 2026-12-27 01:57 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=5: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.468 (94) | 0.475 (669) [0.451, 0.500] | 0.494 (2868) [0.481, 0.506] | 0.509 (11116) [0.501, 0.518] | 0.508 (8144) [0.499, 0.518] | 0.571 (7) | 0.500 | flat -0.022 (noise 0.027) |
| colour_clear | 0.548 (742) | 0.532 (5280) [0.523, 0.541] | 0.541 (22972) [0.537, 0.546] | 0.531 (90673) [0.527, 0.535] | 0.544 (66435) [0.540, 0.547] | 0.586 (70) | 0.500 | flat -0.017 (noise 0.010) |
| colour_confident | 0.611 (244) | 0.604 (1026) [0.583, 0.627] | 0.585 (4152) [0.573, 0.597] | 0.584 (12414) [0.577, 0.592] | 0.584 (12414) [0.577, 0.592] | 0.784 (37) | 0.500 | flat +0.002 (noise 0.022) |
| colour_next | 0.533 (1431) | 0.528 (10040) [0.524, 0.532] | 0.530 (42902) [0.527, 0.534] | 0.523 (165859) [0.520, 0.526] | 0.531 (121510) [0.528, 0.533] | 0.564 (117) | 0.500 | flat -0.009 (noise 0.007) |
| colour_path | 0.498 (20034) | 0.500 (140560) [0.498, 0.502] | 0.502 (600551) [0.500, 0.503] | 0.501 (2321949) [0.501, 0.502] | 0.501 (1701063) [0.501, 0.502] | 0.527 (1638) | 0.500 | flat -0.002 (noise 0.003) |
| colour_strong | 0.628 (86) | 0.641 (217) [0.596, 0.697] | 0.616 (1058) [0.596, 0.637] | 0.614 (3278) [0.600, 0.627] | 0.614 (3278) [0.600, 0.627] | 0.739 (23) | 0.500 | flat +0.022 (noise 0.043) |
| reversal_k13_next | 0.271 (48) | 0.335 (331) [0.289, 0.387] | 0.319 (1654) [0.300, 0.340] | 0.318 (7272) [0.309, 0.326] | 0.325 (5167) [0.316, 0.335] | 0.000 (5) | 0.079 | flat -0.012 (noise 0.037) |
| reversal_k13_now | 0.527 (55) | 0.570 (395) [0.524, 0.623] | 0.577 (1559) [0.555, 0.599] | 0.576 (5986) [0.566, 0.587] | 0.575 (4514) [0.563, 0.588] | 0.667 (3) | 0.079 | flat -0.044 (noise 0.037) |
| reversal_k3_next | 0.636 (44) | 0.645 (664) [0.622, 0.671] | 0.628 (2966) [0.615, 0.641] | 0.601 (10580) [0.593, 0.608] | 0.604 (8140) [0.596, 0.613] | 0.750 (4) | 0.297 | flat +0.028 (noise 0.026) |
| reversal_k3_now | 0.935 (77) | 0.937 (475) [0.922, 0.949] | 0.937 (1980) [0.928, 0.946] | 0.935 (6912) [0.931, 0.940] | 0.933 (5149) [0.928, 0.939] | 1.000 (8) | 0.297 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.458 (48) | 0.476 (798) [0.449, 0.517] | 0.484 (2646) [0.469, 0.501] | 0.486 (8976) [0.477, 0.495] | 0.483 (6986) [0.473, 0.494] | 0.556 (9) | 0.190 | flat -0.033 (noise 0.026) |
| reversal_k5_now | 0.811 (53) | 0.835 (407) [0.812, 0.859] | 0.831 (1671) [0.814, 0.847] | 0.821 (6414) [0.812, 0.829] | 0.815 (4803) [0.806, 0.825] | 0.571 (7) | 0.190 | flat -0.019 (noise 0.026) |
| reversal_k8_next | 0.396 (53) | 0.419 (365) [0.396, 0.446] | 0.406 (1982) [0.389, 0.423] | 0.400 (8677) [0.392, 0.409] | 0.402 (6571) [0.393, 0.412] | 0.000 (9) | 0.122 | flat -0.014 (noise 0.034) |
| reversal_k8_now | 0.653 (49) | 0.721 (376) [0.673, 0.777] | 0.717 (1574) [0.697, 0.739] | 0.701 (6142) [0.690, 0.711] | 0.696 (4555) [0.685, 0.708] | 0.500 (4) | 0.123 | flat -0.042 (noise 0.035) |
| overall | 0.502 (21986) | 0.504 (155080) [0.502, 0.506] | 0.506 (662353) [0.505, 0.508] | 0.505 (2559883) [0.504, 0.505] | 0.506 (1876602) [0.505, 0.506] | 0.528 (1811) | - | flat -0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07391, 0.104] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5279, 'levels': [{'threshold': 0.07391, 'calls_per_day': 146.6, 'win_rate': 0.6019}, {'threshold': 0.104, 'calls_per_day': 36.6, 'win_rate': 0.6342}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42901, 'rate': 0.5305}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 14916 | 0.373 | 0.532 (14718) | 0.576 (1876) | 0.775 (2542) |
| volatility: normal | 14916 | 0.382 | 0.530 (14856) | 0.607 (1398) | 0.787 (2370) |
| volatility: wild | 14916 | 0.388 | 0.533 (14876) | 0.573 (1106) | 0.769 (2120) |
| session: Asia 00-08 | 14997 | 0.380 | 0.527 (14939) | 0.589 (1513) | 0.782 (2356) |
| session: Europe 08-13 | 9300 | 0.383 | 0.541 (9257) | 0.601 (929) | 0.771 (1509) |
| session: US 13-21 | 14871 | 0.384 | 0.536 (14690) | 0.594 (1376) | 0.775 (2355) |
| session: late 21-24 | 5580 | 0.374 | 0.518 (5564) | 0.528 (562) | 0.781 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.364 | 0.349 | 0.234 | 0.234 | 0.583 | 0.243 | 0.485 | 1.229 |
| 6h | 360 | 0.359 | 0.356 | 0.270 | 0.312 | 0.507 | 0.244 | 0.475 | 1.217 |
| 24h | 1440 | 0.373 | 0.367 | 0.271 | 0.305 | 0.534 | 0.264 | 0.482 | 1.207 |
| 7d | 10080 | 0.376 | 0.371 | 0.281 | 0.316 | 0.528 | 0.262 | 0.490 | 1.236 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.231 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.364 / 0.583 / 0.833; 2: 0.359 / 0.450 / 0.900; 3: 0.374 / 0.550 / 0.917; 4: 0.351 / 0.483 / 0.967; 5: 0.372 / 0.667 / 0.967; 6: 0.330 / 0.500 / 1.000; 7: 0.335 / 0.483 / 1.000; 8: 0.358 / 0.550 / 1.000; 9: 0.334 / 0.450 / 1.000; 10: 0.332 / 0.417 / 1.000; 11: 0.361 / 0.550 / 1.000; 12: 0.375 / 0.617 / 1.000; 13: 0.378 / 0.600 / 1.000; 14: 0.365 / 0.583 / 1.000; 15: 0.372 / 0.550 / 1.000
- 6h: 1: 0.359 / 0.507 / 0.883; 2: 0.362 / 0.513 / 0.900; 3: 0.365 / 0.529 / 0.911; 4: 0.357 / 0.518 / 0.914; 5: 0.359 / 0.529 / 0.919; 6: 0.351 / 0.510 / 0.883; 7: 0.355 / 0.540 / 0.883; 8: 0.358 / 0.560 / 0.875; 9: 0.343 / 0.476 / 0.886; 10: 0.349 / 0.501 / 0.867; 11: 0.355 / 0.507 / 0.856; 12: 0.357 / 0.513 / 0.850; 13: 0.353 / 0.510 / 0.833; 14: 0.348 / 0.460 / 0.850; 15: 0.355 / 0.485 / 0.831
- 24h: 1: 0.373 / 0.534 / 0.901; 2: 0.349 / 0.478 / 0.906; 3: 0.359 / 0.511 / 0.908; 4: 0.354 / 0.497 / 0.911; 5: 0.352 / 0.495 / 0.912; 6: 0.356 / 0.520 / 0.903; 7: 0.350 / 0.495 / 0.904; 8: 0.352 / 0.520 / 0.899; 9: 0.350 / 0.501 / 0.898; 10: 0.348 / 0.492 / 0.897; 11: 0.347 / 0.497 / 0.901; 12: 0.356 / 0.513 / 0.901; 13: 0.349 / 0.508 / 0.900; 14: 0.351 / 0.496 / 0.903; 15: 0.353 / 0.508 / 0.908
- 7d: 1: 0.376 / 0.528 / 0.893; 2: 0.359 / 0.484 / 0.902; 3: 0.365 / 0.512 / 0.902; 4: 0.359 / 0.490 / 0.902; 5: 0.362 / 0.503 / 0.902; 6: 0.363 / 0.508 / 0.907; 7: 0.361 / 0.502 / 0.901; 8: 0.359 / 0.501 / 0.900; 9: 0.360 / 0.501 / 0.906; 10: 0.357 / 0.496 / 0.900; 11: 0.358 / 0.495 / 0.899; 12: 0.359 / 0.505 / 0.899; 13: 0.359 / 0.504 / 0.898; 14: 0.360 / 0.505 / 0.899; 15: 0.359 / 0.499 / 0.898
- 30d: 1: 0.381 / 0.531 / 0.896; 2: 0.367 / 0.496 / 0.900; 3: 0.369 / 0.506 / 0.900; 4: 0.366 / 0.498 / 0.901; 5: 0.368 / 0.502 / 0.900; 6: 0.366 / 0.500 / 0.900; 7: 0.365 / 0.503 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.365 / 0.505 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.364 / 0.504 / 0.900; 12: 0.363 / 0.502 / 0.900; 13: 0.364 / 0.505 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.364 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.142 (body 0.110, range 0.174); 'price stays where it was' would score 0.176; colour right 0.533; typical miss of the close 5.6 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.108 (body 0.070, range 0.145); 'price stays where it was' would score 0.115; colour right 0.515; typical miss of the close 9.0 bp; chain ended on the right side 0.458 of 24 chains; n=360
- 24h: match 0.130 (body 0.084, range 0.175); 'price stays where it was' would score 0.134; colour right 0.496; typical miss of the close 7.3 bp; chain ended on the right side 0.479 of 94 chains; n=1440
- 7d: match 0.122 (body 0.080, range 0.163); 'price stays where it was' would score 0.130; colour right 0.499; typical miss of the close 12.0 bp; chain ended on the right side 0.477 of 669 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 14.1 bp; chain ended on the right side 0.495 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.7; 2: 0.192 / 8.4; 3: 0.162 / 10.5; 4: 0.129 / 11.4; 5: 0.118 / 12.0; 6: 0.122 / 13.5; 7: 0.102 / 14.2; 8: 0.098 / 16.0; 9: 0.089 / 16.3; 10: 0.077 / 17.6; 11: 0.078 / 17.8; 12: 0.074 / 18.5; 13: 0.070 / 18.8; 14: 0.064 / 19.3; 15: 0.061 / 19.9

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 210111, probability skill vs chance 0.2363, widened contest next: False
  - now: threshold 0.8354, hit rate recent 0.9339 / long run 0.9382
    - 6h: 19 calls (77 a day), hit rate 0.947, chance 0.314, naive rule 0.547, lift 3.02x
    - 24h: 79 calls (79 a day), hit rate 0.937, chance 0.303, naive rule 0.540, lift 3.09x
    - 7d: 477 calls (68 a day), hit rate 0.939, chance 0.304, naive rule 0.533, lift 3.09x
    - 30d: 1983 calls (66 a day), hit rate 0.937, chance 0.303, naive rule 0.527, lift 3.09x
  - next: threshold 0.5883, hit rate recent 0.6644 / long run 0.6407
    - 6h: 13 calls (53 a day), hit rate 0.615, chance 0.314, lift 1.96x
    - 24h: 47 calls (47 a day), hit rate 0.638, chance 0.303, lift 2.11x
    - 7d: 660 calls (94 a day), hit rate 0.645, chance 0.304, lift 2.12x
    - 30d: 2963 calls (99 a day), hit rate 0.628, chance 0.303, lift 2.07x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.541; 0.40: 508, 0.564; 0.45: 457, 0.609; 0.50: 396, 0.664; 0.55: 344, 0.717; 0.60: 296, 0.763; 0.65: 246, 0.801; 0.70: 192, 0.841; 0.75: 144, 0.878; 0.80: 98, 0.916; 0.85: 49, 0.947; 0.90: 2, 0.924
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 608, 0.440; 0.35: 514, 0.481; 0.40: 422, 0.519; 0.45: 339, 0.554; 0.50: 249, 0.576; 0.55: 127, 0.612; 0.60: 31, 0.636; 0.65: 4, 0.700
- **K=5**: model 1797552000, labels learned 210109, probability skill vs chance 0.2281, widened contest next: True
  - now: threshold 0.7008, hit rate recent 0.7943 / long run 0.8313
    - 6h: 14 calls (57 a day), hit rate 0.500, chance 0.170, naive rule 0.384, lift 2.94x
    - 24h: 54 calls (54 a day), hit rate 0.796, chance 0.188, naive rule 0.443, lift 4.23x
    - 7d: 410 calls (59 a day), hit rate 0.829, chance 0.196, naive rule 0.454, lift 4.22x
    - 30d: 1672 calls (56 a day), hit rate 0.829, chance 0.194, naive rule 0.443, lift 4.27x
  - next: threshold 0.4735, hit rate recent 0.5025 / long run 0.4878
    - 6h: 19 calls (78 a day), hit rate 0.421, chance 0.170, lift 2.48x
    - 24h: 53 calls (53 a day), hit rate 0.491, chance 0.188, lift 2.61x
    - 7d: 792 calls (113 a day), hit rate 0.479, chance 0.196, lift 2.44x
    - 30d: 2650 calls (88 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.439; 0.35: 377, 0.478; 0.40: 312, 0.539; 0.45: 251, 0.598; 0.50: 195, 0.650; 0.55: 146, 0.704; 0.60: 113, 0.745; 0.65: 84, 0.783; 0.70: 54, 0.834; 0.75: 24, 0.866; 0.80: 1, 0.971
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 356, 0.400; 0.35: 269, 0.438; 0.40: 174, 0.473; 0.45: 79, 0.498; 0.50: 21, 0.549; 0.55: 4, 0.464; 0.60: 0, 0.500
- **K=8**: model 1798329600, labels learned 210106, probability skill vs chance 0.203, widened contest next: True
  - now: threshold 0.5741, hit rate recent 0.662 / long run 0.7172
    - 6h: 12 calls (49 a day), hit rate 0.417, chance 0.071, naive rule 0.183, lift 5.83x
    - 24h: 48 calls (48 a day), hit rate 0.667, chance 0.122, naive rule 0.372, lift 5.48x
    - 7d: 376 calls (54 a day), hit rate 0.715, chance 0.123, naive rule 0.378, lift 5.82x
    - 30d: 1574 calls (52 a day), hit rate 0.717, chance 0.127, naive rule 0.379, lift 5.66x
  - next: threshold 0.3805, hit rate recent 0.3296 / long run 0.4101
    - 6h: 22 calls (91 a day), hit rate 0.045, chance 0.071, lift 0.64x
    - 24h: 57 calls (57 a day), hit rate 0.316, chance 0.122, lift 2.60x
    - 7d: 368 calls (53 a day), hit rate 0.405, chance 0.123, lift 3.30x
    - 30d: 1988 calls (66 a day), hit rate 0.403, chance 0.127, lift 3.18x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 278, 0.418; 0.35: 224, 0.471; 0.40: 167, 0.533; 0.45: 122, 0.589; 0.50: 91, 0.633; 0.55: 68, 0.679; 0.60: 47, 0.727; 0.65: 28, 0.759; 0.70: 11, 0.786; 0.75: 0, 0.667
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 178, 0.361; 0.35: 97, 0.390; 0.40: 34, 0.410; 0.45: 8, 0.468; 0.50: 1, 0.457
- **K=13**: model 1798156800, labels learned 210101, probability skill vs chance 0.1704, widened contest next: True
  - now: threshold 0.4757, hit rate recent 0.5367 / long run 0.5761
    - 6h: 12 calls (50 a day), hit rate 0.417, chance 0.052, naive rule 0.175, lift 7.99x
    - 24h: 54 calls (55 a day), hit rate 0.556, chance 0.071, naive rule 0.297, lift 7.88x
    - 7d: 394 calls (56 a day), hit rate 0.566, chance 0.078, naive rule 0.327, lift 7.28x
    - 30d: 1559 calls (52 a day), hit rate 0.577, chance 0.081, naive rule 0.327, lift 7.08x
  - next: threshold 0.2908, hit rate recent 0.2883 / long run 0.3272
    - 6h: 17 calls (71 a day), hit rate 0.118, chance 0.052, lift 2.25x
    - 24h: 51 calls (52 a day), hit rate 0.255, chance 0.071, lift 3.61x
    - 7d: 333 calls (48 a day), hit rate 0.330, chance 0.078, lift 4.25x
    - 30d: 1656 calls (55 a day), hit rate 0.318, chance 0.081, lift 3.90x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.398; 0.35: 113, 0.465; 0.40: 81, 0.513; 0.45: 60, 0.559; 0.50: 42, 0.594; 0.55: 27, 0.631; 0.60: 13, 0.656; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.314; 0.35: 22, 0.348; 0.40: 5, 0.354; 0.45: 1, 0.345

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 12.033 | -0.94% | 0.817 | 0.500 | 0.250 | 0.450 | 0.087 |
| 6h | 10.838 | 1.14% | 0.878 | 0.503 | 0.251 | 0.468 | 0.408 |
| 24h | 12.458 | 2.51% | 0.894 | 0.499 | 0.250 | 0.508 | 0.453 |
| 7d | 19.852 | 2.93% | 0.899 | 0.497 | 0.250 | 0.513 | 0.506 |
| 30d | 24.064 | 3.63% | 0.900 | 0.500 | 0.250 | 0.515 | 0.689 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 11.921 | 12.119 | 12.048 | 12.010 | 12.426 | 12.251 | 11.948 | 11.986 | 11.973 | 12.033 |
| 6h | 10.962 | 10.895 | 10.864 | 10.789 | 11.098 | 11.364 | 10.858 | 10.815 | 10.802 | 10.838 |
| 24h | 12.778 | 12.577 | 12.550 | 12.488 | 12.890 | 12.990 | 12.446 | 12.431 | 12.440 | 12.458 |
| 7d | 20.450 | 20.054 | 20.069 | 19.904 | 20.449 | 20.167 | 19.848 | 19.805 | 19.818 | 19.852 |
| 30d | 24.970 | 24.333 | 24.313 | 24.101 | 24.702 | 24.577 | 24.051 | 24.003 | 24.022 | 24.064 |

## Next candle

- candle starting 2026-12-27 01:57 UTC, last close 1578.55
- P(up) 0.5394, return quantiles (bp): {'05': -5.719, '10': -4.259, '25': -2.066, '40': -0.558, '50': 0.353, '60': 0.954, '75': 2.175, '90': 4.204, '95': 5.417}
- changepoint probability 0.0491, regime age 86.2 min
- agent weights: empirical 0.046, ewma 0.100, garch 0.125, har 0.212, bocpd 0.013, hmm 0.005, online_qr 0.228, lgbm 0.270

## Learning log

- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.69, 10.66, 28.97], current probabilities: [0.967, 0.031, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-27 02:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.491, 'l_abs': 0.68, 'l_hi': 0.745, 'l_lo': 0.707, 'b05': 0.751, 'b25': 0.723, 'b75': 0.642, 'b95': 0.72}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.3, 1.6], [1.5, 1.6], [1.4, 1.6], [1.4, 1.6]], 'cone_width': [1.327, 1.596, 1.81, 1.987, 2.829, 3.001, 3.553, 3.852, 4.407, 4.725, 5.251, 6.053, 5.582, 6.272]}
- calibration offsets (in sigma): {'05': 0.038, '10': -0.004, '25': 0.0, '40': 0.014, '50': 0.04, '60': 0.006, '75': -0.0, '90': -0.006, '95': -0.058}
