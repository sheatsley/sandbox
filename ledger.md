# Ledger

## TODO

- 1.5 Check that GitHub records a prmerge'd PR as merged and the cloud
  session that opened it auto-archives (this PR is the test, using the
  prmerge that pushes the signed squash commit to the PR branch first).
  PR #5 ran the old prmerge from a shell that had it loaded, so it
  closed instead of merging; retested in a fresh shell.
- 1.7 Test a Claude push to main against the new guards.

## In progress

- Guard main: signature check Action (this PR), plus cloud setup
  script and local deny rules (outside this repo).

## Done

- 1.3/1.4 A cloud thread opened PR #1, which added and updated this
  ledger; merged with prmerge.
- 1.1 Cloud session on the Default environment loads
  /root/.claude/CLAUDE.md.
- 1.8 Cloud deny rules: none until the setup script writes
  settings.json; patterns tested in a cloud session.

## Decisions

- prmerge pushes its signed squash commit to the PR branch, then to
  main, so GitHub shows the PR as merged rather than closed. Closed
  PRs left their cloud sessions open.

- Main only holds squash commits signed by Ryan; Claude works on
  feature branches and opens PRs.
- Branch protection can't tell cloud Claude from Ryan (same login,
  Verified SSH signatures), so a push Action flags any commit on main
  not signed with Ryan's GPG key (8385C54F…7BCD8705) and opens an
  issue.
