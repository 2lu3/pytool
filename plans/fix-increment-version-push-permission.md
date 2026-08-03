# fix: Increment Version workflow 403 on push

## Issue
https://github.com/2lu3/pytool/issues/2

## Problem
`increment_version` job commits a version bump then `git push` fails:

```
Permission to 2lu3/pytool.git denied to github-actions[bot].
HTTP 403
```

Repo default workflow permissions are `read`. The workflow never requests write access for `GITHUB_TOKEN`.

## Approach
1. Add `permissions: contents: write` on the `increment_version` job.
2. Remove the manual `git remote set-url` with embedded token; rely on `actions/checkout@v4` persisted credentials once write permission is granted.
3. Keep Discord notify and version bump steps unchanged.

## Out of scope
- Changing repository-wide Actions permission defaults
- Replacing `GITHUB_TOKEN` with a PAT
