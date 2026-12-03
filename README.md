# Renovate SHA-256 GitHub `platformCommit` reproduction

Minimal reproduction for Renovate PR `<https://github.com/renovatebot/renovate/pull/48600>`.

## Setup

- GitHub repository initialized with SHA-256 object hashes (`git init --object-format=sha256`).
- Minimal `renovate.json` and `package.json` with a single outdated dependency (`lodash@4.17.20`).
- Run Renovate against this repository with `platformCommit: "enabled"` (the default on the Mend-hosted GitHub App).

## Current behavior

Renovate detects the outdated `lodash` dependency and creates a local commit, but fails to push the branch via GitHub's REST API, logging:

```text
Platform-native commit: no changed files between commits
```

No branch or PR is created because `treeShaRegex` and `diffTreeLineRegex` in `lib/util/git/index.ts` only match 40-character SHA-1 hashes.

## Expected behavior

Renovate parses the 64-character SHA-256 tree and `diff-tree` hashes, creates the platform-native commit via GitHub's Git Data API, and opens the update PR for `lodash`.
