# ETH-USD 60s candle generator - report

- generated: 2026-12-27 08:30 UTC
- last closed candle: 2026-12-27 08:30 UTC (staleness 0.0 min)
- this generation of the models went live: 2026-10-03 20:04 UTC (numbers for earlier days are a replay of history, minute by minute, with only the past visible)

## Goal keeper alerts

- reversal agent K=8: recent hit rate is below its long-run level - its next daily contest is widened
- reversal agent K=13: recent hit rate is below its long-run level - its next daily contest is widened

## Win-rate ledger (complete UTC days; archived in ledger/winrate.csv)

win rate (predictions judged) [90% interval, resampling whole days]. `colour_confident`, `colour_strong` and `colour_clear` are selections of `colour_next` and are not counted again in `overall`.

| layer | last day | 7 days | 30 days | all | since go-live | today so far | chance | trend |
|---|---|---|---|---|---|---|---|---|
| chain_end_side | 0.468 (94) | 0.475 (669) [0.451, 0.500] | 0.494 (2868) [0.481, 0.506] | 0.509 (11116) [0.501, 0.518] | 0.508 (8144) [0.499, 0.518] | 0.588 (34) | 0.500 | flat -0.022 (noise 0.027) |
| colour_clear | 0.548 (742) | 0.532 (5280) [0.523, 0.541] | 0.541 (22972) [0.537, 0.546] | 0.531 (90673) [0.527, 0.535] | 0.544 (66435) [0.540, 0.547] | 0.580 (300) | 0.500 | flat -0.017 (noise 0.010) |
| colour_confident | 0.611 (244) | 0.604 (1026) [0.583, 0.627] | 0.585 (4152) [0.573, 0.597] | 0.584 (12414) [0.577, 0.592] | 0.584 (12414) [0.577, 0.592] | 0.662 (139) | 0.500 | flat +0.002 (noise 0.022) |
| colour_next | 0.533 (1431) | 0.528 (10040) [0.524, 0.532] | 0.530 (42902) [0.527, 0.534] | 0.523 (165859) [0.520, 0.526] | 0.531 (121510) [0.528, 0.533] | 0.551 (508) | 0.500 | flat -0.009 (noise 0.007) |
| colour_path | 0.498 (20034) | 0.500 (140560) [0.498, 0.502] | 0.502 (600551) [0.500, 0.503] | 0.501 (2321949) [0.501, 0.502] | 0.501 (1701063) [0.501, 0.502] | 0.514 (7112) | 0.500 | flat -0.002 (noise 0.003) |
| colour_strong | 0.628 (86) | 0.641 (217) [0.596, 0.697] | 0.616 (1058) [0.596, 0.637] | 0.614 (3278) [0.600, 0.627] | 0.614 (3278) [0.600, 0.627] | 0.708 (72) | 0.500 | flat +0.022 (noise 0.043) |
| reversal_k13_next | 0.271 (48) | 0.335 (331) [0.289, 0.387] | 0.319 (1654) [0.300, 0.340] | 0.318 (7272) [0.309, 0.326] | 0.325 (5167) [0.316, 0.335] | 0.286 (21) | 0.079 | flat -0.012 (noise 0.037) |
| reversal_k13_now | 0.527 (55) | 0.570 (395) [0.524, 0.623] | 0.577 (1559) [0.555, 0.599] | 0.576 (5986) [0.566, 0.587] | 0.575 (4514) [0.563, 0.588] | 0.562 (16) | 0.079 | flat -0.044 (noise 0.037) |
| reversal_k3_next | 0.636 (44) | 0.645 (664) [0.622, 0.671] | 0.628 (2966) [0.615, 0.641] | 0.601 (10580) [0.593, 0.608] | 0.604 (8140) [0.596, 0.613] | 0.667 (21) | 0.297 | flat +0.028 (noise 0.026) |
| reversal_k3_now | 0.935 (77) | 0.937 (475) [0.922, 0.949] | 0.937 (1980) [0.928, 0.946] | 0.935 (6912) [0.931, 0.940] | 0.933 (5149) [0.928, 0.939] | 0.963 (27) | 0.297 | flat -0.007 (noise 0.016) |
| reversal_k5_next | 0.458 (48) | 0.476 (798) [0.449, 0.517] | 0.484 (2646) [0.469, 0.501] | 0.486 (8976) [0.477, 0.495] | 0.483 (6986) [0.473, 0.494] | 0.500 (24) | 0.190 | flat -0.033 (noise 0.026) |
| reversal_k5_now | 0.811 (53) | 0.835 (407) [0.812, 0.859] | 0.831 (1671) [0.814, 0.847] | 0.821 (6414) [0.812, 0.829] | 0.815 (4803) [0.806, 0.825] | 0.773 (22) | 0.190 | flat -0.019 (noise 0.026) |
| reversal_k8_next | 0.396 (53) | 0.419 (365) [0.396, 0.446] | 0.406 (1982) [0.389, 0.423] | 0.400 (8677) [0.392, 0.409] | 0.402 (6571) [0.393, 0.412] | 0.345 (29) | 0.122 | flat -0.014 (noise 0.034) |
| reversal_k8_now | 0.653 (49) | 0.721 (376) [0.673, 0.777] | 0.717 (1574) [0.697, 0.739] | 0.701 (6142) [0.690, 0.711] | 0.696 (4555) [0.685, 0.708] | 0.760 (25) | 0.123 | flat -0.042 (noise 0.035) |
| overall | 0.502 (21986) | 0.504 (155080) [0.502, 0.506] | 0.506 (662353) [0.505, 0.508] | 0.505 (2559883) [0.504, 0.505] | 0.506 (1876602) [0.505, 0.506] | 0.519 (7839) | - | flat -0.002 (noise 0.003) |

- colour caller: a colour call is confident / strong when |P(up) - 0.5| is at least [0.0752, 0.1067] (about [144, 36] calls a day); over its last 7 days: {'every_minute': 0.5295, 'levels': [{'threshold': 0.0752, 'calls_per_day': 152.4, 'win_rate': 0.6125}, {'threshold': 0.1067, 'calls_per_day': 39.0, 'win_rate': 0.6606}]}
- cross-venue agent: OKX ETH-USDT-SWAP; its candle was there for 1.0 of the last 24 hours, the head that reads it made 1.0 of the predictions; colour right over 30 days with it: {'n': 42900, 'rate': 0.5306}, without it: None

## By market regime (last 30 days of the record)

| regime | candles | candle score | colour right | confident colour right | 'turn is in' hit rate |
|---|---|---|---|---|---|
| volatility: calm | 15047 | 0.373 | 0.532 (14849) | 0.578 (1960) | 0.777 (2569) |
| volatility: normal | 15047 | 0.382 | 0.530 (14985) | 0.608 (1404) | 0.788 (2393) |
| volatility: wild | 15047 | 0.388 | 0.533 (15007) | 0.573 (1118) | 0.767 (2138) |
| session: Asia 00-08 | 15360 | 0.380 | 0.527 (15300) | 0.591 (1610) | 0.784 (2422) |
| session: Europe 08-13 | 9330 | 0.383 | 0.541 (9287) | 0.601 (934) | 0.770 (1511) |
| session: US 13-21 | 14871 | 0.384 | 0.536 (14690) | 0.594 (1376) | 0.775 (2355) |
| session: late 21-24 | 5580 | 0.374 | 0.518 (5564) | 0.528 (562) | 0.781 (812) |

## The goal: generated candle vs real candle

score = 0.5 x body overlap + 0.5 x range overlap (1.0 = identical candle). `site` is the live generator the site draws, `full` is the complete cloud model, `repeat` and `typical` are naive baselines.

| window | n | site score | full score | repeat | typical | site colour right | site body IoU | site range IoU | body size ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1h | 60 | 0.380 | 0.350 | 0.231 | 0.231 | 0.567 | 0.298 | 0.461 | 1.209 |
| 6h | 360 | 0.377 | 0.370 | 0.254 | 0.299 | 0.552 | 0.273 | 0.481 | 1.184 |
| 24h | 1440 | 0.376 | 0.368 | 0.271 | 0.303 | 0.538 | 0.268 | 0.483 | 1.204 |
| 7d | 10080 | 0.376 | 0.372 | 0.281 | 0.316 | 0.531 | 0.263 | 0.490 | 1.251 |
| 30d | 43200 | 0.381 | 0.376 | 0.296 | 0.331 | 0.531 | 0.264 | 0.498 | 1.233 |

## Every candle of the 15-candle chain, judged from its own open (score / colour right / 90% range held the close)

- 1h: 1: 0.380 / 0.567 / 0.867; 2: 0.369 / 0.517 / 0.883; 3: 0.356 / 0.567 / 0.867; 4: 0.346 / 0.450 / 0.850; 5: 0.352 / 0.533 / 0.867; 6: 0.352 / 0.583 / 0.867; 7: 0.380 / 0.567 / 0.850; 8: 0.346 / 0.517 / 0.883; 9: 0.322 / 0.450 / 0.850; 10: 0.336 / 0.450 / 0.867; 11: 0.346 / 0.533 / 0.883; 12: 0.346 / 0.550 / 0.933; 13: 0.338 / 0.500 / 0.983; 14: 0.343 / 0.500 / 0.967; 15: 0.286 / 0.383 / 0.983
- 6h: 1: 0.377 / 0.552 / 0.892; 2: 0.357 / 0.499 / 0.872; 3: 0.365 / 0.560 / 0.867; 4: 0.353 / 0.482 / 0.867; 5: 0.366 / 0.543 / 0.878; 6: 0.365 / 0.526 / 0.928; 7: 0.355 / 0.493 / 0.914; 8: 0.358 / 0.526 / 0.942; 9: 0.353 / 0.504 / 0.936; 10: 0.348 / 0.482 / 0.947; 11: 0.360 / 0.515 / 0.956; 12: 0.361 / 0.507 / 0.972; 13: 0.348 / 0.471 / 0.992; 14: 0.364 / 0.529 / 0.983; 15: 0.345 / 0.504 / 0.986
- 24h: 1: 0.376 / 0.538 / 0.892; 2: 0.356 / 0.491 / 0.893; 3: 0.364 / 0.528 / 0.888; 4: 0.357 / 0.501 / 0.894; 5: 0.361 / 0.520 / 0.892; 6: 0.359 / 0.523 / 0.899; 7: 0.357 / 0.506 / 0.899; 8: 0.352 / 0.515 / 0.903; 9: 0.352 / 0.500 / 0.905; 10: 0.350 / 0.486 / 0.909; 11: 0.354 / 0.502 / 0.913; 12: 0.359 / 0.508 / 0.916; 13: 0.351 / 0.495 / 0.919; 14: 0.356 / 0.496 / 0.922; 15: 0.354 / 0.507 / 0.924
- 7d: 1: 0.376 / 0.531 / 0.893; 2: 0.360 / 0.486 / 0.899; 3: 0.366 / 0.513 / 0.899; 4: 0.359 / 0.490 / 0.899; 5: 0.363 / 0.504 / 0.899; 6: 0.364 / 0.509 / 0.904; 7: 0.361 / 0.501 / 0.900; 8: 0.359 / 0.501 / 0.900; 9: 0.359 / 0.499 / 0.903; 10: 0.357 / 0.494 / 0.900; 11: 0.358 / 0.495 / 0.901; 12: 0.360 / 0.504 / 0.901; 13: 0.358 / 0.502 / 0.901; 14: 0.360 / 0.505 / 0.901; 15: 0.359 / 0.499 / 0.901
- 30d: 1: 0.381 / 0.531 / 0.895; 2: 0.367 / 0.496 / 0.900; 3: 0.369 / 0.507 / 0.899; 4: 0.366 / 0.498 / 0.900; 5: 0.368 / 0.503 / 0.900; 6: 0.366 / 0.501 / 0.900; 7: 0.365 / 0.502 / 0.900; 8: 0.365 / 0.503 / 0.900; 9: 0.365 / 0.506 / 0.900; 10: 0.364 / 0.501 / 0.900; 11: 0.364 / 0.504 / 0.900; 12: 0.364 / 0.502 / 0.900; 13: 0.364 / 0.505 / 0.900; 14: 0.363 / 0.502 / 0.900; 15: 0.363 / 0.499 / 0.900

## The fixed record: the chain frozen at the start of every 15 minutes, compared at its real price level

- 1h: match 0.101 (body 0.061, range 0.141); 'price stays where it was' would score 0.113; colour right 0.517; typical miss of the close 14.5 bp; chain ended on the right side - of 0 chains; n=60
- 6h: match 0.127 (body 0.082, range 0.173); 'price stays where it was' would score 0.154; colour right 0.538; typical miss of the close 5.9 bp; chain ended on the right side 0.625 of 24 chains; n=360
- 24h: match 0.126 (body 0.083, range 0.170); 'price stays where it was' would score 0.135; colour right 0.511; typical miss of the close 7.0 bp; chain ended on the right side 0.511 of 94 chains; n=1440
- 7d: match 0.123 (body 0.081, range 0.165); 'price stays where it was' would score 0.132; colour right 0.501; typical miss of the close 11.6 bp; chain ended on the right side 0.484 of 669 chains; n=10080
- 30d: match 0.120 (body 0.078, range 0.163); 'price stays where it was' would score 0.133; colour right 0.503; typical miss of the close 13.9 bp; chain ended on the right side 0.495 of 2868 chains; n=43200
- by candle of the chain (match / typical miss of the close in bp): 1: 0.367 / 7.6; 2: 0.192 / 8.3; 3: 0.162 / 10.4; 4: 0.130 / 11.3; 5: 0.118 / 11.9; 6: 0.122 / 13.4; 7: 0.102 / 14.1; 8: 0.099 / 15.9; 9: 0.090 / 16.2; 10: 0.077 / 17.5; 11: 0.078 / 17.6; 12: 0.074 / 18.3; 13: 0.069 / 18.8; 14: 0.063 / 19.2; 15: 0.061 / 19.8

## Reversal agents

- a swing point of size K = highest high / lowest low of K candles on each side
- `now`: the turn is in (a swing point at the candle that just closed, give or take one); `next`: a turn is coming (a swing point in one of the next three candles). A call is a hit if that happens.
- an agent picks its own confidence threshold: the best hit rate of its last 7 days among thresholds that keep 48 calls a day
- **K=3**: model 1796860800, labels learned 210504, probability skill vs chance 0.2317, widened contest next: False
  - now: threshold 0.8395, hit rate recent 0.9353 / long run 0.9385
    - 6h: 16 calls (65 a day), hit rate 0.938, chance 0.337, naive rule 0.569, lift 2.79x
    - 24h: 78 calls (78 a day), hit rate 0.936, chance 0.307, naive rule 0.539, lift 3.05x
    - 7d: 476 calls (68 a day), hit rate 0.939, chance 0.304, naive rule 0.533, lift 3.09x
    - 30d: 1987 calls (66 a day), hit rate 0.937, chance 0.304, naive rule 0.527, lift 3.09x
  - next: threshold 0.5885, hit rate recent 0.6587 / long run 0.6409
    - 6h: 15 calls (61 a day), hit rate 0.600, chance 0.337, lift 1.78x
    - 24h: 54 calls (54 a day), hit rate 0.630, chance 0.307, lift 2.05x
    - 7d: 639 calls (91 a day), hit rate 0.643, chance 0.304, lift 2.12x
    - 30d: 2961 calls (99 a day), hit rate 0.627, chance 0.304, lift 2.06x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 563, 0.517; 0.35: 536, 0.542; 0.40: 509, 0.564; 0.45: 457, 0.609; 0.50: 397, 0.664; 0.55: 345, 0.718; 0.60: 297, 0.763; 0.65: 246, 0.802; 0.70: 192, 0.841; 0.75: 144, 0.879; 0.80: 98, 0.916; 0.85: 49, 0.947; 0.90: 2, 0.926
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 609, 0.440; 0.35: 514, 0.482; 0.40: 422, 0.519; 0.45: 339, 0.554; 0.50: 250, 0.576; 0.55: 128, 0.612; 0.60: 31, 0.637; 0.65: 4, 0.702
- **K=5**: model 1797552000, labels learned 210502, probability skill vs chance 0.2238, widened contest next: False
  - now: threshold 0.7013, hit rate recent 0.8095 / long run 0.8322
    - 6h: 14 calls (57 a day), hit rate 0.857, chance 0.186, naive rule 0.458, lift 4.62x
    - 24h: 53 calls (53 a day), hit rate 0.792, chance 0.184, naive rule 0.427, lift 4.31x
    - 7d: 409 calls (58 a day), hit rate 0.831, chance 0.196, naive rule 0.456, lift 4.24x
    - 30d: 1672 calls (56 a day), hit rate 0.830, chance 0.194, naive rule 0.443, lift 4.27x
  - next: threshold 0.4737, hit rate recent 0.4935 / long run 0.4873
    - 6h: 13 calls (53 a day), hit rate 0.462, chance 0.186, lift 2.49x
    - 24h: 53 calls (53 a day), hit rate 0.491, chance 0.184, lift 2.67x
    - 7d: 755 calls (108 a day), hit rate 0.482, chance 0.196, lift 2.46x
    - 30d: 2654 calls (88 a day), hit rate 0.484, chance 0.194, lift 2.49x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 421, 0.439; 0.35: 377, 0.478; 0.40: 312, 0.538; 0.45: 251, 0.598; 0.50: 195, 0.649; 0.55: 146, 0.702; 0.60: 113, 0.745; 0.65: 84, 0.782; 0.70: 54, 0.835; 0.75: 24, 0.864; 0.80: 1, 0.971
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 356, 0.399; 0.35: 268, 0.438; 0.40: 174, 0.473; 0.45: 79, 0.498; 0.50: 21, 0.552; 0.55: 4, 0.473; 0.60: 0, 0.500
- **K=8**: model 1798329600, labels learned 210499, probability skill vs chance 0.2011, widened contest next: True
  - now: threshold 0.5752, hit rate recent 0.7036 / long run 0.7204
    - 6h: 18 calls (74 a day), hit rate 0.833, chance 0.127, naive rule 0.376, lift 6.55x
    - 24h: 54 calls (54 a day), hit rate 0.685, chance 0.119, naive rule 0.348, lift 5.76x
    - 7d: 385 calls (55 a day), hit rate 0.717, chance 0.124, naive rule 0.381, lift 5.80x
    - 30d: 1580 calls (53 a day), hit rate 0.719, chance 0.127, naive rule 0.379, lift 5.67x
  - next: threshold 0.3814, hit rate recent 0.3772 / long run 0.4131
    - 6h: 18 calls (74 a day), hit rate 0.500, chance 0.127, lift 3.93x
    - 24h: 61 calls (61 a day), hit rate 0.311, chance 0.119, lift 2.62x
    - 7d: 374 calls (53 a day), hit rate 0.414, chance 0.124, lift 3.35x
    - 30d: 1993 calls (66 a day), hit rate 0.405, chance 0.127, lift 3.19x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 279, 0.417; 0.35: 224, 0.471; 0.40: 167, 0.533; 0.45: 122, 0.588; 0.50: 91, 0.633; 0.55: 68, 0.680; 0.60: 47, 0.730; 0.65: 28, 0.764; 0.70: 11, 0.787; 0.75: 0, 0.636
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 178, 0.362; 0.35: 98, 0.392; 0.40: 34, 0.413; 0.45: 8, 0.472; 0.50: 1, 0.457
- **K=13**: model 1798156800, labels learned 210494, probability skill vs chance 0.1675, widened contest next: True
  - now: threshold 0.4773, hit rate recent 0.5363 / long run 0.5753
    - 6h: 12 calls (50 a day), hit rate 0.583, chance 0.080, naive rule 0.341, lift 7.32x
    - 24h: 51 calls (52 a day), hit rate 0.569, chance 0.075, naive rule 0.300, lift 7.61x
    - 7d: 397 calls (57 a day), hit rate 0.562, chance 0.078, naive rule 0.329, lift 7.19x
    - 30d: 1555 calls (52 a day), hit rate 0.577, chance 0.081, naive rule 0.327, lift 7.09x
  - next: threshold 0.295, hit rate recent 0.3097 / long run 0.3285
    - 6h: 13 calls (54 a day), hit rate 0.462, chance 0.080, lift 5.79x
    - 24h: 53 calls (54 a day), hit rate 0.302, chance 0.075, lift 4.04x
    - 7d: 339 calls (49 a day), hit rate 0.327, chance 0.078, lift 4.19x
    - 30d: 1659 calls (55 a day), hit rate 0.318, chance 0.081, lift 3.91x
  - now, what each threshold would give (threshold: calls a day, hit rate): 0.30: 161, 0.398; 0.35: 113, 0.464; 0.40: 81, 0.512; 0.45: 60, 0.559; 0.50: 42, 0.594; 0.55: 27, 0.632; 0.60: 13, 0.654; 0.65: 3, 0.667; 0.70: 0, 0.600
  - next, what each threshold would give (threshold: calls a day, hit rate): 0.30: 64, 0.315; 0.35: 22, 0.347; 0.40: 5, 0.356; 0.45: 1, 0.345

## Probability quality (full model)

| window | pinball x1e5 | skill vs empirical | cov 90% | cov 50% | Brier | dir acc | vol corr |
|---|---|---|---|---|---|---|---|
| 1h | 16.319 | 1.12% | 0.850 | 0.500 | 0.249 | 0.550 | 0.178 |
| 6h | 10.472 | 1.73% | 0.886 | 0.494 | 0.249 | 0.560 | 0.407 |
| 24h | 11.313 | 1.80% | 0.886 | 0.492 | 0.250 | 0.511 | 0.354 |
| 7d | 19.603 | 2.98% | 0.899 | 0.499 | 0.250 | 0.514 | 0.514 |
| 30d | 23.956 | 3.62% | 0.900 | 0.500 | 0.250 | 0.515 | 0.691 |

## Per-agent pinball loss x1e5

| window | empirical | ewma | garch | har | bocpd | hmm | online_qr | lgbm | ensemble | calibrated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1h | 16.504 | 16.349 | 16.329 | 16.517 | 16.558 | 16.034 | 16.299 | 16.541 | 16.344 | 16.319 |
| 6h | 10.657 | 10.516 | 10.507 | 10.539 | 10.696 | 10.967 | 10.425 | 10.474 | 10.455 | 10.472 |
| 24h | 11.521 | 11.399 | 11.391 | 11.351 | 11.664 | 11.846 | 11.286 | 11.280 | 11.289 | 11.313 |
| 7d | 20.205 | 19.804 | 19.821 | 19.664 | 20.195 | 19.928 | 19.605 | 19.564 | 19.575 | 19.603 |
| 30d | 24.856 | 24.222 | 24.204 | 23.994 | 24.588 | 24.471 | 23.943 | 23.895 | 23.914 | 23.956 |

## Next candle

- candle starting 2026-12-27 08:30 UTC, last close 1596.23
- P(up) 0.5114, return quantiles (bp): {'05': -9.446, '10': -7.196, '25': -3.924, '40': -1.381, '50': 0.175, '60': 1.543, '75': 4.249, '90': 8.229, '95': 10.885}
- changepoint probability 0.0652, regime age 48.1 min
- agent weights: empirical 0.048, ewma 0.125, garch 0.149, har 0.139, bocpd 0.020, hmm 0.006, online_qr 0.279, lgbm 0.236

## Learning log

- 2026-12-25 00:00 UTC: {"garch": {"alpha": 0.0728, "beta": 0.8799}, "hmm": {"sd_bp": [5.56, 11.78, 33.27], "stay": [0.956, 0.853, 0.404]}, "lgbm": {"challenger_loss": 0.24675, "champion_loss": 0.24681, "promoted": true}, "reversal_k3": {"challenger_loss": 0.48563, "challengers": 1, "chance_loss": 0.61198, "widened": false, "champion_loss": 0.48373, "promoted": false}, "reversal_k5": {"challenger_loss": 0.3807, "challengers": 1, "chance_loss": 0.49569, "widened": false, "champion_loss": 0.37812, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28428, "challengers": 1, "chance_loss": 0.38114, "widened": false, "champion_loss": 0.28392, "promoted": false}, "reversal_k13": {"challenger_loss": 0.19843, "challengers": 3, "chance_loss": 0.27535, "widened": true, "champion_loss": 0.1991, "promoted": true}}
- 2026-12-25 12:00 UTC: {"garch": {"alpha": 0.0507, "beta": 0.9285}, "hmm": {"sd_bp": [5.6, 11.96, 30.89], "stay": [0.958, 0.838, 0.385]}}
- 2026-12-26 00:00 UTC: {"garch": {"alpha": 0.0461, "beta": 0.9383}, "hmm": {"sd_bp": [5.44, 11.8, 31.35], "stay": [0.956, 0.831, 0.367]}, "lgbm": {"challenger_loss": 0.24989, "champion_loss": 0.24985, "promoted": false}, "reversal_k3": {"challenger_loss": 0.4885, "challengers": 1, "chance_loss": 0.61797, "widened": false, "champion_loss": 0.48602, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37985, "challengers": 1, "chance_loss": 0.50162, "widened": false, "champion_loss": 0.37846, "promoted": false}, "reversal_k8": {"challenger_loss": 0.28422, "challengers": 1, "chance_loss": 0.38583, "widened": false, "champion_loss": 0.28417, "promoted": false}, "reversal_k13": {"challenger_loss": 0.20844, "challengers": 3, "chance_loss": 0.27973, "widened": true, "champion_loss": 0.2075, "promoted": false}}
- 2026-12-26 12:00 UTC: {"garch": {"alpha": 0.0475, "beta": 0.9397}, "hmm": {"sd_bp": [5.17, 11.27, 30.61], "stay": [0.958, 0.837, 0.344]}}
- 2026-12-27 00:00 UTC: {"garch": {"alpha": 0.0548, "beta": 0.9344}, "hmm": {"sd_bp": [4.69, 10.66, 28.97], "stay": [0.961, 0.842, 0.374]}, "lgbm": {"challenger_loss": 0.24472, "champion_loss": 0.24468, "promoted": false}, "reversal_k3": {"challenger_loss": 0.48401, "challengers": 1, "chance_loss": 0.61537, "widened": false, "champion_loss": 0.48231, "promoted": false}, "reversal_k5": {"challenger_loss": 0.37586, "challengers": 1, "chance_loss": 0.49371, "widened": false, "champion_loss": 0.3739, "promoted": false}, "reversal_k8": {"challenger_loss": 0.27368, "challengers": 3, "chance_loss": 0.37512, "widened": true, "champion_loss": 0.27411, "promoted": true}, "reversal_k13": {"challenger_loss": 0.19974, "challengers": 3, "chance_loss": 0.27073, "widened": true, "champion_loss": 0.19954, "promoted": false}}
- HMM volatility states (sd, bp per minute): [4.69, 10.66, 28.97], current probabilities: [0.966, 0.032, 0.002]
- live generator: {'versions': 60, 'latest_effective': '2026-12-27 08:40 UTC', 'rows': 2880, 'fit_r2': {'logit_p': 0.49, 'l_abs': 0.694, 'l_hi': 0.734, 'l_lo': 0.696, 'b05': 0.753, 'b25': 0.736, 'b75': 0.656, 'b95': 0.724}}
- goal tuner (multipliers that currently maximise the candle score): {'body_scale': 1.2, 'reach_scale': 1.4, 'ahead': [[1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.4, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6], [1.3, 1.6], [1.4, 1.6]], 'cone_width': [1.745, 2.319, 2.527, 2.562, 2.349, 2.754, 2.616, 2.894, 2.937, 3.086, 3.042, 2.988, 3.045, 3.222]}
- calibration offsets (in sigma): {'05': 0.0245, '10': 0.039, '25': 0.0225, '40': 0.046, '50': 0.065, '60': 0.044, '75': 0.0675, '90': 0.051, '95': -0.0045}
