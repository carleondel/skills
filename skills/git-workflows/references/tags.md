# Tags

Create annotated release tags on the default branch. SemVer **without** a leading `v` (`1.4.0`, not `v1.4.0`).

For release notes, read [Releases](releases.md). For commit types in the range, read [Commits](commits.md).

## SemVer bump

Compare commits since `LAST_TAG`:

| Change | Bump |
|---|---|
| Any `!` | MAJOR |
| Any `feat` | MINOR |
| Only `fix`, `docs`, `refactor`, `chore`, `ci`, `test`, `perf`, `build` | PATCH |

No prior tag: ask for starting version (`0.1.0` or `1.0.0`). Pre-release suffixes only when the user asks.

## Rules

- Annotated tags only (`git tag -a`). Tag on the default branch at the release commit (usually `HEAD` after merge).
- Message: `Release X.Y.Z` title line plus the note from [Releases](releases.md). Use the same section labels and link rules as MR or PR.
- Set the tagger date to the release commit date so the host lists tags in release order. Use `GIT_COMMITTER_DATE` from `git log -1 --format=%cI COMMIT`.
- Push separately: `git push origin TAG_NAME`. Never force-push tags unless the user explicitly asks.
- Never move or delete a remote tag unless the user explicitly asks. Wrong tag: cut the next patch instead.

Optional host release pages are separate from annotated tags. GitLab names this page Deploy > Releases. This skill covers tags only. If the user asks for a host release object, it must point at the same tag and reuse the same note.

## Workflow

Never create or push a tag without user approval at each step.

0. Confirm default branch and release commit (`HEAD`).
1. `git describe --tags --abbrev=0` for last tag. No tag: ask starting version.
2. Generate note from [Releases](releases.md) (`git log LAST_TAG..HEAD --no-merges`).
3. Propose `NEXT_TAG`, SemVer rationale, and full note. Wait for approval.
4. Create and push:

```bash
COMMIT=HEAD
GIT_COMMITTER_DATE="$(git log -1 --format=%cI "$COMMIT")" \
  git tag -a 1.4.0 "$COMMIT" -m "$(cat <<'EOF'
Release 1.4.0

**Features**:
- …
EOF
)"
git push origin 1.4.0
```
