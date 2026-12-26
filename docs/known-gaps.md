# Known gaps

What's missing, or to be removed. Bugs are marked [where they matter](./contributing.md#known-issues),
`rg 🐞` lists them.

- **🐞 Known issue: setupmeta needs a `setup.py`.** It's activated by `setup_requires`, which setuptools
  deprecated, and has no support for `pyproject.toml`. See [future](./future.md).
- **🐞 Known issue: `versioning` isn't validated.** A mistyped strategy is a valid format, made only of
  text: `versioning="distnace"` gives the version `distnace`. `register_keyword()` has a TODO for it.
- **Only git is supported.** Another SCM would be a new `Scm` subclass in `setupmeta/scm.py`,
  picked up by `project_scm()` in `setupmeta/versioning.py`.
- **`pinned.txt`** is still read for `install_requires`, as a legacy fallback to phase out.
- **`setupmeta.model.get_pip()`** is dead code kept for external callers that import it.
