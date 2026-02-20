# Posting Review Comments via GitHub API

## Overview

GitHub's pull request review API lets you post a batch of line-level comments as a single review. This is better than posting individual comments because:
- It groups feedback into one notification, not N
- It shows as a cohesive "review" in the PR timeline
- You can include an overall summary alongside the inline comments

## Building the Review Payload

Construct a JSON file with this structure:

```json
{
  "event": "COMMENT",
  "body": "## Code Review Summary\n\n**3 issues found**: 1 critical, 1 important, 1 minor\n\n...",
  "comments": [
    {
      "path": "src/auth/login.ts",
      "line": 42,
      "side": "RIGHT",
      "body": "**Critical**: SQL injection vulnerability...\n\n```suggestion\nconst user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);\n```"
    }
  ]
}
```

### Field Reference

| Field | Description |
|-------|-------------|
| `event` | Use `"COMMENT"` — posts feedback without approving or requesting changes. The skill provides observations, not a blocking verdict. |
| `body` | The top-level review summary. Appears as the review's main comment. |
| `comments[].path` | File path relative to repo root (must match what's in the diff). |
| `comments[].line` | Line number in the **new version** of the file. This is the line number you see when reading the file on the branch, not a diff position. |
| `comments[].side` | Always `"RIGHT"` — we're commenting on the new (changed) version. |
| `comments[].body` | The comment body. Supports full GitHub markdown including code suggestions. |

### Important: Line Must Be in the Diff

GitHub only accepts comments on lines that appear in the diff. If you want to comment on line 42 of a file, that line must be part of a changed hunk. If it's not in the diff, either:
- Comment on the nearest line that IS in the diff and reference the actual line
- Include it in the top-level summary body instead

To check which lines are in the diff, you can parse `git diff` output for the `@@` hunk headers.

## Posting the Review

Save the payload to a temporary file and use `gh api`:

```bash
# Write payload to temp file (avoids shell escaping issues with JSON)
cat > /tmp/review-payload.json << 'PAYLOAD'
{ ... your JSON ... }
PAYLOAD

# Post the review
gh api \
  repos/{owner}/{repo}/pulls/{pr_number}/reviews \
  --method POST \
  --input /tmp/review-payload.json

# Clean up
rm /tmp/review-payload.json
```

### Getting owner/repo

```bash
# Extract from gh
gh repo view --json nameWithOwner --jq '.nameWithOwner'
# Returns "owner/repo"
```

## Formatting Comments

### Severity Prefixes

Start each comment body with a bold severity tag for visual scanning:

```
**Critical**: This query is vulnerable to SQL injection because...
**Important**: The error from `fetchUser()` is silently swallowed here...
**Minor**: Consider renaming `data` to `userProfile` for clarity...
```

### Code Suggestions

GitHub supports inline code suggestions that the PR author can accept with one click:

````markdown
**Important**: This allocates a new array on every render. Move it outside the component or wrap in `useMemo`.

```suggestion
const OPTIONS = ['draft', 'published', 'archived'] as const;
```
````

Use suggestions when the fix is clear and concise. Skip them when the fix requires broader restructuring.

### Multi-line Comments

To comment on a range of lines (e.g., a whole function), use `start_line` and `start_side`:

```json
{
  "path": "src/utils.ts",
  "line": 50,
  "side": "RIGHT",
  "start_line": 42,
  "start_side": "RIGHT",
  "body": "**Important**: This entire function duplicates the logic in `helpers/format.ts:formatDate()`..."
}
```

## Error Handling

### Common Failures

| Error | Cause | Fix |
|-------|-------|-----|
| `422 Validation Failed` | Line not in diff, or path doesn't match | Verify the line is in a changed hunk; check path matches diff exactly |
| `404 Not Found` | Wrong PR number or repo | Double-check with `gh pr view <number>` |
| `403 Forbidden` | Token lacks permissions | User needs `repo` scope on their gh token |

### Fallback Strategy

If posting line-level comments fails (e.g., line mapping issues), fall back gracefully:

1. Try posting the review with just the summary body (no inline comments)
2. If that also fails, print the review to the terminal so the user still gets the feedback
3. Report what went wrong so the user can fix permissions or try again
