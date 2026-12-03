# AGENTS.md

## Project

<!-- One sentence: what does this project do? -->

### Project structure

<!-- Fill in for the real project: package name, layout, entry point. -->

The package is `myproject` and uses the `src` layout. Configuration of all tools (Poetry, ruff, mypy, pytest, coverage) lives in `pyproject.toml`; the application starts with `python -m myproject` (or `make run`).

```text
.
├── pyproject.toml      # dependencies and tool configuration
├── poetry.lock
├── Makefile            # single entry point for recurring operations
├── src/
│   └── myproject/      # application code; entry point is __main__.py
└── tests/              # mirrors the layout of src/
```

---

## Working with This Codebase

Before starting any non-trivial task, ask all the questions whose answers would help you complete it at the highest possible quality. If after receiving answers new questions arise, continue asking until you have everything you need. Only then begin the task.

This applies to: implementing new features, refactoring, debugging, writing tests, and any task where the requirements, context, or intent are ambiguous.

Do not make assumptions to avoid asking — a wrong assumption costs more to fix than a clarifying question.

---

## Definition of Done

A task is finished only when `make check` (linters plus tests) passes without errors. Before reporting a task as done, run it and read its output.

- If something fails, say so and show the failing output. Never present the work as done.
- Never mask a failure to get a green run: do not skip or delete tests, lower the coverage threshold, weaken the lint or mypy configuration, or add `# noqa` / `# type: ignore` just to silence a check.
- If a check was already failing before your changes, report that separately instead of hiding it or silently fixing unrelated code.
- If you could not run a check, say so explicitly rather than assuming it would pass.

---

## Scope of Changes

Change only what the task requires. If you notice something else that needs fixing, mention it in your report instead of fixing it on your own.

- **No unrelated refactoring.** Do not rename, reformat, or restructure code that the task does not touch. Mixing it in makes the diff hard to review and a commit hard to describe.
- **No new dependencies without asking.** Adding a library is a decision for the user: propose it with a short justification and wait for confirmation.
- **Never edit `poetry.lock` by hand.** Change dependencies only through Poetry commands, and commit `pyproject.toml` and `poetry.lock` together.
- **Do not touch generated files** (for example, files marked "auto-generated", migrations produced by a tool, compiled artifacts). Change the source or the generator and regenerate.
- **Do not change tool configuration to make a check pass.** Settings for ruff, mypy, pytest, and coverage in `pyproject.toml` are changed only when the task is about them and the user agrees.

---

## Environment & Dependencies

This project uses **Poetry** for dependency and virtual environment management.

```bash
poetry install              # install all dependencies
poetry add <pkg>            # add a runtime dependency
poetry add --group dev <pkg>  # add a dev dependency
poetry run <cmd>            # run a command inside the venv
```

**Never use `pip install` directly.** All dependencies must go through Poetry and be committed to `pyproject.toml` and `poetry.lock`. The only exception is installing Poetry itself in a Docker build stage (pinned version, see the Docker section).

### Python version

Use **Python 3.15** everywhere by default: local virtual environment, `pyproject.toml`, `Dockerfile`. If a dependency does not support it yet, do not silently downgrade the version or pin around the problem — stop, report it, and discuss it separately.

### Dependency versions

Use the **latest stable release** of every dependency, build tool, and base image. Never use pre-release versions: alpha, beta, release candidate, or dev builds.

- `poetry add <pkg>` picks the latest stable version by default — never pass `--allow-prereleases`.
- Check for stale versions with `poetry show --outdated` and update with `poetry update`.
- The rule covers Poetry itself and Docker image tags (see the Docker section), not only libraries from `pyproject.toml`.
- Look up the current version in its source of truth (PyPI, the image registry, the project's release page) — never take it from memory or from examples. This file deliberately contains no version numbers: placeholders such as `<latest-stable-version>` must be replaced with a looked-up value before use.
- If the latest stable release breaks something or conflicts with another dependency, report it and discuss it separately instead of pinning an older version on your own.

---

## Terminal Commands

When running shell commands, always prefer long option names (starting with `--`) over short ones (starting with `-`) wherever the tool supports them. Long names are self-documenting and make commands readable without consulting the man page.

```bash
# ✅ — intent is immediately clear
pytest --verbose --exitfirst --cov=src --cov-report=term-missing
ruff format --check --diff .
ruff check --quiet --fix .
git commit --message "добавлена валидация email"
git switch --create feature/add-email-validation

# ❌ — requires mental decoding
pytest -v -x --cov=src
ruff check -q --fix .
git commit -m "добавлена валидация email"
git switch -c feature/add-email-validation
```

This applies to all CLI tools used in the project: `pytest`, `mypy`, `ruff`, `git`, `poetry`, and any others. If a flag has no long form, use the short one and add a comment explaining it.

---

## Makefile

**Recurring operations go through `make`.** This covers installing dependencies, running tests, linting, formatting, starting the app, and cleaning up. The Makefile is the single entry point: it guarantees that developers and agents run the same command with the same flags.

**One-off and infrastructure operations may call tools directly.** Examples: `poetry add <pkg>`, `poetry lock`, ad-hoc diagnostics, and commands inside a `Dockerfile` where `make` may not be available.

**`poetry run ...` commands shown in other sections of this file are reference only.** They illustrate what the matching `make` target runs under the hood. They are not an instruction to type them by hand for recurring tasks.

Rule of thumb: if you are about to run the same command a second time, or it will become part of the regular workflow, add a `make` target instead of repeating the long command.

```bash
make install       # install all dependencies (poetry install)
make test          # run the test suite
make lint          # run all checks without changing files (ruff, mypy)
make format        # auto-format and sort imports (ruff)
make check         # full check before finishing a task: lint + test
make audit         # check dependencies for known vulnerabilities (pip-audit)
make run           # start the application
make clean         # remove build artifacts and caches
```

Before running anything, check whether a target already exists:

```bash
make help   # list all available targets
```

### Example

```bash
# ✅ recurring task — via make
make lint
make test
make test ARGS="tests/test_users.py::test_user_creation_sets_default_role"
make test ARGS="-k email"  # -k has no long form in pytest

# ✅ one-off task — direct call is fine
poetry add httpx
poetry lock

# ❌ recurring task run by hand — will drift from the Makefile
poetry run pytest --cov=src --cov-report=term-missing
poetry run mypy .
```

Keep targets short, composable, and documented with a `##` comment. Targets accept extra arguments through `ARGS`, so a single test or a filter can still be run without bypassing `make`. `make help` is built from the same comments:

```makefile
.PHONY: test
test:  ## Запустить тесты (доп. аргументы pytest — через ARGS="...")
	poetry run pytest --cov=src --cov-report=term-missing $(ARGS)

.PHONY: help
help:  ## Показать доступные цели
	@grep --extended-regexp '^[a-zA-Z_-]+:.*?## ' $(MAKEFILE_LIST) \
		| awk 'BEGIN {FS = ":.*?## "}; {printf "%-15s %s\n", $$1, $$2}'
```

---

## Docker & Docker Compose

The project can be built and run inside Docker. All Docker operations are wrapped in `make` targets — use those instead of invoking `docker` or `docker compose` directly.

```bash
make docker-build    # build the runtime image
make docker-up       # start all services (detached)
make docker-down     # stop and remove containers (data is kept)
make docker-clean    # DESTRUCTIVE: also remove volumes, i.e. database data
make docker-logs     # follow container logs
make docker-shell    # open a shell inside the app container
make docker-test     # run the test suite inside Docker
```

Add the corresponding targets to the `Makefile` if they don't exist yet. Images are tagged with the current Git commit, never with `latest` — a mutable tag does not tell you which code is running and makes rollbacks impossible:

```makefile
IMAGE ?= myproject
TAG ?= $(shell git rev-parse --short HEAD)

.PHONY: docker-build
docker-build:  ## Собрать рабочий образ с тегом из коммита Git
	docker build --tag $(IMAGE):$(TAG) .

.PHONY: docker-up
docker-up:  ## Запустить все сервисы в фоновом режиме
	docker compose up --detach --build

.PHONY: docker-down
docker-down:  ## Остановить и удалить контейнеры и сети (тома сохраняются)
	docker compose down --remove-orphans

.PHONY: docker-clean
docker-clean:  ## ОПАСНО: удалить также тома (данные БД будут потеряны)
	docker compose down --volumes --remove-orphans

.PHONY: docker-logs
docker-logs:  ## Следить за логами всех запущенных контейнеров
	docker compose logs --follow

.PHONY: docker-shell
docker-shell:  ## Открыть интерактивную оболочку в контейнере приложения
	docker compose exec app bash

.PHONY: docker-test
docker-test:  ## Запустить тесты внутри Docker
	docker build --target test --tag $(IMAGE):test .
	docker run --rm $(IMAGE):test poetry run pytest --cov=src --cov-report=term-missing
```

`make docker-clean` deletes data. Never run it without the user's explicit confirmation.

### Environment variables

Never bake secrets into the image. Pass them through a `.env` file that is **never committed** (add it to `.gitignore`). Docker Compose picks it up automatically:

```bash
# .env  (local only, not committed)
DATABASE_URL=postgresql://user:password@db:5432/myproject
SECRET_KEY=your-secret-key
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=myproject
```

Give each service only the variables it needs. The application gets the whole `.env` through `env_file`; the database gets only its own `POSTGRES_*` variables through `environment`, so it never sees `SECRET_KEY`. Make the application wait until the database is actually ready, not merely started:

```yaml
services:
  app:
    build: .
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:<latest-stable-version>-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready --username=${POSTGRES_USER} --dbname=${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
    # Если данные должны переживать `make docker-down`, добавьте именованный том;
    # путь к данным зависит от версии образа — смотрите документацию образа.
```

Provide a `.env.example` file with all required keys and placeholder values — this is the contract for anyone setting up the project:

```bash
# .env.example  (committed)
DATABASE_URL=postgresql://user:password@db:5432/myproject
SECRET_KEY=changeme
POSTGRES_USER=user
POSTGRES_PASSWORD=changeme
POSTGRES_DB=myproject
```

### Running tests inside Docker

Tests run in a dedicated `test` stage of the `Dockerfile` (see below): the runtime image contains only production dependencies, so it has neither pytest nor Poetry. Use `make docker-test`.

### Dockerfile conventions

- **Pin the base image to a patch version** (`<python-patch-version>-slim`), not to a moving tag like `<python-minor-version>-slim`, and never `latest`. Use the `slim` variant without a distribution codename (no `-bookworm` and the like): the OS release then follows the current stable Debian of the official image instead of going stale; the trade-off is that the OS layer may change between rebuilds. Pin by digest (`@sha256:...`) only if strict reproducibility is required — a digest stops receiving security patches until you bump it.
- **Keep pins fresh.** A pin nobody updates goes stale. Use the latest stable version (see "Dependency versions") and automate bumps with Renovate or Dependabot.
- **Multi-stage build.** Poetry and build tools live only in the `builder` stage; the runtime image gets the ready virtual environment and has no Poetry. This keeps the image small and avoids permission problems with Poetry's cache and venv under a non-root user.
- **Dependencies in a separate layer** before the source code, so the cache is not invalidated on every code change. Install with `--no-root` first (the sources are not copied yet), then install the project itself after `COPY src/`.
- **Pin Poetry.** `pip install poetry==<version>` in the `builder` stage is the only allowed `pip install`. Use the latest stable Poetry and keep it in sync with the local one.
- **Run as a non-root user**, with a fixed UID and `COPY --chown`; `USER` goes last, right before `CMD`.
- **Always have a `.dockerignore`.**

```dockerfile
# syntax=docker/dockerfile:1
# Плейсхолдеры: заменить найденными актуальными стабильными версиями (см. "Dependency versions")
ARG PYTHON_VERSION=<latest-stable-3.15.x>
ARG POETRY_VERSION=<latest-stable-poetry>

# --- builder: единственное место, где нужны Poetry и инструменты сборки ---
FROM python:${PYTHON_VERSION}-slim AS builder
ARG POETRY_VERSION
ENV POETRY_VIRTUALENVS_IN_PROJECT=true \
    POETRY_NO_INTERACTION=1
WORKDIR /app
RUN pip install --no-cache-dir poetry==${POETRY_VERSION}

# Слой с зависимостями: кешируется, пока не меняются pyproject.toml и poetry.lock
COPY pyproject.toml poetry.lock ./
RUN poetry install --no-ansi --only=main --no-root

# Исходники копируем после зависимостей, чтобы не сбрасывать кеш, затем ставим сам проект
COPY src/ ./src/
RUN poetry install --no-ansi --only=main

# --- test: dev-зависимости и тесты; в рабочий образ не попадает ---
FROM builder AS test
RUN poetry install --no-ansi --with=dev
COPY tests/ ./tests/

# --- runtime: без Poetry, от непривилегированного пользователя ---
FROM python:${PYTHON_VERSION}-slim AS runtime
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/app/.venv/bin:$PATH"
WORKDIR /app
RUN useradd --create-home --uid 1000 appuser
COPY --from=builder --chown=appuser:appuser /app/.venv ./.venv
COPY --from=builder --chown=appuser:appuser /app/src ./src
USER appuser
CMD ["python", "-m", "myproject"]
```

`runtime` is the last stage, so a plain `docker build` produces it; `--target test` selects the test stage. `PYTHONUNBUFFERED=1` makes sure log output reaches `make docker-logs` immediately.

`.dockerignore` keeps secrets and junk out of the build context. Without it, a single `COPY . .` would bake `.env` into an image layer, and any change in a cache directory would invalidate the build cache:

```text
.git
.venv
.env
.env.*
!.env.example
__pycache__
*.pyc
.pytest_cache
.mypy_cache
.ruff_cache
```

---

## Code Style & Conventions

### Type Hints

Type hints are **required everywhere** — all function arguments, return types, and class attributes must be annotated.

- Use built-in generics: `list[str]`, `dict[str, int]`, `tuple[int, ...]` — not `typing.List`, `typing.Dict`.
- Prefer `X | None` over `Optional[X]`.
- Avoid `Any`. If unavoidable, add an inline comment explaining why.

```python
# ✅
def process(items: list[str]) -> dict[str, int]: ...
def find(name: str) -> User | None: ...


# ❌
def process(items): ...
def find(name: str) -> Optional[User]: ...
```

### TYPE_CHECKING Imports

Use `TYPE_CHECKING` to avoid circular imports:

```python
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from myproject.models import ClassB
```

### Type Checking — mypy

mypy runs in strict mode:

```bash
poetry run mypy .
```

Run via `make lint`. All code must pass with zero errors. Avoid `# type: ignore` — if truly necessary, add a comment explaining why.

### Import Sorting — ruff

Imports are sorted by ruff's isort-compatible `I` rules (enabled in the rule set described in "Linting — ruff"); the separate `isort` tool is **not** used.

```bash
poetry run ruff check --select I --fix .
```

Run via `make format` (sorting) and `make lint` (check). Import order: **standard library → third-party → local**. Always use absolute imports — relative imports are not allowed.

```python
# ✅
import os
from pathlib import Path

import httpx

from myproject.models import User

# ❌
from .models import User
```

### Named Parameters

Use named (keyword) arguments everywhere it is possible when calling functions, methods, and constructors — including calls with a single argument. Named arguments make a call readable without opening the signature and keep it correct when the parameter order changes.

This applies to logger calls too: pass the message as `msg=`, not positionally.

Fall back to positional arguments only where the language does not allow keywords:

- **Positional-only parameters** (`/` in the signature), which includes many built-ins such as `len(items)`, `isinstance(obj, cls)`, `min(a, b)`, `str(value)`, or `list.append(item)`.
- **Variadic `*args` parameters**, e.g. the message of a built-in or custom exception: `raise ValueError("...")`, `raise ConfigurationError("...") from e`.

If you are unsure, check the signature — don't assume.

```python
# ✅
with open(file="file.txt", mode="r") as f:
    ...
result = some_func(timeout=30, retry=True)
user = find_user(user_id=42)
logger.info(msg="Задача завершена", extra={"task_id": task_id})

# ✅ — positional-only parameters, keywords are not allowed
size = len(items)
is_user = isinstance(obj, User)

# ❌
with open("file.txt", "r") as f:
    ...
result = some_func(30, True)
user = find_user(42)
```

### Linting — ruff

```bash
poetry run ruff check .         # lint
poetry run ruff check . --fix   # auto-fix safe issues
```

Run via `make lint` (check) and `make format` (auto-fix).

Do not introduce code that produces ruff warnings. If a rule must be suppressed, add an inline comment with justification. Always put the justification in a **separate trailing comment** after two spaces (`# noqa: CODE  # justification`, same for `# type: ignore[code]`), never as free text right after the codes — tools may not parse it and report an invalid directive:

```python
result = eval(expr)  # noqa: S307  # ввод валидируется выше по стеку
```

The enabled rule set lives in `pyproject.toml` and is the **source of truth** for what ruff enforces. It already covers most of the pitfalls listed at the end of this file, so they do not need to be re-checked by hand:

```toml
[tool.ruff.lint]
# I — сортировка импортов (вместо isort), B — типичные ошибки (в том числе изменяемые
# аргументы по умолчанию), S — безопасность (bandit), DTZ — datetime без часового пояса,
# TID — запрет относительных импортов, BLE — слепой except, UP — современный синтаксис,
# PGH — запрет «голых» noqa и type: ignore
extend-select = ["I", "B", "S", "DTZ", "TID", "BLE", "UP", "PGH"]

[tool.ruff.lint.flake8-tidy-imports]
ban-relative-imports = "all"  # по умолчанию запрещены только относительные импорты из родителей

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101", "S105", "S106"]  # assert и тестовые «пароли» в данных — норма
```

### Formatting — ruff format

Code is formatted by `ruff format` — it is the only formatter in the project; Black and other formatters are not used. Formatting options (line length, quote style) live in `pyproject.toml` under `[tool.ruff]`. Do not format by hand or debate style: run the formatter.

```bash
poetry run ruff format .                 # format files
poetry run ruff format --check --diff .  # check without changing files
```

`make format` applies import sorting and formatting; `make lint` only checks and never changes files:

```makefile
.PHONY: format
format:  ## Отформатировать код и отсортировать импорты (ruff)
	poetry run ruff check --select I --fix .
	poetry run ruff format .

.PHONY: lint
lint:  ## Все проверки без изменения файлов (ruff, mypy)
	poetry run ruff check .
	poetry run ruff format --check .
	poetry run mypy .

.PHONY: check
check: lint test  ## Полная проверка перед завершением работы: линтеры и тесты
```

---

## Languages

| What | Language |
|---|---|
| Replies to the user in chat | Russian |
| Docstrings, comments in all project files, log messages, **exception messages**, commit messages, pull request titles and descriptions | Russian |
| Identifiers (variables, functions, classes, modules) and all code | English |
| Docstring section names (`Args:`, `Returns:`, `Raises:`) and technical markers (`# noqa`, `# type: ignore`) | English |

**Scope: all project files**, not only Python — comments in `Dockerfile`, `Makefile` (including the `##` help text shown by `make help`), YAML, SQL, and shell scripts are also written in Russian. Technical markers (`# noqa`, `# type: ignore`, `# syntax=...`, `Args:`, `Returns:`, CLI flags) stay in English. Annotations in this template that explain an example to the reader (`# ✅`, `# ❌`, file-name labels such as `# .env`) are not part of the example and are not copied into a project.

Exception messages are Russian because they end up in logs and tracebacks next to Russian log messages.

---

## Documentation

- Write docstrings for every **public** module, class, function, and method.
- **Exceptions — no docstring needed** for: test functions (a descriptive name is their documentation), and trivial private helpers whose name and signature fully explain them (for example, a one-line `_is_empty`). If a helper contains a non-obvious *why*, document it.
- **Language:** Russian, in all project files — see "Languages".
- **Format: Google Docstring style.**
- Explain **why** the code does what it does, not just what.
- Add inline comments for anything non-obvious or unexpected.

```python
def calculate_retry_delay(attempt: int) -> float:
    """Вычисляет задержку перед повторной попыткой с экспоненциальным откатом.

    Используем экспоненциальный откат, чтобы снизить нагрузку на сервер
    при последовательных ошибках. Максимум ограничен 60 секундами,
    чтобы не блокировать очередь задач надолго.

    Args:
        attempt: Номер попытки, начиная с 1.

    Returns:
        Количество секунд ожидания перед следующей попыткой.
    """
    return min(2**attempt, 60)
```

---

## Testing

Tests use **pytest** with coverage tracked via `pytest-cov`.

```bash
poetry run pytest                                            # run all tests
poetry run pytest --exitfirst                               # stop on first failure
poetry run pytest --cov=src --cov-report=term-missing       # with coverage
```

Run via `make test`; pass extra pytest arguments with `ARGS`, e.g. `make test ARGS="--exitfirst"`.

### Conventions

- Test files live in `tests/` and mirror the `src/` layout.
- Name tests `test_<what_it_does>` — be descriptive.
- One logical assertion per test where possible.
- Use `pytest.raises` for expected exceptions — never bare `try/except` in tests.
- Fixtures go in `conftest.py` at the appropriate scope level.
- All test functions must have return type `-> None`.
- **Coverage threshold.** The minimum is set in `pyproject.toml` (`[tool.coverage.report] fail_under`) and enforced by `make test`. Never lower it to get a green run — add tests instead.
- **No real network in tests.** Unit tests must not call external services. Tests that genuinely need the network or external infrastructure are marked `@pytest.mark.integration` and are kept out of the default run.
- **Mocking policy.** Mock at the boundaries of the system (HTTP, database, filesystem, clock, randomness), not your own internal code. Over-mocking makes tests pass while the real behaviour is broken.
- **Parametrization.** Use `@pytest.mark.parametrize` for the same check on several inputs instead of loops or copy-pasted tests.
- **Async.** If the project uses `asyncio`, test it with `pytest-asyncio`; async tests are `async def test_...() -> None`.

```python
# ✅
def test_user_creation_sets_default_role() -> None:
    user = User(name="Alice")
    assert user.role == "viewer"


# ❌
def test_user(): ...
```

---

## Security

- **Secrets never leave the environment.** Passwords, API keys, and tokens do not go into code, the repository, logs, or Docker images; they are passed through environment variables (see "Environment variables" in the Docker section).
- **Treat all external input as untrusted** — HTTP requests, files, environment variables, queue messages. Validate type, range, and size at the boundary before using the data.
- **Avoid dangerous calls:** no `eval` / `exec` / `pickle.loads` on untrusted data, no `subprocess` with `shell=True` and user input, no `yaml.load` without a safe loader. Build SQL only with parameterized queries — never with string formatting or f-strings. Ruff's `S` rules (bandit) flag most of these; do not suppress them without a justification.
- **Audit dependencies.** `make audit` runs `pip-audit` and reports dependencies with known vulnerabilities. Update the affected package to the latest stable version; do not ignore a finding silently. `pip-audit` is a dev dependency (`poetry add --group dev pip-audit`) and needs network access, so run it before a release rather than as part of `make check`.

```makefile
.PHONY: audit
audit:  ## Проверить зависимости на известные уязвимости (pip-audit)
	poetry run pip-audit
```

---

## Exception Handling

Exceptions must be handled in the safest, most explicit manner possible. Reliability is the priority.

### Always catch specific exceptions

In general, never catch bare `Exception` or `BaseException` — always name the specific exception type you expect. The one legitimate use of a bare `Exception` catch is a safety-net handler at the end of a critical-path boundary (entry point, worker, request handler), covered in the next section.

```python
# ✅
try:
    response = client.get(url=url, timeout=5)
except httpx.TimeoutException as e:
    raise ExternalServiceError("Таймаут запроса") from e

# ❌ — swallows everything, hides bugs
try:
    response = client.get(url=url, timeout=5)
except Exception:
    pass
```

### Catch-all handler in critical paths

This is the one deliberate exception to the rule above. In code that is critical to the project's reliability — entry points, background workers, request handlers, scheduled jobs — add a bare `Exception` catch at the very end of the handler, after all specific exceptions. Its sole purpose is to ensure nothing escapes silently. It must always log the full traceback and either re-raise or perform a safe shutdown/recovery action. Ruff's `BLE001` flags this catch, so suppress it explicitly with a justification (`# noqa: BLE001  # justification`).

```python
# ✅ — critical path (a boundary: background job) with a safety net at the end
def process_payment(order_id: int) -> None:
    try:
        order = fetch_order(order_id=order_id)
        charge(order=order)
    except OrderNotFoundError:
        # Ожидаемая ситуация, обработана здесь — WARNING, без проброса.
        logger.warning(msg="Заказ не найден", extra={"order_id": order_id})
    except PaymentGatewayError:
        # Граница: логируем здесь один раз. Пробрасываем, только чтобы очередь
        # пометила задачу неудачной и сделала retry; выше по стеку не логируем.
        logger.error(
            msg="Ошибка платёжного шлюза",
            extra={"order_id": order_id},
            exc_info=True,
        )
        raise
    except Exception:  # noqa: BLE001  # страховочный обработчик на границе
        # Непредвиденная ошибка — логируем с трейсбеком и пробрасываем дальше,
        # чтобы очередь могла среагировать корректно.
        logger.critical(
            msg="Непредвиденная ошибка при обработке платежа",
            extra={"order_id": order_id},
            exc_info=True,
        )
        raise
```

This pattern is only appropriate at well-defined boundaries. Do not scatter bare `Exception` catches throughout business logic — that defeats the purpose. See the rule about specific exceptions above.

### Log where you handle, not where you pass through

Every exception is logged **exactly once**: at the place where it is finally handled, or at the boundary (entry point, worker, request handler). Logging and re-raising in every layer makes one failure produce several records — error counters are inflated, the root cause is buried, and real problems drown in noise.

Every `except` block must do one of the following. A bare `pass` is never acceptable.

1. **Handle it finally** — log once and continue with a meaningful fallback (or stop safely).
2. **Pass it up** — a bare `raise`, or wrap it with `raise ... from e` to add context. **Do not log** in an intermediate layer: the context travels in the exception chain, and whoever handles it finally logs it with `exc_info=True`.
3. **Return an explicit fallback** for an expected state that needs no log — with a comment explaining why it is safe.

```python
# ✅ — handled finally: logged once, execution continues with a fallback
except ValueError:
    logger.error(
        msg="Некорректный ввод, используется значение по умолчанию",
        exc_info=True,
    )
    return default_value

# ✅ — passed up with context, no log in this layer
except PaymentGatewayError as e:
    raise PaymentError("Не удалось списать оплату") from e

# ✅ — explicit fallback with a comment explaining why it's safe
except KeyError:
    return default_value  # ключ необязателен; его отсутствие — допустимое состояние

# ❌ — log and re-raise in an intermediate layer: every layer above logs it again
except PaymentGatewayError:
    logger.error(msg="Ошибка платёжного шлюза")
    raise

# ❌
except ValueError:
    pass
```

A boundary that re-raises (for example, so a task queue can retry) is the one place that logs; the framework above it must not log the same exception a second time.

### Always preserve the exception chain

Use `raise ... from` to keep the original traceback when wrapping exceptions:

```python
# ✅
try:
    data = json.loads(s=raw)
except json.JSONDecodeError as e:
    raise ConfigurationError("Неверный формат конфигурации") from e

# ❌ — original traceback is lost
try:
    data = json.loads(s=raw)
except json.JSONDecodeError:
    raise ConfigurationError("Неверный формат конфигурации")
```

### Use custom exception classes

Define domain-specific exceptions rather than reusing built-ins. Place them in `exceptions.py`:

```python
class AppError(Exception):
    """Базовый класс для всех исключений приложения."""


class ConfigurationError(AppError):
    """Ошибка конфигурации приложения."""


class ExternalServiceError(AppError):
    """Ошибка при взаимодействии с внешним сервисом."""
```

### Cleanup with finally and context managers

Use `finally` or context managers (`with`) to guarantee resource cleanup — never rely on an exception being caught to release resources:

```python
# ✅ — file is always closed
with open(file="data.txt", mode="r") as f:
    process(data=f.read())

# ✅ — cleanup always runs
try:
    connection.open()
    connection.send(data=payload)
finally:
    connection.close()
```

---

## Logging

This project uses Python's **stdlib `logging`** module. All log output is human-readable plaintext, intended for development and local debugging.

### Logger instantiation

Every module gets its own logger, named after the module. Never use the root logger directly.

```python
import logging

logger = logging.getLogger(name=__name__)
```

Never call `logging.basicConfig()` inside library or module code — only at the application entry point.

### Log levels

| Level | When to use |
|---|---|
| `DEBUG` | Detailed internal state, variable values, branching decisions — only useful when actively debugging |
| `INFO` | Normal lifecycle events: startup, shutdown, successful operations, key state transitions |
| `WARNING` | An abnormal or expected-but-notable situation that was handled and execution continues (entity not found, retry succeeded) |
| `ERROR` | An operation failed and requires attention; the application continues running |
| `CRITICAL` | The application cannot continue and is about to crash or exit |

```python
logger.debug(msg="Вычисляем задержку повтора", extra={"attempt": attempt})
logger.info(msg="Соединение с базой данных установлено")
logger.warning(msg="Кеш не найден, загружаем из источника", extra={"key": cache_key})
logger.error(msg="Не удалось отправить запрос", extra={"url": url, "status": status})
logger.critical(msg="Конфигурационный файл не найден, завершение работы")
```

### What must always be logged

- **Errors and exceptions** — every exception exactly once, where it is finally handled or at the boundary (see "Log where you handle, not where you pass through"). The level matches the severity: expected situations that were handled (not found, empty result) at `INFO`/`WARNING`; failed operations at `ERROR`; fatal conditions at `CRITICAL`. Use `exc_info=True` at `ERROR` and above.
- **Application startup and shutdown** — at `INFO`, including key config values (but not secrets).
- **External calls** — outgoing HTTP requests, DB queries, and their outcomes at `DEBUG` or `INFO`.
- **Security-relevant events** — authentication attempts, permission denials, at `WARNING` or above.

```python
# ✅ — handled finally: logged once with context, a fallback is returned
# (nothing is re-raised, so no layer above will log it again)
except httpx.HTTPStatusError as e:
    logger.error(
        msg="Внешний сервис вернул ошибку",
        extra={"url": str(e.request.url), "status": e.response.status_code},
        exc_info=True,
    )
    return fallback_response
```

### What must never be logged

Never log the following — even at `DEBUG`:

- **Passwords, API keys, tokens, secrets** of any kind
- **Personal data (PII):** names, emails, phone numbers, IP addresses, user IDs linked to real people
- **Full request/response bodies** unless explicitly sanitized
- **Stack traces at INFO or below** — tracebacks belong at `ERROR` or `CRITICAL`

```python
# ❌ — logs a secret
logger.debug(msg="Подключение к сервису", extra={"api_key": settings.api_key})

# ✅ — log presence, not value
logger.debug(msg="Подключение к сервису", extra={"api_key_set": bool(settings.api_key)})
```

If you must log an object that may contain sensitive fields, implement a `__repr__` or `safe_dict()` method that explicitly redacts them.

### Log messages style

- Language: Russian (see "Languages").
- Messages should be static strings — put variable data in `extra={}`, not in the message itself.

```python
# ✅
logger.info(msg="Задача завершена", extra={"task_id": task_id, "duration_ms": elapsed})

# ❌ — hard to filter/search in log output
logger.info(msg=f"Задача {task_id} завершена за {elapsed}ms")
```

---

## Git

### Branching model

This project follows a lightweight Git Flow with five branch types:

| Branch | Purpose |
|---|---|
| `master` / `main` | Production-ready code only. Never commit directly. |
| `develop` | Integration branch. All completed features merge here. |
| `feature/xxx` | New functionality. Branch off `develop`, merge back into `develop`. |
| `hotfix/xxx` | Urgent fix of production code. Branch off `master` / `main`, merge back into `master` / `main` and into `develop` (if it exists). |
| `experiment/xxx` | Exploratory or throwaway work. No merge guarantees. |

**Branch names** are English, lowercase, kebab-case after the prefix: `feature/add-email-validation`, `hotfix/fix-payment-timeout`. No spaces, underscores, or Cyrillic.

**If `develop` does not exist** (a trunk-based project with only `main`), treat `main` as the integration branch: `feature/xxx` and `hotfix/xxx` branch off `main` and are merged back into it through a pull request. Do not create `develop` on your own — ask the user.

**Releases.** There are no release branches: a release is a tag `vX.Y.Z` on `master` / `main`. Create tags only when the user asks.

### Working in the right branch

Before starting any work, check that you are on an appropriate branch for the task. If not, warn the user and offer to switch or create one.

**When to warn:**

- You are on `master`/`main` or `develop` and are about to implement a feature or make non-trivial changes — suggest creating a `feature/xxx` branch.
- You are on a `feature/xxx` branch but the task is exploratory or throwaway — suggest switching to or creating an `experiment/xxx` branch.
- You are on a branch that does not match any of the five patterns above — warn that the branch name is non-standard and suggest renaming or switching.

**How to check the current branch:**

```bash
git branch --show-current
```

**Switching and creating branches:**

Prefer `git switch` — it is the modern replacement for `git checkout` for branch operations and is clearer in intent. `git checkout` still works but is discouraged for this purpose.

```bash
# ✅ preferred — modern syntax
git switch develop
git switch --create feature/add-email-validation
git switch --create experiment/try-new-caching-strategy

# still works, but outdated
git checkout develop
git checkout -b feature/add-email-validation
```

Always confirm with the user before switching branches or creating new ones. Never switch branches silently.

### Commit regularly

Don't let changes pile up into one large commit. Commit as you complete logical steps: implemented a function — commit, added tests — commit, fixed a bug — commit. This makes reviews easier, lets you roll back to a known-good state, and keeps the project history readable.

### Forbidden operations

Never bypass safeguards or rewrite shared history. If one of these seems necessary, stop and ask the user — do not decide on your own.

- **Never skip checks:** no `--no-verify` on `git commit` or `git push`. A failing check or linter means the problem must be fixed, not bypassed.
- **Never force-push:** no `git push --force` (or `--force-with-lease`), especially to `master`/`main` and `develop`.
- **Never rewrite published history:** no `git commit --amend`, `git rebase`, or `git reset` on commits that have already been pushed. Amending is allowed only for a local, unpushed commit.
- **Never discard uncommitted work silently:** no `git reset --hard`, `git clean --force`, or `git restore .` without the user's explicit confirmation.

```bash
# ✅ — a check failed: fix the cause, then make a new commit
make lint
git commit --message "исправлена ошибка типизации в UserService"

# ❌ — bypasses safeguards and rewrites history
git commit --no-verify --message "исправления"
git commit --amend            # on an already pushed commit
git push --force
```

### Each commit must be meaningful

One commit, one logical change. Don't mix refactoring with new features, bug fixes with formatting changes, or API changes with test updates. If a commit is hard to describe in a single phrase, it should probably be split.

```bash
# ✅ — atomic, descriptive commits
git commit --message "добавлена валидация email при регистрации"
git commit --message "покрыт тестами UserService.create"
git commit --message "исправлена утечка соединений в DatabasePool"

# ❌ — vague, useless messages
git commit --message "фиксы"
git commit --message "wip"
git commit --message "изменения"
```

### Commit messages must be in Russian

Write all messages in Russian, using the **short perfective past passive participle** (краткое страдательное причастие прошедшего времени совершенного вида: «добавлено», «исправлен», «удалены» — not «добавить», «добавлять»). This form is impersonal and subjectless by nature. Start with a lowercase letter, no trailing period. Keep the subject line to **72 characters or fewer**. In special cases — a particularly complex change or one that requires context — a longer body is allowed; separate it from the subject with a blank line.

```bash
# ✅
git commit --message "добавлено кэширование результатов внешнего API"
git commit --message "удалён устаревший модуль legacy_auth"
git commit --message "переименован get_user в find_user_by_id для ясности"

# With a body — when context is needed
git commit --message "увеличен таймаут запросов к платёжному сервису

Платёжный провайдер стал отвечать медленнее под нагрузкой.
Таймаут поднят с 5 до 15 секунд на основе их SLA-документации."

# ❌ — wrong language, wrong form
git commit --message "fix bug"
git commit --message "добавить валидацию"
git commit --message "исправлять баги"
```

### Pull requests

- **One pull request — one logical change.** It targets `develop` (or `main` if `develop` does not exist) and comes from a `feature/xxx` or `hotfix/xxx` branch.
- **Title and description are in Russian.** The title follows the same rules as a commit subject. The description says what changed, why, and how to verify it.
- **Before opening:** `make check` is green and the branch is up to date with its base branch. Bring it up to date by **merging** the base branch into it (after `git fetch`); do not rebase commits that have already been pushed.
- **Push and open pull requests only when the user asks.** Never merge a pull request yourself — merging is the user's decision.

---

## Abstractions

### Don't abstract prematurely

If a pattern appears in the codebase only once, implement it directly. Do not introduce abstract base classes, interfaces, factories, registries, or strategy objects speculatively — they add indirection without delivering any benefit yet.

```python
# ✅ — one use case, one direct implementation
class EmailNotifier:
    def send(self, recipient: str, subject: str, body: str) -> None: ...


# ❌ — abstract machinery for a single concrete thing
class BaseNotifier(ABC):
    @abstractmethod
    def send(self, recipient: str, subject: str, body: str) -> None: ...


class NotifierFactory:
    def create(self, kind: str) -> BaseNotifier: ...
```

The rule of thumb: **if you can't point to two distinct call sites that would benefit from a shared abstraction, don't create one.**

### Propose abstractions when duplication appears

When you are about to add code that is structurally similar to something already in the codebase, do not simply duplicate it. Instead, stop and present the options to the user before writing any code.

For each option, describe:
- **What changes** — what gets extracted, renamed, or restructured.
- **What you gain** — less duplication, easier extension, better testability, clearer intent, etc.
- **What it costs** — added indirection, migration effort, increased surface area, etc.

**Example options to consider and explain:**

| Abstraction | When it helps |
|---|---|
| Shared base class | Two classes share state and behaviour that will evolve together |
| Protocol / interface | Two classes share a contract but have unrelated implementations |
| Helper function | Two call sites share a stateless algorithm |
| Parametrised class | One class can cover both cases with a configuration argument |
| Strategy pattern | The differing part is a behaviour that may grow into more variants |

Present the options clearly, recommend one, and explain the reasoning — then wait for confirmation before proceeding. The user decides; you advise.

---

## Common Pitfalls

Most pitfalls below are caught by the ruff rules from the "Linting — ruff" section. If `make lint` reports one of them, fix the code — do not suppress the rule. They are listed here so you understand *why* the rule exists:

| Pitfall | Ruff rule | Why it is a problem |
|---|---|---|
| `datetime.utcnow()` | `DTZ003` | Returns a naive datetime without timezone. Use `datetime.now(tz=UTC)` |
| Mutable default argument (`def f(x: list = [])`) | `B006` | The default object is created once and shared across all calls. Use `None` and create the object inside |
| `assert` for runtime validation | `S101` | Stripped when Python runs with `-O`. Raise an explicit exception instead |
| Relative imports (`from .models import User`) | `TID252` | Only absolute imports are allowed (see Import Sorting) |
| `value == None` | `E711` | Compare with `is None` / `is not None` |
| Bare `except Exception` in business logic | `BLE001` | Catch the specific exception; the catch-all is allowed only as a safety net at a boundary (see Exception Handling) |
| `# type: ignore` without a code or explanation | `PGH003` | Always give an error code and a justification (see Linting — ruff) |
