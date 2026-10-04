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

Everything Sortroom processed, with the sender's display name beside the address. You can search (sender, name or subject) and filter by category, folder, period, uncertain, starred and deleted mail; on a phone the filters fold into **Filters**. Where a mail is not in its category's folder, the list says where it is. Click a row to open the mail's details (beside the list; on a tablet over it, on a phone above it; **Escape** closes them, **j** / **k** or the arrows go to the next and the previous mail):

- on top what was decided and why: by the model with its confidence, by a sender rule or by hand; the rest under **More details**
- **Accept** – move an uncertain mail to the suggested category, then on to the next mail.
- **Correct** – put a mail into another category (logged as "by hand"), then on to the next mail.
- **Star** – set or remove the star, on the server too.
- **all from this sender** – the list of the sender's mails.
- **Valid until** – set or clear an offer's expiry date.
- **Create a sender rule** – from the mail's sender.

## Subscriptions

The senders whose mails carry an unsubscribe link (the `List-Unsubscribe` header), by the number of mails in the last 90 days, with their name, most frequent category and last mail. You can search for a name or address and filter by category and status:
- **To do** (the default) – not unsubscribed yet, or mail still comes after you did; those come first.
- **Mail despite unsubscribing**, **Unsubscribed**, **All**.

Each sender has one **Unsubscribe**:
- Where the sender offers one-click unsubscribe (RFC 8058), Sortroom sends the request after you confirm; the confirmation names the server it goes to. It only goes to public https addresses, never into your own network. See [PRIVACY.md](https://github.com/mhoenes/sortroom/blob/main/PRIVACY.md).
- Otherwise it opens the sender's unsubscribe page or mail; afterwards the row asks **Done?** to **Mark as unsubscribed**. That and *or by mail* are also behind **⋯**.
- Senders whose mail was sorted as suspicious get no Unsubscribe: it would only tell them the address is read.

The status shows **Unsubscribed** with the date and, if mail still comes, how many since; **Not unsubscribed** takes the mark back. Below the category: the sender rule that applies, or **Create a rule**, which opens [Rules](#rules) with a new row for the address to check and save. After an action the page comes back at the sender's row, with how it went.

The links are read when mail is sorted, and for mail sorted before when the log is reconciled.

## Categories

![Categories page with the Promotions category open](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/categories.png)

The categories of the mailbox, with the number of mails in the last 30 days (a click shows them on the Mails page) and the share of them you **corrected** by hand (see [[Categories]]). Marks after the name show the star (filled: always, faint: when action is needed) and expiry tracking; a folder that differs from the name stands out. For each category you set:
- its name – a new category's key is made from it; later the key is renamed under Maintenance
- the description the model reads; the field grows with it and counts the 4000 characters
- its target folder – the known folders are offered, and a new one is pointed out, since Sortroom creates it on the first run
- the star: never, when action is needed, or always
- whether to track expiry dates, and a folder for expired offers

**Test with the model**, right below the description, checks a draft before you save it; back from the test, the whole form is as you left it, not saved yet. **↑ / ↓** beside the heading change the order of the categories in all lists. See [[Categories]].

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
