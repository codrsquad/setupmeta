# Requirements

If your `setup.py` has no `install_requires`, it comes from `requirements.in`, or else from
`requirements.txt`.

## Pins are removed

A `requirements.txt` often pins exact versions. A library shouldn't impose those
[on the projects that use it](https://packaging.python.org/discussions/install-requires-vs-requirements/),
so `click==8.1.7` becomes `click`. Only plain `==` pins change: `click>=7.0` stays as it is.

Nothing changes in `requirements.in`, it's used as is.

## Keep a pin, or leave a line out

Say so in a comment, at the end of a line, or alone on its line to cover all lines below it:

| Comment | What happens |
| --- | --- |
| `# abstract` | `name==version` becomes `name`, as without a comment |
| `# pinned` | The line is kept as it is |
| `# indirect` | The line is left out |

For example:

```text
click==8.1.7
requests==2.31.0  # pinned
retry>=0.9

# indirect
urllib3==2.2.1
```

See what that gives:

```console
$ python setup.py explain --dependencies
    # This reflects only auto-fill, doesn't look at explicit settings from your setup.py
    install_requires=[
        "click",             # from requirements.txt:1, abstracted by default
        "requests==2.31.0",  # from requirements.txt:2, 'pinned' stated on line
        "retry>=0.9",        # from requirements.txt:3
    ],
```

## Use other files

- `-r other.txt` in a requirements file adds what's in the other one.
- `install_requires="@path/to/reqs.txt"` takes the file you name.
- `extras_require` can do the same: `extras_require={"test": "@tests/requirements.txt"}`.
