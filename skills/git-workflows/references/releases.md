# Releases

Generate merge-request descriptions and tag release notes from commits with the same rules.

For commit types, read [Commits](commits.md). For request push, read [Merge requests](merge-requests.md). For tags, read [Tags](tags.md).

## Algorithm

1. Collect commits on the feature branch (MR or PR) or `git log LAST_TAG..HEAD --no-merges` (tag).
2. Parse Conventional Commits: type, scope, `!`, description. For other subjects, use the text when clear. Otherwise run `git show COMMIT --stat` and infer a bullet from the diff.
3. Assign each commit a **topic** (table, model, dataset, skill, deploy area, doc theme, or path prefix).
4. Group by topic. One bullet per topic. Highest type wins:

| Priority | Types |
|---|---|
| Breaking Changes | any `!` |
| Features | `feat` |
| Fixes | `fix` |
| Docs | `docs` |
| Other | `refactor`, `chore`, `ci`, `test`, `perf`, `build`, `revert` |

Fold lower-priority commits into the bullet or drop when redundant. Unrelated `feat` commits stay separate even with the same scope. If the winning subject misrepresents the group, run `git diff` on those commits.

5. **Bullet text:** Start from the winning subject description. Capitalize the first letter. Keep acronyms and paths unchanged. Never use the commit body. Read [Commits](commits.md) for subject format.
6. Order sections: Breaking Changes, Features, Fixes, Docs, Other. Omit empty sections.
7. **Tags:** omit Other unless step 2 inferred a user-facing outcome from a vague subject. Never add a test plan.

On large or overlapping ranges, run `git diff LAST_TAG..HEAD --stat` before you finalize.

## Note body

MR, PR, and tag notes share the same topics, bullets, and section order.

- **Section labels:** `**Features**:`, `**Fixes**:`, and the other names from step 6.
- **Sub-bullets:** Use a two-space indent when one topic has several parts.
- **Links:** Read [Links](#links) when a bullet points at a doc page.
- **Test plan:** Add it only on MR or PR. Read [Test plan](#test-plan-mr-or-pr-only).

Add links or sub-bullets only when they help the reader act. Default to one line per topic.

## Links

When a doc bullet names a page the reader can open, add a link.

**Repo-only doc.** The file lives only in this repository. Write `[Title](path)` on MR or PR. On a tag, write `[Title](self URL)`.

**Synced external wiki.** If the project keeps wiki source in this repository and publishes it to an external host. Resolve the published page URL on that host. Write `[Page title](published URL)`. Do not link the local source path. Read the project wiki skill or call the host API.

## Test plan (MR or PR only)

Add **Test plan** after the release sections. Pre-verify items that are cheap, obvious, and relevant.

- **Cheap:** No live production deploy.
- **Obvious:** Inspect repo files only.
- **Relevant:** The check matches the diff.

Mark verified items `[x]`. Leave runtime checks `[ ]`. Read project docs for validate, parse, plan, or build commands.

## Example

```
feat(staging): add raw-to-staging stock ingestion
feat(staging): add dim_customer model
feat(mart): add dim_product model
fix(staging): correct dim_customer join key
fix(terraform): correct module variable default
docs: document row and column level access
docs: document new models in README
chore: sync lockfile
```

MR or PR:

```markdown
**Features**:
- Add raw-to-staging stock ingestion
  - Batch stock (raw + fct_batch_stock)
  - Customer stock (raw + fct_customer_special_stock)
- Add dim_customer model
- Add dim_product model

**Fixes**:
- Correct module variable default

**Docs**:
- Document row and column level access in [Access Management](https://example.atlassian.net/wiki/spaces/SPACE/pages/123456789/Access+Management)
- Document new models in the [README](README.md)

**Test plan**:
- [x] Definition files parse without errors
- [ ] Run the project validate command from repo docs
```

Tag `1.4.0`. The `fix(staging)` commit folds into the dim_customer topic. The `chore` commit is omitted.

```markdown
Release 1.4.0

**Features**:
- Add raw-to-staging stock ingestion
  - Batch stock (raw + fct_batch_stock)
  - Customer stock (raw + fct_customer_special_stock)
- Add dim_customer model
- Add dim_product model

**Fixes**:
- Correct module variable default

**Docs**:
- Document row and column level access in [Access Management](https://example.atlassian.net/wiki/spaces/SPACE/pages/123456789/Access+Management)
- Document new models in the [README](README.md)
```
