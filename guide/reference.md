# Reference

**🐞 Known issue:** all of these commands need a `setup.py`, and will go away with it. See
[what's next](future.md).

## Commands

Run them as `python setup.py <command>`. Add `--help` for all options, including those of setuptools.

| Command | What it does |
| --- | --- |
| `explain` | Show all values, and where each one came from |
| `explain --recommend` | Also show what else you could specify |
| `explain --dependencies` | Show [how requirements were filled in](requirements.md) |
| `explain --expand` | Print the same `setup.py`, [without setupmeta](metadata.md#stop-using-setupmeta) |
| `version` | Show the current version |
| `version --show-next minor` | Show what a bump would give |
| `version --bump minor` | Show what [a bump](bump.md) would do |
| `version --bump minor --commit --push` | Bump: create the tag, and push it |
| `check` | The `check` of setuptools, with a count of changed requirements, and pending changes |

## Version formats

`versioning` can be the name of a [strategy](versioning.md), or a format:

```text
branch(<branches>):<main>+<local>
```

For example `branch(main,release):{major}.{minor}.{patch}{post}+{commitid}{dirty}`. `branch(...):` lists
the branches where a bump is allowed, it's optional. These are replaced:

| Marker | Value |
| --- | --- |
| `{major}`, `{minor}`, `{patch}` | The parts of the last version tag |
| `{distance}` | Number of commits since that tag |
| `{post}` | `.post2` for 2 commits after the tag, or nothing |
| `{dev}` | `.dev2` for 2 commits after the tag, or nothing. Adds 1 to the number before it |
| `{commitid}` | `gab0ca91`, the current commit |
| `{devcommit}` | `.gab0ca91`, or nothing if exactly on the tag |
| `{dirty}` | `.dirty` if there are pending changes |
| `{$FOO}`, `{$FOO:default}` | Value of the environment variable `FOO`. Without it, the default, or `None` |
| `{$*FOO}`, `{$FOO*}`, `{$*FOO*}` | Same, for the first variable, by name, that ends with, starts with or contains `FOO` |

With pending changes, `{dev}` and `{devcommit}` also show up on the tag itself.

[PEP 440](https://peps.python.org/pep-0440/) allows little more than numbers in the main part. So
`{commitid}`, `{devcommit}`, `{dirty}` and environment variables are moved to the local part, after the
`+`, if they're not there.

To add only the local part of a strategy to another one, use `post+build-id` or `dev+devcommit`.

## Full control

`versioning` can also be a `dict`:

```python
setup(
    name="greeter",
    versioning={
        "main": "distance",
        "extra": "{commitid}{dirty}",
        "branches": ["main", "release"],
        "version_tag": "v*.*",
    },
    setup_requires="setupmeta",
)
```

| Key | Value |
| --- | --- |
| `main` | A strategy, a format, or a function that gets a `setupmeta.scm.Version`. `--bump` needs one of the first two |
| `extra` | The local part: a format, or a function |
| `branches` | Where a bump is allowed: a list, or names separated by commas. `main,master` by default |
| `version_tag` | Which git tags to look at, as a glob. `v*.*` by default |

## Environment variables

| Variable | What it does |
| --- | --- |
| `SCM_DESCRIBE` | Use this instead of asking git, for builds that have no checkout: `v1.2.0-3-g1234567` |
| `SETUPMETA_GIT_DESCRIBE_COMMAND` | Another command than the one below, without the leading `git` |
| `SETUPMETA_DEBUG` | Set it to `1` to see what setupmeta does, step by step |

This is what setupmeta runs to get the version:

```sh
git describe --dirty --tags --long --first-parent --match 'v*.*'
```

## `setup.py` in a subfolder

If your `setup.py` isn't at the top of the git checkout, setupmeta writes the version next to it, in a
`.setupmeta.version` file. That's for builds that copy the folder elsewhere, away from git. Add the file
to your `.gitignore`.
