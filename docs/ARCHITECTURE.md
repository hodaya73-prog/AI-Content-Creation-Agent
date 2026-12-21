# Architecture

A **Functional AI Prototype**: described here at the design level. The implementation is private.

## Components

| Component | Responsibility |
|---|---|
| Email + Make scenario | Detects a tagged email, calls the service, sends the draft back by email |
| Node.js service | Authenticates, routes email as a new request or a revision, checks duplicates and budgets, orchestrates the agents, stores drafts |
| Writer agent | Produces a structured post brief: headline, caption, call to action, hashtags, text for the picture, picture description, picture ratio |
| Code validators | Accept or reject the brief with a precise list of fixes (they are code, so they do not drift like a prompt) |
| Reviewer agent | A second agent in its own session. Step 1 reads the text against the brand sheet. Step 2 looks at the generated picture |
| Image provider | Generates or fetches a picture without text. Pluggable; a mock provider exists for tests |
| Browser editor | Text and logo are separate editable layers drawn over the picture, then exported as PNG |
| Ledger and retention | Persistent usage and spend counters; deletion of old posts |

## Flow

```mermaid
flowchart TD
    A["Email with subject tag"] --> B["Make: watch mailbox"]
    B -->|"POST, Basic auth"| C["Router<br/>allowed sender, tag, reply id,<br/>quoted history cut, message id seen?"]
    C --> D["Admission<br/>parallel runs, runs per day, daily budget"]
    D --> E{"Same request<br/>recently?"}
    E -->|yes| F["Return the existing draft<br/>no new run"]
    E -->|no| G["Writer agent<br/>(brand sheet + owner notes + request)"]
    G --> H{"Code validators"}
    H -->|"rejected (up to 3)"| G
    H --> I{"Reviewer: text"}
    I -->|"fix (once)"| G
    I --> J["Image provider<br/>https, host allowlist, JPEG/PNG, 15 MB"]
    J --> K{"Reviewer: picture"}
    K -->|"fix (up to 2 more pictures)"| J
    K --> L["Draft stored"]
    M["Per-post budget<br/>(writer + reviewer)"] -.->|"exceeded: skip further reviews"| I
    M -.-> K
    L -->|"email: text, picture, editor link"| B
    L --> N["Browser editor and PNG export"]
    N --> O["Owner publishes manually"]
```

## Design decisions

- **Validation in code, judgement in a second agent.** Rules that can be checked mechanically (length, hashtag count, banned words, quote provenance) are code. Judgement calls (negative message without a banned word, faces in a picture) go to the reviewer agent. The reviewer is a safety net, not a gate: if it is off or fails, the draft continues.
- **Bounded loops.** Every retry loop has a fixed limit, so an unhappy reviewer cannot run up the bill.
- **Text is never drawn by the image model.** Image models garble Hebrew letters, so text and logo are layers in the browser.
- **Human approval.** The service never publishes.
- **Untrusted input.** Anything that comes from email, replies or the web is treated as data, not instructions.
- **Test doubles.** The writer and reviewer can be swapped for deterministic stand-ins and the image provider for a mock, so the whole flow runs offline for free.

## Cost control

Three independent layers, all configurable and in the same currency unit:

1. A cap per agent session (writer and reviewer separately).
2. A cap per post, counting writer and reviewer together. Past it, extra reviews are skipped and the draft is kept with a flag.
3. A daily cap for the whole service. Past it, new requests are refused. Counters are written to disk, so a restart does not reset them.

When the platform does not report a run's cost, a configured estimate is booked instead, so the daily cap still works.
