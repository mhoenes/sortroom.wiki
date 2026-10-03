The admin UI runs on port 8765 of the Docker host. You log in with `ADMIN_PASSWORD`. It is in English or German, set for everybody under **Global settings → Language**. It comes in light and dark: by default it follows the system setting of each device; **Global settings → Appearance** can fix it to light or dark.

The sidebar lists your mailboxes; the badge shows how many mails are waiting for review. For the selected mailbox it has these pages:

## Overview

![Overview of a mailbox](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/overview.png)

- the last and the next run
- mail sorted today, and the share of the model's decisions of the last 30 days you corrected by hand
- mail to review
- this month's cost
- the uncertain mails
- **Suggestions** from your corrections, when there are any: sender rules to create, and categories whose description may be too vague (see [[Categories]])
- the received mail of the last 7 days by folder
- the recent runs, with **Show** for each run that can be undone: its mails, to undo all or some of them (see [[Schedule and maintenance]])

**All mailboxes** at the top of the sidebar shows the same key figures for every mailbox.

## Mails

![Mails page with the detail panel of an uncertain mail](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/mails.png)

Everything Sortroom processed. You can search and filter by category, folder, period, uncertain, starred and deleted mail. Click a mail to open its detail panel (beside the list; on a tablet over its right edge, on a phone above it; **Escape** closes it):

- **Accept** – move an uncertain mail to the suggested category.
- **Correct** – put a mail into another category; it is logged as "by hand".
- **Valid until** – set or clear an offer's expiry date.
- **Create a sender rule** – from the mail's sender.

## Senders

The senders whose mails carry an unsubscribe link (the `List-Unsubscribe` header), by the number of mails in the last 90 days, with their most frequent category and last mail. A filter narrows the list to one category.

- **Unsubscribe** – for senders that offer one-click unsubscribe (RFC 8058). After you confirm, Sortroom sends the unsubscribe request to the sender's server; the confirmation names that server. It only goes to public https addresses, never into your own network. See [PRIVACY.md](https://github.com/mhoenes/sortroom/blob/main/PRIVACY.md).
- **Open link** / **Write mail** – for the other senders: unsubscribe on their page or by mail yourself, then **Mark as unsubscribed**.
- Afterwards the list shows **Unsubscribed on …** and, if mail still comes, how many since. **Reset** takes the mark back.

The links are read when mail is sorted, and for mail sorted before when the log is reconciled.

## Categories

![Categories page with the Promotions category open](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/categories.png)

The categories of the mailbox, with the number of mails in the last 30 days and the share of them you **corrected** by hand (see [[Categories]]). For each one you set:
- its name and the description the model reads
- its target folder
- whether to star mail (always, or when action is needed)
- whether to track expiry dates, and a folder for expired offers

**Test with the model** checks a draft description before you save it. See [[Categories]].

## Rules

Everything Sortroom does by your rules, without asking the model – one form, one **Save rules**:
- **Sender rules** – where mail from a sender goes, before the model is asked (see [[Categories]]).
- **Deletion rules** – what goes to the trash after a time, with a **Dry run** of the rules as they are in the table, saved or not (see [[Schedule and maintenance]]).

## Maintenance

Runs by hand and repairs, each as a background job with its own log. Every task has a **Dry run** that changes nothing. See [[Schedule and maintenance]].

## Settings

- **Mailbox** – display name, and the folder name (the id, see [[Mailboxes and files]]) behind **Rename**.
- **Connection** – IMAP server, port and inbox; sign-in method (password, Google or Microsoft), user, password or OAuth client. **Check connection** logs in with the values in the form and lists the target folders – it saves nothing. **Save & sign in** (Google, Microsoft) saves first, because the sign-in comes back to the stored app.
- **Sorting** – thresholds (minimum confidence, star, time-limited offer), runs (waiting time, look-back, max. mails per run), the default folder for expired mail.
- **Schedule** – automatic sorting and reconcile, one line each.
- **Delete mailbox** at the end.

**Save settings** stays at the bottom of the window and stands out once something changed; a form with unsaved changes says so, and leaving the page asks first. An error about one field shows at that field.

Settings are written to the mailbox's `mailbox.toml` (comments are kept) and checked the way the sorter loads them. The previous version is kept as `mailbox.toml.bak`. They apply from the next run, without a restart.

## Global settings

At the bottom of the sidebar:
- the UI language and appearance (automatic, light or dark)
- **AI service**: the classification endpoint, model and API key; text length, timeout and pause between requests under *Fine-tuning*
- **Mail**: an SMTP account for a note when a scheduled task fails and a daily summary (see [[Schedule and maintenance]])

**Save settings** stays at the bottom of the window. Each test is in its section, tries the values as they are in the form and shows its result there – it saves nothing: **Check model** sends the model one sample mail, **Send test mail** tests the mail account.

**Log out everywhere** (section *Sessions*) logs out every browser that is logged in, this one too – after using someone else's computer, or if a login may have been copied. A normal logout only ends the session of its own browser.
