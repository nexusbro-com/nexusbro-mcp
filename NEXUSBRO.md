# NexusBro website audit

Use the `nexusbro` tools when the user asks to audit, check or improve a website or a landing page.

- `audit_website`: pass `url`, a public website or page (for example `example.com` or `https://example.com/about`). It opens up to 5 pages and returns a health score from 0 to 100, the top issues by severity with how to fix them, and a link to the full report, which it saves as an unlisted page. It usually takes under a minute, so call it once and wait.
- `audit_checks`: no input. Lists what the audit checks, how many pages it opens and how long it takes. Use it to explain a score without starting an audit.

The tools never sign in to a site and never change a page. A local or private address (for example `http://localhost:3000`) is refused: tell the user that only public sites can be audited.

When you answer, give the score, explain the top issues in plain words and share the full report link from the tool answer.
