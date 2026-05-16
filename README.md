# Pytest Concise Guide

This guide condenses the provided pytest 6.2 documentation into a compact,
step-by-step reference. It focuses on usage, fixtures, marks, monkeypatching,
and temporary files.

## Table of contents

- [1. Running pytest](#1-running-pytest)
- [2. Fixtures](#2-fixtures)
- [3. Marks](#3-marks)
- [4. Monkeypatching](#4-monkeypatching)
- [5. Temporary directories and files](#5-temporary-directories-and-files)
- [6. Practical workflow](#6-practical-workflow)

## 1. Running pytest

### Invoke pytest

Run pytest directly:

```bash
pytest
```

Run it through the Python interpreter:

```bash
python -m pytest
```

`python -m pytest` is almost the same as `pytest`, but it also adds the
current directory to `sys.path`.

### Exit codes

Pytest exposes exit codes through `pytest.ExitCode`.

- `0`: tests were collected and all passed.
- `1`: tests ran, and at least one failed.
- `2`: execution was interrupted by the user.
- `3`: pytest had an internal error.
- `4`: pytest command-line usage error.
- `5`: no tests were collected.

Use the enum in Python code:

```python
from pytest import ExitCode
```

### Help and discovery

Useful help commands:

```bash
pytest --version
pytest --fixtures
pytest --markers
pytest -h
pytest --help
```

Use `--fixtures` to inspect available fixtures, including built-ins and plugin
fixtures. Use `--markers` to inspect registered marks.

### Stop early

Stop after the first failure:

```bash
pytest -x
```

Stop after a specific number of failures:

```bash
pytest --maxfail=2
```

### Select tests

Run a file:

```bash
pytest test_mod.py
```

Run a directory:

```bash
pytest tests/
```

Run tests matching a keyword expression:

```bash
pytest -k "MyClass and not method"
```

`-k` matches file names, class names, function names, and parametrized test
names. Matching is case-insensitive and supports Python boolean operators.

Run a single test by node id:

```bash
pytest test_mod.py::test_func
```

Run a method by node id:

```bash
pytest test_mod.py::TestClass::test_method
```

Run tests matching a marker expression:

```bash
pytest -m slow
pytest -m "not slow"
```

Run tests from an installed package:

```bash
pytest --pyargs pkg.testing
```

### Tracebacks and failure output

Show local variables in tracebacks:

```bash
pytest --showlocals
pytest -l
```

Choose traceback style:

```bash
pytest --tb=auto
pytest --tb=long
pytest --tb=short
pytest --tb=line
pytest --tb=native
pytest --tb=no
```

Use `--full-trace` for very long traces. It is useful when interrupting a
hanging run with `Ctrl+C`, because pytest will print the stack trace for the
`KeyboardInterrupt`.

### Summary report

Use `-r` to control the short test summary at the end of the run:

```bash
pytest -ra
pytest -rfs
pytest -rpP
```

Common report characters:

- `f`: failed.
- `E`: error.
- `s`: skipped.
- `x`: xfailed.
- `X`: xpassed.
- `p`: passed.
- `P`: passed with captured output.
- `a`: all except `pP`.
- `A`: all.
- `N`: none.

By default, pytest reports failures and errors, equivalent to `-rfE` behavior.

### Debugging with PDB

Drop into PDB on every failure or `KeyboardInterrupt`:

```bash
pytest --pdb
```

Drop into PDB only for the first failure:

```bash
pytest -x --pdb
```

Drop into PDB for the first three failures:

```bash
pytest --pdb --maxfail=3
```

Start every test inside the debugger:

```bash
pytest --trace
```

After a failure, pytest stores exception data in:

```python
sys.last_value
sys.last_type
sys.last_traceback
```

### Breakpoints

You can use classic PDB breakpoints:

```python
import pdb

pdb.set_trace()
```

When a breakpoint is hit, pytest disables output capture for that test. Capture
resumes when the debugger continues.

Python 3.7+ also supports:

```python
breakpoint()
```

With the default `PYTHONBREAKPOINT`, pytest uses its own PDB trace UI. Use
`--pdbcls` to select a custom debugger class.

### Profiling slow tests

List the slowest tests:

```bash
pytest --durations=10
```

Only show durations above a threshold:

```bash
pytest --durations=10 --durations-min=1.0
```

Very small durations are hidden unless pytest is run with `-vv`.

### Fault handler and exception warnings

Pytest enables Python's `faulthandler` by default. Disable it with:

```bash
pytest -p no:faulthandler
```

Set a timeout that dumps tracebacks for all threads:

```bash
pytest -o faulthandler_timeout=30
```

Pytest can warn about unraisable exceptions and unhandled thread exceptions on
Python versions that support those warnings. Disable those plugins with:

```bash
pytest -p no:unraisableexception
pytest -p no:threadexception
```

### JUnit XML

Create a JUnit XML report:

```bash
pytest --junitxml=path
```

Set the root test-suite name in configuration:

```ini
[pytest]
junit_suite_name = my_suite
```

Add per-test properties:

```python
def test_function(record_property):
    record_property("example_key", 1)
    assert True
```

Add XML attributes to a test case:

```python
def test_function(record_xml_attribute):
    record_xml_attribute("assertions", "REQ-1234")
    assert True
```

Add test-suite-level properties:

```python
def test_suite(record_testsuite_property):
    record_testsuite_property("ARCH", "PPC")
    assert True
```

`record_xml_attribute` is experimental. Some custom attributes may be
incompatible with strict JUnit XML consumers.

### Result logs and pastebin reports

Create a plain-text result log:

```bash
pytest --resultlog=path
```

The result-log feature is deprecated in pytest 6.0.

Upload failure information to a paste service:

```bash
pytest --pastebin=failed
```

Upload the full test-session log:

```bash
pytest --pastebin=all
```

### Plugins at invocation time

Load a plugin early:

```bash
pytest -p mypluginmodule
```

Disable a plugin:

```bash
pytest -p no:doctest
```

### Calling pytest from Python

Invoke pytest from Python code:

```python
import pytest

exit_code = pytest.main(["-q", "tests"])
```

`pytest.main()` returns an exit code instead of raising `SystemExit`.

## 2. Fixtures

### Mental model

A test usually has four phases:

1. Arrange: prepare data, services, state, paths, or configuration.
2. Act: perform the behavior-changing operation.
3. Assert: check the result.
4. Cleanup: undo or delete test state.

Fixtures are reusable units of arrange and cleanup logic. They can also expose
the act operation when that produces clearer test design.

### Define and request fixtures

Define a fixture with `@pytest.fixture`:

```python
import pytest


@pytest.fixture
def user():
    return {"name": "Ada"}


def test_user_name(user):
    assert user["name"] == "Ada"
```

A test requests a fixture by naming it as a function argument. Pytest finds a
fixture with the same name, runs it, caches its value for the test, and passes
the value into the test.

### Fixtures can request fixtures

Fixtures can depend on other fixtures the same way tests do:

```python
import pytest


@pytest.fixture
def first_entry():
    return "a"


@pytest.fixture
def order(first_entry):
    return [first_entry]


def test_order(order):
    order.append("b")
    assert order == ["a", "b"]
```

This makes fixture graphs explicit and modular.

### Fixture reuse and caching

Each test gets its own result from a function-scoped fixture by default:

```python
def test_string(order):
    order.append("b")
    assert order == ["a", "b"]


def test_int(order):
    order.append(2)
    assert order == ["a", 2]
```

Within one test, a fixture is executed only once. If multiple fixtures and the
test itself request the same fixture, all consumers receive the cached value.
Side effects on that object are also shared within that test.

### Request multiple fixtures

A test or fixture can request as many fixtures as needed:

```python
def test_items(order, expected_list):
    order.append(3.0)
    assert order == expected_list
```

Keep dependencies minimal. An unrelated broken fixture can prevent a test from
being attempted.

### Autouse fixtures

An autouse fixture is requested automatically for tests in its availability
scope:

```python
import pytest


@pytest.fixture(autouse=True)
def clean_state():
    reset_global_state()
```

Autouse fixtures are useful for universal setup, but overuse can hide test
dependencies. Prefer explicit fixture arguments when the test needs the fixture
value or when clarity matters.

### Built-in fixtures to know

Common built-in fixtures include:

- `capfd` and `capfdbinary`: capture file descriptor output.
- `capsys` and `capsysbinary`: capture `sys.stdout` and `sys.stderr`.
- `caplog`: control and inspect log records.
- `cache`: store values across pytest runs.
- `doctest_namespace`: inject names into doctest namespace.
- `monkeypatch`: temporarily patch attributes, items, env vars, paths, or cwd.
- `pytestconfig`: access config, plugin manager, and hooks.
- `record_property`: add per-test metadata.
- `record_testsuite_property`: add test-suite metadata.
- `recwarn`: record warnings.
- `request`: inspect the requesting test context.
- `testdir`: create a temporary test directory for plugin testing.
- `tmp_path`: function-scoped `pathlib.Path` temporary directory.
- `tmp_path_factory`: session-scoped `pathlib.Path` temporary directory maker.
- `tmpdir`: legacy function-scoped `py.path.local` temporary directory.
- `tmpdir_factory`: legacy session-scoped `py.path.local` directory maker.

### Fixture scopes

Fixtures are created when first requested and destroyed according to scope:

- `function`: one per test function; this is the default.
- `class`: destroyed after the last test in the class.
- `module`: destroyed after the last test in the module.
- `package`: destroyed after the last test in the package.
- `session`: destroyed at the end of the test session.

Example:

```python
import pytest


@pytest.fixture(scope="session")
def db_connection():
    return connect_to_database()
```

Pytest caches one fixture instance at a time. With parametrized fixtures, a
fixture may be invoked more than once inside a nominal scope.

### Dynamic scope

A fixture scope can be decided by a callable:

```python
def determine_scope(fixture_name, config):
    if config.getoption("--keep-containers", None):
        return "session"
    return "function"


@pytest.fixture(scope=determine_scope)
def docker_container():
    yield spawn_container()
```

The callable runs once during fixture definition and receives `fixture_name` and
`config` keyword arguments.

### Fixture errors

If fixture setup raises an exception, pytest marks the test as an error, not as
a failure. The test body is not run, and later fixtures for that test are not
run. A failure means the test ran and an assertion failed.

### Teardown with yield fixtures

Use `yield` fixtures for setup and teardown:

```python
import pytest


@pytest.fixture
def resource():
    item = create_resource()
    yield item
    item.close()
```

Code before `yield` is setup. The yielded value is passed to the test. Code
after `yield` is teardown and runs after the test finishes.

If setup fails before the `yield`, teardown code after the `yield` is not run.
Fixtures that already yielded successfully are still torn down.

### Teardown with finalizers

You can also register finalizers through the `request` fixture:

```python
import pytest


@pytest.fixture
def resource(request):
    item = create_resource()
    request.addfinalizer(item.close)
    return item
```

Finalizers run after the test. Only add a finalizer after the state it cleans up
has definitely been created. Otherwise cleanup may run for an object that does
not exist or was not fully initialized.

### Safe fixture structure

Prefer one state-changing action per fixture, paired with its own teardown:

```python
@pytest.fixture
def user():
    user = create_user()
    yield user
    delete_user(user)
```

This makes cleanup safer. If one fixture fails, other successfully-created
fixtures can still be finalized independently.

### Fixture availability

Pytest searches for fixtures from the test's perspective:

- local test module fixtures.
- nearby and parent `conftest.py` files.
- fixtures provided by installed plugins.

A `conftest.py` file shares fixtures with tests in its directory and child
directories. Tests do not need to import fixtures from `conftest.py`.

Third-party pytest plugins can provide fixtures. Once installed and loaded,
those fixtures can be requested by name.

### Sharing test data

Store shared test data near tests, often in a fixture or in files under the test
package. Return parsed or ready-to-use objects from fixtures so tests stay
focused on behavior.

### Fixture instantiation order

Pytest determines fixture order from three factors:

1. Scope: higher-scoped fixtures run before lower-scoped fixtures.
2. Dependencies: a fixture runs before fixtures that request it.
3. Autouse: autouse fixtures run first within their scope.

Names, definition order, and request argument order should not be used as the
primary way to force execution order. Use explicit dependencies instead.

### Multiple assertions and fixture safety

A test can contain multiple assertions, but a failed assertion stops the rest of
that test. For setup that mutates state, prefer small fixtures with safe cleanup
instead of one large fixture that performs many unrelated actions.

### The request fixture

Use `request` to inspect the test context:

```python
@pytest.fixture
def fixt(request):
    marker = request.node.get_closest_marker("fixt_data")
    return marker.args[0] if marker else None
```

`request` can expose the current test node, markers, fixture config, and
finalizer registration.

### Passing data from marks to fixtures

A fixture can read marks from the requesting test:

```python
import pytest


@pytest.mark.fixt_data(42)
def test_with_data(fixt):
    assert fixt == 42
```

This is useful when the fixture behavior must vary per test without creating
many separate fixtures.

### Factories as fixtures

Return a factory function when a test needs to create several objects:

```python
import pytest


@pytest.fixture
def make_customer():
    created = []

    def _make_customer(name):
        customer = create_customer(name=name)
        created.append(customer)
        return customer

    yield _make_customer

    for customer in created:
        delete_customer(customer)
```

This keeps cleanup centralized while giving tests flexible object creation.

### Parametrizing fixtures

Parametrize a fixture with `params`:

```python
import pytest


@pytest.fixture(params=["smtp.gmail.com", "mail.python.org"])
def smtp_connection(request):
    return connect(request.param)
```

Every test using the fixture runs once per parameter value. Access the current
value with `request.param`.

### Marks on parametrized fixtures

Use `pytest.param` to attach marks or ids to individual fixture parameters:

```python
import pytest


@pytest.fixture(
    params=[
        pytest.param("fast", id="fast"),
        pytest.param("slow", marks=pytest.mark.slow, id="slow"),
    ]
)
def mode(request):
    return request.param
```

### Modular fixtures

A fixture can compose other fixtures to build higher-level test state:

```python
@pytest.fixture
def app_with_user(app, user):
    app.login(user)
    return app
```

This keeps lower-level fixtures reusable and makes higher-level scenarios
readable.

### Automatic grouping by fixture instances

For parametrized fixtures, pytest tries to minimize active fixture instances.
For example, tests using one module-scoped parameter value may run together,
then pytest tears that value down before creating the next one.

### usefixtures

Use `pytest.mark.usefixtures` when a test needs fixture side effects but not the
fixture value:

```python
import pytest


@pytest.mark.usefixtures("cleandir")
class TestDirectoryInit:
    def test_cwd_starts_empty(self):
        assert list_current_directory() == []
```

Apply it to functions, classes, or modules. Multiple fixtures are allowed:

```python
@pytest.mark.usefixtures("cleandir", "anotherfixture")
def test_something():
    assert True
```

Do not use `usefixtures` on fixture functions; marks apply to tests.

### Overriding fixtures

Fixtures can be overridden at narrower scopes:

- A child `conftest.py` can override a parent `conftest.py` fixture.
- A test module can override a `conftest.py` fixture.
- Direct test parametrization can override a fixture value.
- Parametrized fixtures can be overridden by non-parametrized fixtures, and the
  reverse is also possible.

This lets broad defaults live at the project root while special cases remain
local to a folder, module, class, or test.

### Fixtures from other projects

Projects can expose pytest fixtures through plugin entry points. After the
package is installed, its fixtures can be requested like local fixtures.

## 3. Marks

### Purpose of Marks

`pytest.mark` attaches metadata to tests. Marks are commonly used to:

- select or deselect tests with `-m`.
- skip or xfail tests.
- parametrize tests.
- apply fixtures with `usefixtures`.
- filter warnings for specific tests.
- provide custom metadata to plugins or fixtures.

Marks apply to tests, not fixtures.

### Built-in marks

Common built-in marks include:

- `usefixtures`: require fixtures for a test function or class.
- `filterwarnings`: filter warnings for a test.
- `skip`: always skip a test.
- `skipif`: skip when a condition is true.
- `xfail`: mark an expected failure.
- `parametrize`: call the same test with multiple data sets.

Example:

```python
import pytest


@pytest.mark.slow
def test_large_job():
    assert run_large_job()
```

Run only slow tests:

```bash
pytest -m slow
```

Deselect slow tests:

```bash
pytest -m "not slow"
```

### Register custom marks

Register marks in `pytest.ini`:

```ini
[pytest]
markers =
    slow: marks tests as slow
    serial: marks tests that must not run in parallel
```

Register marks in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
markers = [
    "slow: marks tests as slow",
    "serial: marks tests that must not run in parallel",
]
```

Register marks programmatically:

```python
def pytest_configure(config):
    config.addinivalue_line(
        "markers",
        "env(name): mark test to run only on named environment",
    )
```

Registered marks appear in pytest help and avoid unknown-mark warnings.

### Unknown marks and strict mode

Unregistered marks emit warnings because misspelled marks can silently change
selection behavior. Enforce errors for unknown marks with:

```bash
pytest --strict-markers
```

Or put it in configuration:

```ini
[pytest]
addopts = --strict-markers
markers =
    slow: marks tests as slow
    serial
```

## 4. Monkeypatching

### Purpose of Monkeypatching

The `monkeypatch` fixture safely modifies global state for a test and undoes the
change afterward. Use it for code that depends on globals, environment
variables, dictionaries, import paths, current working directory, or external
systems such as network calls.

### Monkeypatch API

Core methods:

```python
monkeypatch.setattr(obj, name, value, raising=True)
monkeypatch.delattr(obj, name, raising=True)
monkeypatch.setitem(mapping, name, value)
monkeypatch.delitem(mapping, name, raising=True)
monkeypatch.setenv(name, value, prepend=False)
monkeypatch.delenv(name, raising=True)
monkeypatch.syspath_prepend(path)
monkeypatch.chdir(path)
```

`raising=True` means missing attributes or keys raise `AttributeError` or
`KeyError`. Set `raising=False` when absence is acceptable.

### Patch functions or attributes

Patch a function before the code under test calls it:

```python
from pathlib import Path


def getssh():
    return Path.home() / ".ssh"


def test_getssh(monkeypatch):
    def mock_home():
        return Path("/abc")

    monkeypatch.setattr(Path, "home", mock_home)
    assert getssh() == Path("/abc/.ssh")
```

### Patch returned objects

Mock a returned object by providing a small class with the methods your code
uses:

```python
import requests

import app


class MockResponse:
    @staticmethod
    def json():
        return {"mock_key": "mock_response"}


def test_get_json(monkeypatch):
    def mock_get(*args, **kwargs):
        return MockResponse()

    monkeypatch.setattr(requests, "get", mock_get)
    result = app.get_json("https://fakeurl")
    assert result["mock_key"] == "mock_response"
```

Move repeated patches into fixtures:

```python
import pytest
import requests


@pytest.fixture
def mock_response(monkeypatch):
    def mock_get(*args, **kwargs):
        return MockResponse()

    monkeypatch.setattr(requests, "get", mock_get)
```

### Prevent network calls globally

Use an autouse fixture to fail tests that perform HTTP requests:

```python
import pytest


@pytest.fixture(autouse=True)
def no_requests(monkeypatch):
    monkeypatch.delattr("requests.sessions.Session.request")
```

Be careful when patching built-ins or standard-library functions used by pytest,
such as `open` or `compile`. If unavoidable, options such as `--tb=native`,
`--assert=plain`, and `--capture=no` may help, but there is no guarantee.

### Patch environment variables

Set an environment variable:

```python
def test_user(monkeypatch):
    monkeypatch.setenv("USER", "TestingUser")
    assert get_os_user_lower() == "testinguser"
```

Delete an environment variable:

```python
import pytest


def test_missing_user(monkeypatch):
    monkeypatch.delenv("USER", raising=False)

    with pytest.raises(OSError):
        get_os_user_lower()
```

Change `PATH` while preserving separators:

```python
import os


def test_path(monkeypatch):
    monkeypatch.setenv("PATH", "/custom/bin", prepend=os.pathsep)
```

### Patch dictionaries

Patch dictionary values:

```python
def test_connection(monkeypatch):
    monkeypatch.setitem(app.DEFAULT_CONFIG, "user", "test_user")
    monkeypatch.setitem(app.DEFAULT_CONFIG, "database", "test_db")

    result = app.create_connection_string()
    assert result == "User Id=test_user; Location=test_db;"
```

Delete dictionary values:

```python
import pytest


def test_missing_user(monkeypatch):
    monkeypatch.delitem(app.DEFAULT_CONFIG, "user", raising=False)

    with pytest.raises(KeyError):
        app.create_connection_string()
```

Patch dictionaries through fixtures when multiple tests need the same patches.

### Patch import path and current directory

Prepend to `sys.path`:

```python
def test_import_path(monkeypatch, tmp_path):
    monkeypatch.syspath_prepend(tmp_path)
```

`syspath_prepend` also fixes namespace packages and invalidates import caches.

Change the current working directory:

```python
def test_cwd(monkeypatch, tmp_path):
    monkeypatch.chdir(tmp_path)
    assert Path.cwd() == tmp_path
```

All monkeypatch modifications are undone after the requesting test or fixture
finishes.

## 5. Temporary directories and files

### tmp_path

`tmp_path` gives each test a unique temporary directory as a `pathlib.Path`:

```python
CONTENT = "content"


def test_create_file(tmp_path):
    directory = tmp_path / "sub"
    directory.mkdir()

    path = directory / "hello.txt"
    path.write_text(CONTENT)

    assert path.read_text() == CONTENT
    assert len(list(tmp_path.iterdir())) == 1
```

Prefer `tmp_path` for new tests because it uses the standard-library
`pathlib.Path` API.

### tmp_path_factory

`tmp_path_factory` is session-scoped and creates temporary directories from any
test or fixture. Use it for expensive artifacts shared across tests:

```python
import pytest


@pytest.fixture(scope="session")
def image_file(tmp_path_factory):
    path = tmp_path_factory.mktemp("data") / "img.png"
    image = compute_expensive_image()
    image.save(path)
    return path
```

### tmpdir and tmpdir_factory

`tmpdir` is the older function-scoped temporary directory fixture. It returns a
`py.path.local` object:

```python
def test_create_file(tmpdir):
    path = tmpdir.mkdir("sub").join("hello.txt")
    path.write("content")
    assert path.read() == "content"
```

`tmpdir_factory` is the older session-scoped directory factory. It is useful in
legacy suites, but `tmp_path` and `tmp_path_factory` are preferred for new code.

### Base temporary directory

By default, pytest creates temporary directories under the system temporary
directory. The base directory is named like `pytest-NUM`, and old bases beyond
the last three runs are removed.

Override the base temporary directory:

```bash
pytest --basetemp=mydir
```

Warning: pytest removes the contents of `mydir`, so use a directory dedicated to
pytest temporary data.

When running with `pytest-xdist`, pytest arranges worker temp directories under
a shared per-run base directory.

## 6. Practical workflow

Use this sequence when writing tests:

1. Start with plain tests and direct `assert` statements.
2. Extract repeated arrange logic into explicit fixtures.
3. Use fixture dependencies to compose larger scenarios.
4. Add `yield` teardown as soon as a fixture creates external state.
5. Use `tmp_path` for filesystem state.
6. Use `monkeypatch` for controlled global state changes.
7. Use marks for selection, skipping, expected failures, and parametrization.
8. Register custom marks and enable `--strict-markers`.
9. Use `-k`, `-m`, node ids, and `--maxfail` to narrow feedback loops.
10. Use `--pdb`, `--trace`, and `--durations` when debugging.

A compact default command for local feedback is:

```bash
pytest -q --maxfail=1
```

A useful debugging command is:

```bash
pytest -vv -x --pdb --showlocals
```

A CI-oriented command often includes strict markers and reports:

```bash
pytest --strict-markers --junitxml=pytest.xml
```
