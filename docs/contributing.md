# Contributing

Runtime code must stay stdlib-only (plus setuptools), and keep working on the oldest Python we
support (`python_requires` in [setup.py](../setup.py)). Since projects pull setupmeta in at build
time, a bug breaks other people's builds: test coverage is kept at 100%.

`tox -e venv` creates `.venv/`. The tox envs are defined in [tox.ini](../tox.ini). The default envlist
tests only the oldest and newest Python, and `coverage` combines both runs: that's the cheap way to get
full coverage locally, CI covers the versions in between.

`tox -e docs` checks all markdown, `tox -e reformat` fixes most of what it finds, and formats the code.

A new subpackage must be added to `packages` in [setup.py](../setup.py), and a new data file to
`package_data`. Nothing checks that: the tests run on the checkout, so they pass without it.

## The guide

`guide/` is for users. `.github/workflows/guide.yml` publishes it from `main`, not at each release:
mention what isn't released yet as such.

- `tox -e guide` builds it, and fails on a broken link. `tox -e guide -- serve` previews it.
- `tox -e links` checks all links, also those to the web, and from the README to the guide.
- A page that's not in the `nav` of [zensical.toml](../zensical.toml) isn't reported.

The README is also the project's page on PyPI: its links must be absolute.

## Known issues

Something wrong that isn't fixed yet is marked with a 🐞, where one would need to know about it: in the
guide if users are affected, in these docs or in the code if it helps to fix it. `rg 🐞` finds them all.
Remove the marker with the fix.

## Scenario snapshots

`tests/test_scenarios.py` replays every folder with a `setup.py` under `tests/scenarios/`
(edge cases) and `examples/` (vanilla projects), and compares the output to its `expected.txt`.
Replay mechanics are in `tests/scenarios.py`:

- every scenario runs the commands in `SCENARIO_COMMANDS`;
- without a `.commands` file, it runs in place with a fake `SCM_DESCRIBE` version;
- with one, it runs in a fresh clone of a temp bare origin, tagged `v1.2.3`, and runs the extra
  commands listed there too; lines starting with `:` are preparation commands, run before the
  initial commit.

After an intentional behavior change, `tox -e refreshscenarios` regenerates the snapshots:
review the `expected.txt` diffs, they are the user-visible output. Snapshot churn you didn't
intend is a bug to fix, not a snapshot to accept.

## Releasing

Record user-visible changes in the top section of [CHANGELOG.md](../CHANGELOG.md) as you go.
Pushing a `v*` tag triggers `.github/workflows/release.yml`, which runs the tests and publishes
to PyPI. setupmeta versions itself, so the tag normally comes from
`python setup.py version --bump <part> --commit --push`.
