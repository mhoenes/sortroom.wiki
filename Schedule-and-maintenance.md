## Schedule

Every mailbox has two schedules under **Settings → Schedule** (`[schedule]` in its `mailbox.toml`):

```toml
[schedule]
enabled = true            # sort automatically …
interval_minutes = 10     # … every 10 minutes
reconcile_enabled = true  # reconcile the log with the mailbox …
reconcile_hours = 24      # … once a day
```

- **Sort automatically** looks at the inbox's new mail.
  - The first run comes a minute after the container starts.
  - A run that finds the mailbox busy (a run or job started by hand) is skipped and comes again at the next slot.
- **Reconcile automatically** compares the log with the mailbox:
  - Mails you deleted leave *To review*, and mails you filed by hand get their folder.
  - It only reads the mailbox, waits for a run in progress and runs independently of sorting.
  - A reconcile started by hand counts too, and so does its time after a restart.

The overview and the settings show when the next run is due. Changes apply without a restart. `SORTROOM_SCHEDULER=off` in the environment switches both schedules off for the whole container, e.g. for a second container that only serves the UI.

## Try it first

To see what Sortroom would do without moving anything, choose either:
- **Maintenance → Start a run now → Dry run.** It classifies the new mail and writes the result to `mailboxes/<id>/reports/dry-run-*.csv`. The report shows the category, the confidence, the runner-up and the target folder of each mail. It is UTF-8 with `;` as separator, so Excel opens it directly.
- **Switch the schedule off** under Settings until you are happy with the categories.

A dry run doesn't mark mail as processed, so each one classifies the same mail again (a fraction of a cent). That is handy for comparing after changing a description.

## Maintenance tasks

All of these are on the **Maintenance** page. Each runs in the background under the mailbox's lock, has a **Dry run** and shows its log. Jobs are listed until the container restarts. On the command line see [[Command line]].

| Task | What it does |
|---|---|
| **Start a run now** | a normal run, optionally for at most N mails |
| **Backfill** | normal runs only look at the last `lookback_days`; a backfill sorts older mail from a start date |
| **Re-sort a folder** | after changing categories, sorts one folder again |
| **Move a category into its folder** | after changing a category's target folder, moves its already sorted mail there |
| **Rename a folder** | renames a folder on the server (with subfolders and subscriptions), in the log and in the settings |
| **Rename a category key** | in the settings and in the log |
| **Recheck expiry dates** | finds deadlines for offers sorted before expiry tracking was switched on |
| **Reconcile the log with the mailbox** | marks mails you deleted as "no longer in the mailbox" and notes mails you filed by hand; trash, spam, sent and drafts don't count |

Some details:
- **Backfill** works month by month, newest first, in batches of `max_per_run`. It can be stopped and continues where it left off. Expired offers go straight to the expired folder.
- **Re-sort a folder** only moves mail the model confidently assigns to a category with a *different* folder. Uncertain mail and mail of inbox categories stays; stars aren't changed. The expired-offers folder can't be re-sorted.
- **Move a category into its folder** uses the log and makes no model requests.
