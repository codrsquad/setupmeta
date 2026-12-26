# Pick a version strategy

The version of a commit that has a tag is that tag: `v0.1.0` gives `0.1.0`. A strategy decides what it
is for all the other commits. State it in your `setup.py`:

```python
setup(
    name="greeter",
    versioning="dev",
    setup_requires="setupmeta",
)
```

## Which one?

| You publish... | Use | 2 commits after `v0.1.0` |
| --- | --- | --- |
| When you tag a release, and now and then in between | `post` | `0.1.0.post2` |
| When you tag a release, all the rest is a preview of the next one | `dev` | `0.1.1.dev2` |
| Every commit | `distance` | `0.1.2` |

- **`post`**: a commit after a release is an update of that release.
- **`dev`**: a commit after a release is a preview of the next one, assumed to be a patch. pip only
    installs those when asked to, with `pip install --pre`.
- **`distance`**: the last number is the count of commits since the last tag. So tag only versions that
    end with `.0`. You can bump `major` and `minor`, the rest goes up by itself.

Two more add the id of the commit:

- **`devcommit`**: like `dev`, with the commit when it's not the tagged one: `0.1.1.dev2+gab0ca91`.
- **`build-id`**: like `distance`, always with a build number and the commit. The number is the value of
    the first environment variable whose name ends with `BUILD_ID`, or `local` without one. For example
    `0.1.2+h12.gab0ca91` on a CI server, and `0.1.2+hlocal.gab0ca91` on your machine.

**🐞 Known issue:** a mistyped strategy isn't reported. `versioning="distnace"` gives you the version
`distnace`. Check with `python setup.py version` after a change.

## All cases

| State of the checkout | `post` | `dev` | `distance` |
| --- | --- | --- | --- |
| No commit yet | `0.0.0` | `0.0.0` | `0.0.0` |
| 1 commit, no tag yet | `0.0.0.post1` | `0.0.1.dev1` | `0.0.1` |
| Same, with a pending change | `0.0.0.post1+dirty` | `0.0.1.dev1+dirty` | `0.0.1+dirty` |
| Exactly on tag `v0.1.0` | `0.1.0` | `0.1.0` | `0.1.0` |
| Same, with a pending change | `0.1.0+dirty` | `0.1.1.dev0+dirty` | `0.1.0+dirty` |
| 2 commits after the tag | `0.1.0.post2` | `0.1.1.dev2` | `0.1.2` |

A pending change is one to a file that git tracks. New files don't count until you `git add` them. If a
CI server gives you a `+dirty` version, `python setup.py check` lists the files that changed.

## Which tags count

Version tags start with a `v`, and have a dot: `v*.*`. Others are ignored, so you can use them for
something else. To follow only some of them, see [`version_tag`](reference.md#full-control).

## Read it from your code

Ask Python for the version of your installed project, by the `name` in your `setup.py`:

```python
from importlib.metadata import version

__version__ = version("greeter")
```

This also works elsewhere, such as in the `conf.py` of Sphinx: `release = version("greeter")`. It's the
version from when the project was installed. With an editable install (`pip install -e .`), install it
again to refresh it.

## Something else

You can [write your own format](reference.md#version-formats), for example
`{major}.{minor}.{patch}{post}+{commitid}`.
