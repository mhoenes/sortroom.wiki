**Sortroom** sorts your IMAP inbox into folders with a classification model. It runs as one Docker container with a web admin UI. The [README](https://github.com/mhoenes/sortroom#readme) has the overview and a quick start. This wiki is the full documentation.

> **Sortroom is in beta.** Before version 1.0 a new minor version can need action after an update. See [[Upgrading]].

## Getting started
- [[Installation]] – Docker, securing the admin UI, updating, backup
- [[Gmail]] – signing in with Google (your own OAuth app) or an app password
- [[Outlook and Microsoft 365]] – signing in with Microsoft, nothing to register
- [[Other providers]] – any other IMAP mailbox

## Using Sortroom
- [[Admin UI]] – what each page does
- [[Categories]] – how the model decides, writing good descriptions, sender rules, expired offers
- [[Schedule and maintenance]] – automatic runs and reconcile, backfill, re-sort, rename
- [[Mailboxes and files]] – several mailboxes, where settings and logins live, deleting a mailbox

## Automation and reference
- [[HTTP API]] – triggering runs from outside, with n8n as an example
- [[Command line]]
- [[Troubleshooting]]
- [[Development]] – running from source, tests, translations, the Docker image

Privacy: what Sortroom does with your mail is described in [PRIVACY.md](https://github.com/mhoenes/sortroom/blob/main/PRIVACY.md).
