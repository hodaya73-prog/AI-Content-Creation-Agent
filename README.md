<p align="center">
  <img src="https://raw.githubusercontent.com/hodaya73-prog/hodaya73-prog/main/assets/branding-banner.png" alt="sAImplicity — Intelligence meets simplicity" width="100%">
</p>

# AI Content Creation Agent

**From a simple email to ready-to-publish social media content.**

> **Functional AI Prototype & Case Study.** A working prototype that was built, tested locally and documented end to end. The implementation is maintained in a private repository; this repository presents the business case, architecture, automation, security, tests and a demo. It is **not** a production service, and real-model output quality has **not** been measured (see [What is real and what is simulated](#what-is-real-and-what-is-simulated)).

[![Watch the 74-second demo](docs/assets/poster-preview.jpg)](https://hodaya73-prog.github.io/AI-Content-Creation-Agent/)

**▶ [Watch the demo and read the case study](https://hodaya73-prog.github.io/AI-Content-Creation-Agent/)** · 74 seconds · dummy data · every non-real step is labelled

## Business value

Creating one branded post means several separate tasks: finding an idea, writing, generating an image, checking the result against the brand, and fitting it to a platform. This prototype turns those into one email exchange and keeps a person in charge of publishing.

| What the prototype addresses | How |
|---|---|
| Switching between tools | One email in, one email out (text, hashtags, picture, editor link) |
| Brand consistency | A written brand sheet, a banned-words list enforced in code, and a second reviewing agent |
| Invented claims | Any quote attributed to the owner must match the owner's own notes word for word |
| Unplanned AI spend | Three layers of cost caps (per agent session, per post, per day) |
| Data lying around | Configurable retention, deletion on request, and logs without content |

**Value is a hypothesis, not a result.** No time saved, cost per post or engagement figures have been measured, and none are claimed here. [docs/BUSINESS-VALUE.md](docs/BUSINESS-VALUE.md) lists the metrics that would be needed to measure it.

## How it works

```mermaid
flowchart LR
    Mail["Email with a subject tag"] --> Make["Make scenario<br/>(polls the mailbox)"]
    Make -->|"HTTPS, password"| Svc["Node.js service<br/>routing, duplicate check, cost caps"]
    Svc --> Writer["Writer agent"]
    Writer --> Code{"Code validators<br/>length, hashtags, positive wording, quotes"}
    Code -->|"rejected, with fixes"| Writer
    Code --> Rev1{"Reviewer agent<br/>checks the text"}
    Rev1 --> Img["Image provider<br/>host allowlist, JPEG/PNG only"]
    Img --> Rev2{"Reviewer agent<br/>looks at the picture"}
    Rev2 -->|"another picture"| Img
    Rev2 --> Draft["Draft"]
    Draft -->|"email: text, picture, link"| Mail
    Draft --> Editor["Browser editor<br/>text and logo as layers, PNG export"]
```

1. The owner emails a short request to themselves. A tag in the subject starts the agent; ordinary emails are ignored.
2. A **writer agent** drafts a headline, caption, call to action, hashtags and a picture description in the brand voice.
3. **Code, not the model, validates** the draft: lengths, hashtag rules, the banned-words list and quote provenance. Problems go back to the writer as a list of fixes.
4. A **reviewer agent** reads the text against the brand sheet, then looks at the generated picture. It can ask for one text fix and up to two new pictures.
5. The draft returns by email with an editor link. In the editor the text and logo stay separate layers (the image model never writes Hebrew letters), then the owner exports a PNG.
6. **Nothing is published automatically.** The owner reviews and posts.

More: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/AUTOMATION.md](docs/AUTOMATION.md)

## Security and privacy

Reviewed against the OWASP Top 10 (2025) by the author with AI assistance. This is **not** a professional penetration test or a certification.

- Password on every API route, with lock-out after repeated failures
- Text from emails and replies is neutralised before it reaches an agent (prompt-injection control)
- Image downloads: HTTPS only, provider host allowlist, JPEG/PNG only, 15 MB cap (SSRF control)
- Non-root container, strict content-security policy, dependency monitoring
- Retention policy with scheduled deletion, plus deletion of a single post on request
- Usage counters and budgets that survive a restart; duplicate requests do not start a second run
- Logs record lengths and ids, not the content of requests

Details and known limits: [docs/SECURITY-AND-PRIVACY.md](docs/SECURITY-AND-PRIVACY.md)

## Tests and evals

| | Result |
|---|---|
| Automated tests (6 suites: content validators, server, email, reviewer, security attacks on a local copy, cost and privacy controls) | **180 / 180 pass** |
| Evals: 20 scenarios (edge cases, prompt injection, content quality, image quality) | **17 pass, 0 fail, 3 not run** (they need the real model and cost money) |
| Dependency audit (`npm audit`, production) | 0 known vulnerabilities |
| Continuous integration (GitHub Actions in the private repository) | Runs tests and the audit on every push; no secrets, no paid API, no automatic deployment |
| Run locally with no keys (mock mode) | Verified: health check, creating a draft with a picture, and deleting it |

Results were produced in the private repository on 21 Dec 2026 and are reported here from its test and gap report. This repository does not contain the code, so it cannot rerun them. See [docs/TESTING-AND-EVALS.md](docs/TESTING-AND-EVALS.md).

## What is real and what is simulated

| Part | Real | Simulated |
|---|---|---|
| Request routing, validators, prompt-injection and image checks, cost caps, retention, duplicate handling | The actual service code ran in the tests | — |
| Writer and reviewer agents in tests and in the demo video | — | A deterministic test double, so the checks can run for free |
| Pictures in tests and in the demo | — | A sample / mock image |
| Make email scenario and cloud hosting | Existed and were checked read-only (the scenario active and the deployment healthy at the time of checking) | The demo video shows an illustration of that flow, not a live run |
| Quality of real model writing and real generated images | **Not measured** | — |
| Business value (time saved, cost, engagement) | **Not measured** | — |
| The newest controls (persistent budgets, retention, duplicate handling) | Tested locally | **Not deployed** to the hosted service yet |

## Status

- [x] Writer and reviewer agents with code-level validation
- [x] Image-format selection and an editable text and logo layer
- [x] Email trigger and an automation scenario
- [x] Offline tests, evals and continuous integration
- [x] Cost, privacy and duplicate controls (tested locally)
- [ ] Evals against the real model (the three live scenarios)
- [ ] Deploying the newest controls to the hosted service
- [ ] Measuring business value

## Creator & attribution

**Hodaya Kakun | AI & Automation**  
[GitHub portfolio](https://github.com/hodaya73-prog)

An applied AI course project adapted for a positive-content brand, based on the course template [MaceTenth/ad-agents](https://github.com/MaceTenth/ad-agents). The adaptation and business workflow are presented here as a portfolio case study. Original course source code is not distributed in this repository, and neither is the private implementation.
