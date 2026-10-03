The container also has a command line. On the Docker host, prefix the commands with `docker compose exec sortroom`:

```sh
docker compose exec sortroom python -m email_sorter --check
```

## Commands

```sh
python -m email_sorter --check                   # log in, list target folders, send the model a sample mail
python -m email_sorter                           # dry run: classify, write a CSV report, change nothing
python -m email_sorter --live                    # sort for real
python -m email_sorter --since 2026-01-01 --live # backfill older mail
python -m email_sorter --resort-folder INBOX/Travel --live
python -m email_sorter --relocate promotions --live
python -m email_sorter --rename-folder INBOX/Newsletter INBOX/Promotions --live
python -m email_sorter --rename-category newsletter promotions --live
python -m email_sorter --recheck-expiry --live
python -m email_sorter --reconcile --live
python -m email_sorter --delete-old --live        # apply the deletion rules
python -m email_sorter --undo-run last --live    # or the run's start time, e.g. 2026-09-30T10:12:00; the whole run
python -m email_sorter --delete-mailbox <id>     # asks first; --yes for scripts
```

What they do is described on [[Schedule and maintenance]] and [[Mailboxes and files]].

## Options

| Option | What |
|---|---|
| `--live` | change things for real; without it every command is a dry run |
| `--mailbox <id>` | only this mailbox. Normal runs and `--check` cover every mailbox; maintenance commands need it when there are several |
| `--limit N` | classify at most N mails |
| `-v` | log every decision |
| `--config <file>` | another shared config than `config/config.toml` |
| `--yes` | with `--delete-mailbox`: don't ask |
| `--sort-again` | with `--undo-run`: sort the mails again at the next run instead of leaving them where they are |

Unlike the admin UI, `--check` checks both the mailbox login and the model.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | ok |
| `1` | a run failed, or some mails failed (they are tried again next run) |
| `2` | a configuration problem, a login or key that is not set, or an API-key/credit problem |

The commands take the mailbox's lock like the built-in schedule, so they never run at the same time as a scheduled run.
