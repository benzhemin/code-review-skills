# OpenCode Skills: A Comprehensive Learning Guide

## Table of Contents
1. [Introduction](#introduction)
2. [What Are Skills?](#what-are-skills)
3. [Understanding the Skill System](#understanding-the-skill-system)
4. [Creating Your First Skill](#creating-your-first-skill)
5. [Building Code-Review-Automation Skill](#building-code-review-automation-skill)
6. [Skill Structure & Best Practices](#skill-structure--best-practices)
7. [Practical Implementation](#practical-implementation)
8. [Testing & Validation](#testing--validation)
9. [Advanced Configuration](#advanced-configuration)
10. [Troubleshooting](#troubleshooting)

---

## Introduction

This guide teaches you how to create **OpenCode Skills** from the ground up. Skills are reusable instructions that agents can load on-demand to handle specialized tasks. Think of them as plugins that extend OpenCode's capabilities without modifying core code.

**Who should read this guide?**
- Developers learning to extend OpenCode functionality
- Teams building repeatable automation workflows
- Anyone wanting to standardize processes across their organization

**What you'll learn:**
- Core concepts of OpenCode skills
- How to create and structure skills
- A complete code-review-automation example
- Integration with scripts and documentation
- Permission management and best practices

---

## What Are Skills?

### Definition
A **Skill** is a reusable set of instructions defined in a `SKILL.md` file that tells OpenCode agents how to handle specific tasks. Skills are:

- **On-demand**: Loaded only when an agent requests them
- **Scoped**: Limited to a specific domain or workflow
- **Reusable**: Can be shared across projects and team members
- **Discoverable**: Automatically found by OpenCode in standard locations

### Real-World Analogy
If OpenCode is a junior developer, skills are like reference guides or playbooks:
- Instead of asking the same questions repeatedly, the junior developer reads the relevant skill
- The skill provides structured instructions for handling a specific type of task
- This ensures consistency and efficiency across different agents and conversations

### Key Benefits
1. **Consistency**: Teams follow the same processes
2. **Efficiency**: Reduce repeated explanations to agents
3. **Knowledge Sharing**: Document institutional knowledge
4. **Scalability**: Easily deploy to new agents and projects
5. **Maintainability**: Update once, reflect everywhere

---

## Understanding the Skill System

### How Skills Are Discovered

OpenCode searches for skills in these locations (in priority order):

```
Project-level locations (from highest to lowest priority):
├── .opencode/skills/<name>/SKILL.md
├── .claude/skills/<name>/SKILL.md
└── .agents/skills/<name>/SKILL.md

Global locations (available everywhere):
├── ~/.config/opencode/skills/<name>/SKILL.md
├── ~/.claude/skills/<name>/SKILL.md
└── ~/.agents/skills/<name>/SKILL.md
```

**Discovery Behavior:**
- OpenCode walks up from your current working directory until it reaches the git worktree
- It loads ALL matching `skills/*/SKILL.md` files along the path
- Global definitions are always available
- **Closest definition wins**: A project-level skill overrides a global one with the same name

### The Skill Tool

The `skill` tool is how agents access skills:

```javascript
skill({ name: "git-release" })
```

When you call the skill tool:
1. OpenCode searches for `SKILL.md` matching the name
2. Checks permissions (allow/deny/ask)
3. Loads the full content if permitted
4. The agent reads and uses the instructions

### Skill Lifecycle

```
[Skill Created] 
      ↓
[Placed in correct directory]
      ↓
[OpenCode discovers it during agent startup]
      ↓
[Agent can list available skills]
      ↓
[Agent calls skill({ name: "..." }) when needed]
      ↓
[Skill content loaded and used]
```

---

## Creating Your First Skill

### Step 1: Understanding Skill Names

Skill names must follow these rules:

```
✓ VALID:
  - code-review
  - code-review-automation
  - testing-framework-typescript
  - api-v2-deployment

✗ INVALID:
  - CodeReview (uppercase)
  - code_review (underscore)
  - code--review (consecutive hyphens)
  - -code-review (starts with hyphen)
  - code-review- (ends with hyphen)

Regex pattern:
^[a-z0-9]+(-[a-z0-9]+)*$
```

**Naming Guidelines:**
- Use hyphens to separate words
- Start with the domain/system (e.g., "github-", "deploy-")
- Be specific but concise (1-64 characters)
- Examples: `github-pr-review`, `docker-deployment`, `db-migration`

### Step 2: Create the Directory Structure

```bash
# For project-level skills:
mkdir -p .opencode/skills/code-review-automation

# For global skills:
mkdir -p ~/.config/opencode/skills/code-review-automation
```

### Step 3: Write the SKILL.md File

Every skill requires a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: code-review-automation
description: Automate code review process with structured checks and feedback
license: MIT
compatibility: opencode
metadata:
  audience: developers
  workflow: pull-requests
  tags: review, automation, quality
---

## What I Do
Your skill description goes here...

## When to Use Me
Guidelines for when to load this skill...

## How to Use Me
Step-by-step instructions...
```

**Frontmatter Fields:**

| Field | Required | Length | Type | Purpose |
|-------|----------|--------|------|---------|
| `name` | ✓ | 1-64 chars | string | Unique skill identifier (matches directory name) |
| `description` | ✓ | 1-1024 chars | string | What the skill does (shown in skill list) |
| `license` | ✗ | unlimited | string | License type (MIT, Apache-2.0, etc.) |
| `compatibility` | ✗ | unlimited | string | Specify "opencode" for OpenCode compatibility |
| `metadata` | ✗ | unlimited | object | Custom key-value pairs for organization |

**Important Notes:**
- `name` must match the directory name
- `description` should be specific enough for agents to choose correctly
- Unknown frontmatter fields are ignored
- The file MUST be named `SKILL.md` in all caps

---

## Building Code-Review-Automation Skill

Let's build a complete, production-ready code-review-automation skill. This example will show you best practices in action.

### Project Structure

```
project-root/
├── .opencode/
│   ├── skills/
│   │   └── code-review-automation/
│   │       ├── SKILL.md
│   │       ├── scripts/
│   │       │   ├── analyze-changes.js
│   │       │   ├── check-tests.js
│   │       │   └── check-documentation.js
│   │       └── checklists/
│   │           ├── performance.md
│   │           ├── security.md
│   │           └── best-practices.md
│   └── agents/
│       └── code-reviewer/
│           └── CODE_REVIEWER.md
├── AGENTS.md
├── opencode.json
└── package.json
```

### Step 1: Create the Skill Definition

Create `.opencode/skills/code-review-automation/SKILL.md`:

```markdown
---
name: code-review-automation
description: Comprehensive code review process with automated checks, structured checklists, and actionable feedback
license: MIT
compatibility: opencode
metadata:
  audience: all-developers
  workflow: pull-requests
  category: quality-assurance
  version: "1.0"
---

## What I Do

I provide a **structured framework for automating code reviews** on pull requests. I help ensure:

- ✅ Code quality standards are met
- ✅ Security vulnerabilities are identified
- ✅ Performance implications are assessed
- ✅ Tests are comprehensive and passing
- ✅ Documentation is complete and accurate
- ✅ Best practices are followed

I combine **automated checks** with **human judgment**, guiding reviewers through:
1. Automated analysis of code changes
2. Structured review checklists
3. Actionable feedback templates
4. Documentation references

## When to Use Me

Load this skill when you need to:
- Review pull requests comprehensively
- Ensure consistent review standards across your team
- Provide structured feedback on code changes
- Identify potential issues before merge
- Maintain code quality metrics
- Onboard new reviewers with a standardized process

**Do NOT use me if:**
- You're just merging without review
- You need permission-based access control (use your VCS instead)
- Reviewing documentation or configuration only

## How to Use Me

### 1. Load Me When Starting a Review

When you begin reviewing a PR, load this skill:

```
I'm reviewing a new pull request. Can you load the code-review-automation skill to help me?
```

Or let me help you start the process:

```
We have a new PR ready for review. Let's follow the code-review-automation process.
```

### 2. Follow the Three-Phase Review Process

#### Phase 1: Automated Analysis (What I check automatically)
- **Repo structure**: Is code in the right location?
- **Code changes**: What files changed? How many lines?
- **Tests**: Are tests included? Do they pass?
- **Documentation**: Is the README or docs updated?
- **Dependencies**: Are new packages added?

Run the automated checks:
```bash
# From project root
node .opencode/skills/code-review-automation/scripts/analyze-changes.js <PR_NUMBER>
node .opencode/skills/code-review-automation/scripts/check-tests.js <PR_NUMBER>
node .opencode/skills/code-review-automation/scripts/check-documentation.js <PR_NUMBER>
```

#### Phase 2: Structured Checklist Review (Human review with guidance)

Review against our checklists:

**Performance Checklist** (.opencode/skills/code-review-automation/checklists/performance.md)
- [ ] No N+1 queries or obvious performance issues
- [ ] Large loops don't have unnecessary operations
- [ ] Caching is used appropriately
- [ ] Bundle size impact is considered

**Security Checklist** (.opencode/skills/code-review-automation/checklists/security.md)
- [ ] No hardcoded secrets or credentials
- [ ] Input validation is performed
- [ ] SQL injection risks are mitigated
- [ ] Authentication/authorization checks are present

**Best Practices Checklist** (.opencode/skills/code-review-automation/checklists/best-practices.md)
- [ ] Code follows project style guide
- [ ] Functions have single responsibility
- [ ] Naming is clear and descriptive
- [ ] Error handling is appropriate

#### Phase 3: Provide Structured Feedback

Use this template for feedback:

```markdown
## Review Summary

**Status**: ✅ Approved / 🔄 Request Changes / 💭 Comment

**Overall Assessment**: [Your summary]

### Automated Analysis Results
[Include results from scripts]

### Critical Issues
- [ ] Issue 1 (MUST FIX)
- [ ] Issue 2 (MUST FIX)

### Suggestions
- [ ] Suggestion 1 (nice to have)
- [ ] Suggestion 2 (nice to have)

### Questions
- [ ] Question 1
- [ ] Question 2

### Approved For
- ✅ Code Quality
- ✅ Test Coverage
- ✅ Documentation
- ⚠️ Security (needs clarification)
```

### 3. Reference Supporting Documents

The following documents are available in my folder:

**scripts/** - Automation scripts:
- `analyze-changes.js`: Analyzes PR code changes
- `check-tests.js`: Validates test coverage
- `check-documentation.js`: Verifies docs are updated

**checklists/** - Review checklists:
- `performance.md`: Performance review criteria
- `security.md`: Security review criteria
- `best-practices.md`: Code quality standards

## Example Workflow

**Scenario**: You're asked to review a PR that adds a new API endpoint

1. **Load this skill**
   ```
   I need to review a new API endpoint PR. Help me with the code-review-automation skill.
   ```

2. **Run automated analysis**
   ```
   Run the analysis scripts on PR #456
   ```

3. **Follow the checklist**
   - Did the automated check pass?
   - Does security checklist pass?
   - Are performance implications acceptable?
   - Is documentation complete?

4. **Provide feedback**
   ```
   Use the feedback template above to provide structured comments
   ```

5. **Make decision**
   - Approve if all checklist items pass
   - Request changes if critical issues found
   - Comment if asking questions

## Key Principles

1. **Automate what can be automated**: Let scripts handle repetitive checks
2. **Structure human review**: Use checklists to guide reviewers
3. **Be consistent**: Same criteria for all PRs and reviewers
4. **Provide actionable feedback**: Tell developers exactly what to fix
5. **Document decisions**: Keep records of why certain choices were made

## Common Questions

**Q: Can this replace manual code review?**
A: No. This skill structures and enhances manual review but cannot replace human judgment.

**Q: How do I customize this for my team?**
A: Edit the checklists/ folder files to match your standards. See the project's AGENTS.md for override instructions.

**Q: What if the automated checks fail?**
A: Review the failure reason and either fix the code or update the check if it's incorrect.

**Q: Can multiple people use this simultaneously?**
A: Yes! This skill is designed for team use. Each reviewer follows the same process.

## Related Resources

- Project Code Standards: See CODING_STANDARDS.md
- Git Workflow: See GIT_WORKFLOW.md
- Testing Guide: See TESTING_GUIDE.md
- Security Policy: See SECURITY.md

---

*Last updated: February 2026*
*Maintained by: Engineering Team*
```

### Step 2: Create Support Scripts

Create `.opencode/skills/code-review-automation/scripts/analyze-changes.js`:

```javascript
#!/usr/bin/env node

/**
 * Analyze Code Changes
 * 
 * This script analyzes PR changes to provide automated insights:
 * - Changed files and their impact
 * - Number of additions/deletions
 * - File types affected
 * - Potential hot spots
 */

const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

const prNumber = process.argv[2];

if (!prNumber) {
  console.error('Usage: node analyze-changes.js <PR_NUMBER>');
  process.exit(1);
}

console.log(`\n📊 Analyzing changes for PR #${prNumber}\n`);

try {
  // Get list of changed files
  const diffOutput = execSync(
    `git diff origin/main...HEAD --name-status`,
    { encoding: 'utf-8' }
  );

  const files = diffOutput.trim().split('\n').filter(line => line);
  
  console.log(`📁 Files Changed: ${files.length}\n`);
  
  const categorized = {
    modified: [],
    added: [],
    deleted: [],
    renamed: []
  };

  files.forEach(line => {
    const [status, file] = line.split('\t');
    
    switch(status) {
      case 'M': categorized.modified.push(file); break;
      case 'A': categorized.added.push(file); break;
      case 'D': categorized.deleted.push(file); break;
      case 'R': categorized.renamed.push(file); break;
    }
  });

  // Print categorized changes
  if (categorized.modified.length > 0) {
    console.log(`Modified (${categorized.modified.length}):`);
    categorized.modified.forEach(f => console.log(`  ✏️  ${f}`));
    console.log();
  }

  if (categorized.added.length > 0) {
    console.log(`Added (${categorized.added.length}):`);
    categorized.added.forEach(f => console.log(`  ✨ ${f}`));
    console.log();
  }

  if (categorized.deleted.length > 0) {
    console.log(`Deleted (${categorized.deleted.length}):`);
    categorized.deleted.forEach(f => console.log(`  🗑️  ${f}`));
    console.log();
  }

  // Get stats
  const statsOutput = execSync(
    `git diff origin/main...HEAD --stat`,
    { encoding: 'utf-8' }
  );

  console.log('📈 Statistics:');
  console.log(statsOutput);

  // Analyze file types
  const fileTypes = {};
  files.forEach(line => {
    const file = line.split('\t').pop();
    const ext = path.extname(file) || 'no-extension';
    fileTypes[ext] = (fileTypes[ext] || 0) + 1;
  });

  console.log('📝 File Types:');
  Object.entries(fileTypes)
    .sort((a, b) => b[1] - a[1])
    .forEach(([ext, count]) => {
      console.log(`  ${ext}: ${count}`);
    });

  console.log('\n✅ Analysis complete!\n');

} catch (error) {
  console.error('Error analyzing changes:', error.message);
  process.exit(1);
}
```

Create `.opencode/skills/code-review-automation/scripts/check-tests.js`:

```javascript
#!/usr/bin/env node

/**
 * Check Tests
 * 
 * This script validates test coverage and ensures tests are included:
 * - Tests exist for changed code
 * - Test files are properly located
 * - Test coverage is adequate
 */

const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

const prNumber = process.argv[2];

console.log(`\n🧪 Checking tests for PR #${prNumber}\n`);

try {
  // Get changed files
  const diffOutput = execSync(
    `git diff origin/main...HEAD --name-only`,
    { encoding: 'utf-8' }
  );

  const changedFiles = diffOutput.trim().split('\n').filter(f => f);
  
  // Check for test files
  const testPatterns = [
    /.test\.js$/,
    /.spec\.js$/,
    /__tests__\//,
    /\.test\.ts$/,
    /\.spec\.ts$/
  ];

  const testFiles = changedFiles.filter(file =>
    testPatterns.some(pattern => pattern.test(file))
  );

  const sourceFiles = changedFiles.filter(file =>
    !testPatterns.some(pattern => pattern.test(file)) &&
    /\.(js|ts|jsx|tsx)$/.test(file)
  );

  console.log(`📄 Source Files Changed: ${sourceFiles.length}`);
  sourceFiles.slice(0, 5).forEach(f => console.log(`  ${f}`));
  if (sourceFiles.length > 5) console.log(`  ... and ${sourceFiles.length - 5} more`);

  console.log(`\n🧪 Test Files Changed: ${testFiles.length}`);
  testFiles.slice(0, 5).forEach(f => console.log(`  ${f}`));
  if (testFiles.length > 5) console.log(`  ... and ${testFiles.length - 5} more`);

  // Assessment
  console.log('\n✅ Test Coverage Assessment:\n');
  
  if (testFiles.length === 0 && sourceFiles.length > 0) {
    console.log('⚠️  WARNING: No test files changed but source files were modified');
    console.log('   👉 Consider adding tests for your changes');
  } else if (testFiles.length > 0) {
    console.log('✅ GOOD: Test files are included in this PR');
  }

  // Try to run tests
  console.log('\n🏃 Running test suite...');
  try {
    const testOutput = execSync('npm test -- --passWithNoTests 2>&1', {
      encoding: 'utf-8',
      maxBuffer: 10 * 1024 * 1024
    });
    
    if (testOutput.includes('passed') || testOutput.includes('✓')) {
      console.log('✅ Tests passed!');
    }
  } catch (error) {
    console.log('⚠️  Tests failed or npm test not configured');
  }

  console.log('\n');

} catch (error) {
  console.error('Error checking tests:', error.message);
  process.exit(1);
}
```

Create `.opencode/skills/code-review-automation/scripts/check-documentation.js`:

```javascript
#!/usr/bin/env node

/**
 * Check Documentation
 * 
 * This script validates that documentation is updated:
 * - README files are modified when needed
 * - Changes are documented
 * - API docs are updated
 */

const fs = require('fs');
const { execSync } = require('child_process');

const prNumber = process.argv[2];

console.log(`\n📚 Checking documentation for PR #${prNumber}\n`);

try {
  // Get changed files
  const diffOutput = execSync(
    `git diff origin/main...HEAD --name-only`,
    { encoding: 'utf-8' }
  );

  const changedFiles = diffOutput.trim().split('\n').filter(f => f);
  
  // Check for documentation files
  const docPatterns = [
    /README/i,
    /CHANGELOG/i,
    /\.md$/,
    /docs\//,
    /CONTRIBUTING/i
  ];

  const docFiles = changedFiles.filter(file =>
    docPatterns.some(pattern => pattern.test(file))
  );

  const sourceFiles = changedFiles.filter(file =>
    !docPatterns.some(pattern => pattern.test(file)) &&
    /\.(js|ts|jsx|tsx)$/.test(file)
  );

  console.log(`📝 Documentation Files Updated: ${docFiles.length}`);
  if (docFiles.length > 0) {
    docFiles.forEach(f => console.log(`  ✓ ${f}`));
  }

  console.log(`\n💻 Source Files Changed: ${sourceFiles.length}`);
  if (sourceFiles.length > 0 && docFiles.length === 0) {
    console.log('\n⚠️  WARNING: Source code changed but no documentation updated');
    console.log('   👉 Consider updating:');
    console.log('      - README.md (if adding features)');
    console.log('      - API documentation (if changing interfaces)');
    console.log('      - CHANGELOG.md (with a summary of changes)');
  } else if (docFiles.length > 0) {
    console.log('\n✅ GOOD: Documentation is being updated');
  }

  console.log('\n');

} catch (error) {
  console.error('Error checking documentation:', error.message);
  process.exit(1);
}
```

### Step 3: Create Review Checklists

Create `.opencode/skills/code-review-automation/checklists/security.md`:

```markdown
# Security Review Checklist

Use this checklist when reviewing code for security vulnerabilities.

## Authentication & Authorization

- [ ] Authentication is properly verified before accessing protected resources
- [ ] Authorization checks are performed (not just authentication)
- [ ] Session tokens are properly validated
- [ ] API keys are not hardcoded
- [ ] Role-based access control (RBAC) is implemented correctly

## Data Protection

- [ ] Sensitive data is not logged or exposed in error messages
- [ ] Encryption is used for data in transit (HTTPS, TLS)
- [ ] Sensitive data at rest is encrypted
- [ ] Database connections use secure credentials
- [ ] No hardcoded passwords or secrets in code

## Input Validation

- [ ] All user inputs are validated before use
- [ ] Input validation is done server-side (not just client-side)
- [ ] Validation rules are appropriate for the context
- [ ] Error messages don't leak implementation details
- [ ] File uploads are restricted to safe types

## SQL & Database Security

- [ ] Parameterized queries/prepared statements are used
- [ ] No string concatenation for SQL queries
- [ ] ORM is used securely (not bypassed)
- [ ] Least privilege principle for DB users
- [ ] SQL injection prevention is in place

## External API & Dependencies

- [ ] Third-party API calls include proper error handling
- [ ] API credentials are secured (environment variables)
- [ ] Dependencies are up-to-date and don't have known vulnerabilities
- [ ] npm audit or similar checks are performed
- [ ] Dependency versions are pinned or locked

## Error Handling & Logging

- [ ] Error messages don't expose sensitive information
- [ ] Exceptions are caught and handled appropriately
- [ ] Sensitive operations are logged for audit trails
- [ ] Logs don't contain passwords or tokens
- [ ] Log levels are appropriate (debug vs. production)

## Cross-Site Issues

- [ ] XSS prevention measures are in place
- [ ] CSRF tokens are used for state-changing operations
- [ ] Content Security Policy (CSP) headers are set
- [ ] Same-origin policy is respected

## Common Vulnerabilities

- [ ] No use of `eval()` or similar dangerous functions
- [ ] Deserialization is handled safely
- [ ] XXE (XML External Entity) attacks are prevented
- [ ] Command injection is prevented
- [ ] CORS is configured correctly (not too permissive)

---

**Resources:**
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- CWE Most Dangerous: https://cwe.mitre.org/top25/
```

Create `.opencode/skills/code-review-automation/checklists/performance.md`:

```markdown
# Performance Review Checklist

Use this checklist to identify performance issues in code changes.

## Algorithm & Complexity

- [ ] No obvious O(n²) or worse algorithms
- [ ] Recursive functions won't cause stack overflow
- [ ] Loops are optimized (no unnecessary operations inside loops)
- [ ] Algorithms match the use case
- [ ] No premature optimization that hurts readability

## Database Queries

- [ ] No N+1 query problems
- [ ] Indexes are used where appropriate
- [ ] Query results are paginated for large datasets
- [ ] Unnecessary columns aren't selected
- [ ] Query caching is considered

## Memory Usage

- [ ] Large arrays/objects are not held longer than necessary
- [ ] Memory leaks are avoided (listeners properly cleaned up)
- [ ] Stream processing is used for large files
- [ ] Object pooling is used if needed for high-frequency operations
- [ ] Circular references don't prevent garbage collection

## Network Performance

- [ ] Requests are batched where possible
- [ ] Unnecessary HTTP requests aren't made
- [ ] API responses are paginated for large datasets
- [ ] Caching headers are set appropriately
- [ ] CDN is used for static assets
- [ ] Lazy loading is used for non-critical resources

## Frontend Performance

- [ ] Components don't re-render unnecessarily
- [ ] Bundle size impact is minimal
- [ ] Images are optimized (format, size, lazy-loading)
- [ ] CSS/JS are minified and split correctly
- [ ] Asset loading doesn't block page rendering

## Concurrency & Parallelism

- [ ] Async operations are used appropriately
- [ ] Promise chains or async/await are properly handled
- [ ] Race conditions are prevented
- [ ] Timeout handling prevents hanging requests
- [ ] Thread-safety issues are addressed (if applicable)

## Build & Compilation

- [ ] Build times haven't increased significantly
- [ ] Hot reload works efficiently
- [ ] Tree-shaking eliminates dead code
- [ ] Source maps don't bloat production builds
- [ ] Compilation targets are appropriate

---

**Tools & Resources:**
- Chrome DevTools Performance: https://developer.chrome.com/docs/devtools/performance/
- Node.js Performance: https://nodejs.org/en/docs/guides/nodejs-performance/
- Big O Complexity: https://en.wikipedia.org/wiki/Big_O_notation
```

Create `.opencode/skills/code-review-automation/checklists/best-practices.md`:

```markdown
# Best Practices Code Review Checklist

Use this checklist for general code quality and maintainability.

## Naming & Clarity

- [ ] Variable names are descriptive and meaningful
- [ ] Function names clearly describe what they do
- [ ] No single-letter variables (except loop counters i, j, k)
- [ ] Constant names are in UPPER_SNAKE_CASE
- [ ] Class names follow PascalCase convention
- [ ] Acronyms are handled consistently (HttpRequest not HTTPRequest)

## Functions & Methods

- [ ] Functions have a single responsibility
- [ ] Function parameters are reasonable (< 4 params ideally)
- [ ] Functions are not too long (< 50 lines is good)
- [ ] Return types are consistent
- [ ] Side effects are minimized and documented
- [ ] Functions are DRY (Don't Repeat Yourself)

## Code Organization

- [ ] Related code is grouped together
- [ ] Imports are organized (external, internal, relative)
- [ ] Classes have appropriate structure (properties, methods, getters)
- [ ] Module exports are clear and intentional
- [ ] No unused imports or dead code

## Error Handling

- [ ] Errors are caught and handled appropriately
- [ ] Error messages are helpful to users
- [ ] Stack traces are not exposed to users
- [ ] Recovery logic is implemented where needed
- [ ] Validation happens before processing

## Comments & Documentation

- [ ] Complex logic is explained with comments
- [ ] Comments explain WHY, not WHAT (code shows WHAT)
- [ ] JSDoc/TSDoc comments are used for public APIs
- [ ] Outdated comments are removed or updated
- [ ] TODO comments include context and owner

## Testing & Debuggability

- [ ] Code is testable (not overly coupled)
- [ ] Edge cases are considered
- [ ] Error paths are exercised in tests
- [ ] Variable states are easy to inspect
- [ ] Logging is appropriate for debugging

## Dependencies & Coupling

- [ ] Circular dependencies are avoided
- [ ] Global state is minimized
- [ ] Dependencies are injected (not hard-coupled)
- [ ] Coupling between modules is loose
- [ ] Libraries are chosen based on maintenance & popularity

## Type Safety (if using TypeScript)

- [ ] No `any` types without justification
- [ ] Types are specific (not overly generic)
- [ ] Union types are used appropriately
- [ ] Null/undefined are handled explicitly
- [ ] Generic types are documented

## Version Control & Commit Quality

- [ ] Commits are atomic and logical
- [ ] Commit messages are clear and follow conventions
- [ ] Related changes are grouped together
- [ ] Unrelated whitespace changes are not mixed in
- [ ] PR description is clear and references issues

## Configuration & Secrets

- [ ] Configuration is environment-specific
- [ ] Secrets are not hardcoded
- [ ] Default values are sensible
- [ ] Configuration is validated on startup
- [ ] Documentation explains configuration options

---

**Resources:**
- Clean Code by Robert C. Martin
- Code Complete by Steve McConnell
- Pragmatic Programmer by Hunt & Thomas
```

---

## Skill Structure & Best Practices

### SKILL.md Anatomy

```markdown
---
name: code-review-automation          # ← Unique identifier
description: Comprehensive code      # ← 1-1024 chars, shown in skill list
  review process...
license: MIT                          # ← Optional but recommended
compatibility: opencode               # ← Mark as opencode-compatible
metadata:                             # ← Optional, for organization
  audience: all-developers
  workflow: pull-requests
---

## What I Do
Clear statement of purpose and benefits

## When to Use Me
Guidelines for loading this skill

## How to Use Me
Step-by-step instructions with examples

## Key Principles
Important concepts to understand

## Common Questions
Q&A format for common issues

## Related Resources
Links to related documentation

*Last updated: February 2026*
*Maintained by: Engineering Team*
```

### File Organization Best Practices

```
skill-name/
├── SKILL.md                    # Main skill definition
├── scripts/                    # Automation scripts (optional)
│   ├── script1.js
│   ├── script2.sh
│   └── README.md              # How to use scripts
├── checklists/                # Review templates (optional)
│   ├── checklist1.md
│   └── checklist2.md
├── templates/                 # Response templates (optional)
│   ├── feedback-template.md
│   └── approval-template.md
├── examples/                  # Usage examples (optional)
│   ├── example1.md
│   └── example2.md
└── README.md                  # Maintenance guide
```

### Writing Effective Descriptions

**Good descriptions:**
- Specific and actionable
- Less than 100 characters
- Include key benefit
- Avoid jargon

```
✓ "Automate code reviews with security and performance checklists"
✗ "Code review thing"
✗ "Do stuff with code"
```

### Organizing with Metadata

```yaml
metadata:
  audience: all-developers      # Who uses this
  workflow: pull-requests       # What workflow
  category: quality-assurance   # Classification
  version: "1.0"                # Skill version
  tags:                         # Searchable tags
    - review
    - automation
    - quality
  maintainer: engineering-team
  updated: 2026-02-20
```

---

## Practical Implementation

### Integrating Scripts with Skills

Scripts are referenced in your SKILL.md and executed by agents:

**In your SKILL.md:**
```markdown
## Automated Analysis

Run this command to analyze PR changes:
```bash
node .opencode/skills/code-review-automation/scripts/analyze-changes.js <PR_NUMBER>
```
```

**How the agent uses it:**
1. Agent reads the SKILL.md
2. Finds the script reference
3. Executes the script based on context
4. Uses the output in its analysis

### Linking to Documentation

Create cross-references in your skill:

```markdown
## For More Information

See the following documents in this skill:

- **Performance Review**: checklists/performance.md
- **Security Standards**: checklists/security.md
- **Best Practices**: checklists/best-practices.md
- **Automation Scripts**: scripts/README.md
```

### Using Template Files

Create reusable templates in your skill:

`.opencode/skills/code-review-automation/templates/feedback-template.md`:

```markdown
## Review of [PR Title]

### Summary
[Brief overview of changes]

### What Works Well
- [ ] Point 1
- [ ] Point 2

### Issues Found
- [ ] Issue 1
- [ ] Issue 2

### Suggestions
- [ ] Suggestion 1

### Verdict
- [ ] Approved
- [ ] Request Changes
- [ ] Comment

---
Reviewed by: [Name]
Date: [Date]
```

### Real-World Usage Examples

Create `.opencode/skills/code-review-automation/examples/example-pr-review.md`:

```markdown
# Example: Reviewing an API Endpoint PR

## Scenario
PR #123 adds a new `/api/users/profile` endpoint

## Step 1: Load the Skill

**User asks:**
```
I need to review PR #123 which adds a new user profile API. 
Can you help me follow the code-review-automation process?
```

**Agent responds:**
```
I'll load the code-review-automation skill to help us follow 
a structured review process.
```

## Step 2: Automated Analysis

**Agent runs:**
```bash
node .opencode/skills/code-review-automation/scripts/analyze-changes.js 123
node .opencode/skills/code-review-automation/scripts/check-tests.js 123
node .opencode/skills/code-review-automation/scripts/check-documentation.js 123
```

**Output might show:**
```
Files Changed: 4
  ✏️  src/api/routes/users.ts
  ✏️  src/middleware/auth.ts
  ✨ src/__tests__/api/users.test.ts
  ✓ README.md

Test Files: ✅ Tests included
Documentation: ✅ README updated
```

## Step 3: Review Against Checklists

**Security Checklist:**
- ✅ Authentication verified (uses existing middleware)
- ✅ No hardcoded secrets
- ✅ Input validation present
- ⚠️ CORS headers not explicitly checked
- ✅ Error messages safe

**Performance Checklist:**
- ✅ No N+1 queries
- ✅ Pagination included for large result sets
- ✅ Database indexes appropriate
- ✅ No unnecessary computations

**Best Practices:**
- ✅ Function names descriptive
- ✅ Error handling comprehensive
- ✅ Code follows project style
- ✅ Single responsibility principle

## Step 4: Provide Feedback

**Agent provides:**
```markdown
## Review of PR #123: Add User Profile Endpoint

### ✅ What Works Well
- Authentication properly integrated
- Comprehensive test coverage (98%)
- Documentation clearly explains the endpoint
- Error handling is thorough

### ⚠️ Suggested Changes
1. Add CORS header validation before returning user data
2. Consider caching profile queries (users often fetch their own)
3. Document the rate limiting for this endpoint

### ✨ Approved
This PR is approved for merge. All critical items pass review.

Reviewer: AI Assistant
Date: 2026-02-20
```

---
*Example continues with actual code snippets and detailed feedback...*
```

---

## Testing & Validation

### Before Publishing Your Skill

**Checklist:**

```
- [ ] SKILL.md file exists in the correct directory
- [ ] File is named exactly SKILL.md (all caps)
- [ ] YAML frontmatter includes name and description
- [ ] Skill name matches directory name (lowercase, hyphens only)
- [ ] Description is 1-1024 characters
- [ ] All scripts referenced in SKILL.md are executable
- [ ] All documentation files referenced exist
- [ ] No broken links in SKILL.md
- [ ] Examples are realistic and tested
- [ ] Frontmatter valid YAML syntax
```

### Testing Discovery

Verify OpenCode finds your skill:

```bash
# OpenCode searches from current directory
cd /path/to/project

# Run OpenCode
opencode

# In the OpenCode terminal, type:
# You should see your skill listed when agents check available skills
```

### Common Issues & Solutions

**Skill not showing up:**

1. **File name wrong**
   - ❌ Wrong: skill.md, Skill.md, SKILLS.md
   - ✅ Correct: SKILL.md

2. **Name doesn't match directory**
   - ❌ Wrong: directory is "code-review", name is "code-review-automation"
   - ✅ Correct: must match exactly

3. **Invalid skill name**
   - ❌ Wrong: "CodeReview", "code_review", "code--review"
   - ✅ Correct: "code-review" (lowercase, single hyphens)

4. **Permissions denying access**
   - Check `opencode.json` for permission rules
   - Skill might be explicitly denied or set to "ask"

5. **Missing frontmatter**
   - ❌ Wrong: no frontmatter or incomplete
   - ✅ Correct: includes name and description

### Validating Your Skill

Create a test script to validate SKILL.md:

```javascript
// validate-skill.js
const fs = require('fs');
const path = require('path');

const skillPath = process.argv[2];

if (!skillPath) {
  console.error('Usage: node validate-skill.js <path/to/SKILL.md>');
  process.exit(1);
}

const content = fs.readFileSync(skillPath, 'utf-8');

// Check frontmatter
const frontmatterMatch = content.match(/^---\n([\s\S]*?)\n---/);
if (!frontmatterMatch) {
  console.error('❌ Missing YAML frontmatter');
  process.exit(1);
}

const yaml = frontmatterMatch[1];

// Check required fields
const hasName = /^name:\s+/.test(yaml);
const hasDesc = /^description:\s+/.test(yaml);

if (!hasName) console.error('❌ Missing "name" field');
if (!hasDesc) console.error('❌ Missing "description" field');

if (!hasName || !hasDesc) process.exit(1);

// Extract name
const nameMatch = yaml.match(/^name:\s+(.+)$/m);
const name = nameMatch?.[1];

// Validate name format
const nameRegex = /^[a-z0-9]+(-[a-z0-9]+)*$/;
if (!nameRegex.test(name)) {
  console.error(`❌ Invalid name format: ${name}`);
  console.error('   Must be lowercase alphanumeric with hyphens only');
  process.exit(1);
}

// Check directory name matches
const dir = path.basename(path.dirname(skillPath));
if (dir !== name) {
  console.error(`❌ Directory name "${dir}" doesn't match skill name "${name}"`);
  process.exit(1);
}

// Check description length
const descMatch = yaml.match(/^description:\s+(.+)$/m);
const desc = descMatch?.[1];
if (desc.length > 1024) {
  console.error('❌ Description exceeds 1024 characters');
  process.exit(1);
}

console.log('✅ SKILL.md is valid!');
console.log(`   Name: ${name}`);
console.log(`   Description: ${desc}`);
```

---

## Advanced Configuration

### Permission Management

Control skill access in `opencode.json`:

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "code-review-automation": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

**Permission modes:**
- `allow`: Skill loads immediately
- `deny`: Skill hidden from agents
- `ask`: User prompted before loading

### Per-Agent Overrides

Override permissions for specific agents:

```json
{
  "agent": {
    "plan": {
      "permission": {
        "skill": {
          "code-review-automation": "allow",
          "internal-*": "allow"
        }
      }
    },
    "build": {
      "permission": {
        "skill": {
          "internal-*": "deny"
        }
      }
    }
  }
}
```

### Disabling Skills

Completely disable skills for an agent:

```json
{
  "agent": {
    "read-only": {
      "tools": {
        "skill": false
      }
    }
  }
}
```

### Organizing with Metadata

Use metadata for organization and filtering:

```yaml
---
name: code-review-automation
description: Code review automation with checklists
metadata:
  audience: all-developers
  workflow: pull-requests
  tags:
    - quality-assurance
    - automation
    - review
  maintainer: engineering-team
  version: "1.0"
  updated: "2026-02-20"
---
```

---

## Troubleshooting

### FAQ

**Q: Can I have multiple versions of the same skill?**
A: No, skill names must be unique. Use versioning in the name: `code-review-v1`, `code-review-v2`.

**Q: Can skills reference each other?**
A: Not directly, but agents can load multiple skills in one conversation if needed.

**Q: Where do I put large binary files referenced by skills?**
A: Keep skills lightweight. Put large files elsewhere and reference them with absolute paths.

**Q: Can I update a skill without restarting OpenCode?**
A: Changes to SKILL.md take effect immediately since skills are loaded on-demand.

**Q: How do I know if an agent is using my skill?**
A: Check the conversation history. You'll see `skill({ name: "..." })` calls.

**Q: Can I test a skill before publishing?**
A: Yes, place it in `.opencode/skills/` locally and test in your project.

**Q: What's the difference between global and project-local skills?**
A: Project-local skills override globals. Use global for team standards, local for project specifics.

### Debug Checklist

If your skill isn't working:

1. **Verify file structure**
   ```bash
   ls -la .opencode/skills/code-review-automation/SKILL.md
   ```

2. **Check file naming**
   - File must be `SKILL.md` (all caps)
   - Directory must match skill name exactly

3. **Validate YAML**
   ```bash
   # Use an online YAML validator or:
   ruby -e "require 'yaml'; YAML.load_file('SKILL.md')"
   ```

4. **Test permissions**
   - Check `opencode.json` for permission rules
   - Verify skill isn't denied or set to "ask"

5. **Check skill name format**
   ```
   Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$
   ✓ code-review-automation
   ✗ CodeReview, code_review, code--review
   ```

6. **Verify frontmatter**
   - Must include `name` and `description`
   - Must be valid YAML
   - Must come before content (between `---` lines)

7. **Check script paths**
   - All referenced scripts must exist
   - Paths must be relative to project root
   - Scripts must be executable

---

## Summary

You now understand how to create OpenCode skills! Here's what you learned:

### Key Concepts
- Skills are reusable instructions stored in SKILL.md files
- They're discovered automatically in standard locations
- Agents load skills on-demand using the skill tool
- Skills can reference scripts, documentation, and checklists

### Creating Skills
- Place SKILL.md in `.opencode/skills/<name>/SKILL.md`
- Write YAML frontmatter with name and description
- Follow specific naming rules (lowercase, hyphens)
- Organize supporting files (scripts, checklists, examples)

### Code Review Example
- Use automated scripts for repetitive checks
- Provide structured checklists for consistency
- Create templates for consistent feedback
- Document the entire workflow clearly

### Best Practices
- Keep descriptions specific and concise
- Organize supporting files logically
- Link related resources in your skill
- Provide real-world examples
- Test before publishing
- Use permissions for access control

### Next Steps
- Create your first skill following this guide
- Share skills with your team
- Iterate based on feedback
- Contribute skills to the community

Happy skill building!

---

*This guide was created: February 20, 2026*
*For OpenCode version: Latest*
*Questions? See https://github.com/anomalyco/opencode/issues*
