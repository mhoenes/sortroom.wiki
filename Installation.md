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
   ```

   Sortroom runs as user and group 1000 and takes over `config/`, `logs/` and `mailboxes/` when the container starts. To run it as another user, e.g. the owner of a NAS share, set `PUID` and `PGID` in `.env` (see the table below). A folder it can't write is shown read-only in the UI.
2. **Configure.** In `.env` set `ADMIN_PASSWORD` (at least 8 characters). In `docker-compose.yml` set `TZ` to your time zone; expiry dates, "today" and the times in the UI follow it.
3. **Start** with `docker compose up -d` and open `http://<docker-host>:8765`. Without Compose: see *With docker run instead of Compose* below.
4. **API key.** Under **Global settings** enter it and press **Check model**. That sends the model one sample mail and shows the answer; then **Save settings**.
5. **First mailbox.** Under **Add mailbox** choose the type and enter the login; the standard categories are the default. For an IMAP login with password, **Check connection** on that page logs in before anything is created.

From then on the mailbox is sorted every 10 minutes. New mail waits 24 hours in the inbox first. You can try everything without moving mail: see *Try it first* on [[Schedule and maintenance]].

### Settings in `.env`

| Variable | What |
|---|---|
| `ADMIN_PASSWORD` | login for the admin UI (required, at least 8 characters) |
| `API_TOKEN` | only for the [[HTTP API]], at least 16 characters |
| `PUID`, `PGID` | user and group Sortroom runs as (default 1000); the three folders are given to them when the container starts. `0` (root) is refused |
| `UI_PORT` | host port of the admin UI (default 8765) |
| `UI_SECURE_COOKIES=1` | when the UI is served over HTTPS |
| `SORTROOM_IMAGE` | another image, e.g. a pinned version `ghcr.io/mhoenes/sortroom:0.13`, `:edge` or a local build |
| `SORTROOM_SCHEDULER=off` | no automatic runs in this container |
| `SOURCE_URL` | where the sidebar's "Source code" link points (see License in the README) |

Logins and the API key are **not** set here but in the UI. See [[Mailboxes and files]].

## With docker run instead of Compose

Everything `docker-compose.yml` sets up also works with a plain `docker run`, e.g. for a NAS UI or a container manager without Compose. Get `.env` and `config/config.toml` as in step 1 (`docker-compose.yml` isn't needed) and set `ADMIN_PASSWORD` in `.env`. Then, in the `sortroom` folder:

```sh
docker run -d --name sortroom --restart unless-stopped --stop-timeout 30 \
  -p 8765:8765 \
  --env-file .env -e TZ=Europe/Berlin \
  -v "$PWD/config:/app/config" \
  -v "$PWD/mailboxes:/app/mailboxes" \
  -v "$PWD/logs:/app/logs" \
  ghcr.io/mhoenes/sortroom:latest
```

- `--stop-timeout 30` gives a run in progress up to 30 seconds to finish and log what it has when the container is stopped (Docker's default is 10; `docker-compose.yml` sets `stop_grace_period: 30s` for the same reason).
- `-p 8765:8765` publishes the admin UI; `-p 127.0.0.1:8765:8765` only on the host itself (see *Keep the admin UI private*). `UI_PORT` in `.env` only applies to Compose: change the first number here instead.
- `TZ` is your time zone.
- The image is named on the command line; `SORTROOM_IMAGE` in `.env` only applies to Compose. Pin a version the same way, e.g. `ghcr.io/mhoenes/sortroom:0.29`.
- Another user than 1000: `PUID` and `PGID` in `.env`, or `-e PUID=1002 -e PGID=1002`.
- Keep the command, e.g. in a file `run.sh`: you need it again for every update.

The logs of the scheduled runs: `docker logs -f sortroom`.

## Keep the admin UI private

The UI speaks plain HTTP on port 8765, on every network interface of the host. You have three options:
- Use it only in your home network or over a VPN.
- Put it behind a reverse proxy with HTTPS and set `UI_SECURE_COOKIES=1`.
- Publish it on the host itself only: change the port line in `docker-compose.yml` to `"127.0.0.1:8765:8765"`.

Logins last 7 days; the login page says so. The cookies are signed with a random key kept in `secrets.toml` (`[ui] session_secret`; `SESSION_SECRET` in `.env` sets one yourself). After 5 failed logins from one address within 15 minutes, further attempts are refused for a while. Behind a **reverse proxy in another container** (Traefik, nginx, Caddy on the Docker network) Sortroom sees only the proxy's address, so everybody shares one count: a few wrong passwords from anywhere lock you out too. Set `FORWARDED_ALLOW_IPS` in `.env` to the proxy's address or network (e.g. `172.18.0.2` or `172.18.0.0/16`) and restart the container, so the real client address from `X-Forwarded-For` is used. List only a proxy that is the only way to reach port 8765: a header anyone can set would let a guesser pick their own address. **Global settings → Sessions** says when this is needed, and the log warns at the first failed login. **Global settings → Log out everywhere** ends every session at once.

## Updating

```sh
docker compose pull && docker compose up -d
```

With `docker run`: pull the image, remove the container and start it again with the same command. Settings, logins and logs are in the folders and stay.

```sh
docker pull ghcr.io/mhoenes/sortroom:latest
docker rm -f sortroom
sh run.sh   # the docker run command from above
```

- **Versions:** `docker-compose.yml` uses `ghcr.io/mhoenes/sortroom:latest`, the latest release. To stay on one version, set `SORTROOM_IMAGE=ghcr.io/mhoenes/sortroom:0.26` (only patch updates) or `:0.29.0` (exactly this one) in `.env`. `:edge` follows the development branch – only for trying out what is not released yet.
- **Minor versions:** read [[Upgrading]] before you update to a new minor version.

## Backup

Back up the whole folder, above all `config/` and `mailboxes/`. They hold:
- the settings
- the logins and the API key (`secrets.toml`, not copied anywhere else)
- each mailbox's log `state.db`

`logs/` is optional. See [[Mailboxes and files]].

**Don't run two installations on the same mailbox**, e.g. the container and a copy on your PC. Each has its own log, and they would not know about each other's work.
