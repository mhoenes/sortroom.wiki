The admin UI runs on port 8765 of the Docker host. You log in with `ADMIN_PASSWORD`. It is in English or German, set for everybody under **Global settings → Language**.

The sidebar lists your mailboxes; the badge shows how many mails are waiting for review. For the selected mailbox it has these pages:

## Overview

![Overview of a mailbox](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/overview.png)

- the last and the next run
- mail sorted today
- mail to review
- this month's cost
- the uncertain mails
- the received mail of the last 7 days by folder
- the recent runs

**All mailboxes** at the top of the sidebar shows the same key figures for every mailbox.

## Mails

![Mails page with the detail panel of an uncertain mail](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/mails.png)

Everything Sortroom processed. You can search and filter by category, folder, period, uncertain, starred and deleted mail. Click a mail to open its detail panel:

- **Accept** – move an uncertain mail to the suggested category.
- **Move** – put a mail into another category; it is logged as "by hand".
- **Valid until** – set or clear an offer's expiry date.
- **Create a sender rule** – from the mail's sender.

## Categories

![Categories page with the Promotions category open](https://raw.githubusercontent.com/mhoenes/sortroom/main/docs/screenshots/categories.png)

The categories of the mailbox, with the number of mails in the last 30 days. For each one you set:
- its name and the description the model reads
- its target folder
- whether to star mail (always, or when action is needed)
- whether to track expiry dates, and a folder for expired offers

**Test with the model** checks a draft description before you save it. See [[Categories]].

## Maintenance

Runs by hand and repairs, each as a background job with its own log. Every task has a **Dry run** that changes nothing. See [[Schedule and maintenance]].

## Settings

- **Mailbox** – name (its folder follows it), IMAP server, port and inbox.
- **Login** – sign-in method (password, Google or Microsoft), user, password or OAuth client; **Save & sign in** and **Save & check**.
- **Sorting** – minimum confidence, star threshold, time-limited offer threshold, waiting time, look-back, max. mails per run, default folder for expired mail.
- **Schedule** – automatic sorting and reconcile.
- **Sender rules**.
- **Delete mailbox** at the end.

Settings are written to the mailbox's `mailbox.toml` (comments are kept) and checked the way the sorter loads them. The previous version is kept as `mailbox.toml.bak`. They apply from the next run, without a restart.

## Global settings

At the bottom of the sidebar:
- the UI language
- the classification endpoint, model, text length, timeout and pause between requests
- the API key

**Save & check** sends the model one sample mail.
