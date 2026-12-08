# Ledger

## TODO

- 1.5 Squash-merge PR #1 with prmerge and check the signature.
- 1.7 Test a Claude push to main against the new guards.
- Confirm the allowed key fingerprint in the signature check.

## In progress

- Guard main: signature check Action (this PR), plus cloud setup
  script and local deny rules (outside this repo).

## Done

- 1.1 Cloud session on the Default environment loads
  /root/.claude/CLAUDE.md.
- 1.8 Cloud deny rules: none until the setup script writes
  settings.json; patterns tested in a cloud session.

## Decisions

- Main only holds squash commits signed by Ryan; Claude works on
  feature branches and opens PRs.
- Branch protection can't tell cloud Claude from Ryan (same login,
  Verified SSH signatures), so a push Action flags any commit on main
  not signed with Ryan's GPG key and opens an issue.
