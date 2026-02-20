---
name: review-branch
description: Orchestrates a complete Spring Boot branch review workflow - creates a draft PR, performs a thorough code review using a senior backend engineer review prompt, posts line-level comments on the PR, then marks it ready. Use this skill whenever the user says "review my branch", "review this branch", "submit for review", "create a review PR", or any variation of wanting their current Spring Boot branch reviewed and commented on GitHub. Also use when someone asks to "open a PR with review comments", wants automated code review feedback on a Java/Spring Boot backend, or mentions reviewing a Spring Boot service, microservice, or backend API branch.
---

# Review Branch

Automates the full cycle of getting a Spring Boot branch reviewed on GitHub: draft PR creation, expert-level backend code analysis driven by a dedicated review prompt, inline comment posting, and marking the PR ready. This avoids premature notifications (draft PRs don't ping reviewers) while ensuring review findings land as proper GitHub review comments, not just local output.

## Prerequisites

- `gh` CLI authenticated and available
- Current directory is a git repository
- Working branch is different from the default branch
- All changes committed (the skill reviews committed code, not working tree changes)

## Workflow

### Phase A: Create Draft PR

1. **Detect the base branch** — the repo's default branch:
   ```bash
   gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
   ```

2. **Find the divergence point** for review scope:
   ```bash
   git merge-base <default-branch> HEAD
   ```

3. **Push the branch** if it hasn't been pushed yet:
   ```bash
   git push -u origin HEAD
   ```

4. **Create the draft PR**. Generate a title from the branch name or commit messages. Use a minimal body — the review comments will provide the substance:
   ```bash
   gh pr create --draft --base <default-branch> --title "<title>" --body "<body>"
   ```

5. **Capture the PR number** from the output. You'll need it for Phase C.

### Phase B: Code Review (Spring Boot Expert Prompt)

This is where the real analysis happens. The review is driven by a dedicated Spring Boot expert review prompt that ensures deep, architecture-aware analysis.

1. **Load the review prompt**: Read `references/springboot-review-prompt.md`. This prompt establishes the reviewer persona (senior backend engineer, 15+ years, architecture perspective) and provides the full review checklist covering:
   - Architecture & layering (controller/service/repository separation, DTO vs entity exposure)
   - Spring Boot specifics (bean scope, DI patterns, auto-configuration, profiles)
   - API design (REST conventions, validation, pagination, idempotency)
   - Data access & JPA/Hibernate (N+1 queries, transaction boundaries, eager fetching)
   - Security (auth, injection, secrets, CORS, mass assignment)
   - Error handling & resilience (circuit breaking, retry logic, transaction rollback)
   - Performance (thread pool, connection pool, caching, async processing)
   - Testing (test isolation, `@SpringBootTest` misuse, mock balance)
   - Observability (structured logging, health checks, metrics)
   - Configuration & deployment (migrations, graceful shutdown, container readiness)

2. **Adopt the review prompt's persona and checklist**, then gather the code:

   ```bash
   git diff --stat <merge-base>..HEAD
   git diff <merge-base>..HEAD
   ```

3. **Read changed files in full** where the diff alone isn't enough — the review prompt emphasizes understanding how code is *used*, not just what changed. For instance, if a `@Service` method is modified, read the whole service and its callers to judge architecture impact.

4. **Apply the review dimensions** from the prompt systematically. Not every dimension will have findings — skip ones that don't apply. The prompt guides severity categorization and output format.

5. **For each finding, record** (as specified by the review prompt):
   - `path`: File path relative to repo root
   - `line`: The specific line number in the file (from the new version)
   - `severity`: Critical / Important / Minor
   - `body`: What's wrong, the **production impact** (specific, not generic), and how to fix it — with a code snippet when the fix is straightforward

6. **Prepare a summary comment**: Total findings by severity, overall assessment (ready to merge / needs fixes / needs discussion), and acknowledgment of well-designed patterns the reviewer noticed.

### Phase C: Post Review Comments

Post findings as a proper GitHub pull request review with inline comments. This is the payoff — findings appear right on the relevant lines in the GitHub UI.

Read `references/posting-review.md` for the detailed gh API commands and formatting.

**Key steps:**

1. **Build the review payload** — a JSON object with an array of line-level comments and an overall review body.

2. **Post the review** via `gh api` as a single review (not individual comments). This groups all feedback into one cohesive review.

3. **Mark the PR as ready** once the review is posted:
   ```bash
   gh pr ready <pr-number>
   ```

4. **Report back** to the user with:
   - The PR URL
   - A summary of findings (X critical, Y important, Z minor)
   - Whether you recommend addressing issues before requesting human review

## Edge Cases

- **No issues found**: Post a review with an approving body ("Code looks good — no issues found") and mark ready. A clean review is still valuable signal.
- **Branch already has a PR**: Skip Phase A entirely. Detect with `gh pr list --head <branch> --json number` and use the existing PR number.
- **Uncommitted changes**: Warn the user that only committed changes will be reviewed. Don't commit on their behalf.
- **Branch is behind base**: Note this in the review summary but proceed — the review covers the branch's changes, not the merge result.

## What This Skill Does NOT Do

- It does not merge the PR
- It does not request specific reviewers (the user can do that after)
- It does not run tests (use the test-runner or CI for that)
- It does not modify code — it only comments on it
