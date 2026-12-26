# Where setupmeta is going

`setup.py` is on its way out, and most of what setupmeta does goes with it. The version for users is in
the [guide](../guide/future.md).

## What's left without `setup.py`

- **Auto-fill: nothing.** Metadata in `pyproject.toml` is static, there's nothing to fill in.
- **The commands `explain`, `version` and `check`: they go with `setup.py`.** setuptools deprecated
  running it, and `setup_requires`, which activates setupmeta.
- **Versioning: still needed.** That's the strategies, and maybe the bumps.

## Not decided yet

Versions from git tags have to work with `pyproject.toml` too. Either setupmeta learns to do that, or
projects move to another tool, such as [setuptools-scm](https://github.com/pypa/setuptools-scm). That
takes a closer look at how the two differ, so neither the docs nor the code should assume an answer.

What another tool must have is an equivalent of `distance`. With continuous deployment, every commit
gets published, so each one needs its own release version. Without `distance`, each one would need a
tag.

Whatever the answer, `setup.py` keeps working for a while, for those who use it. The tests stay, to
check that it does, with some modernizing.

## Compared so far

With setuptools-scm 10.3.4, 2 commits after `v0.2.0`:

| setupmeta | Version | setuptools-scm |
| --- | --- | --- |
| `distance` | `0.2.2` | No equivalent found |
| `dev` | `0.2.1.dev2` | `guess-next-dev` |
| `post` | `0.2.0.post2` | `post-release` |

- With `local_scheme = "dirty-tag"`, it adds the same `+dirty`.
- Not tried: its calendar and `semver-pep440` schemes, those that read `towncrier` fragments, and
  writing a scheme of our own. [Issue 93](https://github.com/codrsquad/setupmeta/issues/93) has the idea
  of contributing one.
- Still to look at: bumps with their checks, custom formats, and `build-id`.
