# refineid-java

Dormant Java repository.

## Rules

- **Worktrees & gates:** never edit the main checkout or put worktrees
  under `/tmp`; use `../wt/refineid-java-<topic>` on `<topic>`. Never
  `--no-verify` or weaken checks.
- **Security & hygiene floors:** PIN1, PIN2, PUK, and CAN never travel
  over any network and are never logged or formatted (including
  candidate lengths). Never put credentials, personal data, device IDs,
  private paths, or private repo names in commits, PRs, issues, logs,
  screenshots, or fixtures. No embargo policy except unfixed exploit
  detail (tell the owner privately).
- **Issues with judgment:** only the front agent (or single agent)
  writes to the issue tracker; filing is a judgment call, not a reflex
  (search open issues first; discuss ambiguous findings with the owner,
  or file clear out-of-scope defects directly).
- **No backwards compatibility:** delete replaced code/APIs/scripts and
  update callers in the same change. Comments describe present behavior
  only.
- **Commits & integration:** small focused commits once checks pass,
  push, open a PR, squash-merge into `main` once checks and required
  review pass, then sync `main` and remove the worktree/branch.

## Review

Self-review directly verifiable routine maintenance (include
`Self-reviewed:` in the squash body). Use focused review for bounded
questions, and deep review (one strong reviewer from a distinct training
organization via [.agents/skills/deep-code-review/SKILL.md](.agents/skills/deep-code-review/SKILL.md))
for semantic changes to credentials, trust, crypto, signing, security
boundaries, release integrity, or agent authority.
