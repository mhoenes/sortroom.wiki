Sortroom is in beta. A new **minor** version (e.g. 0.11 → 0.12) can change settings, files or the HTTP API in a way that needs action after the update. Every such change is listed here, newest first. **Patch** versions (e.g. 0.12.0 → 0.12.1) need nothing.

To update: `docker compose pull && docker compose up -d` – with `docker run`, see *Updating* on [[Installation]]. To stay on a version, set `SORTROOM_IMAGE=ghcr.io/mhoenes/sortroom:0.29` in `.env`.

## To 0.29

Nothing is needed; two things are worth a look.
- **Stopping the container.** A run cut off in the middle used to leave mail moved but missing from the log. Now each batch is logged as soon as it has moved, and a stopping Sortroom stops asking the model, applies what it has and waits up to 25 seconds for the runs. `docker-compose.yml` sets `stop_grace_period: 30s`; **if you keep your own Compose file or use `docker run`**, add that (`--stop-timeout 30` for `docker run`), or Docker ends the container after its default 10 seconds.
- **`/health` no longer says `busy`.** It answers `{"status": "ok"}` and nothing else; whether a mailbox is busy is in `GET /mailboxes` (with the token). The container's health check is unaffected.

New and off by default: **Settings → Log → Forget mails after** and the category setting **Dangerous mail** (below). Also: a deletion rule's trash folder is now the shallowest folder with a trash name, and the rules don't run when several are equally likely (the job says which); the base image of the container is pinned by digest.

## To 0.28

Nothing to do; the first start after the update does the work itself.
- **The log gets indexes.** Each mailbox's `state.db` is brought up to date once, when it is first opened (by the schedule or a page): it takes a fraction of a second for a log of tens of thousands of mails (0.4 s for 100,000) and makes the file about a quarter larger. In return the sidebar's counts and the lists by period no longer read the whole log: 147 ms became 2 ms per mailbox and click with 100,000 mails. Like every log step it can't be undone: a log from 0.28 isn't opened by an older Sortroom (*the log is from a newer Sortroom*), so keep that in mind before going back to a pinned older version.
- **Security headers.** Every response now says that no other site may show the UI in a frame, and the pages aren't stored by the browser, so the back button after logging out doesn't show subjects and senders again (a page you go *Back* to is fetched again). A form posted with an invalid token (even one with an umlaut) is refused with *Form expired* instead of an error.

## To 0.27.3

**Everybody has to log in once more** after this update. The session cookies are now signed with a random key, made once and kept in `secrets.toml` next to `config.toml` (`[ui] session_secret`), instead of one derived from the admin password. That file is in the backup like the rest of your secrets; losing the entry only logs everybody out. `SESSION_SECRET` in `.env` still overrides it. Where the file can't be written, logins end when the container restarts, and the log says so. A visitor who isn't logged in no longer sees the error page with the mailbox names for an unknown address; he is sent to the login.

## To 0.27

Nothing to do; the settings files and the log stay as they are.
- **All mailboxes:** a long mailbox name stays in its card. A mailbox without a login shows *Not set up*, no figures, and *Add the login* as its button. A notice on top says when no API key for the AI service is saved, as then nothing is sorted. Only a figure that counts something is a link (the cost isn't one), the cards are as high as their content, and on a phone **Add mailbox** is below the cards. The cards no longer show the server (0.27.1); it is in the mailbox's settings.
- **Daily summary mail:** each group (*To review*, *Starred* …) is a tinted band with an accent bar, so it is easy to see where a new group begins, and sender addresses no longer show as blue underlined links.

## To 0.26

Nothing to do for most setups; the settings files and the log stay as they are.
- **Mails page:** a box per mail and one for the whole page; while some are chosen a bar offers **Accept suggestions**, **Move to …** (a category or the inbox), **Star** and **Remove star**. See [[Admin UI]].
- **Behind a reverse proxy in another container:** the lock after failed logins sees only the proxy's address (it did before, too). **Global settings → Sessions** now says so, and the log warns at the first failed login. To fix it, set `FORWARDED_ALLOW_IPS` in `.env` to the proxy's address or network and restart – see *Keep the admin UI private* on [[Installation]]. With the proxy on the host's own `127.0.0.1` nothing is needed.

## To 0.25

Nothing to do; the settings files and the log stay as they are. In the admin UI:
- **Maintenance:** the real button of each task is named after it (*Sort now*, *Sort older mails*, *Apply rules* …) instead of *Run*, and every task that moves mail asks first – the six sorting, re-sorting, rules, move and expiry tasks; reconciling doesn't, as it changes nothing on the server. What is used often comes first (sorting, *Undo a run*, looking after the mailbox); re-sorting a folder, expiry dates, moving a category and the renames are folded under **More tasks**. Recent jobs are below the tasks (on top while one runs). In German the backfill is called *Nachsortieren*.
- **Job page:** while a job runs only its state and the new log lines are fetched, no more reloading every 3 seconds. A failure says what it points to (connection, AI service) with the way there. The log marks warnings and errors, can show only those and be copied. *Run for real now* after a dry run asks with the number of mails the dry run counted.
- **Category test:** the page leads with what the draft would file differently, says what the sample was and gives a verdict in words; the unchanged mails are folded. A new category or one without mails says why there is little to show.
- A page of the UI that fails (for example a job gone after a restart) shows an error page with the way on instead of `{"detail": …}`; the HTTP API is unchanged.

## To 0.24

Nothing to do; the settings files and the log stay as they are. On the **login page**:
- **Password managers** find a user name (`admin`, hidden) next to the password and offer to fill and save the login. A button at the end of the field shows or hides the password.
- Sent here from a page, it says *Please log in to continue.* A wrong password marks the field. While the address is locked after failed logins, the field and the button are disabled.
- Without `ADMIN_PASSWORD` it shows a notice with a link to [[Installation]] instead of an error. On a phone the keyboard no longer opens at once, and the button is busy while the login is checked.

## To 0.23

Nothing to do; the settings files and the log stay as they are. On the **Rules** page:
- **Order:** the sender rules are checked from top to bottom and the first match wins; each rule has ↑ ↓ buttons now (before, you had to delete a rule and type it again).
- **What a rule does:** under each sender rule it says in words what it matches and how many mails of the last 30 days it catches (from the log, also for rules not saved yet). A rule that a rule above takes entirely says *Never reached*.
- **Phone:** each rule is a block; an error is shown at the field of its rule, and the dry run goes to it.
- **Deletion rules:** a changed rule reminds you of the dry run before you save; a dry run that can't reach the mailbox says so.

## To 0.22

Nothing to do; the settings files and the log stay as they are. In the admin UI:
- **Overview:** an error of today shows its message and what to do about it (*Check the connection*, *Check the AI service*), and only while no later run made it good. *To review* has **Start reviewing** and an **Accept** in each row. The figures each name one period and lead to what is behind them; the runs card shows today in one line and only the runs worth a look.
- **All mailboxes:** a mailbox with an open error comes first and shows it on its card. The sums are one line below the subtitle, and a card's button is **Review (n)** when there is something to review.
- **Undo a run:** the mails of a run are one block each on a phone; **Undo the chosen mails** asks first; the mails can be chosen by where the run put them; and *Afterwards* is a visible choice (leave them in the inbox, or sort them again at the next run).
- **Add mailbox:** **Check connection** before creating (IMAP login with password), required fields marked and errors at their field, three numbered steps, and the standard categories as the default.
- Buttons: a plain button is filled and has no frame now, so it no longer looks like a field.

## To 0.21

Nothing to do; the settings files stay as they are. On the **Categories** page:
- The star is one choice, **Never / When action is needed / Always**, instead of two checkboxes. In `mailbox.toml` it is still `flag` and `flag_on_action`.
- A new category starts with its name; the key is made from it.
- **↑ / ↓** beside a category's heading change the order of the categories in all lists. They rearrange the `[categories.…]` tables in `mailbox.toml`; a comment directly above a category's header stays with the one before.

## To 0.20

Nothing to do; the settings files stay as they are. The log gets a column for the senders' display names by itself.
- The **Senders** page is now **Subscriptions**, at `/ui/m/<mailbox>/subscriptions`. The old address `/senders` is gone: update a bookmark.
- Mails show the sender's **display name** beside the address. For mail sorted before, the names come with the next reconcile (daily, or *Reconcile the log with the mailbox* under Maintenance).
- On the **Mails** page, *Accept* and *Correct* open the next mail of the list, and the details can set or remove the star.

## To 0.19

Nothing to do; the settings files stay as they are. In the admin UI:
- **Rules** is a page of its own in each mailbox's menu, with the sender rules and the deletion rules and one save. The deletion rules have a **Dry run** there that tries them as they are in the table.
- The tests in the settings **save nothing** any more: **Check model** and **Send test mail** (Global settings) and **Check connection** (a mailbox's settings, section *Connection*) try the values in the form. Saving is **Save settings**. **Save & sign in** for Google and Microsoft still saves.
- A mailbox's server and login are one section, *Connection*; errors show at their field.

## To 0.18

Nothing to do. The **daily summary** is now an HTML mail: one card per mailbox, and with the address of the interface set (Global settings → Mail) each subject opens that mail in the admin UI. Under **Global settings**, *Save & check* and *Save & send a test mail* moved into the Model and Mail sections and show their result there.

## To 0.17

Nothing to do. New and off until you set it up: **mail from Sortroom** – a note when a scheduled task fails, and a daily summary (Global settings → Mail, see [[Schedule and maintenance]]).

## To 0.16

Nothing to do. New:
- **Deletion rules** move old mail out of folders such as Promotions into the trash, once a day. There are none until you set them up (Settings → Deletion rules). See [[Schedule and maintenance]].
- **Suggestions** from your corrections on the overview: sender rules, and descriptions that may be too vague. See [[Categories]].
- The log (`state.db`) gets one more step on first start, a table for dismissed suggestions. A log from 0.16 is refused by older versions.

## To 0.15.2

Nothing to do. The container now starts as root for a moment: it gives `config/`, `mailboxes/` and `logs/` to the user Sortroom runs as – 1000 as before, or `PUID`/`PGID` if you set them – and then runs Sortroom as that user. Folders that belonged to someone else and were read-only in the UI become writable. If you run the container with `user:` / `--user`, nothing changes. See [[Installation]].

## To 0.15

Nothing to do. The admin UI got a design pass:
- **Dark mode**, following the system setting of each device. To fix it for everybody, choose **Global settings → Appearance** (stored as `[ui] theme` in `config.toml`).
- **Costs** show small amounts with two significant digits instead of $0.00; in German as `0,00042 $`.
- Forms warn about **unsaved changes**, and help tips (?) open with a tap.

## To 0.14

Nothing to do. Two things behave differently:
- **Renaming a mailbox** under Settings no longer changes its id (the folder under `mailboxes/`, used by `--mailbox`, the HTTP API and the UI addresses). To change the id, use the new field **Folder name**.
- **The log** (`state.db`) now has a version and is brought up to date step by step when it is opened. Going back to 0.13 afterwards still works; a log from a *newer* Sortroom is refused by an older one.

## To 0.13.3

Usually nothing to do. **Sender rules** now compare whole addresses and domains ([[Categories]]): `@shop.com` no longer matches `x@shop.com.example` or `x@shop.community`, and a rule with a dot but no `@` (`shop.com`) means that domain and its subdomains. If you relied on a rule matching only part of a domain, write it as a domain or a word. A category key `inbox` is no longer allowed.

## To 0.13.2

Nothing to do. From now on `:latest` is always the latest **release**; until 0.13.1 it followed the development branch. Whoever wants that branch uses `:edge`.

## To 0.13

Nothing to do. New:
- **Undo a run** (Maintenance, or *Undo* in the run log). Only runs from 0.13 on can be undone. See [[Schedule and maintenance]].
- **Senders** page: the senders with an unsubscribe link, with one-click unsubscribe. It fills up with newly sorted mail; for mail sorted before, run *Reconcile the log with the mailbox* once (or wait for the daily reconcile). See [[Admin UI]].
- **Correction rate** per category on the *Categories* page and on the overview. Corrections are counted from 0.13 on, so it starts at 0 %.

## To 0.12

Nothing to do. New:
- **Sign-in with Google and Microsoft (OAuth).**
  - Microsoft (Outlook.com, Microsoft 365) no longer accepts passwords for IMAP. Switch those mailboxes to *Microsoft (OAuth)* under Settings → Login. See [[Outlook and Microsoft 365]].
  - Gmail can use *Google (OAuth)* instead of an app password. See [[Gmail]].
- **Add mailbox** starts with the type of mailbox.

## To 0.11

Nothing to do. The log is reconciled with the mailbox once a day by default (Settings → Schedule).

## To 0.10

Logins and the API key are no longer read from `.env`.
1. After the update, enter the API key under Global settings, and each mailbox's user and password in its Settings.
2. Then delete `IMAP_*` and `CLASSIFIER_API_KEY` from `.env`.

Until then runs stop with "not set: …".
