# fastapi-oneshot

Run a one-shot Python script against your FastAPI app, with the app's dependencies — DB sessions, settings, clients — injected into the script's `main` through ordinary `Depends`.

The app's lifespan, `yield` dependencies and `dependency_overrides` all work as they do for a request handler.

## Installation

Install into the same environment as your app (Python 3.10+, FastAPI 0.115+):

```console
uv add --dev fastapi-oneshot
```

## Usage

Write a script that defines `main`. Every parameter is a dependency; `get_argv` returns the arguments after `--`:

```python
# scripts/backfill.py
import argparse
import sqlite3
from typing import Annotated

from fastapi import Depends
from fastapi_oneshot import get_argv

from myapp.dependencies import get_db


def main(
    db: Annotated[sqlite3.Connection, Depends(get_db)],
    argv: Annotated[list[str], Depends(get_argv)],
) -> None:
    parser = argparse.ArgumentParser(prog="backfill")
    parser.add_argument("--dry-run", action="store_true")
    args = parser.parse_args(argv)
    ...
```

Run it from your project root, pointing `--app` at the `FastAPI` instance:

```console
fastapi-oneshot scripts/backfill.py --app myapp.main:app -- --dry-run
```

The command exits with 0 when `main` returns, and with 1 when it raises (the traceback is printed). End a successful run by returning from `main`.

## Overriding dependencies

`main` runs as an in-process request with no headers, cookies or body, and app middleware and app-level dependencies apply to it. Override any dependency that reads the request, such as authentication, at module level in the script, importing the app through the same path as `--app`:

```python
from myapp.auth import get_current_user
from myapp.main import app
from myapp.models import User

app.dependency_overrides[get_current_user] = lambda: User(id=0, name="oneshot")
```

## License

MIT
