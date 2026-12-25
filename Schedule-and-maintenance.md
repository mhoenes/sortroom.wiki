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

A mailbox with **deletion rules** also has them applied once a day (see *Deletion rules* below).

**Sorting new mail right away.** By default new mail waits 24 hours in the inbox, so you see it there first. To have it sorted within a minute or two instead, set **Waiting time in hours** to `0` (Settings → Sorting) and **Interval in minutes** to `1` or `2` (Settings → Schedule). A run that finds no new mail asks the model nothing and costs nothing; it only logs in and reads the headers of the last days' mail. Sortroom can't beat your phone, though: the server announces new mail to your mail app at the same moment.

The overview and the settings show when the next run is due. Changes apply without a restart. `SORTROOM_SCHEDULER=off` in the environment switches both schedules off for the whole container, e.g. for a second container that only serves the UI.

## Mail from Sortroom

Sortroom can send its own mail over one SMTP account, for all mailboxes, to one recipient. Set it up under **Global settings → Mail** and press **Send test mail** – it tries the values in the form without saving them; the result shows below the button, a failure with the server's reason.

- **SMTP server, port, encryption** – usually STARTTLS on port 587, or SSL/TLS on port 465. *None* only for a mail server in your own network.
- **User and password** – usually your full address; the password is stored in `config/secrets.toml` like the API key and never shown again.
- **From, To** – many providers only accept your own address as sender.
- **Address of this interface** – e.g. `http://nas:8765`. Then the mails link to the pages they are about; without it there are no links.

Two kinds of mail, each switched on separately:

**A note when a scheduled task fails.** When a scheduled run, reconcile or the deletion rules of a mailbox can't work at all – the IMAP login fails, the model's key or credit is gone, the service is down, or the mailbox's login is missing – one mail with the reason. While the problem lasts nothing more comes; when the task works again, one more mail says so. Single mails that fail don't count: the next run retries them. Runs started by hand show their result right away and send nothing.

**A daily summary** at the time you choose (default 07:00), one HTML mail for all mailboxes, with a plain-text part for mail programs without HTML. Per mailbox:
- what waits under *To review*, with the model's suggestions;
- mail starred in the last 24 hours;
- offers that expire today or tomorrow;
- runs with errors in the last 24 hours.

Each list names at most 5 mails, with sender and time. With the address of this interface set, each list links to its page and each subject opens that mail in the admin UI. On a day with nothing to report no mail comes.

If the recipient is a mailbox Sortroom sorts, these mails get sorted too. A sender rule for the From address that leaves them in the inbox keeps them where you see them (see [[Categories]]).

In `config.toml` (the password goes in `secrets.toml`, `[smtp] password`):

```toml
[mail]
host = "smtp.example.com"
port = 587
security = "starttls"          # starttls, ssl or none
user = "me@example.com"
sender = "Sortroom <me@example.com>"
recipient = "me@example.com"
ui_url = "http://nas:8765"
notify_failures = true
digest = true
digest_time = "07:00"
```

## Try it first

To see what Sortroom would do without moving anything, choose either:
- **Maintenance → Start a run now → Dry run.** It classifies the new mail and writes the result to `mailboxes/<id>/reports/dry-run-*.csv`. The report shows the category, the confidence, the runner-up and the target folder of each mail. It is UTF-8 with `;` as separator, so Excel opens it directly.
- **Switch the schedule off** under Settings until you are happy with the categories.

A dry run doesn't mark mail as processed, so each one classifies the same mail again (a fraction of a cent). That is handy for comparing after changing a description.

## Maintenance tasks

All of these are on the **Maintenance** page (re-sorting, expiry dates, moving a category and the renames under **More tasks**). Each runs in the background under the mailbox's lock, has a **Dry run** and shows its log; the task that moves mail asks before it runs for real. Jobs are listed until the container restarts. On the command line see [[Command line]].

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
| **Apply the deletion rules** | moves old mail into the trash according to the mailbox's deletion rules (see below) |
| **Undo a run** | lists the mails of a run, backfill or re-sort; moves the chosen ones back where they came from and removes the stars it set |

Some details:
- **Backfill** works month by month, newest first, in batches of `max_per_run`. It can be stopped and continues where it left off. Expired offers go straight to the expired folder.
- **Re-sort a folder** only moves mail the model confidently assigns to a category with a *different* folder. Uncertain mail and mail of inbox categories stays; stars aren't changed. The expired-offers folder can't be re-sorted.
- **Move a category into its folder** uses the log and makes no model requests.
- **Reconcile** also reads the unsubscribe links and the senders' display names of already sorted mail for the *Subscriptions* page and the mail lists, and notices mails you moved from the model's folder into another category's folder, or back into the inbox, for the correction rate on the *Categories* page (see [[Admin UI]]).

## Deletion rules

Folders such as Promotions or the expired-offers folder fill up over time. A deletion rule empties a folder by itself: mail that arrived on the server more than the given number of days ago goes to the **trash** of the mailbox. It isn't deleted for real, so it can be taken back from the trash until the trash is emptied.

Set them up under **Rules → Deletion rules**, one row per folder:
- **Folder** – any folder, not only the categories' folders. The inbox, trash, spam, sent and drafts, and views like Gmail's "All Mail", can't have a rule.
- **Older than (days)** – counted from the arrival on the server, so mail Sortroom never sorted is covered too.
- **Only read** – unread mail stays.
- **Starred too** – without it, starred mail always stays.

The rules run **once a day** by themselves for every mailbox that has any, independent of the sorting schedule, and by hand under **Maintenance → Apply the deletion rules**. Try them first with **Dry run** below the table on the Rules page: it takes the rules as they are in the table, saved or not, and lists per rule how many mails would go, with a few of them (date, sender, subject). Nothing is moved.

- **The trash folder** is the one the server marks as trash (`\Trash`), otherwise found by its name ("Trash", "Papierkorb", "Deleted Items" …) – the one nearest the top, so a folder of your own such as `Projekte/Papierkorb` doesn't count. Without one, or with several equally likely, the rules don't run and the job says why.
- **At most 1000 mails per run**; the rest follows the next day.
- Mails a rule moved count as "no longer in the mailbox" in the log. The run shows up in the run log as *Deletion rules*.
- New mailboxes start without rules.

In `mailbox.toml`:

```toml
[[delete_rules]]
folder = "INBOX/Promotions"
days = 30
only_read = true      # optional
starred = false       # optional: starred mail stays

[[delete_rules]]
folder = "INBOX/Promotions/Expired"
days = 7
```

## Undoing a run

Every live run, backfill and re-sort notes which mails it sorted, where they came from and how their log entry looked before. Each run that can be undone has its own page: open it with **Undo …** next to the run on the overview, or pick the run under **Maintenance → Undo a run** and click **Show its mails**.

The page says what the run did ("4 to Finance, 2 to Purchases …") and lists every mail of it: received date, subject and sender, and where undoing takes it back ("Finance → **Inbox**", with "star removed" where the run set one). A mail that can't go back any more is faint, with why. The mails that can be undone are ticked; the buttons above the list choose all of them or just those the run put into one folder (e.g. when one category's description was wrong). Start a **Dry run**, or **Undo the chosen mails**, which asks first: it can't be undone itself. Mails left out can still be undone later. On a phone each mail is one block.

- The mails go back to the inbox, or for a re-sort back into the re-sorted folder, where they also get their previous category back. The stars the run set are removed.
- *Afterwards* is a choice: they stay in the inbox and aren't sorted again, or with **Sort them again at the next run** they leave the log, so the next run sorts them with the current categories. The next run only looks at the last `lookback_days`; the page says how many chosen mails are older, and those need a backfill.
- Mails that changed since stay as they are: moved or deleted by you, corrected on the Mails page, sorted again by a later run, or moved to the expired folder. Expired offers the run moved are not brought back.
- Each mail of a run can be undone once, as long as the run is in the run log (180 days). The undo shows up there as its own entry. Runs from before version 0.13 can't be undone.
- If moving some mails fails, those stay undoable and the undo can be started again.
