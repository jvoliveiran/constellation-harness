---
status: in-progress
type: feature
source: user
date-created: 14-12-2026
last-edit: 14-12-2026
---
# Init: `--invisible` keeps the harness out of git

`/constellation:init` gets an optional `--invisible` argument. In this mode
git versions nothing that the harness writes in the target project.

**Decision**: the ignore entry goes into `.git/info/exclude`, not into
`.gitignore`. `.gitignore` is a tracked file, so a line in it is a versioned
trace of the harness.

**Scope**:
1. `commands/init.md`: parse `--invisible`. Write `/.constellation/` to the
   exclude file before the scaffold. Skip the CI offer and the scaffold
   commit. Write `statusLine` to `.claude/settings.local.json`. Refuse the
   mode when git already tracks files under `.constellation/`.
2. `templates/config.json`: new key `"invisible": false`. Init sets `true`.
3. `templates/sync-artifacts.sh`: exit 0 with no commit when
   `git check-ignore -q .constellation` succeeds.
4. Orchestrator and `git-commit` skills: state the inverted artifact rule.
   Never `git add -f` a `.constellation` path.
5. `scripts/selftest.sh`: fixture 8b for the no-commit exit. The config
   coherence check includes `invisible`.
6. README and CHANGELOG.

**Not changed**: `guard-git.sh` and `session-start.sh`. Both read
`git status --porcelain -- .constellation`, which prints nothing for an
excluded directory.

**Acceptance**:
- After `init --invisible`, `git status --porcelain` prints the same lines
  as before init.
- `sync-artifacts.sh` exits 0 and creates no commit in an invisible project.
- A project that tracks `.constellation/` behaves as before.

**Known limits**: no shared artifacts for teammates. A fresh clone, a new
worktree, or `git clean -fdx` does not have `.constellation/`. Branch names
and the PR gate summary comment still show on GitHub.
