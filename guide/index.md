<div class="sm-hero" markdown>

# Your version comes from git tags

<p class="sm-tagline">setupmeta is a setuptools plugin that computes your project's version, bumps it for
you, and fills in the rest of your <code>setup.py</code> from the files you already have.</p>

[Get started](start.md){ .md-button .md-button--primary }
[Reference](reference.md){ .md-button }

</div>

This is the whole `setup.py` of a small project:

```python
from setuptools import setup

setup(
    name="greeter",
    versioning="dev",
    setup_requires="setupmeta",
)
```

Ask what it amounts to:

```console
$ python setup.py explain
                       author: (auto-adjust          ) Jane Doe
                           \_: (greeter/__init__.py:4) Jane Doe jane@example.com
                 author_email: (auto-adjust          ) jane@example.com
                 bugtrack_url: (auto-fill            ) https://github.com/jane/greeter/issues
                  description: (greeter/__init__.py:2) Greet people from the terminal
             install_requires: (requirements.txt     ) ["click", "requests==2.31.0", "retry>=0.9"]
                      license: (auto-fill            ) MIT
             long_description: (README.md            ) # greeter Greet people from the terminal.
long_description_content_type: (README.md            ) text/markdown
                         name: (explicit             ) greeter
                     packages: (auto-fill            ) ["greeter"]
               setup_requires: (explicit             ) ["setupmeta"]
                          url: (auto-fill            ) https://github.com/jane/greeter
                           \_: (greeter/__init__.py:5) https://github.com/jane
                      version: (git                  ) 0.1.1.dev2
                   versioning: (explicit             ) dev
```

- `version` comes from git: 2 commits after the tag `v0.1.0`.
- `author` and `description` come from the docstring of `greeter/__init__.py`, at the lines shown.
- A line that starts with `\_` is another place where the value above it was seen.
- `explicit` is what `setup.py` states itself. That always wins.

Ready to release? This tags the current commit `v0.2.0`, and pushes the tag:

```sh
python setup.py version --bump minor --commit --push
```

!!! note "Only for projects that have a `setup.py`"

    setupmeta doesn't support projects that only have a `pyproject.toml`, see
    [what's next](future.md).

## What it can do

<div class="grid cards sm-cards" markdown>

-   :material-tag-outline:{ .lg .middle } **Compute the version**

    ---

    Choose what versions look like between two releases.

    [:octicons-arrow-right-24: Pick a version strategy](versioning.md)

-   :material-arrow-up-bold-outline:{ .lg .middle } **Tag a release**

    ---

    See what a bump would do, then create the tag and push it.

    [:octicons-arrow-right-24: Bump the version](bump.md)

-   :material-file-document-edit-outline:{ .lg .middle } **Fill in the metadata**

    ---

    Take the description, author, license and packages from your files.

    [:octicons-arrow-right-24: Auto-filled metadata](metadata.md)

-   :material-format-list-checks:{ .lg .middle } **Reuse your requirements**

    ---

    Get `install_requires` from `requirements.txt`, without its pins.

    [:octicons-arrow-right-24: Requirements](requirements.md)

</div>
