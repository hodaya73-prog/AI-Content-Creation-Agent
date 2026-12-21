# Security and privacy

> Self-review by the author, with AI assistance, against the [OWASP Top 10:2025](https://top10.owasp.org/2025/). **Not** a professional penetration test and **not** a certification. The author wrote the code and also reviewed it, so some issues may have been missed.

## Controls

| Area | Control |
|---|---|
| Access (A01, A07) | Password on every API route except the health check. Lock-out after repeated failures, keyed on the client address the proxy reports. Passwords are never logged |
| Prompt injection (A05) | Text from emails, replies and the web is wrapped as data. Angle brackets in it are replaced so it cannot close a tag and add instructions. Reviewer notes sent back to the writer are treated the same way |
| Server-side request forgery (A01) | Picture downloads: HTTPS only, no credentials in the address, provider host allowlist, destination re-checked after redirects |
| File handling (A08) | Only real JPEG or PNG bytes are saved, up to 15 MB. An HTML page or script delivered as a "picture" is refused |
| Configuration (A02) | Strict content-security policy with no inline code, HSTS, no server banner, non-root container |
| Supply chain (A03) | One runtime dependency, a lock file, `npm audit` in CI, Dependabot |
| Errors (A10) | Oversized or malformed bodies get a clear 4xx, not a dropped connection |
| Logging (A09) | Failed logins are logged with the address; request content is not logged, only its length |
| Cost abuse (A06) | Per-session, per-post and daily budgets; runs per day and in parallel; bounded retry loops |
| Duplicates | The same request text, or the same email message id, does not start a second run |

## Privacy

| Data | Where | Retention |
|---|---|---|
| Requests, replies, drafts, pictures | The service's own disk | Configurable retention (default 90 days) with scheduled deletion; a single post can be deleted on request. A running post is never deleted |
| Usage and spend counters | The service's own disk | Last 24 hours. Times and numbers only, no text |
| Processed email ids | The service's own disk | The most recent 500 |
| Agent conversations | The AI provider | Governed by the provider's policy, **outside the service's control** |
| Picture description | The image provider | Governed by the provider's policy, **outside the service's control** |
| Email content and run history | The automation platform | Governed by the platform's plan, **outside the service's control** |

Deleting a post removes the service's copy only. The text of requests is free text and could contain personal data, so the retention period should be chosen deliberately. This is a working document, not legal advice.

## Testing

A scripted attack suite (41 checks) runs against a local copy of the server with simulated agents: password guessing, path traversal, oversized and malformed bodies, injection attempts, unexpected HTTP methods and exposed files. It ran before and after the fixes (16 of 34 passed at first; all pass now). The cost and privacy controls have their own suite (29 checks), and the evals add prompt-injection and image-handling scenarios. See [TESTING-AND-EVALS.md](TESTING-AND-EVALS.md).

## Not covered

- Business-logic abuse beyond the budget controls
- Account security at the automation, hosting, code and AI platforms (two-factor authentication was not verified)
- Forged `From` headers (mitigated, not eliminated)
- Attacks against the live site (it was only scanned, not attacked)
- The security of the third-party platforms themselves
- Secret scanning on the private repository is unavailable on the free plan; history was checked by pattern search instead, with no keys found

## Known gap

An email address belonging to the author appears in the private repository's git history and commit metadata. It is not in the current files and not in this public repository, which does not contain that history.
