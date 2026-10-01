Sortroom sorts on its own schedule. The HTTP API is for triggering runs from outside, e.g. from cron, home automation or [n8n](https://n8n.io).

## Authentication

Set `API_TOKEN` in `.env` (at least 16 characters, e.g. `openssl rand -base64 32`) and restart the container. Every endpoint except `/health` needs the header:

```
Authorization: Bearer <API_TOKEN>
```

- A missing or wrong token gets **401**.
- Without a valid `API_TOKEN` in `.env`, every endpoint answers **500** "API_TOKEN is not configured".

The API is served on the same port as the admin UI (8765).

## Endpoints

| Endpoint | What |
|---|---|
| `GET /health` | liveness, no token needed |
| `GET /mailboxes` | the configured mailboxes |
| `POST /run` | a normal run of every mailbox, or of one |
| `POST /backfill` | a backfill in the background, returns a job |
| `GET /jobs/{id}` | status and result of a backfill job |
| `POST /recheck-expiry` | find expiry dates of already sorted offers |
| `DELETE /mailboxes/{id}` | delete a mailbox for good |

### `GET /health`

```json
{"status": "ok", "busy": false}
```

`busy` is true while a run holds a mailbox's lock.

### `GET /mailboxes`

```json
[{"id": "me-example-com", "name": "me@example.com", "busy": false},
 {"id": "work", "name": "Work", "busy": true}]
```

### `POST /run`

Body (all optional): `{"live": true, "limit": 50, "mailbox": "work"}`

- `live` defaults to **true**. With `false` it is a dry run that writes a CSV report and changes nothing.
- Without `mailbox`, every mailbox is run one after the other. A busy one is skipped (`"skipped": "another run is active"`).
- With `mailbox`, a busy mailbox answers **409**.

```sh
curl -X POST http://docker-host:8765/run \
  -H "Authorization: Bearer $API_TOKEN" -H "Content-Type: application/json" \
  -d '{"live": true}'
```

```json
{"ok": true,
 "results": {
   "me-example-com": {"ok": true, "exit_code": 0, "live": true, "classified": 3, "moved": 2, "flagged": 1,
                      "kept_in_inbox": 1, "time_limited_offers": 1, "expired_moved": 0, "failed": 0,
                      "cost_usd": 6e-05, "categories": {"promotions": 2, "finance": 1},
                      "report": null, "error": null},
   "work": {"ok": true, "skipped": "another run is active"}}}
```

`ok` at the top is false if a mailbox's run failed. Its `error` then says why, e.g. a login problem.

### `POST /backfill` and `GET /jobs/{id}`

Sorts older mail from a start date, in the background. Body: `{"since": "2026-01-01", "live": false, "limit": 500, "mailbox": "work"}`

- `live` defaults to **false** here, a dry run.
- `mailbox` is needed when there are several (**422** otherwise).
- It answers **202** with the job:

```json
{"id": "3f9c1a2b4d5e", "mailbox": "work", "kind": "backfill", "label": "Backfill since 1 Jan 2026 (dry run)",
 "status": "running", "started": "2026-09-30T10:00:00", "finished": null,
 "request": {"since": "2026-01-01", "live": false, "limit": 500, "mailbox": "work"},
 "result": null, "error": null}
```

Poll `GET /jobs/3f9c1a2b4d5e` until `status` is `done` (with `result` like a run's) or `failed` (with `error`). Jobs are kept in memory until the container restarts, and they also appear on the mailbox's Maintenance page.

### `POST /recheck-expiry`

Body: `{"live": true, "mailbox": "work"}`. Answers with a run's result. `mailbox` is needed when there are several.

### `DELETE /mailboxes/{id}`

Deletes the mailbox for good (see [[Mailboxes and files]]):

```json
{"deleted": "work", "revoked": null}
```

`revoked` is `true` if a Google sign-in was revoked, `false` if that failed, and `null` if there was nothing to revoke.

## Status codes

| Code | When |
|---|---|
| 401 | missing or wrong token |
| 404 | unknown mailbox or job |
| 409 | the mailbox is busy (a run, backfill or job holds its lock) |
| 422 | invalid body; several mailboxes but no `mailbox`; `since` in the future |
| 500 | `API_TOKEN` not configured; configuration error, e.g. a login or the API key not set |

## API and schedule

Runs from the API and from the built-in schedule share the mailbox's lock, so they never overlap: whoever comes second is skipped or gets 409. If an outside tool should drive the runs of a mailbox alone, switch **Sort automatically** off in its settings.

FastAPI's generated pages `/docs`, `/redoc` and `/openapi.json` describe the endpoints. They need the admin UI login (calling the endpoints needs the token). `/docs` and `/redoc` load their viewer from `cdn.jsdelivr.net`.

## Example: n8n

A workflow that runs every mailbox every 30 minutes and notifies you when a run fails:

1. **Schedule Trigger** – every 30 minutes.
2. **HTTP Request**
   - Method `POST`, URL `http://sortroom:8765/run` (see below for the address).
   - Authentication: *Generic Credential Type → Header Auth*, with name `Authorization` and value `Bearer <API_TOKEN>`.
   - Send Body: JSON `{"live": true}`.
   - Under *Settings* set *On Error* to *Continue*, so a 409 or 500 doesn't stop the workflow.
3. **IF** – condition `{{ $json.ok }}` is not true.
4. On the *true* branch a notification node (e-mail, Telegram, ntfy …) with e.g. `{{ JSON.stringify($json.results) }}`.

**The address.** If n8n runs in the same Docker network as Sortroom, use the container name `http://sortroom:8765`. Otherwise use the host's address, e.g. `http://192.168.1.10:8765`. To share a network between two compose projects, create it once with `docker network create automation`, then add this to both `docker-compose.yml` files:

```yaml
networks:
  default:
    name: automation
    external: true
```
