# NexusBro website audit

Use the `nexusbro` tools when the user asks to audit, check or improve a website or a landing page.

- `audit_website`: pass `url`, a public website or page (for example `example.com` or `https://example.com/pricing`). It crawls up to 5 pages and returns a health score from 0 to 100, the top issues by severity, a fix prompt and a link to the full report. It takes 20 to 90 seconds, so call it once and wait.
- `audit_checks`: no input. Lists what the audit checks, how many pages it scans and how long it takes. Use it to explain a score without starting an audit.

Both tools are read only. They never sign in to a site and never change a page. A local or private address (for example `http://localhost:3000`) is refused: tell the user only public sites can be audited.

When you answer, give the score, explain the top issues in plain words and share the Full report link from the tool answer.
