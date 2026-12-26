# setupmeta internals

For maintainers. See the [README](../README.md) for a first run, the [guide](../guide/index.md) for
usage, and the [changelog](../CHANGELOG.md) for release history.

setupmeta is a setuptools plugin, activated by `setup_requires="setupmeta"` in a project's `setup.py`.
Before adding to it, read [where it's going](./future.md): most of it goes away with `setup.py`.

## Follow a command

What happens on `python setup.py version`, in a project that uses setupmeta:

1. setuptools calls `finalize_dist()` in `setupmeta/hook.py`, one of our
   [entry points](./setuptools-integration.md). It attaches a `SetupMeta` object to the distribution,
   and takes over its `parse_command_line()`.
2. setuptools reads `setup.cfg`, then calls that `parse_command_line()`, which runs
   `SetupMeta.finalize()` in `setupmeta/model.py`. It gathers [values](./autofill.md) in order: those
   stated explicitly, those from `PKG-INFO`, then those found in the project's modules.
3. Still in there, `Versioning.auto_fill_version()` gets the [version](./versioning.md): `project_scm()`
   picks where to read it from, `Git.get_version()` turns the output of `git describe` into a `Version`,
   and `Strategy.rendered()` turns that into text.
4. `MetaDefs.fill_dist()` hands all values to setuptools, which continues as if `setup.py` had stated
   them.
5. setuptools runs our `VersionCommand`, in `setupmeta/commands.py`. It prints the version, or calls
   `Versioning.bump()`.

A build (`uv build`, `pip install`) goes through steps 1 to 4 too, then runs commands of setuptools.

## Where changes belong

Each file only imports from those below it:

```text
hook.py                   what setuptools calls
  └─ model.py             finding values, and which one wins
       ├─ content.py      reading README files
       ├─ license.py      recognizing a license
       └─ versioning.py   strategies, version formats, bumps
            └─ scm.py     git, and versions as read from it
commands.py               explain, version, check
  └─ __init__.py          requirements, setuptools fields (MetaDefs), running programs
```

All of them import `__init__.py`. `commands.py` gets to the rest through the `SetupMeta` object.

## Decisions

- **Only projects that ask for it are affected.** setupmeta can be installed next to a project that
  doesn't use it. Without `setupmeta` in its `setup_requires`, nothing changes.
- **What's explicit wins.** A value from `setup()` or `setup.cfg` is never replaced.
- **Modules are read, never imported.** Importing one could need dependencies that aren't there yet when
  building.
- **A bump is a dry run by default**, `--commit` and `--push` have to be asked for.
- **Only `v*.*` tags are version tags**, unless a project configures `version_tag`.
- **Nothing new for `setup.py`.** It has to keep working as it does, see [future](./future.md).

## Pages

- [setuptools integration](./setuptools-integration.md): how and when setuptools hands us control.
- [Auto-fill](./autofill.md): how values are found, ranked, and reported by `explain`.
- [Versioning](./versioning.md): strategies, where versions are read from, and the bump flow.
- [Bootstrap](./bootstrap.md): why our own `setup.py` looks the way it does.
- [Contributing](./contributing.md): tests, scenario snapshots, the guide, known issues, releasing.
- [Known gaps](./known-gaps.md): what's missing, and planned removals.
- [Future](./future.md): what goes away with `setup.py`, and what isn't decided yet.
