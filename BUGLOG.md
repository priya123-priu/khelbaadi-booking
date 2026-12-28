# Task 2: Booking Engine Bug Fixes

| # | Complaint | What the customer saw | Cause | What I changed | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | No 11 pm slot on Saturday at Vijay Nagar, although it is open till midnight on Friday and Saturday. | `src/slots.js`, `openHours`: it always used `venue.closes` (23:00) and never read `venue.lateClose` (rules, section 1). | On the days listed in `lateClose`, use its closing time. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | A Thursday 5 pm game cost Rs 800 instead of Rs 1,400. | `src/pricing.js`, `priceFor`: `hour > 17` left out 17:00, but peak starts at 17:00 (section 2). | Changed it to `hour >= 17`. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | A valid number typed with +91 was rejected. | `src/phone.js`, `normalisePhone`: it removed only spaces, so `+91` and hyphens failed the 10-digit check (section 4). | Remove spaces and hyphens, then `+91`, `91` (12 digits) or `0` (11 digits). | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## Test results (`npm test`, 39 tests)

| | Passing | Failing |
| --- | --- | --- |
| Before | 22 | 17 |
| After | 25 | 14 |

No test that passed before fails now. The 14 remaining failures were already failing and are outside these three complaints.

## Screenshots

The demo clock was Friday 18 December 2026, 4:30 pm, with the computer in India time.

| Complaint | Before | After |
| --- | --- | --- |
| C2: Saturday 11 pm slot | ![before](docs/before-c2-saturday-11pm.png) | ![after](docs/after-c2-saturday-11pm.png) |
| C3: Thursday 5 pm price | ![before](docs/before-c3-thursday-5pm.png) | ![after](docs/after-c3-thursday-5pm.png) |
| C5: number with +91 | ![before](docs/before-c5-phone-plus91.png) | ![after](docs/after-c5-phone-plus91.png) |

Prices on the page look 100 times too large (C9). That is a separate bug in `public/format.js` and is not fixed here.
