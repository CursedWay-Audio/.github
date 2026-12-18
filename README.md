# .github

Organisation-wide defaults for [CursedWay-Audio](https://github.com/CursedWay-Audio).

| Path | Purpose |
| --- | --- |
| `profile/README.md` | The organisation profile page |
| `CONTRIBUTING.md`, `SECURITY.md` | Default community files for repositories without their own |
| `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/` | Default pull request and issue templates |
| `workflow-templates/` | Starter workflows offered in every repository of the organisation (`CI passed`, `code-review`) |

## Shared CI

The shared pieces are not copied here. Repositories use
[ansromanov/ci-workflows](https://github.com/ansromanov/ci-workflows) directly, pinned to a commit
SHA (currently `b73c2da14f45d9f8aa6fb18c5ef54699f60da262`, v1.0.1):

- `check-needs`: the aggregate `CI passed` job.
- `code-review`: the `code-review` gate.
- `.github/workflows/dependabot-automerge.yml`: auto-merge for Dependabot pull requests.

Branch rules on the default branch of every repository: pull request required, squash only,
required checks `CI passed` and `code-review`, linear history, no deletion and no force push.
Dependabot's `github-actions` ecosystem bumps the pinned SHA.

This repository follows the same rules, so a change here goes through a pull request.
