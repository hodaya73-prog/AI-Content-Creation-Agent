# Automation (Make)

## What the scenario does

1. **Watch emails** in the owner's mailbox, filtered to the owner's address and the subject tag.
2. **HTTP request** to the service with the sender, subject, body and message id, authenticated with a password.
3. **Filter**: only continue when the service says an email should be sent.
4. **Router**: with a picture, fetch it and send the email with an attachment; without one, send the email as text.

All decisions (who is allowed, new request or revision, loop prevention, duplicates) are made by the service and tested there, not in Make. Make only moves messages.

## Rules enforced by the service

| Situation | Result |
|---|---|
| Sender not on the allowed list | Ignored |
| New request without the subject tag | Ignored |
| Tagged subject | New post |
| Reply carrying the post id in the subject | Revision of the same post, in the same agent session |
| An email the service itself sent | Ignored (prevents a loop) |
| The same message id twice | Ignored |
| The same request text again within a short window | No second run; the existing draft is returned |
| A reply while the agent is still working | Answered as "busy" |

Quoted history ("On … wrote:", `>` lines, signatures) is cut before the agent sees a reply.

## Status

- The service-side email handling is implemented and covered by automated tests (30 checks).
- The Make scenario exists and was seen active, polling every 15 minutes (the polling interval of the free plan). It was inspected read-only; this publication did not trigger it.
- A **verified, recorded end-to-end live run** (real mailbox, real agents, real picture) is not part of this case study.
- The demo video illustrates this flow with dummy data and a mock mail client; it is not a recording of a live run.

## Limits worth knowing

- With a 15-minute polling interval, the delay before a request is picked up can reach 15 minutes.
- The sender check relies on the email `From` header, which can be forged. Mail-provider filtering and the required subject tag reduce, but do not remove, that risk.
- A lock-out alert exists in code but is not connected.
