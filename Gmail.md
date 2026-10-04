A Gmail mailbox can use either of two logins:

- **Sign-in with Google (OAuth)**. The recommended way. You create your own OAuth app once, for free, which takes about ten minutes.
- **An app password**. Quicker, but it needs two-factor authentication on the Google account, and Google may stop offering app passwords.

## Sign-in with Google

Sortroom can't bring a shared app for Gmail. Gmail's scope `https://mail.google.com/` is *restricted*, and Google only allows restricted scopes in a shared app after a security assessment. Your own app is only used by you and needs no approval.

### Create the app

The names are those of the Google Cloud console; they may differ slightly.

1. **Project.** In the [Google Cloud console](https://console.cloud.google.com/) create a project, e.g. "Sortroom", and select it. Under **APIs & Services → Library** enable the **Gmail API**.
2. **Consent screen.** Open **Google Auth Platform** and press **Get started**:
   - app name "Sortroom"
   - your address as support and developer contact
   - audience **External**
3. **Scope.** Under **Data access → Add or remove scopes**, enter `https://mail.google.com/` under *Manually add scopes*, then **Add to table → Update → Save**. Google marks it as *restricted*; it is the only scope that allows IMAP.
4. **Publish the app.** Under **Audience** press **Publish app** so the status is **In production**. This is important: while an app is in *Testing*, Google ends its sign-ins after 7 days.
   - A published app works for your own use (up to 100 users) without Google's verification.
   - **Don't submit it for verification**, and leave the links under **Branding** (home page, privacy policy, terms) empty. Google only accepts those on a domain you have proven to own.
5. **Client.** Under **Clients → Create client** choose the type **Desktop app**. Copy the **client ID** (ending in `.apps.googleusercontent.com`) and the **client secret** right away. Newer consoles show the secret only once.

### Add the mailbox

1. **Add mailbox → Gmail.** The server (`imap.gmail.com:993`) and the sign-in method are set by the type.
2. Three steps stand above the fields (your OAuth app, its client ID and secret, the sign-in). Enter your Gmail address as **User**, plus the **client ID** and **client secret**, then **Create mailbox**.
3. **Sign in with Google** opens a new tab.
   - Choose the account.
   - Google warns that it *hasn't verified this app*. That is about your own app; continue via **Advanced → Go to Sortroom**.
   - Allow the access. Google words it as "read, compose, send and permanently delete all your email". That is what `https://mail.google.com/` means; Sortroom only reads, moves and flags. See [PRIVACY.md](https://github.com/mhoenes/sortroom/blob/main/PRIVACY.md).
4. **Back to Sortroom.** If the admin UI runs on another computer, the tab ends on an error page at `http://localhost…`. That is expected: copy its whole address into the field Sortroom shows. If you use the UI on the Docker host itself, it comes back by itself.
5. **Check connection** in the mailbox's settings (section *Connection*) logs in and lists the target folders.

Sortroom keeps only the token of the sign-in in the mailbox's `secrets.toml`. You need to sign in again after changing the client ID, or when you remove the access at [myaccount.google.com/connections](https://myaccount.google.com/connections). Deleting the mailbox in Sortroom revokes the sign-in at Google.

## App password

1. Turn on two-factor authentication for the Google account. Then create an app password under [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).
2. **Add mailbox → Other IMAP server**:
   - server `imap.gmail.com`, port 993
   - your Gmail address as user
   - the app password (16 characters, spaces don't matter)

## Folders are labels

Gmail has no folders below the inbox. For `imap.gmail.com` the standard categories therefore use top-level labels: `Promotions`, not `INBOX/Promotions`. Outlook and other clients still show them.
