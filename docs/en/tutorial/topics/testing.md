# Testing times

Most software development doesn't involve writing new code - it's modifying existing code. Ensuring that existing code continues to work in the way we expect is a key part of the software development process. One way to do ensure the behavior of our app is with a *test suite*.

## Running the test suite

It turns out the project from the core tutorial already has a test suite! When we originally generated our project, two top-level directories were generated: `src` and `tests`. The `src` folder contains the code for our app; the `tests` folder contains our test suite. Inside the `tests` folder is a file named `test_app.py` with the following content:

```python
def test_first():
    """An initial test for the app."""
    assert 1 + 1 == 2
```

This is a [Pytest](https://pytest.org) *test case* - a block of code that can be executed to verify some behavior of your app. In this case, the test is a placeholder, and doesn't test anything about our app - but it is a test that we can perform.

We can run this test suite using the `--test` option to `briefcase dev`. The development environment that Briefcase creates includes the app's test requirements (such as `pytest`), so they were installed the first time you ran `briefcase dev`. However, if you've changed your test requirements since then, you'll need to pass in the `-r` option to ensure that the development environment is updated. We'll include `-r` here to be safe:

/// tab | macOS

```console
(beeware-venv) $ briefcase dev --test -r

[helloworld] Activating dev environment...
...

[helloworld] Installing requirements...
...
Installing dev requirements... done

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
platform darwin -- Python 3.13.11, pytest-9.2.0, pluggy-1.7.0 -- /Users/brutus/beeware-tutorial/helloworld/.briefcase/helloworld/venv-dev.cpython-313-darwin/bin/python
cachedir: /var/folders/b_/khqk71xd45d049kxc_59ltp80000gn/T/.pytest_cache
rootdir: /Users/brutus/beeware-tutorial/helloworld
configfile: pyproject.toml
plugins: Faker-40.69.0, anyio-4.16.0
collecting ... collected 1 item

tests/test_app.py::test_first PASSED                                     [100%]

============================== 1 passed in 0.05s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Linux

```console
(beeware-venv) $ briefcase dev --test -r

[helloworld] Activating dev environment...
...

[helloworld] Installing requirements...
...
Installing dev requirements... done

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
platform linux -- Python 3.13.11, pytest-9.2.0, pluggy-1.7.0 -- /home/brutus/beeware-tutorial/helloworld/.briefcase/helloworld/venv-dev.cpython-313-x86_64-linux-gnu/bin/python
cachedir: /tmp/.pytest_cache
rootdir: /home/brutus/beeware-tutorial/helloworld
configfile: pyproject.toml
plugins: Faker-40.69.0, anyio-4.16.0
collecting ... collected 1 item

tests/test_app.py::test_first PASSED                                     [100%]

============================== 1 passed in 0.05s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Windows

```doscon
(beeware-venv) C:\...>briefcase dev --test -r

[helloworld] Activating dev environment...
...

[helloworld] Installing requirements...
...
Installing dev requirements... done

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
platform win32 -- Python 3.13.11, pytest-9.2.0, pluggy-1.7.0 -- C:\Users\brutus\beeware-tutorial\helloworld\.briefcase\helloworld\venv-dev.cp313-win_amd64\Scripts\python.exe
cachedir: C:\Users\brutus\AppData\Local\Temp\.pytest_cache
rootdir: C:\Users\brutus\beeware-tutorial\helloworld
configfile: pyproject.toml
plugins: Faker-40.69.0, anyio-4.16.0
collecting ... collected 1 item

tests/test_app.py::test_first PASSED                                     [100%]

============================== 1 passed in 0.05s ===============================

[helloworld] Test suite passed!
```

///

Success! We've just executed a single test that verifies Python math works in the way we'd expect (What a relief!).

Let's replace this placeholder test with a test to verify that our `greeting()` method behaves the way we'd expect. Replace the contents of `test_app.py` with the following:

```python
from helloworld.app import greeting


def test_name():
    """If a name is provided, the greeting includes the name"""

    assert greeting("Alice") == "Hello, Alice"


def test_empty():
    """If a name is not provided, a generic greeting is provided"""

    assert greeting("") == "Hello, stranger"
```

This defines two new tests, verifying the two behaviors we expect to see: the output when a name is provided, and the output when the name is empty.

We can now re-run the test suite. This time, we don't need to provide the `-r` option, as the test requirements have already been installed; we only need to use the `--test` option:

/// tab | macOS

```console
(beeware-venv) $ briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 2 items

tests/test_app.py::test_name PASSED                                      [ 50%]
tests/test_app.py::test_empty PASSED                                     [100%]

============================== 2 passed in 0.11s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Linux

```console
(beeware-venv) $ briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 2 items

tests/test_app.py::test_name PASSED                                      [ 50%]
tests/test_app.py::test_empty PASSED                                     [100%]

============================== 2 passed in 0.11s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Windows

```doscon
(beeware-venv) C:\...>briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 2 items

tests/test_app.py::test_name PASSED                                      [ 50%]
tests/test_app.py::test_empty PASSED                                     [100%]

============================== 2 passed in 0.11s ===============================

[helloworld] Test suite passed!
```

///

Excellent! Our `greeting()` utility method is working as expected.

## Test driven development

Now that we have a test suite, we can use it to drive the development of new features. Let's modify our app to have a special greeting for one particular user. We can start by adding a test case for the new behavior that we'd like to see to the bottom of `test_app.py`:

```python
def test_brutus():
    """If the name is Brutus, a special greeting is provided"""

    assert greeting("Brutus") == "BeeWare the IDEs of Python!"
```

Then, run the test suite with this new test:

/// tab | macOS

```console
(beeware-venv) $ briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED                                      [ 33%]
tests/test_app.py::test_empty PASSED                                     [ 66%]
tests/test_app.py::test_brutus FAILED                                    [100%]

=================================== FAILURES ===================================
_________________________________ test_brutus __________________________________

    def test_brutus():
        """If the name is Brutus, a special greeting is provided"""

>       assert greeting("Brutus") == "BeeWare the IDEs of Python!"
E       AssertionError: assert 'Hello, Brutus' == 'BeeWare the IDEs of Python!'
E
E         - BeeWare the IDEs of Python!
E         + Hello, Brutus

tests/test_app.py:19: AssertionError
=========================== short test summary info ============================
FAILED tests/test_app.py::test_brutus - AssertionError: assert 'Hello, Brutus' == 'BeeWare the IDEs of Python!'

  - BeeWare the IDEs of Python!
  + Hello, Brutus
========================= 1 failed, 2 passed in 0.15s ==========================

[helloworld] Test suite failed! (return code 1)
```

///

/// tab | Linux

```console
(beeware-venv) $ briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED                                      [ 33%]
tests/test_app.py::test_empty PASSED                                     [ 66%]
tests/test_app.py::test_brutus FAILED                                    [100%]

=================================== FAILURES ===================================
_________________________________ test_brutus __________________________________

    def test_brutus():
        """If the name is Brutus, a special greeting is provided"""

>       assert greeting("Brutus") == "BeeWare the IDEs of Python!"
E       AssertionError: assert 'Hello, Brutus' == 'BeeWare the IDEs of Python!'
E
E         - BeeWare the IDEs of Python!
E         + Hello, Brutus

tests/test_app.py:19: AssertionError
=========================== short test summary info ============================
FAILED tests/test_app.py::test_brutus - AssertionError: assert 'Hello, Brutus' == 'BeeWare the IDEs of Python!'

  - BeeWare the IDEs of Python!
  + Hello, Brutus
========================= 1 failed, 2 passed in 0.15s ==========================

[helloworld] Test suite failed! (return code 1)
```

///

/// tab | Windows

```doscon
(beeware-venv) C:\...>briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED                                      [ 33%]
tests/test_app.py::test_empty PASSED                                     [ 66%]
tests/test_app.py::test_brutus FAILED                                    [100%]

=================================== FAILURES ===================================
_________________________________ test_brutus __________________________________

    def test_brutus():
        """If the name is Brutus, a special greeting is provided"""

>       assert greeting("Brutus") == "BeeWare the IDEs of Python!"
E       AssertionError: assert 'Hello, Brutus' == 'BeeWare the IDEs of Python!'
E
E         - BeeWare the IDEs of Python!
E         + Hello, Brutus

tests/test_app.py:19: AssertionError
=========================== short test summary info ============================
FAILED tests/test_app.py::test_brutus - AssertionError: assert 'Hello, Brutus' == 'BeeWare the IDEs of Python!'

  - BeeWare the IDEs of Python!
  + Hello, Brutus
========================= 1 failed, 2 passed in 0.15s ==========================

[helloworld] Test suite failed! (return code 1)
```

///

This time, we see a test failure - and the output explains the source of the failure: the test is expecting the output "BeeWare the IDEs of Python!", but our implementation of `greeting()` is returning "Hello, Brutus". Let's modify the implementation of `greeting()` in `src/helloworld/app.py` to have the new behavior:

```python
def greeting(name):
    if name:
        if name == "Brutus":
            return "BeeWare the IDEs of Python!"
        else:
            return f"Hello, {name}"
    else:
        return "Hello, stranger"
```

If we run the tests again, we'll now see our tests pass:

/// tab | macOS

```console
(beeware-venv) $ briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED                                      [ 33%]
tests/test_app.py::test_empty PASSED                                     [ 66%]
tests/test_app.py::test_brutus PASSED                                    [100%]

============================== 3 passed in 0.15s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Linux

```console
(beeware-venv) $ briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED                                      [ 33%]
tests/test_app.py::test_empty PASSED                                     [ 66%]
tests/test_app.py::test_brutus PASSED                                    [100%]

============================== 3 passed in 0.15s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Windows

```doscon
(beeware-venv) C:\...>briefcase dev --test

[helloworld] Activating dev environment...

[helloworld] Running test suite in dev environment...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED                                      [ 33%]
tests/test_app.py::test_empty PASSED                                     [ 66%]
tests/test_app.py::test_brutus PASSED                                    [100%]

============================== 3 passed in 0.15s ===============================

[helloworld] Test suite passed!
```

///

## Runtime tests

So far, we've been running the tests in development mode. This is especially useful when you're developing new features, as you can rapidly iterate on adding tests, and adding code to make those tests pass. However, at some point, you'll want to verify that your code also runs correctly when inside the bundle app environment.

The `--test` and `-r` options can also be passed to the `run` command. If you use `briefcase run --test -r`, the same test suite will run, but it will run inside the packaged application bundle rather than your development environment:

/// tab | macOS

```console
(beeware-venv) $ briefcase run --test -r

[helloworld] Updating application code...
Installing src/helloworld... done
Installing tests... done

[helloworld] Updating requirements...
...
[helloworld] Built build/helloworld/macos/app/Hello World.app (test mode)

[helloworld] Starting test_suite...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED [ 33%]
tests/test_app.py::test_empty PASSED [ 66%]
tests/test_app.py::test_brutus PASSED [100%]

============================== 3 passed in 0.21s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Linux

```console
(beeware-venv) $ briefcase run --test -r

[helloworld] Finalizing application configuration...
Targeting ubuntu:noble (Vendor base debian)
Determining glibc version... done
Targeting glibc 2.39
Targeting Python3.12

[helloworld] Updating application code...
Installing src/helloworld... done
Installing tests... done

[helloworld] Updating requirements...
...
[helloworld] Built build/helloworld/linux/ubuntu/noble/helloworld-0.0.1/usr/bin/helloworld (test mode)

[helloworld] Starting test_suite...
===========================================================================
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED [ 33%]
tests/test_app.py::test_empty PASSED [ 66%]
tests/test_app.py::test_brutus PASSED [100%]

============================== 3 passed in 0.21s ===============================

[helloworld] Test suite passed!
```

///

/// tab | Windows

```doscon
(beeware-venv) C:\...>briefcase run --test -r

[helloworld] Updating application code...
Installing src/helloworld... done
Installing tests... done

[helloworld] Updating requirements...
...
[helloworld] Built build\helloworld\windows\app\src\Hello World.exe (test mode)

===========================================================================
Log started: 2022-12-02 10:57:34Z
PreInitializing Python runtime...
PythonHome: C:\Users\brutus\beeware-tutorial\helloworld\windows\app\Hello World\src
PYTHONPATH:
- C:\Users\brutus\beeware-tutorial\helloworld\windows\app\Hello World\src\python313.zip
- C:\Users\brutus\beeware-tutorial\helloworld\windows\app\Hello World\src
- C:\Users\brutus\beeware-tutorial\helloworld\windows\app\Hello World\src\app_packages
- C:\Users\brutus\beeware-tutorial\helloworld\windows\app\Hello World\src\app
Configure argc/argv...
Initializing Python runtime...
Running app module: tests.helloworld
---------------------------------------------------------------------------
============================= test session starts ==============================
...
collecting ... collected 3 items

tests/test_app.py::test_name PASSED [ 33%]
tests/test_app.py::test_empty PASSED [ 66%]
tests/test_app.py::test_brutus PASSED [100%]

============================== 3 passed in 0.21s ===============================

[helloworld] Test suite passed!
```

///

As with `briefcase dev --test`, the `-r` option is only needed the first time you run the test suite to ensure that the test dependencies are present. On subsequent runs, you can omit this option.

You can also use the `--test` option on mobile backends: - so `briefcase run iOS --test` and `briefcase run android --test` will both work, running the test suite on the mobile device you select.
