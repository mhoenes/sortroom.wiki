## What you need

- A machine that runs Docker, amd64 or arm64 (e.g. a home server, a NAS or a Raspberry Pi).
- Access to each mailbox:
  - **Outlook.com / Microsoft 365:** the sign-in with your account. See [[Outlook and Microsoft 365]].
  - **Gmail:** your own OAuth app or an app password. See [[Gmail]].
  - **Any other provider:** the IMAP login. See [[Other providers]].
- An API key for the classification endpoint, e.g. from [OpenRouter](https://openrouter.ai/settings/keys), or your own server that speaks the [TypeSafe API](https://docs.typesafe.ai/api).

## Setting up

1. **Get the files.** Create a folder with the three files Sortroom needs on the host. The code comes with the image.

   ```sh
   mkdir -p sortroom/config sortroom/logs sortroom/mailboxes && cd sortroom
   curl -fsSLO https://raw.githubusercontent.com/mhoenes/sortroom/main/docker-compose.yml
   curl -fsSL -o .env https://raw.githubusercontent.com/mhoenes/sortroom/main/.env.example
   curl -fsSL -o config/config.toml https://raw.githubusercontent.com/mhoenes/sortroom/main/config/config.toml
   sudo chown -R 1000:1000 config logs mailboxes
   ```

   The container runs as uid 1000 and must be able to write `config/`, `logs/` and `mailboxes/`. A folder it can't write is shown read-only in the UI.
2. **Configure.** In `.env` set `ADMIN_PASSWORD` (at least 8 characters). In `docker-compose.yml` set `TZ` to your time zone; expiry dates, "today" and the times in the UI follow it.
3. **Start** with `docker compose up -d` and open `http://<docker-host>:8765`.
4. **API key.** Under **Global settings** enter it and press **Save & check**. That sends the model one sample mail and shows the answer.
5. **First mailbox.** Under **Add mailbox** choose the type, enter the login and pick the standard categories. **Save & check** in the mailbox's settings logs in and lists the target folders.

From then on the mailbox is sorted every 10 minutes. New mail waits 24 hours in the inbox first. You can try everything without moving mail: see *Try it first* on [[Schedule and maintenance]].

### Settings in `.env`

| Variable | What |
|---|---|
| `ADMIN_PASSWORD` | login for the admin UI (required, at least 8 characters) |
| `API_TOKEN` | only for the [[HTTP API]], at least 16 characters |
| `UI_PORT` | host port of the admin UI (default 8765) |
| `UI_SECURE_COOKIES=1` | when the UI is served over HTTPS |
| `SORTROOM_IMAGE` | another image, e.g. a pinned version `ghcr.io/mhoenes/sortroom:0.13`, `:edge` or a local build |
| `SORTROOM_SCHEDULER=off` | no automatic runs in this container |
| `SOURCE_URL` | where the sidebar's "Source code" link points (see License in the README) |

Logins and the API key are **not** set here but in the UI. See [[Mailboxes and files]].

## Keep the admin UI private

The UI speaks plain HTTP on port 8765, on every network interface of the host. You have three options:
- Use it only in your home network or over a VPN.
- Put it behind a reverse proxy with HTTPS and set `UI_SECURE_COOKIES=1`.
- Publish it on the host itself only: change the port line in `docker-compose.yml` to `"127.0.0.1:8765:8765"`.

Logins last 7 days. After 5 failed logins from one address within 15 minutes, further attempts are refused for a while. **Global settings → Log out everywhere** ends every session at once.

## Updating

```sh
docker compose pull && docker compose up -d
```

- **Versions:** `docker-compose.yml` uses `ghcr.io/mhoenes/sortroom:latest`, the latest release. To stay on one version, set `SORTROOM_IMAGE=ghcr.io/mhoenes/sortroom:0.15` (only patch updates) or `:0.15.0` (exactly this one) in `.env`. `:edge` follows the development branch – only for trying out what is not released yet.
- **Minor versions:** read [[Upgrading]] before you update to a new minor version.

## Backup

Back up the whole folder, above all `config/` and `mailboxes/`. They hold:
- the settings
- the logins and the API key (`secrets.toml`, not copied anywhere else)
- each mailbox's log `state.db`

`logs/` is optional. See [[Mailboxes and files]].

**Don't run two installations on the same mailbox**, e.g. the container and a copy on your PC. Each has its own log, and they would not know about each other's work.
