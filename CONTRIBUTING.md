# Contributing

Thanks for helping. These rules apply to every CursedWay-Audio repository unless the
repository's own `CONTRIBUTING.md` or `AGENTS.md` says otherwise.

## Workflow

1. **Start with an issue.** Describe what is wrong or needed and why, with evidence (a command,
   a log, a file). For a small fix, a pull request alone is fine.
2. **Branch from the default branch.** Never push to it directly; it is protected.
3. **Test first.** A behaviour change comes with a test that fails before the change and passes
   after it. Keep decisions in pure functions; put network and disk access behind an interface
   that tests can fake.
4. **Keep pull requests small**, one task each, with a Conventional Commits title
   (`feat:`, `fix:`, `docs:`, `ci:`, `chore:` ...). Write `Closes #N` in the body.
5. **Review your own change** before asking others, fix what you find, and let CI finish.
6. Pull requests are **squash-merged**, and the branch is deleted after the merge. History stays
   linear: no merge commits, no force pushes to the default branch.

Do not change version numbers or the changelog by hand in a feature pull request; releases are
cut by the release automation.

## Required checks

A pull request merges when both required checks are green:

- **`CI passed`**: one aggregate job that succeeds only when every needed job succeeded.
  A skipped job counts as a failure unless the workflow lists it as allowed to be skipped.
- **`code-review`**: green when a comment by a repository owner, member or collaborator names the
  current head commit (the shared action ignores other commenters):

  ```
  <!-- code-review: done --> head <full 40-character SHA>: findings fixed
  ```

  A new push moves the head and resets the check.

Both come from the shared pieces in
[ansromanov/ci-workflows](https://github.com/ansromanov/ci-workflows), pinned to a commit SHA
(plugin repositories call them through `cwa-shared`). Pin every GitHub Action to a full commit SHA.

## Security

Never commit secrets, tokens or personal data. To report a vulnerability, follow
[SECURITY.md](SECURITY.md) and do not open a public issue.

## Licences

By contributing you agree that your contribution is licensed under the licence of the
repository you contribute to.
