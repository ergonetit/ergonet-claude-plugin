---
name: manage-services
description: Manage the user's Ergonet services beyond publishing: mailboxes and aliases, support tickets, renewals and orders, files of a hosted website. Use when the user asks to create or change a mailbox, open or answer a ticket with Ergonet support, check what expires or renew a service, or read, analyse, upload, move, archive or delete files (including logs) on one of their Ergonet websites.
---

# Manage Ergonet services

Use the tools of the `ergonet` MCP server. To publish a whole site, use the `publish-site` skill instead.

## Find out what can be done

1. Call `elenco_operazioni` without arguments to see the areas (services, mail, support, renewals).
2. Call `elenco_operazioni` with the area to get its operations: id, kind (read, write, destructive), parameters and the HTTP request each one corresponds to. Read the description of the operation: it says when the user must confirm.

## Two routes: prefer the direct one

- **Direct (preferred):** if you can send HTTP requests yourself (for example from a terminal), call `permesso_api`. It returns a temporary permission and how to use it; then make the requests listed by `elenco_operazioni`. Treat the permission as a secret and ask for a new one when it expires.
- **Through the MCP server (fallback):** if your environment cannot reach the Ergonet API, call `leggi` for read operations, `esegui` for write operations and `esegui_distruttiva` for destructive ones, passing the operation id and its parameters.

## Files of a website

The space of a site starts at the account folder `/`: the public site is `/httpdocs`, the web server logs are in `/logs`, `/private` is not published.

- **Read or analyse files (logs, configuration):** on the direct route call `permesso_lettura_file`. It returns a temporary permission and the requests to list folders and download files of any size; then read, search or filter the downloaded copies locally. You do not need an upload permission to read.
- **Upload or publish:** `permesso_pubblicazione` (see the `publish-site` skill).
- **Fallback tools** through the MCP server: `elenco_file`, `leggi_file`, `info_file`, `carica_file`, `crea_cartella`, `rinomina_file`, `sposta_file`, `copia_file`, `cambia_permessi`, `crea_archivio`, `elenco_archivio`, `estrai_archivio`, `elimina_file`. They work on one file at a time, with size limits: `leggi_file` reads files up to 20 MB and returns at most 512 KB per call, so for a large text file ask for a range of lines (`da_riga`, `a_riga`) or the last lines (`ultime_righe`). There is no search inside files: download them with the direct route when you can.

## Rules

- Find the service first (`elenco_siti` or the `servizi` operations). Never guess an `idvendita`.
- Before anything that writes, pays or deletes, tell the user exactly what you are about to do and wait for an explicit yes. This includes sending a ticket (show subject and text), replacing or deleting files, deleting a mailbox, and renewing a service (services, duration, expected total, payment method).
- Renewals are paid only with the prepaid credit, a saved payment method or a bank transfer. Never ask the user for card data.
- If an operation is refused as protected (`OPERAZIONE_PROTETTA`), it is reserved to the user in the Ergonet control panel: say so and do not retry or look for another way.
- Never ask the user for their Ergonet password, an FTP account or an API key.
