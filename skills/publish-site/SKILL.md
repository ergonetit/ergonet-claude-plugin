---
name: publish-site
description: Publish a website to an Ergonet hosting plan. Use when the user asks to publish, deploy or upload a site to Ergonet, or to put files online on one of their Ergonet domains.
---

# Publish a site to Ergonet

Use the tools of the `ergonet` MCP server.

1. Call `elenco_siti` to list the user's hosting services. If more than one matches, ask the user which site to use. Never guess the `idvendita`.
2. Call `permesso_pubblicazione` with that `idvendita`. It returns a short-lived upload permission, valid only for that site, and the exact steps to upload.
3. Before writing anything, read the destination folder. If it already contains files, tell the user what is there and ask whether to overwrite it or publish into a subfolder. Never overwrite an existing site without an explicit yes.
4. Follow the returned steps: create the archive, upload it, extract it, delete the archive.
5. Check the result by listing the folder and opening the public URL, then tell the user the address.

## Fallback: only if the procedure above fails

The steps above are the normal way to publish: always try them first, and do not use `carica_file` by default. They need direct HTTP access to the Ergonet API. Only if they fail (for example because your environment cannot send those requests), upload through the MCP server instead:

1. Call `elenco_file` with the `idvendita` to see what is already in `/httpdocs` (or in a subfolder).
2. Call `carica_file` once per file, with the destination path inside `/httpdocs` and the content. Use `codifica: "base64"` for images and other binary files. Missing folders are created.
3. `carica_file` refuses to replace an existing file. Only after the user says yes, call it again with `sovrascrivi: true`.

This route is meant for small sites: at most 5 MB per file.

The permission expires after a few minutes. If it has expired, ask for a new one with `permesso_pubblicazione`; do not ask the user for a password or an FTP account.
