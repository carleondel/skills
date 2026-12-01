# Merge requests

Open and update merge requests or pull requests after branch validation and rebase. Generate the description from [Releases](releases.md). Push only when the user asks.

> **Important:** Two different "draft" meanings appear in this workflow. **Draft status** is a host flag on the MR or PR. It stays on until the user asks to mark the request ready. **Draft description** is the proposed title, body, and test plan you show the user before push. Never push without draft status. Never mark ready without user approval.

## Host paths

| Host | Tool | Draft status flag |
|---|---|---|
| GitLab | Git push options over SSH | `-o merge_request.draft` on **every** create and update push |
| GitHub | `gh` CLI | `--draft` on create. Run `gh pr ready` only when the user asks |
| Other | Host web UI or CLI | Start as draft when the host supports it |

Use the project setup doc for SSH, auth, and CLI prerequisites.

For GitLab push options, read [GitLab push options](#gitlab-push-options) below.

## Branches

**Never commit or push directly to the default branch.** All work happens on a short-lived feature branch. If the current branch is the default branch, create a feature branch before you touch any files:

```bash
git checkout -b BRANCH_NAME
```

Branch naming has no strict convention. Pick a short, sensible name.

Push the feature branch only when the user asks.

## Branch validation

Before you open or update a request, run these checks. If any check fails, stop.

1. **Check merge status.** Run `git fetch origin`, then `git branch --merged origin/DEFAULT_BRANCH`.
2. **Stop if already merged.** If the current branch appears in that output, stop. Ask the user: "This branch is already merged into the default branch. Do you want to create a new branch from the current HEAD instead?"
3. **Handle the answer.** If the user says yes, propose a sensible name derived from the diff, run `git checkout -b NEW_BRANCH_NAME`, then continue the rebase flow. If the user says no, abort.
4. **Relevant name.** The branch name must be descriptive and specific. Names like `fix`, `update`, `patch`, `test`, `wip`, or a bare ticket number are too vague. If the name looks irrelevant, suggest a better one. Wait for the user to confirm before you continue.

Before you open or update a request, rebase onto the latest default branch:

```bash
git fetch origin
git rebase origin/DEFAULT_BRANCH
```

## Title

Use a Conventional Commits subject line. If the branch has several commits, use the main `feat` or `fix` subject. If several features land, pick the most significant.

Target branch: the repo default branch (for example `main` or `master`).

## Draft status

**Draft status is mandatory on every host.** Every request starts as a draft and stays a draft until the user explicitly asks to mark it ready for review.

- **GitLab:** Pass `-o merge_request.draft` on every push that creates or updates the MR. This includes force pushes after amend or rebase. A push without this option can clear draft status.
- **GitHub:** Pass `--draft` to `gh pr create`. Never run `gh pr ready` unless the user asks.

After every GitLab push, confirm the MR still shows **Draft** on the host. If it does not, push again with `-o merge_request.draft` only.

## Labels

Add labels only when the project defines them.

1. Read label conventions from project docs (`AGENTS.md`, `CONTRIBUTING.md`, README) or from labels on recent requests.
2. Propose labels that match the diff: commit scopes, top-level directories touched, or labels the project already uses for similar changes.
3. Skip labels when the project has none, or when nothing in the diff maps clearly.

On GitLab, repeat `-o merge_request.label="..."` once per label. On GitHub, pass `--label` to `gh pr create`. No assignees or reviewers unless the user asks.

## Ask every time

After all commits on the branch are done, propose opening a request. Never create it without user approval.

0. **Branch validation.** Run the checks above. Resolve any issue with the user.
1. **Draft description.** Generate the description from branch commits with [Releases](releases.md). Add the test plan. Pre-verify test items and tick them in the proposal. Wait for approval.
2. **Rebase.** `git fetch origin` then `git rebase origin/DEFAULT_BRANCH`. If conflicts occur, stop and ask the user.
3. **Push with draft status.** Push the branch after rebase. Always pass the host draft flag from the table above. If a force push is required (`--force-with-lease`), explain why and wait for approval. Never force-push without `-o merge_request.draft` on GitLab.
4. **Create or update.** On GitLab, the same push command creates the MR on first push and updates the open MR on later pushes.
5. **Verify draft status.** Confirm the MR or PR still shows Draft on the host. Return the request URL from the push output or host CLI.

Marking the request ready, the merge itself, and branch cleanup happen on the host and are out of scope.

## GitHub pull requests

Build the body from [Releases](releases.md). Use a HEREDOC or `--body-file` for multiline text.

```bash
gh pr create \
  --draft \
  --base DEFAULT_BRANCH \
  --title "feat(mart): add customer and product dimensions" \
  --body-file /tmp/pr-body.md
```

To update an open PR after new commits, push the branch. Use `gh pr edit` when title or body must change.

## GitLab push options

Build the description as one single-quoted string with `\n` escapes. See [Releases](releases.md) for the description content.

Replace `DEFAULT_BRANCH` with the repo default branch. **Always** pass `-o merge_request.draft` on create and update pushes.

### Create MR

```bash
git push -u origin HEAD \
  -o merge_request.create \
  -o merge_request.target=DEFAULT_BRANCH \
  -o merge_request.draft \
  -o merge_request.title="feat(mart): add customer and product dimensions" \
  -o merge_request.description='**Features**:\n- Add conformed customer dimension model\n- Add product dimension model\n\n**Docs**:\n- Document new models in the README\n\n**Test plan**:\n- [x] Definition files parse without errors\n- [ ] Run the project validate or build command from repo docs'
```

### Update MR (including force push after amend)

```bash
git push --force-with-lease origin HEAD \
  -o merge_request.draft \
  -o merge_request.title="feat(mart): add customer and product dimensions" \
  -o merge_request.description='**Features**:\n- …\n\n**Test plan**:\n- [x] …'
```

To restore draft status without new commits:

```bash
git push origin HEAD -o merge_request.draft
```

Add `-o merge_request.label="..."` for each label when the project defines them.
