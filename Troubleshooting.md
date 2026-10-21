## Where are the logs?

- **Jobs from the admin UI:** every job started in the UI shows its log on its own page. You find it under Maintenance → *Recent jobs*.
- **Scheduled runs:** they log to `logs/sortroom.log` and to `docker compose logs -f sortroom` (`docker logs -f sortroom` without Compose). The overview's *Recent runs* shows their result.

## Locked out of the login

**"Too many failed logins" although you typed the right password once**
Behind a reverse proxy in another container Sortroom counts all logins as coming from the proxy, so wrong passwords from anywhere count against you. **Global settings → Sessions** names the proxy's address when that is the case; set `FORWARDED_ALLOW_IPS=<that address>` in `.env` and restart the container (see *Keep the admin UI private* on [[Installation]]). The lock ends by itself after 15 minutes, or by restarting the container.

**`<defunct>` processes pile up in `docker top` or `ps`**
Up to 0.27.1 the container's first process was the web server, which doesn't collect processes that end after their parent (the Docker health check's, for one). From 0.27.2 `tini` is PID 1 and does, so update the image and restart the container; the old entries go with the restart.

## Files and permissions

**A page says it is read-only, or saving fails with "not writable"**
Sortroom can't write the folder. When the container starts it gives `config/`, `mailboxes/` and `logs/` to `PUID`:`PGID` (default 1000); its log then says *gave … file(s) and folder(s) to …*. Some network shares don't allow changing the owner: the log says *could not change the owner*. Then set `PUID` and `PGID` to the share's owner (e.g. `id -u` and `id -g` of that user on the NAS), or give the folders that user's rights on the NAS.

**The container doesn't start: "PUID='0' is not allowed"**
Sortroom never runs as root. Use the user that owns the folders.

## Mail from Sortroom

**The test mail fails**
The message names the server's reason. Check server, port and encryption together (587 with STARTTLS, 465 with SSL/TLS), and the login. Many providers need an app password for this, like for IMAP, and only accept your own address as *From*.

**No daily summary**
It comes once a day after the set time, and not on a day with nothing to report. The container log says *daily summary: nothing to report today*, or why sending failed. A failed attempt isn't repeated the same day.

## Logins and sign-in

**"not set: IMAP password (mailbox settings) …"**
The login or the API key is missing. Enter it in the mailbox's Settings or under Global settings.

**The IMAP check fails**
- Check the server, the port (993) and the login.
- Gmail and accounts with two-factor authentication need an app password or the OAuth sign-in.
- Microsoft only accepts the OAuth sign-in. See [[Outlook and Microsoft 365]].
- Some providers switch IMAP off by default.

**"The sign-in with Google has expired or was revoked"**
Sign in again in the mailbox's Settings (**Save & sign in**). If it happens every week, your Google app is still in *Testing*: publish it (see [[Gmail]]). The message ends with the provider's reason where it gives one, e.g. `(AADSTS70000)` when the access was removed in the Microsoft account.

**Google shows "Access blocked" or asks for verification**
Publish the app, but don't submit it for verification and leave the branding links empty (see [[Gmail]]).

**Microsoft shows an error (AADSTS…) at the sign-in**
- *AADSTS50020* in the Entra admin center: a personal account can't register apps without an Azure account. You don't need to; Sortroom brings its own app.
- *redirect_uri is not valid* with your own app: add `http://localhost/oauth/callback` for the platform *Mobile and desktop applications* (or in the manifest), see [[Outlook and Microsoft 365]].
- In an organization it may say that an administrator has to approve the app first.

**After signing in, the tab shows "This site can't be reached"**
That is expected when the admin UI runs on another computer. Copy the whole address of that page into the field on Sortroom's sign-in page.

## The model

**The model check fails with HTTP 401, 402 or 403**
The API key is wrong, or the provider account has no credit left.

**Costs stay at $0**
The provider doesn't report the cost in `usage.cost`. OpenRouter does.

## Sorting

**Mail stays in the inbox**
One of these applies:
- It is younger than the waiting time.
- The model was uncertain; see *To review*.
- Its category has no target folder.

**Nothing is sorted at all**
- Check the status under Settings → Schedule.
- `SORTROOM_SCHEDULER` must not be `off`.
- Check the last runs on the overview.

**Mail is sorted into the wrong category**
Sharpen the description of the category (see [[Categories]]) and check it with **Test with the model**. For senders that are always the same, a sender rule is simpler.

**New mail keeps showing up under *To review* after I deleted it**
The daily reconcile removes deleted mail from the list. To do it at once, use Maintenance → *Reconcile the log with the mailbox*.

## Still stuck?

Open an [issue](https://github.com/mhoenes/sortroom/issues) with:
- the Sortroom version (bottom of the sidebar)
- your mail provider
- the relevant log lines

Leave out addresses, tokens and passwords.
