# Changelog

## Unreleased

### Breaking changes

- Python 3.10 support is dropped, because Python 3.10 reached end of
  life in October 2026. Python 3.11 through 3.14 are supported.

### Internal

- The development lock file moves to Pillow 13 and filelock 4.2.12,
  whose security fixes need Python 3.11.

## 3.0.1 (2026-10-28)

### Fixed

- The source distribution builds with every `uv_build` release up to 1.0
  instead of refusing anything from 0.13 on. The upper bound only ever
  stopped other build frontends such as `python -m build` and distro
  packagers, who then needed a new release before they could build
  (asked for in portalocker by @jeremycline in PR #155).

### Internal

- The development lock file moves to patched releases of uv, virtualenv,
  filelock, Pillow, urllib3, certifi and Django. The 14-day resolver
  shield stays on, with a dated per-package exception for each of these
  fixes. The Python 3.10 resolution keeps filelock 4.1 and Pillow 12.3,
  because their patched releases need Python 3.11.
- The quickstart, the Grafana examples and the coverage reporting
  landed on develop after 3.0.0 and ship with this release. No code
  under `django_statsd` changed.

## 3.0.0 (2026-09-12)

### Breaking changes

- Python 3.10+ and Django 5.2+ are now required. Django is an explicit
  install dependency. Django 4.2 reached end of life in April 2026, so
  the supported matrix is Django 5.2, 6.0 and 6.1.
- `django_statsd.urls` (Python 2 `httplib` patching) has been removed. It
  had been silently dead code on Python 3.
- `cjson` and `coffin` patching removed (both packages are long dead).
- `django_statsd.__about__` removed. Use `django_statsd.__version__`.
- Database timing has been reimplemented on Django's
  `connection.execute_wrapper()` and must be enabled with the new
  `STATSD_TRACK_DATABASE` setting. The old `TimingCursorWrapper` never
  worked on Python 3, so no working behaviour was lost.

### Fixed

- The middleware scope now uses `asgiref.local.Local` instead of
  `threading.local`, making it correct under ASGI/async deployments.
- The tracked view name is stored on the request scope instead of the
  shared middleware instance, fixing a race between concurrent requests.
- Celery signal receivers were connected with weak references to local
  closures and were garbage-collected immediately. The `celery.status.*`
  counters now actually fire, per signal invocation instead of once at
  import.
- `process_exception`/`process_response` no longer raise `AttributeError`
  when the scope was never started.

### Internal

- Modern packaging (`pyproject.toml` + `uv_build`), `py.typed`, ruff
  lint/format, strict typing checked by mypy, basedpyright, pyrefly and
  ty, 100% test coverage enforced in CI, split GitHub Actions workflows
  with PyPI Trusted Publishing, furo-themed documentation.
- basedpyright runs without blanket rule suppressions. celery has local
  stubs under `typings/` instead, and the one genuinely unknown call
  into redis is cast at the call site.
- Every code sample in README.md and under `docs/` is executed as a
  test, inside a request the middleware is timing, so a sample that
  drifts from the API fails the build.
- The documentation is organised by what you want to measure instead of
  by which module does it, and every claim about a metric name is
  backed by a transcript recorded from a real run and checked by a
  test.
- The README carries a logo, six badges, a recording of metrics
  arriving, a timing breakdown chart and a Grafana screenshot, each one
  generated from real behaviour by a committed script.
- A quickstart that goes from `pip install` to packets on the wire in a
  minute, and to graphs in five, with `examples/` holding the UDP
  listener and the compose stack it tells you to run.

## 2.7.0 and earlier

See the [git history](https://github.com/WoLpH/django-statsd/commits/master).
