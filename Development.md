Sortroom is written in Python 3.13, with FastAPI and Jinja templates. The log is SQLite.

## Running from source

```sh
git clone https://github.com/mhoenes/sortroom.git && cd sortroom
python -m venv .venv
.venv/bin/pip install -r requirements-dev.txt -c requirements-lock.txt   # Windows: .venv\Scripts\pip
cp .env.example .env                                 # set ADMIN_PASSWORD
SORTROOM_SCHEDULER=off .venv/bin/python -m uvicorn email_sorter.api:app --port 8765
```

- **Files:** locally they live in the repository folder (`config/`, `mailboxes/`, `logs/`), which git ignores.
- **Schedule:** `SORTROOM_SCHEDULER=off` keeps a development copy from sorting real mailboxes that another installation already sorts.
- **Windows PowerShell:** set the variable first with `$env:SORTROOM_SCHEDULER = "off"`.

## Tests

```sh
.venv/bin/python -m pytest
```

The tests never touch a real mailbox or model. A local `.env` is ignored while they run.

The CI also runs the linter and the type check; their settings are in `pyproject.toml`:

```sh
.venv/bin/ruff check .
.venv/bin/mypy
```

## Dependencies

`requirements*.txt` name what Sortroom needs, with lower bounds. `requirements-lock.txt` pins every package, the indirect ones included; the image and the CI install with it as constraints (`-c requirements-lock.txt`), so the tests run against exactly what the image ships.

To update the pinned versions, run the command in the lock file's header (it needs [uv](https://docs.astral.sh/uv/)), run the tests and commit the new lock file:

```sh
uv pip compile requirements-dev.txt --universal --python-version 3.13 --annotation-style line --upgrade -o requirements-lock.txt
```

## Translations

UI texts are English, in the templates (`{{ _('…') }}`) and in the Python code (`_("…")` from `email_sorter/i18n.py`).

- **Catalogs:** each further language has a catalog `email_sorter/locale/<code>.json` that maps the English text to its translation (`[singular, plural]` for `ngettext`).
- **Checking:** `python tools/i18n_check.py` lists missing and unused texts; the tests fail on a missing one.
- **A new language** needs a catalog, an entry in `i18n.LANGUAGES` and, if wanted, its own `example_mailbox.<code>.toml` with standard categories.

## The model's wire format

The classifier speaks the [TypeSafe API](https://docs.typesafe.ai/api). If the format changes, only `build_request()` and `parse_response()` in `email_sorter/classifier.py` need updating.

## Docker image

GitHub Actions (`.github/workflows/docker.yml`) runs the tests on every push and publishes the image to the GitHub Container Registry for amd64 and arm64:

| Tag | Built from |
|---|---|
| `:latest` | the latest version tag, i.e. the latest release |
| `:0.13.2` and `:0.13` | a tag `v0.13.2` |
| `:edge` | `main` – not released yet, may break |
| `:sha-<commit>` | every published commit |

- **Forks:** a fork publishes to `ghcr.io/<you>/sortroom`. A new package is private until you make it public.
- **Local build:** `docker build -t sortroom .` and `SORTROOM_IMAGE=sortroom` in `.env`.

## Releases

A tag `vX.Y.Z` on `main` publishes the image. Before 1.0, a minor version may need action from users; describe that on [[Upgrading]] before tagging.
