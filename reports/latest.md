# ETH-USD 60s candle generator - report

- generated: 2026-12-13 07:53 UTC
- last closed candle: 2026-12-13 07:53 UTC (staleness 0.7 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=3: recent hit rate is below its long-run level - its next daily contest is widened
- WIN RATE FALLING: colour_path 0.500 in the last 7 days, -0.004 against the 7 before
- WIN RATE FALLING: overall 0.504 in the last 7 days, -0.004 against the 7 before

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.521 (96) | 0.489 (671) [0.466, 0.512] | 0.507 (2877) [0.494, 0.522] | 0.512 (9782) [0.503, 0.522] | 0.512 (6810) [0.501, 0.524] | 0.387 (31) | 0.500 | flat -0.013 (noise 0.027) |
| colour_clear | 0.548 (775) | 0.544 (5456) [0.535, 0.553] | 0.547 (23564) [0.541, 0.553] | 0.530 (80118) [0.525, 0.534] | 0.544 (55880) [0.541, 0.548] | 0.556 (234) | 0.500 | flat +0.008 (noise 0.010) |
| colour_confident | 0.577 (239) | 0.584 (910) [0.559, 0.611] | 0.566 (4589) [0.555, 0.577] | 0.580 (10414) [0.572, 0.588] | 0.580 (10414) [0.572, 0.588] | 0.727 (44) | 0.500 | flat +0.035 (noise 0.023) |
| colour_next | 0.530 (1435) | 0.527 (10046) [0.519, 0.539] | 0.532 (43051) [0.528, 0.536] | 0.521 (145919) [0.518, 0.524] | 0.531 (101570) [0.528, 0.533] | 0.549 (468) | 0.500 | flat +0.000 (noise 0.007) |
| colour_path | 0.500 (20090) | 0.500 (140644) [0.499, 0.502] | 0.502 (602714) [0.501, 0.503] | 0.501 (2042866) [0.501, 0.502] | 0.502 (1421980) [0.501, 0.502] | 0.519 (6552) | 0.500 | down -0.004 (noise 0.002) |
| colour_strong | 0.610 (82) | 0.603 (234) [0.577, 0.636] | 0.588 (1251) [0.566, 0.610] | 0.611 (2775) [0.596, 0.625] | 0.611 (2775) [0.596, 0.625] | 0.909 (11) | 0.500 | flat -0.025 (noise 0.045) |
| reversal_k13_next | 0.302 (43) | 0.291 (437) [0.263, 0.321] | 0.316 (1838) [0.298, 0.336] | 0.315 (6598) [0.307, 0.324] | 0.323 (4493) [0.313, 0.334] | 0.273 (11) | 0.078 | flat -0.023 (noise 0.031) |
| reversal_k13_now | 0.643 (56) | 0.567 (346) [0.518, 0.611] | 0.577 (1565) [0.552, 0.602] | 0.575 (5265) [0.563, 0.586] | 0.572 (3793) [0.558, 0.586] | 0.643 (14) | 0.078 | flat +0.002 (noise 0.041) |
| reversal_k3_next | 0.615 (65) | 0.601 (805) [0.580, 0.622] | 0.612 (3032) [0.597, 0.626] | 0.596 (9193) [0.588, 0.603] | 0.599 (6753) [0.590, 0.609] | 0.455 (33) | 0.295 | flat -0.043 (noise 0.026) |
| reversal_k3_now | 0.951 (81) | 0.930 (554) [0.913, 0.945] | 0.935 (1883) [0.926, 0.944] | 0.935 (6029) [0.930, 0.940] | 0.932 (4266) [0.926, 0.938] | 0.938 (16) | 0.295 | flat -0.013 (noise 0.018) |
| reversal_k5_next | 0.479 (71) | 0.464 (500) [0.431, 0.502] | 0.483 (1938) [0.463, 0.505] | 0.484 (7469) [0.474, 0.494] | 0.481 (5479) [0.469, 0.494] | 0.429 (35) | 0.187 | flat -0.014 (noise 0.031) |
| reversal_k5_now | 0.886 (70) | 0.809 (441) [0.768, 0.847] | 0.809 (1768) [0.792, 0.826] | 0.817 (5630) [0.809, 0.826] | 0.809 (4019) [0.799, 0.820] | 0.842 (19) | 0.188 | flat -0.018 (noise 0.030) |
| reversal_k8_next | 0.379 (66) | 0.375 (528) [0.340, 0.411] | 0.399 (2194) [0.380, 0.418] | 0.398 (7832) [0.388, 0.406] | 0.398 (5726) [0.388, 0.409] | 0.357 (28) | 0.122 | flat -0.024 (noise 0.031) |
| reversal_k8_now | 0.714 (63) | 0.687 (374) [0.659, 0.712] | 0.688 (1698) [0.668, 0.707] | 0.696 (5438) [0.684, 0.706] | 0.688 (3851) [0.676, 0.701] | 0.611 (18) | 0.122 | flat -0.033 (noise 0.033) |
| overall | 0.505 (22136) | 0.504 (155346) [0.504, 0.505] | 0.506 (664558) [0.505, 0.507] | 0.505 (2252021) [0.504, 0.505] | 0.506 (1568740) [0.505, 0.506] | 0.521 (7225) | - | down -0.004 (noise 0.002) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.07757, 0.1112] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5288, 'levels': [{'threshold': 0.07757, 'calls_per_day': 147.0, 'win_rate': 0.5905}, {'threshold': 0.1112, 'calls_per_day': 36.9, 'win_rate': 0.61}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 43047, 'rate': 0.5325}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15038 | 0.377 | 0.530 (14958) | 0.565 (2006) | 0.761 (2567) |
| volatility: normal | 15037 | 0.385 | 0.535 (14989) | 0.579 (1533) | 0.764 (2348) |
| volatility: wild | 15038 | 0.391 | 0.532 (15007) | 0.557 (1169) | 0.755 (2274) |
| session: Asia 00-08 | 15353 | 0.382 | 0.528 (15300) | 0.559 (1664) | 0.769 (2363) |
| session: Europe 08-13 | 9300 | 0.382 | 0.535 (9261) | 0.588 (1003) | 0.763 (1497) |
| session: US 13-21 | 14880 | 0.391 | 0.537 (14834) | 0.586 (1400) | 0.744 (2429) |
| session: late 21-24 | 5580 | 0.377 | 0.527 (5559) | 0.516 (641) | 0.778 (900) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.415 | 0.407 | 0.306 | 0.306 | 0.550 | 0.311 | 0.519 | 1.454 |
| 6h | 360 | 0.386 | 0.391 | 0.281 | 0.329 | 0.551 | 0.271 | 0.501 | 1.188 |
| 24h | 1440 | 0.385 | 0.384 | 0.303 | 0.341 | 0.524 | 0.260 | 0.510 | 1.197 |
| 7d | 10080 | 0.387 | 0.383 | 0.300 | 0.339 | 0.529 | 0.264 | 0.509 | 1.281 |
| 30d | 43200 | 0.385 | 0.379 | 0.298 | 0.333 | 0.532 | 0.267 | 0.502 | 1.209 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.415 / 0.550 / 0.933; 2: 0.408 / 0.600 / 1.000; 3: 0.388 / 0.550 / 1.000; 4: 0.422 / 0.683 / 1.000; 5: 0.401 / 0.617 / 1.000; 6: 0.407 / 0.650 / 1.000; 7: 0.384 / 0.533 / 0.883; 8: 0.364 / 0.483 / 1.000; 9: 0.354 / 0.433 / 0.533; 10: 0.385 / 0.517 / 1.000; 11: 0.356 / 0.450 / 0.800; 12: 0.365 / 0.500 / 1.000; 13: 0.381 / 0.500 / 0.883; 14: 0.383 / 0.583 / 1.000; 15: 0.393 / 0.583 / 1.000
- 6h: 1: 0.386 / 0.551 / 0.928; 2: 0.381 / 0.553 / 1.000; 3: 0.377 / 0.522 / 0.992; 4: 0.375 / 0.539 / 0.992; 5: 0.366 / 0.483 / 0.986; 6: 0.374 / 0.525 / 0.983; 7: 0.353 / 0.486 / 0.839; 8: 0.373 / 0.539 / 0.989; 9: 0.361 / 0.480 / 0.578; 10: 0.361 / 0.494 / 0.986; 11: 0.364 / 0.514 / 0.811; 12: 0.349 / 0.472 / 0.967; 13: 0.369 / 0.508 / 0.878; 14: 0.365 / 0.539 / 0.964; 15: 0.366 / 0.548 / 1.000
- 24h: 1: 0.385 / 0.524 / 0.910; 2: 0.370 / 0.488 / 0.835; 3: 0.377 / 0.521 / 0.996; 4: 0.378 / 0.522 / 0.998; 5: 0.373 / 0.508 / 0.989; 6: 0.373 / 0.501 / 0.992; 7: 0.373 / 0.508 / 0.912; 8: 0.371 / 0.504 / 0.997; 9: 0.369 / 0.512 / 0.761; 10: 0.370 / 0.500 / 0.997; 11: 0.370 / 0.518 / 0.903; 12: 0.359 / 0.468 / 0.983; 13: 0.370 / 0.495 / 0.931; 14: 0.364 / 0.488 / 0.988; 15: 0.365 / 0.502 / 0.834
- 7d: 1: 0.387 / 0.529 / 0.897; 2: 0.373 / 0.495 / 0.890; 3: 0.375 / 0.507 / 0.905; 4: 0.372 / 0.498 / 0.902; 5: 0.374 / 0.503 / 0.908; 6: 0.373 / 0.503 / 0.904; 7: 0.373 / 0.505 / 0.900; 8: 0.371 / 0.498 / 0.908; 9: 0.371 / 0.506 / 0.901; 10: 0.370 / 0.498 / 0.900; 11: 0.372 / 0.509 / 0.897; 12: 0.369 / 0.493 / 0.923; 13: 0.370 / 0.502 / 0.917; 14: 0.369 / 0.498 / 0.917; 15: 0.371 / 0.508 / 0.909
- 30d: 1: 0.385 / 0.532 / 0.898; 2: 0.370 / 0.493 / 0.897; 3: 0.373 / 0.510 / 0.900; 4: 0.369 / 0.498 / 0.899; 5: 0.371 / 0.504 / 0.901; 6: 0.368 / 0.499 / 0.900; 7: 0.369 / 0.504 / 0.899; 8: 0.369 / 0.506 / 0.900; 9: 0.367 / 0.501 / 0.896; 10: 0.368 / 0.506 / 0.900; 11: 0.368 / 0.507 / 0.899; 12: 0.367 / 0.502 / 0.900; 13: 0.366 / 0.502 / 0.900; 14: 0.366 / 0.502 / 0.900; 15: 0.366 / 0.501 / 0.898

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.164 (body 0.107, range 0.222); 'price stays where it was' would score 0.090; colour right 0.567; typical miss of the close 6.1 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.130 (body 0.086, range 0.174); 'price stays where it was' would score 0.135; colour right 0.500; typical miss of the close 8.5 bp; chain ended on the right side 0.417 of 24 chains; n=360
- 24h: match 0.133 (body 0.086, range 0.179); 'price stays where it was' would score 0.151; colour right 0.495; typical miss of the close 7.4 bp; chain ended on the right side 0.469 of 96 chains; n=1440
- 7d: match 0.124 (body 0.080, range 0.168); 'price stays where it was' would score 0.139; colour right 0.506; typical miss of the close 14.2 bp; chain ended on the right side 0.493 of 671 chains; n=10080
- 30d: match 0.125 (body 0.081, range 0.169); 'price stays where it was' would score 0.137; colour right 0.504; typical miss of the close 14.6 bp; chain ended on the right side 0.506 of 2877 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.373 / 7.9; 2: 0.201 / 8.9; 3: 0.165 / 11.3; 4: 0.134 / 11.9; 5: 0.120 / 12.6; 6: 0.121 / 14.5; 7: 0.113 / 14.8; 8: 0.101 / 16.9; 9: 0.089 / 17.4; 10: 0.081 / 18.4; 11: 0.083 / 18.6; 12: 0.080 / 19.4; 13: 0.074 / 19.4; 14: 0.072 / 20.0; 15: 0.065 / 21.0

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 190307, probability skill vs chance 0.2269, widened contest next: True
  - now: threshold 0.8428, hit rate recent 0.9503 / long run 0.9344
    - 6h: 14 calls (57 a day), hit rate 0.929, chance 0.289, naive rule 0.480, lift 3.22x
    - 24h: 72 calls (72 a day), hit rate 0.931, chance 0.312, naive rule 0.523, lift 2.98x
    - 7d: 540 calls (77 a day), hit rate 0.931, chance 0.302, naive rule 0.514, lift 3.08x
    - 30d: 1879 calls (63 a day), hit rate 0.935, chance 0.298, naive rule 0.515, lift 3.13x
  - next: threshold 0.5659, hit rate recent 0.5594 / long run 0.603
    - 6h: 27 calls (110 a day), hit rate 0.444, chance 0.289, lift 1.54x
    - 24h: 79 calls (79 a day), hit rate 0.544, chance 0.312, lift 1.74x
    - 7d: 801 calls (114 a day), hit rate 0.600, chance 0.302, lift 1.99x
    - 30d: 3052 calls (102 a day), hit rate 0.610, chance 0.298, lift 2.05x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 560, 0.511; 0.35: 532, 0.535; 0.40: 500, 0.562; 0.45: 447, 0.611; 0.50: 391, 0.665; 0.55: 341, 0.715; 0.60: 292, 0.763; 0.65: 241, 0.796; 0.70: 190, 0.830; 0.75: 145, 0.869; 0.80: 98, 0.907; 0.85: 40, 0.953; 0.90: 1, 0.872
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 589, 0.440; 0.35: 493, 0.481; 0.40: 392, 0.522; 0.45: 306, 0.555; 0.50: 212, 0.580; 0.55: 94, 0.605; 0.60: 17, 0.623; 0.65: 2, 0.727
- **K=5**: model 1797033600, labels learned 190305, probability skill vs chance 0.2105, widened contest next: False
  - now: threshold 0.699, hit rate recent 0.8617 / long run 0.8182
    - 6h: 16 calls (65 a day), hit rate 0.875, chance 0.190, naive rule 0.431, lift 4.61x
    - 24h: 66 calls (66 a day), hit rate 0.848, chance 0.199, naive rule 0.438, lift 4.27x
    - 7d: 442 calls (63 a day), hit rate 0.810, chance 0.189, naive rule 0.421, lift 4.29x
    - 30d: 1762 calls (59 a day), hit rate 0.810, chance 0.190, naive rule 0.426, lift 4.26x
  - next: threshold 0.456, hit rate recent 0.4632 / long run 0.4677
    - 6h: 24 calls (98 a day), hit rate 0.500, chance 0.190, lift 2.63x
    - 24h: 85 calls (85 a day), hit rate 0.447, chance 0.199, lift 2.25x
    - 7d: 524 calls (75 a day), hit rate 0.464, chance 0.189, lift 2.46x
    - 30d: 1956 calls (65 a day), hit rate 0.483, chance 0.190, lift 2.54x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 422, 0.430; 0.35: 377, 0.470; 0.40: 307, 0.536; 0.45: 246, 0.597; 0.50: 191, 0.647; 0.55: 148, 0.687; 0.60: 116, 0.729; 0.65: 89, 0.768; 0.70: 56, 0.816; 0.75: 24, 0.853; 0.80: 2, 0.917
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 333, 0.402; 0.35: 252, 0.430; 0.40: 160, 0.459; 0.45: 65, 0.488; 0.50: 14, 0.545; 0.55: 2, 0.492
- **K=8**: model 1796601600, labels learned 190302, probability skill vs chance 0.1928, widened contest next: False
  - now: threshold 0.593, hit rate recent 0.6862 / long run 0.6916
    - 6h: 15 calls (62 a day), hit rate 0.600, chance 0.117, naive rule 0.342, lift 5.12x
    - 24h: 63 calls (63 a day), hit rate 0.667, chance 0.123, naive rule 0.357, lift 5.40x
    - 7d: 373 calls (53 a day), hit rate 0.681, chance 0.122, naive rule 0.353, lift 5.59x
    - 30d: 1693 calls (56 a day), hit rate 0.688, chance 0.124, naive rule 0.360, lift 5.55x
  - next: threshold 0.3631, hit rate recent 0.3625 / long run 0.383
    - 6h: 21 calls (86 a day), hit rate 0.381, chance 0.117, lift 3.25x
    - 24h: 74 calls (75 a day), hit rate 0.338, chance 0.123, lift 2.74x
    - 7d: 537 calls (77 a day), hit rate 0.372, chance 0.122, lift 3.06x
    - 30d: 2210 calls (74 a day), hit rate 0.399, chance 0.124, lift 3.22x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.410; 0.35: 224, 0.466; 0.40: 171, 0.526; 0.45: 123, 0.578; 0.50: 92, 0.624; 0.55: 71, 0.662; 0.60: 48, 0.708; 0.65: 28, 0.754; 0.70: 10, 0.767; 0.75: 0, 0.692
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 165, 0.364; 0.35: 95, 0.396; 0.40: 39, 0.420; 0.45: 11, 0.495; 0.50: 2, 0.576; 0.55: 0, 0.429
- **K=13**: model 1796515200, labels learned 190297, probability skill vs chance 0.1805, widened contest next: False
  - now: threshold 0.4818, hit rate recent 0.6415 / long run 0.5762
    - 6h: 13 calls (54 a day), hit rate 0.615, chance 0.065, naive rule 0.286, lift 9.44x
    - 24h: 55 calls (56 a day), hit rate 0.618, chance 0.082, naive rule 0.328, lift 7.50x
    - 7d: 339 calls (49 a day), hit rate 0.572, chance 0.078, naive rule 0.297, lift 7.30x
    - 30d: 1558 calls (52 a day), hit rate 0.577, chance 0.080, naive rule 0.309, lift 7.22x
  - next: threshold 0.3224, hit rate recent 0.304 / long run 0.3064
    - 6h: 8 calls (33 a day), hit rate 0.375, chance 0.065, lift 5.75x
    - 24h: 42 calls (42 a day), hit rate 0.262, chance 0.082, lift 3.18x
    - 7d: 428 calls (61 a day), hit rate 0.294, chance 0.078, lift 3.75x
    - 30d: 1841 calls (61 a day), hit rate 0.316, chance 0.080, lift 3.95x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 160, 0.401; 0.35: 114, 0.461; 0.40: 80, 0.518; 0.45: 57, 0.563; 0.50: 40, 0.593; 0.55: 24, 0.631; 0.60: 10, 0.638; 0.65: 2, 0.562
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.316; 0.35: 21, 0.367; 0.40: 4, 0.392; 0.45: 0, 0.385

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 13.643 | 1.85% | 0.933 | 0.500 | 0.248 | 0.567 | 0.273 |
| 6h | 13.570 | 3.02% | 0.919 | 0.506 | 0.247 | 0.565 | 0.424 |
| 24h | 11.735 | 3.64% | 0.910 | 0.499 | 0.248 | 0.537 | 0.449 |
| 7d | 23.256 | 2.68% | 0.901 | 0.501 | 0.250 | 0.520 | 0.590 |
| 30d | 25.565 | 4.18% | 0.900 | 0.500 | 0.250 | 0.512 | 0.710 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 13.900 | 13.959 | 13.920 | 13.922 | 14.167 | 14.193 | 13.802 | 13.608 | 13.725 | 13.643 |
| 6h | 13.992 | 14.163 | 13.833 | 13.617 | 14.414 | 14.088 | 13.642 | 13.554 | 13.588 | 13.570 |
| 24h | 12.179 | 11.999 | 11.971 | 11.780 | 12.171 | 12.611 | 11.733 | 11.700 | 11.726 | 11.735 |
| 7d | 23.895 | 23.460 | 23.472 | 23.284 | 23.863 | 23.814 | 23.249 | 23.199 | 23.219 | 23.256 |
| 30d | 26.681 | 25.829 | 25.771 | 25.593 | 26.165 | 26.069 | 25.547 | 25.509 | 25.522 | 25.565 |

## Next candle

- candle starting 2026-12-13 07:53 UTC, last close 1492.74
- P(up) 0.5315, return quantiles (bp): {'05': -6.535, '10': -4.234, '25': -2.647, '40': -0.866, '50': 0.388, '60': 1.005, '75': 2.912, '90': 5.556, '95': 7.664}
- changepoint probability 0.0522, regime age 66.6 min
- agent weights: empirical 0.012, ewma 0.013, garch 0.051, har 0.210, bocpd 0.004, hmm 0.004, online_qr 0.261, lgbm 0.445

## Learning log

- 2026-12-11 00:00 UTC: {"garch": {"alpha": 0.0778, "beta": 0.874}, "hmm": {"sd_bp": [6.77, 13.75, 39.9], "stay": [0.958, 0.899, 0.591]}, "lgbm": {"challenger_loss": 0.2469, "champion_loss": 0.24705, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48632, "challengers": 1, "chance_loss": 0.61292, "widened": false, "champion_loss": 0.48372, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37372, "challengers": 3, "chance_loss": 0.48222, "widened": true, "champion_loss": 0.37389, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2752, "challengers": 1, "chance_loss": 0.37169, "widened": false, "champion_loss": 0.27399, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19271, "challengers": 1, "chance_loss": 0.26445, "widened": false, "champion_loss": 0.19102, "promoted": false}}
- 2026-12-11 12:00 UTC: {"garch": {"alpha": 0.0804, "beta": 0.8737}, "hmm": {"sd_bp": [6.71, 13.34, 36.71], "stay": [0.961, 0.891, 0.664]}}
- 2026-12-12 00:00 UTC: {"garch": {"alpha": 0.0853, "beta": 0.8708}, "hmm": {"sd_bp": [6.5, 12.79, 35.95], "stay": [0.966, 0.894, 0.679]}, "lgbm": {"challenger_loss": 0.25136, "champion_loss": 0.25135, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48706, "challengers": 1, "chance_loss": 0.60819, "widened": false, "champion_loss": 0.48382, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37204, "challengers": 3, "chance_loss": 0.47932, "widened": true, "champion_loss": 0.37226, "promoted": true}, "reversal_k8": {"challenger_loss": 0.2778, "challengers": 1, "chance_loss": 0.371, "widened": false, "champion_loss": 0.27568, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19793, "challengers": 1, "chance_loss": 0.27164, "widened": false, "champion_loss": 0.19636, "promoted": false}}
- 2026-12-12 12:00 UTC: {"garch": {"alpha": 0.0863, "beta": 0.8842}, "hmm": {"sd_bp": [5.81, 11.93, 34.33], "stay": [0.963, 0.903, 0.688]}}
- 2026-12-13 00:00 UTC: {"garch": {"alpha": 0.0847, "beta": 0.8968}, "hmm": {"sd_bp": [4.93, 10.43, 32.08], "stay": [0.96, 0.92, 0.722]}, "lgbm": {"challenger_loss": 0.25014, "champion_loss": 0.25015, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48939, "challengers": 1, "chance_loss": 0.61268, "widened": false, "champion_loss": 0.48578, "promoted": false}, "reversal_k5": {"challenger_loss": 0.38019, "challengers": 1, "chance_loss": 0.48776, "widened": false, "champion_loss": 0.37767, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28587, "challengers": 1, "chance_loss": 0.37372, "widened": false, "champion_loss": 0.28469, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20915, "challengers": 1, "chance_loss": 0.28395, "widened": false, "champion_loss": 0.20869, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.93, 10.43, 32.08], current probabilities: [0.925, 0.073, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-13 08:05 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.437, 'l_abs': 0.676, 'l_hi': 0.737, 'l_lo': 0.656, 'b05': 0.719, 'b25': 0.757, 'b75': 0.645, 'b95': 0.748}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.3, 'reach_scale': 1.3, 'ahead': [[1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.4, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5], [1.3, 1.5]], 'cone_width': [15.372, 1.293, 2.895, 1.267, 1.733, 4.707, 4.211, 139.576, 3.948, 7.264, 2.531, 4.265, 3.704, 33.989]}
- calibration offsets (in sigma): {'05': 0.146, '10': 0.172, '25': 0.03, '40': 0.028, '50': 0.06, '60': -0.008, '75': -0.01, '90': -0.072, '95': -0.066}
