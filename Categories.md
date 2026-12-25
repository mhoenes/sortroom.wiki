## How the model decides

1. **Which mail.** Sortroom looks at mail in the inbox from the last `lookback_days` (7) that isn't in the mailbox's log yet and arrived at least `min_age_hours` ago:
   - The waiting time is 24 hours with the standard categories; 0 sorts at once.
   - With **Sort read mails at once**, mail you already read doesn't wait.
2. **What it sends.** In one request the model gets sender, recipient, subject, attachment names, whether it is a mailing list, and up to 3000 characters of the cleaned text.
3. **What it answers.** Which category fits and how sure it is, and whether the mail needs action from you. For categories with expiry tracking it also answers whether the mail is a time-limited offer and when it ends. The model can only choose among your categories.
4. **Moving.** Confidence ≥ `min_confidence` (0.70) moves the mail to the category's folder. Below that it stays in the inbox and shows up under *To review*.
5. **Starring.** "Needs action" ≥ 0.80 in a category with the star **When action is needed**, or a category with the star **Always**, flags the mail.
6. **Read state.** Mail is read with `BODY.PEEK`, so unread mail stays unread.

`max_per_run` (200) caps the model requests per run, which limits the cost if a lot of mail arrives at once. With the default model on OpenRouter a mail costs roughly $0.00002.

## Standard categories

**Add mailbox** offers the same twelve categories in English and in German. Only keys and folders differ; the descriptions the model reads are English in both. The English names follow Gmail's tabs where they overlap.

| Key (en / de) | Folder (en / de) | Notes |
|---|---|---|
| finance / finanzen | INBOX/Finance / INBOX/Finanzen | routine bills, receipts, statements |
| purchases / bestellungen | INBOX/Purchases / INBOX/Bestellungen | |
| travel / reisen | INBOX/Travel / INBOX/Reisen | travel only |
| appointments / termine | INBOX/Appointments / INBOX/Termine | booked events and appointments |
| documents / unterlagen | INBOX/Documents / INBOX/Unterlagen | to keep for years: contracts, official letters, tax certificates |
| promotions / werbung | INBOX/Promotions / INBOX/Werbung | expiry tracking; expired offers → …/Expired, …/Abgelaufen |
| updates / benachrichtigungen | INBOX/Updates / INBOX/Benachrichtigungen | |
| portal | – (inbox) | "new document in your customer portal" notices |
| personal / persoenlich | – (inbox) | |
| security / sicherheit | – (inbox) | always starred |
| suspicious / verdaechtig | INBOX/Suspicious / INBOX/Verdächtig | phishing and scams, never starred |
| other / sonstiges | – (inbox) | |

For Gmail the folders are top-level labels (`Promotions`, not `INBOX/Promotions`).

## Writing good descriptions

The description is all the model knows about a category.

- **Explain it like to a person.** Write what belongs in the folder, and what doesn't when it is easily confused with another category. For example: "Not advertising for events", "travel only".
- **Keep the text in English**, even in a German mailbox. The standard descriptions do that.
- **Test before saving.** **Test with the model** on the Categories page classifies the category's last 10 mails and 15 others with the draft description, and shows what would change. It starts with up to 10 mails you corrected into or away from the category, with where you put them as the right answer, and says how many of them the draft would get right. The result leads with a verdict and the mails that would be filed differently, says what the sample was made of and folds the unchanged ones. Nothing is moved or saved, and it costs a fraction of a cent.
- **Find weak spots.** Mails under *To review*, and mails you move by hand, show where a description is too vague.
- **Watch the correction rate.** The Categories page shows, per category, the share of the mails the model filed there in the last 30 days that you put elsewhere by hand. A high rate means the description is too vague or overlaps another one.
  - Counted as corrected: moved to another category (or kept in the inbox) on the Mails page, or moved from the model's folder into another category's folder or back into the inbox (noticed by the reconcile).
  - Not counted: sender rules, uncertain mails, mails moved into other folders such as an archive, deleted mails, expired offers.
  - Moving a mail back where the model put it takes the correction back.

## Suggestions from your corrections

The overview shows a **Suggestions** card when your corrections point to something:
- **A sender rule.** When 3 mails of one sender were corrected to the same place within 60 days, Sortroom suggests a rule for that address – or for the whole domain (`@shop.com`) when several of its addresses agree. Never for freemail domains such as gmail.com or web.de. There is no suggestion when the sender also sends mail the model filed right in another category (a rule would misfile it), or when a rule for it exists. **Create the rule** adds it; **Dismiss** keeps it from coming back.
- **A vague description.** When many mails of a category were corrected in the last 30 days – at least 3, and at least a fifth of what the model filed there, or 3 put into it from elsewhere – the card links to the category. Corrections a sender rule explains (suggested or existing) don't count. **Dismiss** hides the hint for 30 days.

After you **move** a mail on the Mails page, its detail offers **Always for this sender?** with the new category chosen.

**Dangerous mail** marks a category for phishing and scams (`danger = true` in the file): its mails are red on the Mails page and its senders get no Unsubscribe. Standard for suspicious / verdaechtig, also after a mailbox from before 0.29; renaming the key keeps it.

Categories can be added, renamed or deleted freely. Renaming a key keeps the log in line (see [[Schedule and maintenance]]).

## Sender rules

Under **Rules** in the mailbox's menu.

- **Order.** Sender rules are checked before the model, in order. The first matching one decides (case-insensitive).
- **What a rule matches:**

  | Rule | Matches |
  |---|---|
  | `news@shop.com` – an address | exactly this sender |
  | `@shop.com` – a domain with @ | every sender of exactly this domain (not `x@shop.com.example`, not `x@mail.shop.com`) |
  | `shop.com` – a domain without @ | this domain and its subdomains (`x@mail.shop.com`), not `x@myshop.com` |
  | `newsletter` – other text | any sender address that contains it |

  Domains are compared whole, so a rule for your bank can't be fooled by a look-alike domain.
- **Actions.** **Leave in the inbox** keeps the mail untouched. A category moves it to that category's folder.
- **No model request.** A rule costs nothing, and its mail gets no star and no expiry date.
- **Where.** Create rules under Settings, or from a mail on the Mails page. They apply to normal runs, backfills and re-sorts; the waiting time still applies.

In `mailbox.toml`:

```toml
[[sender_rules]]
match = "scanner@example.com"   # scan-to-mail: always stays in the inbox
action = "inbox"

[[sender_rules]]
match = "@newsletter.example"
action = "promotions"           # any category key
```

## Expired offers

- **Expiry tracking.** For categories with **Track expiry date** (Promotions), the model also estimates when an offer ends: the same day, 1–2 days, a week or a month.
- **Deadlines in the text win.** An explicit one ("valid until 30 September", "gültig bis 30.09.") takes precedence over the estimate.
- **Moving.** Every live run moves mails whose last valid day has passed to the category's expired folder (`INBOX/Promotions/Expired`), or to the mailbox's default folder for expired mail. Without such a folder the dates are only recorded.
- **By hand.** You can set or clear an offer's date on the Mails page.
- **Older mail.** Offers sorted before expiry tracking was on get their dates via **Recheck expiry dates** ([[Schedule and maintenance]]).
