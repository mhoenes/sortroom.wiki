The admin UI runs on port 8765 of the Docker host. You log in with `ADMIN_PASSWORD`; a password manager can fill it, and a button shows the password while you type. It is in English or German, set for everybody under **Global settings → Language**. It comes in light and dark: by default it follows the system setting of each device; **Global settings → Appearance** can fix it to light or dark.

The sidebar lists your mailboxes; the badge shows how many mails are waiting for review. For the selected mailbox it has these pages:

## Overview

![Overview of a mailbox](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/overview.png)

- below the title what the mailbox is doing: the schedule (a link to switch it on when it is off) and the waiting time
- an **error of today**, when no later run made it good: what it said, what it means, and **Check the connection** or **Check the AI service**
- four figures, each with one period, each a link to what is behind it: the last run (Maintenance), starred mail of 7 days, the share of the model's decisions of 30 days you corrected by hand (Categories) and this month's cost (the AI service)
- mail to review: **Start reviewing** opens the newest uncertain mail on the Mails page, and **Accept** in a row takes its suggestion (where the category has a folder); with nothing to review it says so
- **Suggestions** from your corrections, when there are any: sender rules to create, and categories whose description may be too vague (see [[Categories]])
- the received mail of the last 7 days by folder; each bar opens those mails
- the runs: today in one line (runs, mails moved, errors), the runs worth a look of the last 7 days (with errors, and everything but scheduled runs) with their messages and **Undo …**, and the latest runs folded (see [[Schedule and maintenance]])

**All mailboxes** at the top of the sidebar has a card per mailbox, the ones with an open error first, with its error and the way out. A line below the title sums up sorted today, to review and the cost. A card's button is **Review (n)** when there is something to review; a mailbox without a login says *Not set up* and offers **Add the login**, and a notice on top says when no API key for the AI service is saved (nothing is sorted then). **Add mailbox** is in the header, on a phone below the cards.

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

**Several mails at once.** Each mail has a box (a deleted one doesn't), and the box in the header chooses the whole page; on a phone **Choose mails** switches the boxes on, and a tap on a row chooses it. While some are chosen, a bar shows how many and offers **Accept suggestions** (each mail goes to the folder of its suggested category; a mail already sorted, or whose category has no folder, stays), **Move to …** (one category or the inbox), **Star**, **Remove star** and **Clear**. Moving asks first, with how many. All of it uses one IMAP session; the result is one sentence (*2 mails moved, 1 not found …*), and what didn't work stays chosen. Moving counts as a correction of the model's decision, like for a single mail.

## Subscriptions

The senders whose mails carry an unsubscribe link (the `List-Unsubscribe` header), by the number of mails in the last 90 days, with their name, most frequent category and last mail. You can search for a name or address and filter by category and status:
- **To do** (the default) – not unsubscribed yet, or mail still comes after you did; those come first.
- **Mail despite unsubscribing**, **Unsubscribed**, **All**.

Each sender has one **Unsubscribe**:
- Where the sender offers one-click unsubscribe (RFC 8058), Sortroom sends the request after you confirm; the confirmation names the server it goes to. It only goes to public https addresses, never into your own network. See [PRIVACY.md](https://github.com/mhoenes/sortroom/blob/main/PRIVACY.md).
- Otherwise it opens the sender's unsubscribe page or mail; afterwards the row asks **Done?** to **Mark as unsubscribed**. That and *or by mail* are also behind **⋯**.
- Senders whose mail was sorted into a category marked *Dangerous mail* (standard: suspicious / verdaechtig) get no Unsubscribe: it would only tell them the address is read.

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

**Test with the model**, right below the description, checks a draft before you save it; the result leads with what would be filed differently and says what the sample was; back from the test, the whole form is as you left it, not saved yet. **↑ / ↓** beside the heading change the order of the categories in all lists. See [[Categories]].

## Rules

Everything Sortroom does by your rules, without asking the model – one form, one **Save rules**:
- **Sender rules** – where mail from a sender goes, before the model is asked (see [[Categories]]). The first matching rule wins and the order of the rows is the order of the check: **↑ / ↓** move a rule. Under each rule: what it matches in words, how many mails of the last 30 days it catches (from the log, saved or not), and *Never reached* when a rule above takes everything it would. A rule can also be made from a mail on the Mails page, on Subscriptions and from the Overview's suggestions.
- **Deletion rules** – what goes to the trash after a time, with a **Dry run** of the rules as they are in the table, saved or not (see [[Schedule and maintenance]]).

## Maintenance

Runs by hand and repairs, each as a background job with its own log. Every task has a **Dry run** that changes nothing; the real button is named after the task (*Sort now*, *Apply rules* …) and asks first when the task moves mail. Sorting, **Undo a run** and looking after the mailbox come first; re-sorting a folder, expiry dates, moving a category and the renames are folded under **More tasks**. See [[Schedule and maintenance]].

**A job's page** shows its state and the log while it runs (no reloading), says in words what a failure points to, marks warnings and errors in the log (*Problems only*, *Copy log*) and, after a dry run, offers *Run for real now* with the number of mails it counted.

## Settings

- **Mailbox** – display name, and the folder name (the id, see [[Mailboxes and files]]) behind **Rename**.
- **Connection** – IMAP server, port and inbox; sign-in method (password, Google or Microsoft), user, password or OAuth client. **Check connection** logs in with the values in the form and lists the target folders – it saves nothing. **Save & sign in** (Google, Microsoft) saves first, because the sign-in comes back to the stored app.
- **Sorting** – thresholds (minimum confidence, star, time-limited offer), runs (waiting time, look-back, max. mails per run), the default folder for expired mail.
- **Schedule** – automatic sorting and reconcile, one line each.
- **Log** – *Forget mails after*: the reconcile removes mails sorted longer ago from the log (6 months at the earliest; *keep everything* by default). Mails still in the inbox for review stay, and a forgotten mail that is put back into the inbox is sorted again. The *All* period and the cost totals then cover only what the log still holds.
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
