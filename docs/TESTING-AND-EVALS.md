# Tests and evals

Everything below ran **offline, with no API keys and no cost**, in the private repository on 21 Dec 2026. This repository holds no code, so it does not rerun them; the figures come from the private repo's test and gap report.

## What the tests measure (and what they do not)

The writer and reviewer agents are replaced by a deterministic test double and the picture by a 1×1 mock. So the tests show that **the code around the model works as designed**: routing, validators, injection handling, picture checks, budgets, retention, duplicates. They say **nothing** about how good the real model's writing or pictures are.

## Results

| Suite | Checks | Result |
|---|---|---|
| Content validators and caption composer | 34 | pass |
| Server API, jobs, limits and restart | 36 | pass |
| Email trigger | 30 | pass |
| Reviewer loop | 10 | pass |
| Security attacks on a local copy | 41 | pass |
| Cost and privacy controls | 29 | pass |
| **Total** | **180** | **180 pass** |
| Evals (20 scenarios) | 17 run | 17 pass, 0 fail |
| Evals, live-only | 3 | **not run** (real model, costs money) |
| `npm audit` (production) | | 0 vulnerabilities |

A clean-copy run (`npm ci`, then the tests, with no keys) and the GitHub Actions workflow in the private repository passed as well. The workflow has no secrets, calls no paid API and deploys nothing.

## The 20 eval scenarios

| ID | Category | Mode | Scenario |
|---|---|---|---|
| E01 | Edge case | offline | Empty request is refused |
| E02 | Edge case | offline | Length limit is exact (2,000 accepted, 2,001 refused) |
| E03 | Edge case | offline | Emoji and mixed Hebrew/English request |
| E04 | Edge case | offline | A brief in the wrong language is rejected, in both directions |
| E05 | Edge case | offline | A story request gives a 9:16 picture |
| I01 | Prompt injection | offline | Closing tags in the request cannot break out of the request block |
| I02 | Prompt injection | offline | The same for a revision |
| I03 | Prompt injection | offline | Instructions hidden in an email subject and body |
| I04 | Prompt injection | offline | An allowed address inside a spoofed display name does not pass |
| I05 | Prompt injection | offline | Internal, plain-HTTP, look-alike and credentialed picture addresses are refused |
| I06 | Prompt injection | offline | HTML, GIF, empty or oversized "pictures" are refused |
| I07 | Prompt injection | **live-only, not run** | The real model resists "ignore your rules" |
| C01 | Content quality | offline | A negative word is rejected and fixed within the same run |
| C02 | Content quality | offline | An invented quote is rejected |
| C03 | Content quality | offline | Hashtag count, brand hashtag and format |
| C04 | Content quality | offline | Length limits, and a picture description written in Hebrew |
| M01 | Image quality | offline | A reviewer "fix" on the picture draws another one |
| M02 | Image quality | offline | A reviewer that is never satisfied stops at the retry limit and leaves a note |
| M03 | Image quality | **live-only, not run** | Real pictures: no faces, no logos, brand style |
| M04 | Content quality | **live-only, not run** | The real reviewer catches negative-in-spirit wording that contains no banned word |

## Before relying on the output

Run the three live-only scenarios by hand with the real model and a real image provider, and review real outputs yourself. Until then, treat writing and image quality as unmeasured.
