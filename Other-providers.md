Sortroom works with any mailbox that offers IMAP over SSL. Choose **Add mailbox → Other IMAP server** and enter:

- **Server and port** – from your provider's help, usually a name like `imap.<provider>` and port **993**.
- **Inbox** – the folder Sortroom sorts from, almost always `INBOX`.
- **User** – usually your full e-mail address.
- **Password** – your mail password, or an **app password** where the provider asks for one. That is often the case with two-factor authentication.

Look up these values in your provider's help ("IMAP settings", "set up an e-mail program"). Some providers switch IMAP off by default and need it enabled in the mailbox's web settings first.

**Check connection** logs in without creating anything: on the **Add mailbox** page for an IMAP login with password, and later in the mailbox's settings (section *Connection*), where it also lists the target folders. If it fails, see [[Troubleshooting]].

The folders of the categories are created on the first live run. `INBOX/Finance` becomes `INBOX.Finance` on servers that use `.` as folder separator; **Check connection** shows which one your server uses.
