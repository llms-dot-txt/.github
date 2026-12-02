# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [llms-txt](https://github.com/llms-dot-txt/llms-txt/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## What counts

- A way to make the CLI or library read, write or fetch something it shouldn't, for example writing outside the output path.
- Input (an `llms.txt`, sitemap or web page) that makes the parser hang or use excessive memory.
- A bug in a published package that could put users' sites or systems at risk.

## Important limitation

`check`, `fromSite` and `fromSitemap` fetch URLs you give them. Treat fetched content as untrusted, and don't point them at internal addresses from a server that accepts URLs from users.
