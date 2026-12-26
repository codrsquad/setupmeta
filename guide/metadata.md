# Auto-filled metadata

setupmeta fills in what your `setup.py` doesn't state, from files that most projects have anyway.
`python setup.py explain` shows what it found, and where.

What you state in `setup()` or in `setup.cfg` always wins.

**🐞 Known issue:** this has no future with `pyproject.toml`, where metadata is stated rather than
computed. See [what's next](future.md).

## What comes from which file

| Value | Comes from |
| --- | --- |
| `description` | The first line of your README, see [below](#description) |
| `long_description`, and its content type | `README.rst`, `README.md`, or else `README*` |
| `license` | The text of a `LICENSE*` file: MIT, Apache, GPL, MPL and BSD are recognized |
| `packages`, `package_dir` | All packages in `src/`, or else those whose name starts with your project's |
| `py_modules` | A `<name>.py` module, if there are no packages |
| `entry_points` | An `entry_points.ini` file |
| `include_package_data` | `True` if there's a `MANIFEST.in` |
| `install_requires` | `requirements.in` or `requirements.txt`, see [requirements](requirements.md) |
| `version` | Git tags, see [versions](versioning.md) |
| `author`, `url` and others | Your code, see below |

**🐞 Known issue:** a folder that has no `__init__.py` is left out of `packages`, with no warning
([issue 92](https://github.com/codrsquad/setupmeta/issues/92)). Add an empty one, or state `packages`
yourself.

When building from an sdist, the values recorded in its `PKG-INFO` are used.

## Where values come from

State simple values in your code, in one of two ways. As variables:

```python
__author__ = "Jane Doe jane@example.com"
__url__ = "https://github.com/jane"
```

Or in the first paragraph of a docstring, after its first line:

```python
"""
Greet people from the terminal

author: Jane Doe jane@example.com
url: https://github.com/jane
"""
```

This works for `version`, `versioning`, `url`, `download_url`, `bugtrack_url`, `license`, `keywords`,
`author`, `maintainer`, `contact` and `platforms`. Your code is read as text, never imported.

setupmeta looks in these files, in this order. The first value found wins:

1. `setup.py`, where `__title__` can also give the `name`
2. `<name>.py`
3. `__about__.py`, `__version__.py`, then `__init__.py`, in each top-level package, also under `src/`

## Shortcuts

- **Emails**: `Jane Doe jane@example.com` is split into `author` and `author_email`. Same for
    `maintainer` and `contact`.
- **GitHub links**: with only an owner, as in `https://github.com/jane`, the name of your project is
    added to `url`. `bugtrack_url` is then its `issues` page.
- **Relative links**: `download_url` and `bugtrack_url` can be relative to `url`.
- **Markers**: links can have `{name}` and `{version}` in them, as in `archive/v{version}.tar.gz`.

## Description

The first line of your README is used, without its `#`. If that's too short, or only the name of your
project, it's the first line of the docstring instead.

Two markers in your README change what goes in `long_description`. Each must be alone on its line:

- `.. [[end long_description]]` leaves out all that follows.
- `.. [[include <relative-path>]]` adds the contents of another file.

## Stop using setupmeta

`python setup.py explain --expand` prints a `setup.py` with all values filled in, one that doesn't need
setupmeta:

```console
$ python setup.py explain --expand
...
__version__ = "0.1.1.dev2"

setup(
    author="Jane Doe",                     # from greeter/__init__.py:4
    author_email="jane@example.com",
...
```

It's also a good start for moving to `pyproject.toml`.
