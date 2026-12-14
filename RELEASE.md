# Release guide

This repo is set up for GitHub Releases.

## Local flow

1. Tag the release:

```sh
git tag v1.0.0
```

2. Push the branch and tag:

```sh
git push origin main
git push origin v1.0.0
```

3. Confirm that the GitHub Actions release workflow completed. A push of a `v*` tag triggers it. The workflow builds the CLI and creates the GitHub release with notes from `CHANGELOG.md`; it does not upload the binary.

## Notes

- No release assets are required for v1.0.0.
- The binary is built locally from source.
- The project is intended to be public under `chiragmehta/is-modifier-down`.
