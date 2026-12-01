---
name: git-workflows
description: >
  Conventional Commits workflow for any git repository. Trunk-based
  development with short-lived branches, rebase merge into the default branch,
  split commits for review, commit-driven release notes, SemVer tags, and
  assembled tag notes from git log. Use when the user asks to commit,
  write a commit message, split changes into commits, rebase a branch, open or
  update a merge request or pull request, prepare an MR or PR title,
  description, or test plan, tag a release, bump a version, or write a release
  note or changelog. Also use when staging or committing git changes in the
  current project.
---

# Git workflows

This skill covers [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) on a trunk-based workflow. Short-lived feature branches merge into the default branch through a merge request or pull request.

Use rebase merge. Branch commits land on the default branch as-is. History stays linear.

Resolve the default branch from the remote (`git symbolic-ref refs/remotes/origin/HEAD`), project docs, or recent requests on the host. Many repos use `main` or `master`.

**Only commit, tag, or push when the user explicitly asks.** Never commit or tag proactively.

**Never open or update a merge request or pull request without the host draft flag.** Never mark a request ready unless the user explicitly asks. Read [Merge requests](references/merge-requests.md).

## Read the reference the task needs

| Task | Read |
|---|---|
| Commit, split, amend | [Commits](references/commits.md) |
| Branch, rebase, open or update MR or PR | [Merge requests](references/merge-requests.md) |
| MR or tag release note, test plan | [Releases](references/releases.md) |
| Tag, version bump, push tag | [Tags](references/tags.md) |

Read only the reference the task needs.

## End-to-end checklist

```
Task progress:
- [ ] Commits done? → follow commits.md
- [ ] Opening or updating an MR or PR? → merge-requests.md, then releases.md for the description
- [ ] Draft flag on push? → GitLab: `-o merge_request.draft`. GitHub: `--draft`. Every create and update push
- [ ] User approved? → execute push from merge-requests.md
- [ ] Tagging a release? → releases.md (generate note from git log) → tags.md (create and push tag)
```

## Safety

- Never update git config.
- Never run destructive git commands (`push --force`, `reset --hard`) unless the user explicitly requests them.
- Never skip hooks (`--no-verify`) unless the user explicitly requests it.
- Never force-push to the default branch. Warn if requested.
- Never force-push tags. Never retag a published release unless the user explicitly asks.
- Never rewrite a commit already merged into the default branch.
- Never commit files that likely contain secrets (`.env`, credentials). Before staging, scan the diff for a value that looks like a key, token, or password. Scan even when the file has an ordinary name. If you find one, stop. Tell the user the file and line. Wait for confirmation before staging.

## When to ask the user

- Ask before every `git add`, `git commit`, push, amend, force push, MR or PR create, tag create, or tag push.
- Ask if the branch is the default branch, already merged, or poorly named.
- Ask if a rebase has conflicts.
- Ask before you start an interactive rebase or split an existing commit, and before the force push that follows it.
- Ask before tag delete or tag move.
