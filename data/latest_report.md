# Guatemala flight scan

35,393 trip combinations across 90 US airports, 2026-12-08T05:39:49+00:00 UTC.

All-in = Google Flights fare + ESTIMATED checked bag. Rows marked `guess` use a pessimistic placeholder and need verifying.

| # | All-in | Match | Fare | Bag | Route | Dates | Days | Airlines | Stops | Bag est |
|--:|-------:|------:|-----:|----:|-------|-------|-----:|----------|------:|---------|
| 1 | **$413** | 34 cheapest-only | $287 | $126 | IAH<->GUA | 2027-01-13 -> 2027-02-03 | 21 | Frontier | 1 | stale |
| 2 | **$415** | 34 cheapest-only | $289 | $126 | IAH<->GUA | 2027-01-09 -> 2027-02-03 | 25 | Frontier | 1 | stale |
| 3 | **$426** | 34 cheapest-only | $300 | $126 | IAH<->GUA | 2027-01-06 -> 2027-02-03 | 28 | Frontier | 1 | stale |
| 4 | **$437** | 34 cheapest-only | $311 | $126 | DFW<->GUA | 2027-01-13 -> 2027-02-03 | 21 | Frontier | 1 | stale |
| 5 | **$437** | 34 cheapest-only | $311 | $126 | IAH->GUA / GUA->DFW | 2027-01-06 -> 2027-02-03 | 28 | Frontier | 2 | stale |
| 6 | **$441** | 15 cheapest-only | $315 | $126 | PHL<->GUA | 2027-01-06 -> 2027-02-03 | 28 | Frontier | 1 | stale |
| 7 | **$442** | 15 cheapest-only | $316 | $126 | TPA->GUA / GUA->BOS | 2027-01-05 -> 2027-01-29 | 24 | Frontier | 2 | stale |
| 8 | **$443** | 34 cheapest-only | $317 | $126 | DFW<->GUA | 2027-01-09 -> 2027-02-03 | 25 | Frontier | 1 | stale |
| 9 | **$459** | 0 cheapest-only | $351 | $108 | TPA->GUA / GUA->MSY | 2027-01-05 -> 2027-01-25 | 20 | Frontier, United | 2 | stale |
| 10 | **$460** | 15 cheapest-only | $347 | $113 | TPA->GUA / GUA->MSY | 2027-01-05 -> 2027-01-28 | 23 | Frontier, American | 2 | stale |
| 11 | **$471** | 15 cheapest-only | $411 | $60 | BOS<->GUA | 2027-01-12 -> 2027-02-03 | 22 | COPA | 1 | stale |
| 12 | **$473** | 15 cheapest-only | $383 | $90 | TPA<->GUA | 2026-12-31 -> 2027-01-21 | 21 | United | 1 | stale |
| 13 | **$488** | 15 cheapest-only | $350 | $138 | TPA->GUA / GUA->EWR | 2027-01-05 -> 2027-02-02 | 28 | Frontier, Arajet | 2 | guess |
| 14 | **$488** | 15 cheapest-only | $388 | $100 | TPA<->GUA | 2027-01-12 -> 2027-02-02 | 21 | American | 2 | stale |
| 15 | **$495** | 15 cheapest-only | $387 | $108 | LGA->GUA / GUA->TPA | 2027-01-13 -> 2027-02-04 | 22 | Frontier, Delta | 2 | stale |
| 16 | **$516** | 15 cheapest-only | $421 | $95 | TPA->GUA / GUA->MSY | 2026-12-28 -> 2027-01-25 | 28 | American, United | 3 | stale |
| 17 | **$534** | 15 cheapest-only | $434 | $100 | MCO<->GUA | 2026-12-30 -> 2027-01-20 | 21 | Avianca | 1 | stale |
| 18 | **$545** | 50 partial | $419 | $126 | DEN<->GUA | 2027-01-10 -> 2027-01-31 | 21 | Frontier | 1 | stale |
| 19 | **$558** | 50 partial | $432 | $126 | DEN<->GUA | 2027-01-07 -> 2027-01-28 | 21 | Frontier | 1 | stale |
| 20 | **$580** | 50 partial | $454 | $126 | DEN<->GUA | 2027-01-06 -> 2027-01-27 | 21 | Frontier | 1 | stale |
| 21 | **$616** | 50 partial | $516 | $100 | MSY->GUA / GUA->BOS | 2026-12-08 -> 2026-12-28 | 20 | American | 3 | stale |
| 22 | **$616** | 50 partial | $516 | $100 | BNA->GUA / GUA->BOS | 2026-12-08 -> 2026-12-28 | 20 | American | 3 | stale |
| 23 | **$616** | 50 partial | $521 | $95 | MSY->GUA / GUA->BOS | 2026-12-08 -> 2026-12-31 | 23 | American, United | 3 | stale |
| 24 | **$616** | 50 partial | $521 | $95 | BNA->GUA / GUA->BOS | 2026-12-08 -> 2026-12-31 | 23 | American, United | 3 | stale |
| 25 | **$622** | 50 partial | $522 | $100 | MSY->GUA / GUA->BOS | 2026-12-08 -> 2026-12-27 | 19 | American | 3 | stale |
| 26 | **$787** | 100 ideal | $687 | $100 | DEN<->GUA | 2026-12-08 -> 2026-12-29 | 21 | American | 1 | stale |
