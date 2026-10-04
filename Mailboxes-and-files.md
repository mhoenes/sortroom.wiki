## Several mailboxes

Each mailbox lives in its own folder with its own settings, login, log and reports:

```
config/config.toml        # shared: endpoint and model ([classifier]), UI language and appearance, mail ([mail])
config/secrets.toml       # the API key and the SMTP password
mailboxes/
  me-example-com/
    mailbox.toml          # name, [imap], [rules], [schedule], [[sender_rules]], [categories.*]
    secrets.toml          # the IMAP login (password or OAuth token)
    data/state.db         # the log of processed mail and runs
    reports/              # dry-run CSV reports
  work/
    …
  .locks/                 # one lock per mailbox, held while a run or job works on it
```

- **The id is the folder name.** It is used for `--mailbox`, the [[HTTP API]] and the UI addresses. **Add mailbox** derives it from the display name: "me@example.com" lives in `mailboxes/me-example-com/`, "Büro" in `mailboxes/buero/` (`-2` etc. when the name is taken).
- **Renaming** a mailbox under Settings only changes its display name; the id stays, so scripts and bookmarks keep working.
- **Folder name** under Settings → Mailbox (**Rename**) changes the id and moves the folder (lowercase letters, digits, `-` and `_`). That is refused while a run or job is active. Scripts that use the old id need the new one.
- **Normal runs** cover every mailbox. Maintenance tasks work on one.
- **One at a time:** a run, backfill or job takes its mailbox's lock in `mailboxes/.locks/`; whatever comes second is skipped. The system releases the lock when its process ends, so a crash leaves nothing to clean up, and it holds across containers that share the `mailboxes/` folder.
- **A broken `mailbox.toml`** (edited by hand, say) only stops its own mailbox: the UI names it and the error on every page, the others keep being sorted. The previous version is kept as `mailbox.toml.bak`.

## Logins and the API key

They are set in the UI and stored in plain text, readable only by the container user (mode `0600`).

- **Write-only fields:** a stored password, secret or key is never shown again. Leave the field empty to keep it.
- **Where they are stored:**
  - `mailboxes/<id>/secrets.toml` – the mailbox's IMAP user and password; with an OAuth sign-in the client secret (Google) and the token of the sign-in instead of a password.
  - `config/secrets.toml` – the API key of the classification endpoint, and the SMTP password if Sortroom sends mail.
- **When they apply:** they are read at the start of every run, so a change needs no restart.
- **Backup:** they are not copied as `.bak` and are excluded from git and the Docker build – **include them in your backup**.

## Files

| Path | What |
|---|---|
| `config/config.toml` | shared settings: endpoint, model, UI language and appearance, mail |
| `config/secrets.toml` | the API key and the SMTP password (mode 0600) |
| `mailboxes/.digest-sent` | the day the daily summary was last sent |
| `mailboxes/<id>/mailbox.toml` | a mailbox's settings; `.bak` is the previous version |
| `mailboxes/<id>/secrets.toml` | the mailbox's login: password, or OAuth client secret and token (mode 0600) |
| `mailboxes/<id>/data/state.db` | SQLite log of every processed mail and run (runs are kept 180 days), what each run changed (for undo), the corrections, the senders' display names and their unsubscribe links |
| `mailboxes/<id>/reports/dry-run-*.csv` | dry-run results incl. the runner-up category |
| `logs/sortroom.log` | the application log (rotating, 5 × 1 MB) |

The log stores sender, subject, category, confidence, folder, expiry date and cost of each mail, not its text. See [PRIVACY.md](https://github.com/mhoenes/sortroom/blob/main/PRIVACY.md).

## Deleting a mailbox

**Delete mailbox** at the end of a mailbox's Settings removes it from Sortroom **for good**. To confirm, type the mailbox's name.

- **What is deleted:** its settings, login, log and reports.
- **What stays:** nothing on the IMAP server changes; folders and mail stay as they are.
- **Sign-ins:** a Google sign-in is revoked at Google. For Microsoft, remove the access in your account (see [[Outlook and Microsoft 365]]).
- **While something runs:** deleting is refused while a run or job is active for the mailbox.

The same is possible with `DELETE /mailboxes/{id}` ([[HTTP API]]) and `--delete-mailbox <id>` ([[Command line]]).
