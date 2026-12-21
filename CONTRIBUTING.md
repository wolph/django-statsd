# Contributing to django-statsd

Contributions are welcome. This guide covers the development workflow.

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/django-statsd/issues) first, then open
a [new issue](https://github.com/wolph/django-statsd/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/django-statsd/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

Include the relevant `STATSD_*` settings and your `MIDDLEWARE` order.

## Setting up

1. Clone and install:

   ```bash
   git clone https://github.com/WoLpH/django-statsd.git
   cd django-statsd
   uv sync --all-extras
   ```

2. Install the git hooks:

   ```bash
   lefthook install
   ```

### Prerequisites

- Python 3.11 or newer
- [uv](https://docs.astral.sh/uv/) (package manager)
- [lefthook](https://github.com/evilmartians/lefthook) (git hooks)

## Running the tests

```bash
uv run pytest
```

That runs every test with coverage reporting against a minimal Django
project in `tests/`. To run a subset:

```bash
uv run pytest tests/test_middleware.py -x
```

Lint and format:

```bash
uv run ruff check django_statsd tests
uv run ruff format django_statsd tests
```

Type-check:

```bash
uv run ty check django_statsd
```

### Running the matrix

tox owns the support matrix, so a local `tox` run is the same one CI
drives. tox-uv provisions any Python you do not have installed.

```bash
tox                    # everything: matrix, lint, types, docs, coverage
tox -e lint            # ruff check and format check
tox -e docs-examples   # execute the README and docs samples
tox -e py313-django61  # a single cell
```

The coverage environment combines the data from every cell and fails
under 100%, so a single cell on its own will report gaps.

New functionality needs tests. Coverage is enforced at 100%. Every CI
check has to pass: tests, lint, all four type checkers, docs and the
documentation samples. The change should work on Python 3.11 through
3.14 and Django 5.2, 6.0 and 6.1.

## Development workflow

### Pre-commit hooks

Lefthook runs these checks in parallel on every commit:

- `ruff check` for linting
- `ruff format` for formatting, which restages what it fixes
- `ty check` for type errors

If a hook fails, fix the issue and commit again.

### Code style

- **Formatter**: ruff, 79-character lines
- **Quotes**: single quotes for all strings, docstrings included
- **Docstrings**: Google style (`Args:`, `Returns:`, `Raises:`)
- **Type hints**: required on every function and method

Four type checkers run in CI, all in strict mode: mypy with
django-stubs, basedpyright, pyrefly and ty. A change has to satisfy all
four.

### Documentation samples are tests

Every `python` and `bash` block in README.md and under docs/ is
executed by `tests/docs_examples`, inside a request the middleware is
timing. A sample that calls an API that no longer exists fails the
build, and the traceback points at the line in the document.

That puts two constraints on what you write. A python sample has to run
against the package alone, with no imaginary application to import
from. A bash sample has to be one of the install commands the harness
knows how to rewrite. Anything else belongs in a `console` block, which
the harness skips on purpose.

### Transcripts are recordings

The documentation never says what a metric is called without showing
it. The files under `docs/_transcripts/` are produced by really running
requests, queries and tasks with the statsd connection captured, and
`tests/docs_examples/test_transcripts.py` regenerates them and fails if
they drift. Nothing in them is typed by hand.

The demo application lives in `tests/docs_examples/_demo.py`. Its views
declare `__module__ = 'myproject.views'`, and django-statsd names a
view metric after the view's own module, so they really report under
that name. A transcript, the dashboard screenshot and the prose all
quote the same strings, and nothing is rewritten on the way out.

Two transcripts hold real durations rather than only names:
`payload.txt` and `chart_data.txt`. Durations change from run to run,
so their tests check the metric names and leave the numbers alone.

### The examples directory

`examples/` holds the things the quickstart tells a reader to run: a UDP
listener that prints every packet as it arrives, and a compose stack
with statsd, Graphite and Grafana already wired together.

`docs/generate/dashboard.py` drives that same compose file to record the
README screenshot, so the picture and the stack a reader brings up are
the same stack. Change the compose file and the screenshot changes with
it, which is the point.

The stack binds 18225, 18280 and 13200 rather than 8125, 8080 and 3000,
because those are the ports another statsd or Grafana on the same
machine already has.

### Regenerating the images

```bash
tox -e docs-assets
```

That rebuilds the transcripts, the logo, the timing chart, the terminal
recording and the Grafana screenshot. It needs more than Python:

- `asciinema` and `agg` for the terminal recording
- `docker` for the dashboard, which brings up statsd, Graphite and
  Grafana, drives five minutes of real traffic at them and screenshots
  the result

CI never runs this. Those tools are too heavy and too flaky for a pull
request gate, so the images are committed artefacts and the deterministic
half is what gets gated: transcripts, samples and the `-W` docs build.
Regenerate the images when behaviour they show has changed.

### Checking the prose

```bash
uv run python docs/generate/style_check.py
```

Counts the style guide's tells in this project and in a reference
corpus side by side. It is advisory and never fails. A pattern the
reference also uses is the author's and stays.

### Building the documentation

```bash
uv sync --extra docs
uv run sphinx-build -W -b html docs docs/_build/html
```

Open `docs/_build/html/index.html` to preview. The `-W` flag turns
warnings into errors, which is what CI does too.

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/django-statsd/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->
