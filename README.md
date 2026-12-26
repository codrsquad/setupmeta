# setupmeta

[![Version on PyPI](https://img.shields.io/pypi/v/setupmeta.svg)](https://pypi.org/project/setupmeta/)
[![Tested with GitHub Actions](https://github.com/codrsquad/setupmeta/actions/workflows/tests.yml/badge.svg)](https://github.com/codrsquad/setupmeta/actions)
[![Test coverage](https://coveralls.io/repos/github/codrsquad/setupmeta/badge.svg?branch=main)](https://coveralls.io/github/codrsquad/setupmeta?branch=main)
[![Python versions tested](https://img.shields.io/pypi/pyversions/setupmeta.svg)](https://pypi.org/project/setupmeta/)
[![Version on conda-forge](https://img.shields.io/conda/vn/conda-forge/setupmeta)](https://anaconda.org/conda-forge/setupmeta)

**Get your version from git tags, and keep your `setup.py` short.** setupmeta is a setuptools plugin
that computes your project's version, bumps it for you, and fills in the rest of your `setup.py` from
the files you already have.

This can be your whole `setup.py`:

```python
from setuptools import setup

setup(
    name="greeter",
    versioning="dev",
    setup_requires="setupmeta",
)
```

## Try it

With git and [uv](https://docs.astral.sh/uv/) installed, add the `versioning` and `setup_requires` lines
to a project that has a `setup.py`. Then ask what setupmeta fills in:

```console
$ uvx --with setuptools --with setupmeta python -W ignore setup.py explain
          author: (auto-adjust          ) Jane Doe
              \_: (greeter/__init__.py:4) Jane Doe jane@example.com
     description: (greeter/__init__.py:2) Greet people from the terminal
install_requires: (requirements.txt     ) ["click", "requests==2.31.0", "retry>=0.9"]
         license: (auto-fill            ) MIT
        packages: (auto-fill            ) ["greeter"]
         version: (git                  ) 0.1.1.dev2
...
```

Each line shows a value, and the file it came from. Here the version says that there were 2 commits
since the tag `v0.1.0`. What you state yourself in `setup()` or `setup.cfg` always wins.

## More to try

| To… | Read |
| --- | --- |
| Set up a project | [Get started](https://codrsquad.github.io/setupmeta/start/) |
| Publish at each release, or at each commit | [Pick a version strategy](https://codrsquad.github.io/setupmeta/versioning/) |
| Tag the next version | [Bump the version](https://codrsquad.github.io/setupmeta/bump/) |
| Stop repeating yourself in `setup.py` | [Auto-filled metadata](https://codrsquad.github.io/setupmeta/metadata/) |
| Get `install_requires` from `requirements.txt` | [Requirements](https://codrsquad.github.io/setupmeta/requirements/) |
| Look up a command, a format or a variable | [Reference](https://codrsquad.github.io/setupmeta/reference/) |

## Using `pyproject.toml`?

**🐞 Known issue:** setupmeta only works with a `setup.py`, which setuptools is moving away from.
Existing projects keep working. How to get the same versions with `pyproject.toml` isn't decided yet,
see
[what's next for setupmeta](https://codrsquad.github.io/setupmeta/future/).

[Examples](https://github.com/codrsquad/setupmeta/tree/main/examples) ·
[Changelog](https://github.com/codrsquad/setupmeta/blob/main/CHANGELOG.md) ·
[Contributing](https://github.com/codrsquad/setupmeta/blob/main/docs/contributing.md)
