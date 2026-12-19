---
"@quartz-community/created-modified-date": patch
---

Builds from a shallow clone warn that git dates are wrong: with depth 1 (Cloudflare Pages, Netlify and others), every page gets the latest commit's date, which also goes into the sitemap and RSS. The warning says how to fetch the full history.
