# How to make a new Tikibase release

In a branch:

- update [CHANGELOG.md](CHANGELOG.md) and commit to `main`
- replace all occurrences of `0.6.3` with the new version and commit to `main`

Tag the new version in the codebase:

```text
git checkout main && git sync --all && git tag v0.6.3 && git push --tags
```

6. publish the release
