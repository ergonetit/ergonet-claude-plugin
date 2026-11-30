---
name: publish-site
description: Publish a website to an Ergonet hosting plan. Use when the user asks to publish, deploy or upload a site to Ergonet, or to put files online on one of their Ergonet domains.
---

# Publish a site to Ergonet

Use the tools of the `ergonet` MCP server.

Call `guida` with `argomento: "pubblicazione"` and follow the procedure it returns. The procedure is kept up to date on the server: follow it rather than what you remember.

These rules always apply:

- Find the site with `elenco_siti`. If more than one matches, ask the user which one. Never guess the `idvendita`.
- Never overwrite an existing site without an explicit yes from the user.
- Never ask the user for their Ergonet password, an FTP account or an API key.
