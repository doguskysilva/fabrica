# AGENTS.md

Shared GitHub Actions workflows. See `README.md` for usage and the security rules; every change must keep them.

- This repository is public. No secrets, server names, domains or other server details. App-specific values are inputs.
- Reusable workflows live in `.github/workflows/reusable-*.yml` and call each other with `$/`.
- Pin every action to a full commit SHA with a version comment.
- A change to inputs, secrets, outputs or behaviour that breaks callers needs a new major version.
- Check with `actionlint` (and `shellcheck` installed). It does not know `$/`, so lint a copy with `$/` rewritten to `./`, as `ci.yml` does.
