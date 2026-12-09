# AGENTS.md

## Project

<!-- One sentence: what does this project do? -->

---

## Working with This Codebase

Before starting any non-trivial task, ask all the questions whose answers would help you complete it at the highest possible quality. If after receiving answers new questions arise, continue asking until you have everything you need. Only then begin the task.

This applies to: implementing new features, refactoring, debugging, writing tests, and any task where the requirements, context, or intent are ambiguous.

Do not make assumptions to avoid asking — a wrong assumption costs more to fix than a clarifying question.

---

## Definition of Done

A task is finished only when `make check` (linters plus tests) passes without errors. Before reporting a task as done, run it and read its output.

- If something fails, say so and show the failing output. Never present the work as done.
- Never mask a failure to get a green run: do not skip or delete tests, lower the coverage threshold, weaken the lint or mypy configuration, or add `# noqa` / `# type: ignore` just to silence a check. A suppression is acceptable only with a justification, following the format in "Linting and Formatting — ruff".
- If a check was already failing before your changes, report it separately instead of hiding it or silently fixing unrelated code. To tell old failures from your own, when the task touches code, run `make check` before your first edit and keep that result. The task is then done when your changes add no new failures and every pre-existing one is reported; state explicitly that `make check` is not fully green.
- If you could not run a check, say so explicitly rather than assuming it would pass.
- If you changed the `Dockerfile`, `compose.yaml`, `.dockerignore`, `pyproject.toml`, or `poetry.lock`, `make check` does not verify the image build: also run `make docker-build` and `make docker-test`, or say explicitly that you could not (for example, Docker is unavailable).
- Integration tests are not part of `make check`. If the code you changed is covered by them, run them too when the environment allows it; if it does not (no network, no access to the external service), say explicitly that they were not run.

### Final report

The final report is your last message to the user when you finish a task: what was done and in what state you leave it. The rules throughout this file require some facts to be reported instead of decided silently, and they are collected here so that none is lost. Go through the checklist before sending the report. Include every item that applies, and leave out items that do not apply rather than writing "none" for each.

1. **What was done.** The changes in a few sentences, the branch, and the commits.
2. **What was not done.** Parts of the task left undone or done differently from the request, and why. Without this item, a partly finished task reads as a finished one.
3. **`make check` result.** Green, or not fully green: failures caused by your changes (with the failing output) listed separately from the failures that were there before your first edit.
4. **Checks that were not run, and why:** `make check` itself, `make docker-build` / `make docker-test` after changes to the files listed above, integration tests that cover the changed code.
5. **Suppressions.** Every `# noqa` and `# type: ignore` you added, with its justification.
6. **Dependencies and versions.** Every added library with its version. If the version chosen by `poetry add` differs from the newest release on PyPI: both versions and the resulting changes to `pyproject.toml` and `poetry.lock`. Also report available updates and security fixes you found, and a pinned Poetry version that differs from the local one (see "Dependency versions").
7. **Missing infrastructure.** A missing `Makefile` or standard target, which means the Definition of Done could not be confirmed (see "Makefile").
8. **Problems outside the task.** Anything you noticed but did not fix (see "Scope of Changes"), including bugs revealed by tests (see "Expected Values Come from Requirements, Not from the Code").
9. **Decisions waiting for the user.** Proposals you made and did not act on: a new dependency, a version bump, a new `make` target, an abstraction.

---

## Scope of Changes

Change only what the task requires. If you notice something else that needs fixing, mention it in the final report (see "Final report") instead of fixing it on your own.

- **No unrelated refactoring.** Do not rename, reformat, or restructure code that the task does not touch. Mixing it in makes the diff hard to review and a commit hard to describe.
- **No new dependencies without asking.** Adding a library is a decision for the user: propose it with a short justification and wait for confirmation.
- **Do not touch generated files** (for example, files marked "auto-generated", migrations produced by a tool, compiled artifacts). Change the source or the generator and regenerate.

---

## Environment & Dependencies

This project uses **Poetry** for dependency and virtual environment management.

```bash
poetry install              # установить все зависимости (регулярно — через `make install`)
poetry add <pkg>            # добавить runtime-зависимость
poetry add --group dev <pkg>  # добавить dev-зависимость
poetry run <cmd>            # выполнить команду внутри venv
```

**Never use `pip install` directly.** All dependencies must go through Poetry and be committed to `pyproject.toml` and `poetry.lock`. The only exception is installing Poetry itself in a Docker build stage (pinned version, see the Docker section).

### Python version

The project targets **Python 3.15** — any 3.15.x patch release. The constraint in `pyproject.toml` is `>=3.15,<3.16`, so Poetry resolves dependencies against 3.15 only. Use the language features available in 3.15. Moving to 3.16 is a version bump and is the user's decision (see "Dependency versions").

### Dependency versions

When a dependency, build tool, or base image is first introduced into the project, use its **latest stable release at that moment**. Never use pre-release versions: alpha, beta, release candidate, or dev builds.

**Raising a version later is a decision for the user.** Once a version is in the project, do not bump it on your own — not a library, not Python, not Poetry, not an image tag. A bump can change behavior, break compatibility, or (for databases and other stateful services) make existing data unusable. Propose it with a short justification and wait for confirmation. Security fixes are no exception: report them and ask.

- `poetry add <pkg>` picks the latest stable version by default — never pass `--allow-prereleases`. It picks the latest version **compatible with the project's `python` constraint**, which may be older than the newest release. After adding, compare the chosen version with the newest release on PyPI (the source of truth, see below); if they differ, report it instead of accepting it silently.
- To see what is stale, run `poetry show --outdated` and report the result. Do not run `poetry update` or edit pins without agreement.
- The rule covers Python itself, Poetry, and Docker image tags (see the Docker section), not only libraries from `pyproject.toml`.
- Look up the current version in its source of truth (PyPI, the image registry, the project's release page) — never take it from memory or from examples. Placeholders such as `<latest-stable-version>` must be replaced with a looked-up value before use.
- If the current version cannot be looked up (no network access, registry unreachable), stop and ask the user. Do not substitute a version "from memory" or leave a placeholder in place.
- If the latest stable release breaks something or conflicts with another dependency at introduction time, report it and discuss it separately instead of pinning an older version on your own.
- If the version chosen by `poetry add` differs from the latest one, do not continue work that depends on that library until the user answers, and list the resulting changes to `pyproject.toml` and `poetry.lock` in the final report (see "Final report").

---

## Terminal Commands

When running shell commands, always prefer long option names (starting with `--`) over short ones (starting with `-`) wherever the tool supports them. Long names are self-documenting and make commands readable without consulting the man page. The examples below are one-off commands; recurring checks and formatting go through `make` (see "Makefile").

```bash
# ✅ — намерение понятно сразу
poetry run pytest --verbose --exitfirst tests/billing/test_invoice_status.py
poetry add --group dev pytest-asyncio
docker compose logs --no-color --tail=200 app
git commit --message "добавлена валидация email"
git switch --create feature/add-email-validation develop

# ❌ — требует расшифровки
poetry run pytest -v -x tests/billing/test_invoice_status.py
poetry add -G dev pytest-asyncio
git commit -m "добавлена валидация email"
git switch -c feature/add-email-validation develop
```

This applies to all CLI tools used in the project: `pytest`, `mypy`, `ruff`, `git`, `poetry`, and any others. If a flag has no long form, use the short one and add a comment explaining it.

**Run only commands that finish on their own.** Never start a command that waits for input or runs until interrupted: interactive shells and prompts, follow/watch modes (`--follow`, `--watch`), and servers or workers in the foreground (for example `make run` for a service). A hung command blocks the whole session. Only servers and workers may be started as long-running processes: if you need one, run it in the background with a timeout and stop it afterwards, or ask the user to start it. Follow/watch modes and interactive sessions are never allowed, not even in the background.

---

## Makefile

**Recurring operations go through `make`.** This covers installing dependencies, running tests, linting, formatting, starting the app, and cleaning up. The Makefile is the single entry point: it guarantees that developers and agents run the same command with the same flags.

**One-off and infrastructure operations may call tools directly.** Examples: `poetry add <pkg>`, ad-hoc diagnostics, and commands inside a `Dockerfile` where `make` may not be available.

**`poetry run <cmd>` is for one-off calls** (for example, a single test, see "Testing"). It does not replace `make` targets for recurring tasks.

Rule of thumb: if you are about to run the same command a second time, or it will become part of the regular workflow, propose adding a `make` target instead of repeating the long command, and wait for the user's confirmation before editing the `Makefile`.

```bash
make install       # установить все зависимости (poetry install)
make test          # запустить тесты
make lint          # все проверки без изменения файлов (ruff, mypy)
make format        # отформатировать код и отсортировать импорты (ruff)
make check         # полная проверка перед завершением задачи: lint + test
make run           # запустить приложение
make clean         # удалить артефакты сборки и кэши
```

Before running anything, check whether a target already exists:

```bash
make help   # показать все доступные цели
```

Only the standard targets are listed here. What exactly each one runs is defined in the project's `Makefile`; do not duplicate those commands in this file.

**If the `Makefile` or a standard target (including the `docker-*` targets named in this file) is missing**, do not replace it with your own command or invent a target on the fly. Report it to the user and propose adding the target; until then the Definition of Done cannot be confirmed, and you must say so explicitly.

---

## Docker & Docker Compose

The project can be built and run inside Docker. Recurring Docker operations are wrapped in `make` targets — use those. One-off operations (viewing logs, running a command in a container) may call `docker compose` directly, but the rule about commands that finish on their own (see "Terminal Commands") applies: never `docker compose logs --follow` and never an interactive shell. Use `docker compose logs --no-color --tail=200` and `docker compose exec --no-TTY <service> <command>` instead.

```bash
make docker-build    # build the runtime image
make docker-up       # start all services (detached)
make docker-down     # stop and remove containers
make docker-test     # run the test suite inside Docker
```

Images built for delivery with `make docker-build` are tagged with the current Git commit, never with `latest` — a mutable tag does not tell you which code is running and makes rollbacks impossible. `make docker-up` is for local runs: Compose names and tags the images it builds itself, and this rule does not apply to them.

### Environment variables

Never bake secrets into the image. Pass them through a `.env` file that is **never committed** (add it to `.gitignore`); Docker Compose picks it up automatically.

Give each service only the variables it needs. The application gets the whole `.env` through `env_file`; the database gets only its own `POSTGRES_*` variables through `environment` (as `${POSTGRES_USER}` and so on), so it never sees `SECRET_KEY`. If the application genuinely needs a value, it receives it, even if another service uses it too. Do not split `.env` into per-service files: that duplicates values and breaks `${VAR}` substitution in `compose.yaml`, which reads only the root `.env`.

Make the application wait until the database is actually ready, not merely started: give the database service a `healthcheck` (for PostgreSQL, `pg_isready --username=... --dbname=...`) and declare the dependency as `depends_on: {db: {condition: service_healthy}}`.

Provide a `.env.example` file with all required keys and placeholder values — this is the contract for anyone setting up the project:

```bash
# .env.example  (коммитится)
DATABASE_URL=postgresql://user:changeme@db:5432/myproject
SECRET_KEY=changeme
POSTGRES_USER=user
POSTGRES_PASSWORD=changeme
POSTGRES_DB=myproject
```

If `.env` is missing, ask the user. Do not create it yourself, not even by copying `.env.example`: the services would start with placeholder secrets and hide the missing configuration.

### Running tests inside Docker

Tests run in a dedicated `test` stage of the `Dockerfile` (see below): the runtime image contains only production dependencies, so it has neither pytest nor Poetry. Use `make docker-test`.

### Dockerfile conventions

- **Pin the base image to a patch version** (`<latest-stable-version>-slim`, full `X.Y.Z`), not to a moving tag with only the minor version, and never `latest`. Use the `slim` variant without a distribution codename (no `-bookworm` and the like): the OS release then follows the current stable Debian of the official image instead of going stale; the trade-off is that the OS layer may change between rebuilds. Pin by digest (`@sha256:...`) only if strict reproducibility is required — a digest stops receiving security patches until you bump it. The same applies to images in `compose.yaml` (for example `postgres`): pin the most specific version tag the image offers (`X.Y.Z`, or `X.Y` for PostgreSQL), never a major-only tag such as `17`.
- **Pins are bumped by agreement.** A pin nobody revisits goes stale, but bumping it is the user's decision (see "Dependency versions"). Bumps may be automated with Renovate or Dependabot only as pull requests that the user reviews and merges.
- **Multi-stage build.** Poetry and build tools live only in the `builder` stage; the runtime image gets the ready virtual environment and has no Poetry. This keeps the image small and avoids permission problems with Poetry's cache and venv under a non-root user.
- **Dependencies in a separate layer** before the source code, so the cache is not invalidated on every code change. Install with `--no-root` first (the sources are not copied yet), then install the project itself after `COPY src/`.
- **Pin Poetry.** `pip install poetry==<latest-stable-version>` in the `builder` stage is the only allowed `pip install`. Use the latest stable Poetry at project creation. If the pinned version differs from the local one, report it; do not change either side without agreement.
- **Run as a non-root user**, with a fixed UID and `COPY --chown`; `USER` goes last, right before `CMD`.
- **Keep the venv inside the project** (`POETRY_VIRTUALENVS_IN_PROJECT=true` in `builder`), copy `/app/.venv` into `runtime` and put `/app/.venv/bin` first in `PATH`. Otherwise Poetry creates the venv in its cache and `runtime` has nothing to copy.
- **Stage order: `builder` → `test` → `runtime`.** `test` is built `FROM builder` and adds dev dependencies and `tests/`; `runtime` is built from a fresh `python:<version>-slim` image and is the last stage, so a plain `docker build` produces it and `--target test` selects the tests.
- **Set `PYTHONUNBUFFERED=1`** in `runtime` so that log output reaches the container logs immediately; also `PYTHONDONTWRITEBYTECODE=1`.
- **Always have a `.dockerignore`.**

`.dockerignore` keeps secrets and junk out of the build context. Without it, a single `COPY . .` would bake `.env` into an image layer, and any change in a cache directory would invalidate the build cache.

Use an **allowlist**: ignore everything, then re-include only what the `Dockerfile` actually copies. This way secrets and any new junk directory are excluded by default and there is no list of folders to maintain. Docker matches patterns from the context root only, so caches nested inside re-included directories need a `**/` prefix; later lines override earlier ones, so they go last:

```text
*
!pyproject.toml
!poetry.lock
!src/
!tests/
**/__pycache__
**/*.pyc
```

If the `Dockerfile` starts copying another path, add a matching `!` line.

---

## Code Style & Conventions

### Project Layout

The project uses the **`src` layout**:

```text
pyproject.toml
src/
    myproject/                    # импортируемый пакет: весь код приложения здесь
        __init__.py
        billing/
            invoice_status.py
tests/
    billing/
        test_invoice_status.py    # тесты повторяют структуру пакета
```

- All application code lives in `src/myproject/`; nothing importable sits at the repository root. `src/` is not on the import path by itself, so the code is importable only through the installed package (`make install` installs it), never by accident from the current directory.
- Import the package by its name — `from myproject.billing.invoice_status import is_overdue` — never with a `src.` prefix.
- Tests mirror the package structure: the tests for `src/myproject/billing/invoice_status.py` live in `tests/billing/test_invoice_status.py`.

### Type Hints

Type hints are **required everywhere**: all function arguments, return types, and class attributes. Avoid `Any`; if it is unavoidable, add an inline comment explaining why.

mypy runs in strict mode as part of `make lint`, and all code must pass it with zero errors. Missing annotations and outdated type syntax (`typing.List`, `Optional[X]`) are reported by mypy and ruff — follow their output.

### Naming

Every name must be detailed and unambiguous: a reader should understand what it is or does without opening its body. Do not save on letters — a longer name is better than a short one that needs a comment.

- **Functions and methods:** verb + object — `calculate_retry_delay`, `fetch_job_by_id`, `validate_email_address`. A bare verb or a bare noun (`process`, `handle`, `data`) is not enough.
- **Variables, parameters, attributes:** nouns that say what the value holds, including the unit when it matters — `retry_delay_seconds`, `active_user_ids`, not `d`, `tmp`, `lst`.
- **Booleans:** a question form — `is_active`, `has_permission`, `should_retry`.
- **Classes:** nouns describing the entity or role — `PaymentGatewayClient`, not `Manager` or `Helper`.
- **Modules and packages:** lowercase `snake_case` nouns that name the responsibility of what is inside — `invoice_repository.py`, `payment_gateway_client.py`, `billing/`. No dumping-ground names (`utils.py`, `helpers.py`, `common.py`, `misc.py`) and no names that shadow the standard library or installed packages (`email.py`, `logging.py`, `httpx.py`).
- **No abbreviations and no one-letter names**, except universally established ones (`id`, `url`, `http`) and the conventional `e` for a caught exception, as in `except ... as e`.

```python
# ✅
def fetch_unpaid_invoices_for_customer(customer_id: int) -> list[Invoice]: ...
retry_delay_seconds = calculate_retry_delay(attempt=attempt_number)

# ❌
def get_inv(c: int) -> list[Invoice]: ...
d = calc(n)
```

```text
# ✅ — имя модуля говорит, что внутри
src/myproject/
    billing/
        invoice_repository.py
        payment_gateway_client.py
        retry_delay_calculation.py
    notifications/
        email_message_sender.py

# ❌ — свалка, сокращения, тень stdlib
src/myproject/
    utils.py
    helpers.py
    inv_repo.py
    email.py
```

### Named Parameters

Use named (keyword) arguments everywhere it is possible when calling functions, methods, and constructors — including calls with a single argument. Named arguments make a call readable without opening the signature and keep it correct when the parameter order changes.

Fall back to positional arguments only where the language does not allow keywords:

- **Positional-only parameters** (`/` in the signature), which includes many built-ins such as `len(items)`, `isinstance(instance, cls)`, `min(first_value, second_value)`, or `list.append(item)`.
- **Variadic `*args` parameters**, e.g. the message of a built-in or custom exception: `raise ValueError("...")`, `raise ExternalServiceError("...") from e`.
- **Logger calls.** The message is passed positionally, followed by the values for its %-placeholders: `logger.info("Задача %s завершена", task_id)` (see "Log messages style"). Keyword arguments of the logger itself, such as `exc_info=True`, stay named.

If you are unsure, check the signature — don't assume.

```python
# ✅
payload_json = json.dumps(obj=payload, ensure_ascii=False)
result = fetch_remote_report(timeout_seconds=30, should_retry=True)
user = find_user_by_id(user_id=42)

# ✅ — позиционно там, где ключевые аргументы недопустимы
size = len(items)
is_user = isinstance(instance, User)
logger.info("Задача %s завершена", task_id)

# ❌
payload_json = json.dumps(payload, ensure_ascii=False)
result = fetch_remote_report(30, True)
user = find_user_by_id(42)
```

### Functional Style

Prefer a functional style where it makes sense: it makes code easier to test, reason about, and compose. It is a default, not a dogma — if a loop or a class is clearer, use it.

- **Pure functions.** Where practical, a function depends only on its arguments and returns a result, without side effects (no I/O, no mutation of arguments or global state). Keep side effects at the edges (entry points, adapters) and the logic in the pure core.
- **Time is an argument.** A function that depends on the current date or time takes it as a parameter (`today: date`, `now: datetime`); only the edge reads the clock, as an aware value (`datetime.now(tz=UTC)`). Reading the clock inside the logic makes the result change from run to run and forces tests to mock the clock instead of simply passing a date.
- **Lazy evaluation.** Prefer iterators and generators (`Iterator[T]`, `Iterable[T]`, generator expressions, `itertools`) over building intermediate lists, especially for large or unbounded data. Materialize with `list(...)` only when a real list is needed (several passes, indexing, `len`).
- **Chaining and pipelines.** Build processing as a chain of small single-purpose steps (`map`, `filter`, comprehensions, `itertools`, `functools`) instead of one long loop with mutable accumulators. Name each step with a function so the pipeline reads top to bottom.
- **Clear types.** Model data with explicit types instead of bare `dict`, `tuple`, or strings: `@dataclass(frozen=True)` / `NamedTuple` for immutable values, `Enum` and `Literal` for closed sets of options, `NewType` for domain identifiers. Immutable data removes a whole class of bugs with shared state.

```python
# ✅ — чистые шаги, ленивый конвейер, понятные типы
@dataclass(frozen=True)
class Invoice:
    invoice_id: int
    amount_cents: int
    is_paid: bool
    issued_on: date


def is_unpaid(invoice: Invoice) -> bool:
    return not invoice.is_paid


def sum_amount_cents(invoices: Iterable[Invoice]) -> int:
    return sum(invoice.amount_cents for invoice in invoices)


total_unpaid_cents = sum_amount_cents(
    invoices=filter(is_unpaid, invoices),  # ленивый фильтр, список не строится
)

# ❌ — мутация накопителя, смешаны фильтрация и суммирование, нет типа для данных
total = 0
for row in rows:
    if not row["paid"]:
        total += row["amount"]
```

Do not force it: do not replace a clear `for` loop with a nested `reduce`, do not chain so deep that a reader cannot follow it, and do not rewrite existing code into this style unless the task requires it (see "Scope of Changes").

### Linting and Formatting — ruff

ruff is the only linter, import sorter, and formatter in the project; Black, isort, and flake8 are not used. Its rule set and formatting options (line length, quote style) live in `pyproject.toml` and are the **source of truth** for what is enforced: import order (standard library → third-party → local), absolute imports only, modern type syntax, and the usual pitfalls (mutable default arguments, naive datetimes, blind `except`, bandit security checks). Do not re-check these rules or format code by hand: `make format` applies sorting and formatting, `make lint` only checks and never changes files, `make check` runs `lint` and `test`. If `make lint` reports a problem, fix the code instead of suppressing the rule.

If a rule genuinely must be suppressed, add an inline comment with a justification. Always put the justification in a **separate trailing comment** after two spaces (`# noqa: CODE  # justification`, same for `# type: ignore[code]`), never as free text right after the codes — tools may not parse it and report an invalid directive:

```python
def handle_message_received(message: Message, context: Context) -> None:  # noqa: ARG001  # параметр требуется сигнатурой колбэка
```

---

## Languages

| What | Language |
|---|---|
| Replies to the user in chat | Russian |
| Docstrings, comments in all project files, log messages, **exception messages**, commit messages | Russian |
| Identifiers (variables, functions, classes, modules) and all code | English |
| Docstring section names (`Args:`, `Returns:`, `Raises:`) and technical markers (`# noqa`, `# type: ignore`) | English |

**Scope: all project files**, not only Python — comments in `Dockerfile`, `Makefile` (including the `##` help text shown by `make help`), YAML, SQL, and shell scripts are also written in Russian. Technical markers (`# noqa`, `# type: ignore`, `Args:`, `Returns:`, CLI flags) stay in English.

Exception messages are Russian because they end up in logs and tracebacks next to Russian log messages. This applies to messages written by the project's code; messages produced by libraries and dependencies are shown as they are, without wrapping them only to translate.

---

## Documentation

- Write docstrings for every **public** module, class, function, and method.
- **Exceptions — no docstring needed** for: test functions (a descriptive name is their documentation), and trivial private helpers whose name and signature fully explain them (for example, a one-line `_is_empty`). If a helper contains a non-obvious *why*, document it.
- **Language:** Russian, in all project files — see "Languages".
- **Format: Google Docstring style.**
- Explain **why** the code does what it does, not just what.
- **List exceptions in `Raises:`.** Every exception a public function raises on purpose — its own `raise` and the exceptions it deliberately lets through from below — is listed with the condition that triggers it. The caller must catch specific exceptions (see "Always catch specific exceptions") and can only do so if it knows which ones to expect.
- Add inline comments for anything non-obvious or unexpected.

```python
def calculate_retry_delay(attempt: int) -> int:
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

Run the full suite via `make test`. A single test or a filter is a one-off operation: run `poetry run pytest <path>::<test>` directly — it runs without coverage (the Makefile passes `--cov`, a direct call does not), so the coverage threshold does not apply to it.

### Conventions

- **Layout.** Test files mirror the package structure (see "Project Layout").
- **No real network in tests.** Unit tests must not call external services. Tests that genuinely need the network or external infrastructure are marked `@pytest.mark.integration` and are kept out of the default run.
- **Async.** If the project uses `asyncio`, test it with `pytest-asyncio`; async tests are `async def test_...() -> None`.
- **Lint rules relaxed for tests.** `pyproject.toml` disables for `tests/` the rules that conflict with ordinary test code — for example `S101` (every `assert`), `S105` / `S106` (literal passwords in fixtures), `PLR2004` (boundary values such as `30` and `31`). If `make lint` still reports them in tests, the configuration is wrong: report it instead of suppressing each line or replacing `assert` with other checks.

### Test Behaviour, Not Implementation

Tests check business requirements, not how the code happens to be written today. A test tied to the implementation breaks on every refactoring and still says nothing about whether the requirement holds.

- **Test through the public interface** — the functions and classes the rest of the code uses. Do not call private `_helpers` or read private attributes.
- **Name the test after the requirement** it checks: `test_unpaid_invoice_older_than_30_days_is_overdue`, not `test_check_dates` or `test_is_overdue_2`.
- **Mock only at the boundaries:** network, clock, filesystem, external services. Do not mock the project's own code just to assert that it calls itself (`assert_called_once` on an internal helper). Create boundary mocks with `create_autospec(spec=..., instance=True)`, not a bare `Mock()`: it rejects calls that do not match the real signature, so a test cannot pass against a method the real client does not have.
- **A refactoring that keeps behaviour must not break tests.** If it does, the test was tied to the implementation: rewrite the test instead of keeping the old structure for its sake.

```python
# ✅ — проверяется требование через публичный интерфейс
def test_unpaid_invoice_older_than_30_days_is_overdue() -> None:
    invoice = Invoice(invoice_id=1, amount_cents=10_000, is_paid=False, issued_on=date(year=2026, month=1, day=1))
    assert is_overdue(invoice=invoice, today=date(year=2026, month=2, day=15))


# ❌ — проверяется устройство кода: приватный хелпер и факт вызова
def test_is_overdue() -> None:
    with patch("myproject.billing.invoice_status._days_since_issue") as days_mock:
        is_overdue(invoice=invoice, today=today)
    days_mock.assert_called_once()
```

### Cover Positive and Negative Cases

Every behaviour that decides something (a rule, a condition, a validation, a state transition) gets a test for the case where it happens and a test for the case where it must not: invalid input, a boundary value, a forbidden state. Put negative cases right at the boundary (30 and 31 days, not 5 and 500): only they catch an off-by-one or an inverted comparison. A pure transformation with no forbidden state (for example, formatting an amount) needs no artificial negative pair.

A negative test checks two things:

- **The specific outcome**, not just that something failed: the specific exception class (see "Use custom exception classes") or the specific `False` / empty result. A check for any exception also passes on an unrelated bug, such as a typo in the code.
- **That nothing happened.** A raised exception does not prove that the side effect did not occur before it: assert that the boundary mock was not called (no payment sent) or that the data stayed unchanged.

A predicate returning `True` / `False` is one behaviour: cover both sides with one parametrized test (see "Parametrized Tests"). "Returns a result" and "raises an exception" are two behaviours: write separate tests.

```python
# ✅ — «срабатывает»
def test_paying_unpaid_invoice_marks_it_paid() -> None:
    paid_invoice = pay_invoice(invoice=unpaid_invoice, payment_gateway=create_autospec(spec=PaymentGatewayClient, instance=True))
    assert paid_invoice.is_paid


# ✅ — «не срабатывает»: конкретное исключение и отсутствие побочного эффекта
def test_paying_already_paid_invoice_is_rejected_without_charge() -> None:
    payment_gateway = create_autospec(spec=PaymentGatewayClient, instance=True)
    with pytest.raises(expected_exception=InvoiceAlreadyPaidError):
        pay_invoice(invoice=paid_invoice, payment_gateway=payment_gateway)
    payment_gateway.charge.assert_not_called()


# ❌ — только happy path, а негативная проверка ловит что угодно
def test_pay_invoice() -> None:
    payment_gateway = create_autospec(spec=PaymentGatewayClient, instance=True)
    assert pay_invoice(invoice=unpaid_invoice, payment_gateway=payment_gateway).is_paid
    with pytest.raises(expected_exception=Exception):
        pay_invoice(invoice=paid_invoice, payment_gateway=payment_gateway)
```

### Expected Values Come from Requirements, Not from the Code

A test must not lock in a bug.

- **Take the expected value from the requirement** — the task, the spec, the domain rule. Never run the code and copy its output into the `assert`: such a test confirms whatever the code does, bugs included.
- **If a test fails because the code is wrong, fix the code, not the test.** Do not change the expected value and do not mark the test `skip` / `xfail` to make it pass. If the bug is outside the task, report it to the user (see "Scope of Changes").
- **Every fixed bug gets a regression test** that fails before the fix and passes after it, named after the correct behaviour, not after the bug.

```python
# ✅ — регрессионный тест: срок оплаты в последний день ещё не просрочен
def test_invoice_due_today_is_not_overdue() -> None:
    assert not is_overdue(invoice=invoice_due_on_2026_02_15, today=date(year=2026, month=2, day=15))


# ❌ — ожидание подогнано под текущий (ошибочный) вывод кода
def test_invoice_due_today() -> None:
    assert is_overdue(invoice=invoice_due_on_2026_02_15, today=date(year=2026, month=2, day=15))  # так сейчас возвращает код
```

### Parametrized Tests

When the same check runs on several inputs, use `@pytest.mark.parametrize` with readable `ids` instead of copy-pasted tests or a loop inside one test: each case is reported separately, and the first failure does not hide the rest. Do not parametrize **different** behaviours into one test: if the body needs an `if` to choose what to expect, split it into separate tests.

```python
# ✅
@pytest.mark.parametrize(
    argnames=("days_since_issue", "is_expected_overdue"),
    argvalues=[(29, False), (30, False), (31, True)],
    ids=["before_due_date", "on_due_date", "after_due_date"],
)
def test_invoice_is_overdue_only_after_30_days(days_since_issue: int, is_expected_overdue: bool) -> None:
    invoice = make_unpaid_invoice(days_since_issue=days_since_issue)
    assert is_overdue(invoice=invoice, today=TODAY) == is_expected_overdue


# ❌ — цикл внутри теста: первый упавший случай скрывает остальные
def test_overdue() -> None:
    for days, expected in [(29, False), (30, False), (31, True)]:
        assert is_overdue(invoice=make_unpaid_invoice(days_since_issue=days), today=TODAY) == expected
```

---

## Configuration

- **One place.** All settings are read in `src/myproject/settings.py`: a frozen `pydantic-settings` class built once at application startup and passed down as an argument. Nothing else reads `os.environ` or calls `os.getenv`: a value read in the middle of the code is a hidden dependency that tests cannot control.
- **Secrets are typed `SecretStr`**, so they do not leak through `repr` or logs (see "What must not be logged").
- **Fail fast.** A missing or invalid variable stops the application at startup, not on first use somewhere deep in a request. Messages written by the project's code are in Russian (see "Languages"); a validation error produced by `pydantic-settings` is shown as it is.
- **`.env.example` stays complete.** Every new variable is added to `.env.example` in the same commit.
- **Tests build settings explicitly**: every field is passed to the constructor and the `.env` file is switched off with `_env_file=None`. Skipping a field is not enough: `pydantic-settings` then takes it from the environment variables of the shell or CI, and the test silently depends on the machine it runs on.

---

## Security

- **Treat all external input as untrusted** — HTTP requests, files, environment variables, queue messages. Validate type, range, and size at the boundary before using the data.
- **Do not read or print secret files.** Never open, `cat`, or echo `.env`, `.env.*` (except `.env.example`), key files, or credentials: their contents would land in the conversation and its transcripts. To learn which variables exist, read `.env.example`. If you need to know whether a value is set, ask the user. The same applies to commands that print the environment or resolved configuration: `docker compose config`, `docker compose exec ... env`, `printenv`, `docker inspect`.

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

# ❌ — глотает всё подряд и скрывает ошибки
try:
    response = client.get(url=url, timeout=5)
except Exception:
    pass
```

### Catch-all handler in critical paths

This is the one deliberate exception to the rule above. In code that is critical to the project's reliability — entry points, background workers, request handlers, scheduled jobs — add a bare `Exception` catch at the very end of the handler, after all specific exceptions. Its sole purpose is to ensure nothing escapes silently. It must always log the full traceback and either re-raise or perform a safe shutdown/recovery action. Ruff's `BLE001` does not flag a handler that re-raises or logs the traceback with `exc_info=True`, so this pattern needs no `# noqa`. If ruff does flag a catch-all that neither re-raises nor logs the traceback, fix the handler instead of suppressing the rule.

```python
# ✅ — критический путь (граница: фоновая задача) со страховочным обработчиком в конце
def process_job(job_id: int) -> None:
    try:
        job = fetch_job_by_id(job_id=job_id)
        execute_job(job=job)
    except JobNotFoundError:
        # Ожидаемая ситуация, обработана здесь — WARNING, без проброса.
        logger.warning("Задача %s не найдена", job_id)
    except ExternalServiceError:
        # Граница: логируем здесь один раз. Пробрасываем, только чтобы очередь
        # пометила задачу неудачной и сделала retry; выше по стеку не логируем.
        logger.error("Ошибка внешнего сервиса при обработке задачи %s", job_id, exc_info=True)
        raise
    except Exception:
        # Непредвиденная ошибка — логируем с трейсбеком и пробрасываем дальше,
        # чтобы очередь могла среагировать корректно.
        logger.critical("Непредвиденная ошибка при обработке задачи %s", job_id, exc_info=True)
        raise
```

This pattern is only appropriate at well-defined boundaries. Do not scatter bare `Exception` catches throughout business logic — that defeats the purpose. See the rule about specific exceptions above.

### Log where you handle, not where you pass through

Every exception is logged **exactly once**: at the place where it is finally handled, or at the boundary (entry point, worker, request handler). Logging and re-raising in every layer makes one failure produce several records — error counters are inflated, the root cause is buried, and real problems drown in noise.

Every `except` block must do one of the following. A bare `pass` is never acceptable.

1. **Handle it finally** — log once and continue with a meaningful fallback (or stop safely). At a boundary, log once and re-raise instead (see the last paragraph of this section).
2. **Pass it up** — a bare `raise`, or wrap it with `raise ... from e` to add context. **Do not log** in an intermediate layer: the context travels in the exception chain, and whoever handles it finally logs it with `exc_info=True`.
3. **Return an explicit fallback** for an expected state that needs no log — with a comment explaining why it is safe.

```python
# ✅ — обработано окончательно: залогировано один раз, работа продолжается со значением по умолчанию
except ValueError:
    logger.error("Некорректный ввод, используется значение по умолчанию", exc_info=True)
    return default_value

# ✅ — проброшено выше с контекстом, в этом слое без лога
except TimeoutError as e:
    raise ExternalServiceError("Внешний сервис не ответил") from e

# ✅ — явное значение по умолчанию с комментарием, почему это безопасно
except KeyError:
    return default_value  # ключ необязателен; его отсутствие — допустимое состояние

# ❌ — лог и проброс в промежуточном слое: каждый слой выше залогирует ещё раз
except TimeoutError:
    logger.error("Внешний сервис не ответил")
    raise

# ❌
except ValueError:
    pass
```

A boundary that re-raises (for example, so a task queue can retry) is the one place that logs; the framework above it must not log the same exception a second time.

### Use custom exception classes

Define domain-specific exceptions rather than reusing built-ins. Place them in `src/myproject/exceptions.py`:

```python
class AppError(Exception):
    """Базовый класс для всех исключений приложения."""


class ExternalServiceError(AppError):
    """Ошибка при взаимодействии с внешним сервисом."""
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

### What must always be logged

- **Errors and exceptions** — see "Log where you handle, not where you pass through" in Exception Handling; use `exc_info=True` at `ERROR` and above.
- **Application startup and shutdown** — at `INFO`, including key config values (but not secrets).
- **External calls** — outgoing HTTP requests, DB queries, and their outcomes at `DEBUG` or `INFO`.
- **Security-relevant events** — successful authentication at `INFO`; failed attempts and permission denials at `WARNING` or above.

### What must not be logged

Logs are internal and serve debugging, so being able to understand what happened takes priority over protection against leaks: log everything needed for that, including personal data (names, emails, IP addresses, user IDs) and request/response bodies. The only exceptions:

- **Passwords, API keys, tokens, secrets** of any kind, even at `DEBUG`. They are not needed for debugging, and a leaked secret grants access. Mask them inside logged bodies and objects.
- **Stack traces at INFO or below** — tracebacks belong at `ERROR` or `CRITICAL`.

```python
# ❌ — в лог попадает секрет
logger.debug("Подключение к сервису с ключом %s", settings.api_key.get_secret_value())

# ✅ — логируется наличие значения, а не само значение
logger.debug("Подключение к сервису, ключ задан: %s", bool(settings.api_key))
```

If you must log an object that may contain secret fields, implement a `__repr__` or `safe_dict()` method that explicitly redacts them.

### Log messages style

- Language: Russian (see "Languages").
- **Variable data goes into %-placeholders**, passed as arguments after the message. The message template stays a constant string, so records of one kind can be found and grouped by it, and `logging` builds the final string only when the record is actually emitted. If formatting fails, `logging` reports the error to stderr instead of raising it at the call site — this matters in an `except` block, where the logger call is the last safety net.
- **No f-strings, `str.format()`, or `%` in the message itself**: the string is then built before the logger is called, and a formatting error is raised from the logging line. ruff reports these (`G001`, `G002`, `G004`).
- **No `extra={}`**: the plaintext formatter does not print it, so the data would silently disappear from the log.

```python
# ✅
logger.info("Задача %s завершена за %s мс", task_id, elapsed_ms)

# ❌ — строка собирается до вызова логгера; ошибка форматирования вылетит из строки лога
logger.info(f"Задача {task_id} завершена за {elapsed_ms} мс")

# ❌ — стандартный форматтер не выводит extra: task_id не попадёт в лог
logger.info("Задача завершена", extra={"task_id": task_id})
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
| `hotfix/xxx` | Urgent fix. Branch off `develop` and merge back into `develop`, exactly like `feature/xxx`; the prefix only marks urgency. |
| `experiment/xxx` | Exploratory or throwaway work. No merge guarantees. |

**Branch names** are English, lowercase, kebab-case after the prefix: `feature/add-email-validation`, `hotfix/fix-payment-timeout`. No spaces, underscores, or Cyrillic.

**If `develop` does not exist** (a trunk-based project with only `main`), treat `main` as the integration branch: `feature/xxx` and `hotfix/xxx` branch off `main` and are merged back into it. Do not create `develop` on your own — ask the user.

**Releases.** There are no release branches: a release is a tag `vX.Y.Z` on `master` / `main`. Create tags only when the user asks.

**Merging and pushing.** The agent commits only to a `feature/`, `hotfix/` or `experiment/` branch. The only change it makes to `develop` is merging a finished `feature/` or `hotfix/` branch into it. It never commits to or merges into `master`/`main` (that is the user's decision), and pushes only when the user asks.

**Merge only a green branch.** Merge into `develop` only after `make check` passes on the branch. If `develop` has moved since the branch was created, run `make check` on `develop` again after the merge: two changes that pass separately can fail together. If it fails, report it and fix it in a new `feature/` or `hotfix/` branch — never by committing to `develop` directly.

### Working in the right branch

Before starting any work, check that you are on an appropriate branch for the task. If not, warn the user and offer to switch or create one. Make no changes and no commits until the user answers.

**When to warn:**

- You are on `master`/`main` or `develop` and are about to make any change that will be committed, even a one-line fix — suggest creating a `feature/xxx` or `hotfix/xxx` branch.
- You are on a `feature/xxx` branch but the task is exploratory or throwaway — suggest switching to or creating an `experiment/xxx` branch.
- You are on a branch that does not match any of the five patterns above — warn that the branch name is non-standard and suggest renaming or switching.

**How to check the current branch:**

```bash
git branch --show-current
```

**Switching and creating branches:**

Prefer `git switch` — it is the modern replacement for `git checkout` for branch operations and is clearer in intent. `git checkout` still works but is discouraged for this purpose.

```bash
# ✅ предпочтительно — современный синтаксис
git switch develop
git switch --create feature/add-email-validation develop
git switch --create experiment/try-new-caching-strategy develop

# работает, но устарело
git checkout develop
git checkout -b feature/add-email-validation develop
```

Always pass the base branch explicitly (`develop`, or `main` in a trunk-based project). Without it, the new branch starts from the current `HEAD` and drags along whatever commits are checked out there, for example those of another feature branch.

### Forbidden operations

Never bypass safeguards or rewrite shared history. If one of these seems necessary, stop and ask the user — do not decide on your own.

- **Never skip checks:** no `--no-verify` on `git commit` or `git push`. A failing check or linter means the problem must be fixed, not bypassed.
- **Never force-push:** no `git push --force` or `--force-with-lease`, and no forced refspec such as `git push origin +branch` — especially to `master`/`main` and `develop`.
- **Never rewrite published history:** no `git commit --amend`, `git rebase`, or `git reset` on commits that have already been pushed. Amending is allowed only for a local, unpushed commit.
- **Never delete remote references or unmerged branches on your own:** no `git push --delete`, `git push origin :branch`, or `git branch --delete --force` for a branch that was pushed or holds unmerged commits.
- **Never discard uncommitted work silently, by any command.** Anything that irreversibly throws away uncommitted changes needs the user's explicit confirmation — for example `git reset --hard`, `git clean --force`, `git restore <path>` / `git restore .`, `git checkout -- <path>` / `git checkout .`, `git stash drop` / `git stash clear`, `git switch --discard-changes`. Saving the work first (a commit on a `feature/`, `hotfix/` or `experiment/` branch, or `git stash push`) is fine.

The lists above are examples, not an exhaustive whitelist: the rule is about the **effect** of a command, not its name. If a command can destroy work or rewrite shared history and is not listed, treat it the same way.

### Commit regularly, one logical change per commit

Don't let changes pile up into one large commit: commit as you complete logical steps (implemented a function, added tests, fixed a bug). This makes reviews easier and lets you roll back to a known-good state. One commit — one logical change: don't mix refactoring with new features, bug fixes with formatting changes, or API changes with test updates. If a commit is hard to describe in a single phrase, split it.

```bash
# ✅ — атомарные коммиты с понятным описанием
git commit --message "добавлена валидация email при регистрации"
git commit --message "покрыт тестами UserService.create"
git commit --message "исправлена утечка соединений в DatabasePool"

# ❌ — расплывчатые, бесполезные сообщения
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

# С телом — когда нужен контекст
git commit --message "увеличен таймаут запросов к платёжному сервису

Платёжный провайдер стал отвечать медленнее под нагрузкой.
Таймаут поднят с 5 до 15 секунд на основе их SLA-документации."

# ❌ — не тот язык, не та форма
git commit --message "fix bug"
git commit --message "добавить валидацию"
git commit --message "исправлять баги"
```

---

## Abstractions

### Don't abstract prematurely

If a pattern appears in the codebase only once, implement it directly. Do not introduce abstract base classes, interfaces, factories, registries, or strategy objects speculatively — they add indirection without delivering any benefit yet.

The rule of thumb: **if you can't point to two distinct call sites that would benefit from a shared abstraction, don't create one.**

### Propose abstractions when duplication appears

When you are about to add code that is structurally similar to something already in the codebase, do not simply duplicate it. Instead, stop and present the options to the user before writing any code.

For each option, describe:
- **What changes** — what gets extracted, renamed, or restructured.
- **What you gain** — less duplication, easier extension, better testability, clearer intent, etc.
- **What it costs** — added indirection, migration effort, increased surface area, etc.

Present the options clearly, recommend one, and explain the reasoning — then wait for confirmation before proceeding. The user decides; you advise.
