# Get started

You need git 1.8.4 or later, and a project with a `setup.py`. setupmeta runs on Python 3.10 or later.

## Turn it on

Add two lines to your `setup.py`:

```python
from setuptools import setup

setup(
    name="greeter",
    versioning="dev",  # Get the version from git tags
    setup_requires="setupmeta",  # Turn setupmeta on
)
```

`versioning` is optional: without it, setupmeta fills in the metadata, but leaves the version to you.

## See what it does

With [uv](https://docs.astral.sh/uv/), there's nothing to install:

```console
$ uvx --with setuptools --with setupmeta python -W ignore setup.py version
running version
0.1.1.dev2
```

Without uv, install both in your virtual environment. Recent versions of Python don't come with
setuptools.

```sh
pip install setuptools setupmeta
python -W ignore setup.py version
```

The rest of this guide shortens these commands to `python setup.py ...`.

`python setup.py explain` shows all values, with the file each one came from. Remove from your
`setup.py` what it finds by itself, and run it again to check.

**🐞 Known issue:** without `-W ignore`, each command starts with a long warning about
`fetch_build_eggs` being deprecated. It's about `setup_requires`, which is how projects turn setupmeta
on, see [what's next](future.md). `-W ignore` hides setupmeta's own warnings too: leave it out if a
version isn't what you expect.

## Tag your first version

Without any tag, versions start from `0.0.0`. Give your project a first one:

```sh
git tag -a v0.1.0 -m "Version 0.1.0"
git push origin v0.1.0
```

From then on, [setupmeta can do it for you](bump.md).

## Build it

Nothing changes there. `uv build`, `python -m build` and `pip install .` all see the `setup_requires`
line, and get setupmeta by themselves.

On a CI server, make sure that git tags are available. GitHub's `actions/checkout` fetches only the last
commit by default, without its earlier tags, and the version then starts from `0.0.0`:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
```

Next, [pick a version strategy](versioning.md), or see
[what else can be filled in](metadata.md).
