Microsoft no longer accepts passwords for IMAP, not even app passwords. This applies to Outlook.com and Hotmail since 2024 and to Microsoft 365. Sortroom therefore signs in with your Microsoft account through OAuth. **For personal accounts there is nothing to register:** Sortroom brings its own Microsoft app.

## Add the mailbox

1. **Add mailbox → Outlook.com / Microsoft 365.** The server (`outlook.office365.com:993`) and the sign-in method are set by the type.
2. Enter your address as **User**. Leave **Client ID** and **Tenant** empty, then **Create mailbox**.
3. **Sign in with Microsoft** opens a new tab. Choose the account and allow Sortroom access to your mail.
4. **Back to Sortroom.** If the admin UI runs on another computer, the tab ends on an error page at `http://localhost…`. That is expected: copy its whole address into the field Sortroom shows. If you use the UI on the Docker host itself, it comes back by itself.
5. **Check connection** in the mailbox's settings (section *Connection*) logs in and lists the target folders.

Sortroom keeps only the token of the sign-in in the mailbox's `secrets.toml`. Microsoft offers no way to revoke it from Sortroom. To end the access, remove Sortroom under [account.live.com/consent/Manage](https://account.live.com/consent/Manage) (personal accounts) or [myapplications.microsoft.com](https://myapplications.microsoft.com/) (work accounts).

## Microsoft 365 in an organization

- **IMAP** must be allowed for the mailbox; administrators can switch it off.
- **Approval:** the organization may require an administrator to approve Sortroom's app before users can sign in. The sign-in then says so.
- **Own app:** if the organization only allows its own apps, register one as below and enter its client ID and tenant.

## Your own app (optional)

Registering an app needs a Microsoft Entra tenant. A work account has one. A personal Outlook.com account can't register apps without an Azure account: the Entra admin center answers with *AADSTS50020*.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com/) open **App registrations → New registration**. Enter a name, e.g. "Sortroom", and the account types, usually *Accounts in this organizational directory only*.
2. Under **Authentication** add the platform **Mobile and desktop applications** with the redirect URI `http://localhost/oauth/callback`. Don't use one of the suggested URIs. If the portal only offers the suggestions, open **Manifest** instead and enter it there:
   ```json
   "publicClient": {
       "redirectUris": [ "http://localhost/oauth/callback" ]
   },
   ```
3. Under **API permissions** add the delegated permissions `offline_access` and `IMAP.AccessAsUser.All` (Microsoft Graph). Sortroom asks for them at the sign-in anyway; listed here, an administrator can grant them for the whole organization.
4. Copy the **Application (client) ID** into the mailbox's settings. There is no client secret. For **Tenant**:
   - your organization's tenant ID, for an app of one organization
   - empty (`common`), for one that allows personal and work accounts
   - `consumers`, for personal accounts only
