# Commits

This page shows how to write commit messages and split changes. It covers the commit approval workflow.

MR titles use the same subject format. For release-note bullets, read [Releases](releases.md).

## Commit message format

```
<type>[optional scope][optional !]: <description>

[optional body — why, not what]
```

- **Types:** `feat`, `fix`, `docs`, `refactor`, `chore`, `ci`, `test`, `perf`, `build`, `revert`.
- **Scope:** Pick the most relevant noun: business domain, component, top-level directory, or tooling area.
- **Scope conventions:** Read project docs or recent commits. Use scope when it helps. Omit scope when it adds no clarity.
- **Breaking changes:** Append `!` before the colon (`feat(api)!: …`). Add a `Breaking Changes: <description>` footer when the change needs a longer explanation.
- **Description:** Use imperative mood. Use lowercase. Never add a trailing period.
- **Release bullets:** The subject description feeds MR and tag release notes. Read [Releases](releases.md) for rewrite and consolidation rules.
- **Body:** Required when the change is non-trivial. Explain why, not what. The body is never a release bullet.
- **Language:** English.

Write one logical change per commit. Clean subjects keep MR and tag notes readable.

## Splitting commits

Default rules when you propose a split:

1. One logical unit per commit (one feature, one fix, one doc update).
2. Keep paired artifacts for the same unit in one commit. Examples include a model and its schema file, or config and template the project treats as one change.
3. Never mix unrelated areas or domains in one commit.

## Ask every time

Never stage or commit without explicit user approval at each step.

1. **Inspect.** Run `git status`, `git diff`, and `git log` (recent messages).
2. **Propose a split plan.** List each commit with subject line and files. Wait for the user to confirm or adjust the plan.
3. **For each commit,** show the exact subject, optional body, and files to stage. Wait for approval before `git add`.
4. **Commit.** Stage only approved files. Commit with a HEREDOC message. Run `git status` after the commit.
5. **Hooks.** If a pre-commit hook modifies files, fix the issue and create a **new** commit. Amend only when the user asks to amend.

If the split is obvious and the user already specified it, still show the plan. If the user has not confirmed, wait before the first `git add`.

## Amending

Amend only when all of these hold:

- The user explicitly asks to amend.
- The commit is the most recent one on the branch.
- The commit is not already pushed, or the user accepts the force push an open MR requires. Read the force-push rule in the git-workflows skill Safety section.

## Examples

### Data platform changes

```
feat(staging): add dim_customer model

Expose conformed customer master data for downstream marts.
```

```
fix(terraform): correct module variable default

The previous default pointed at the wrong environment bucket.
```

```
feat(api)!: rename response field product_id

Align the API with the project glossary. Clients must update field names.
```

### Tooling and config

```
fix(terraform): skip resources when schedule is absent

A manifest without a schedule never creates a scheduled job resource.
```

```
feat(mart): add incremental load for fct_orders

Reduce full-refresh cost on large order history.
```

```
chore(ci): add pre-commit hook for yaml formatting
```

```
docs: document deployment auth prerequisites in README
```

### Split plan

When the user asks to commit changes to two models and a README update:

```
Proposed commits:

1. feat(staging): add dim_customer model
   - data/staging/dim_customer.sql
   - data/staging/dim_customer.yml

2. feat(mart): add dim_product model
   - data/mart/dim_product.sql
   - data/mart/dim_product.yml

3. docs: document new models in README
   - README.md

Confirm or adjust before commit 1 is staged.
```
