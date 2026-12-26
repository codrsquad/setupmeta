# Bump the version

A version is a git tag, so bumping it means adding the next one.

## See what's next

These two change nothing:

```console
$ python setup.py version
0.1.1.dev2

$ python setup.py version --show-next minor
0.2.0
```

## Try a bump, then do it

Without `--commit`, a bump only shows what it would do:

```console
$ python setup.py version --bump minor
Not committing bump, use --commit to commit
Not pushing bump, use --push to push
Would run: git fetch --all
Would run: git tag -a v0.2.0 -m "Version 0.2.0"
```

Use `major`, `minor` or `patch`. With `--commit`, the tag is created on your machine. Add `--push` to
push it, which is what triggers a release in many projects. It pushes all your local tags:

```console
$ python setup.py version --bump minor --commit --push
Running: git fetch --all
Running: git tag -a v0.2.0 -m "Version 0.2.0"
Running: git push --tags origin
```

## When it refuses

- You're on another branch than `main` or `master`. To allow others, see
    [version formats](reference.md#version-formats).
- You have pending changes, and used `--commit`.
- The remote has tags that you don't have: run `git fetch --tags`.
- Your branch is behind its remote: run `git pull`. Without `--commit` this can be missed, as nothing is
    fetched.
- The strategy computes that part itself: `distance` can't bump `patch`.

## If your code states the version

You don't need to state a `__version__` in your code, you can
[read it from there](versioning.md#read-it-from-your-code). If one is stated, in a file that
[setupmeta reads](metadata.md#where-values-come-from), it's kept in line with the tags:

- You get a warning when it's not the same as the last tag.
- A bump changes it, commits that as "Version 0.2.0", then tags that commit. The commit skips your git
    hooks. With `--push`, it's pushed too.

**🐞 Known issue:** if your branch is behind its remote, that commit is made before the bump is refused.
Run `git pull` before a bump to avoid it. If it already happened, `git reset --keep HEAD~1` removes the
commit.
