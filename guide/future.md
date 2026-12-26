# What's next for setupmeta

setupmeta is a plugin for `setup.py`, and Python projects are moving to `pyproject.toml`. This page says
what that means for you.

## If you use it today

Your project keeps working. setupmeta still supports `setup.py`, and is still tested with it, on all
Python versions from 3.10.

**🐞 Known issue:** setuptools has deprecated `setup_requires`, which is how you turn setupmeta on. For
now, that's only a warning when you run `python setup.py` yourself. Builds with `uv build`,
`python -m build` or `pip` don't show it.

## With `pyproject.toml`

setupmeta doesn't support projects that only have a `pyproject.toml`. What happens to each part of it:

- **Versions from git tags** are still needed there. The [`distance`](versioning.md) strategy in
    particular lets you publish every commit, without having to tag each one. How to offer that with
    `pyproject.toml` isn't decided yet: in setupmeta, or with another tool.
- **Filling in metadata** will go. In a `pyproject.toml`, you state it once, and there's nothing left to
    guess.
- **The `setup.py` commands** (`explain`, `version`, `check`) stay for a while, and will go with
    `setup.py`.

Is there something you'd miss? Tell us in an [issue](https://github.com/codrsquad/setupmeta/issues).
