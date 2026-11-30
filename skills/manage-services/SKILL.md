---
name: manage-services
description: Work on the user's Ergonet services and answer technical questions about them. Use when the user asks about their Ergonet hosting, websites and their files or logs, domains, mailboxes, support tickets, renewals or orders, or wants to check, change or fix something on one of their Ergonet services.
---

# Manage Ergonet services

Use the tools of the `ergonet` MCP server. To publish a whole site, use the `publish-site` skill instead.

The server is the source of truth: what can be done, how, and with which limits is written in its instructions, in the descriptions of its tools and in its guides. Follow them rather than what you remember.

1. Call `guida` without arguments to see the topics, then read the guide of the topic you are working on.
2. Call `elenco_operazioni` to see the areas and their operations, with parameters and the kind of each one (read, write, destructive). Read the description of an operation before using it: it says when the user must confirm.

## Rules

- Find the service first. Never guess an `idvendita`.
- Before anything that writes, pays or deletes, tell the user exactly what you are about to do and wait for an explicit yes.
- If an operation is refused as protected (`OPERAZIONE_PROTETTA`), it is reserved to the user in the Ergonet control panel: say so and do not retry or look for another way.
- Never ask the user for their Ergonet password, an FTP account, an API key or card data.
