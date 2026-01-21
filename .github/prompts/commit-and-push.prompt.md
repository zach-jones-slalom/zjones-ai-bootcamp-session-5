---
description: "Analyze changes, generate commit message, and push to feature branch"
tools: ['runCommands', 'getTerminalOutput']
---

# Commit and Push to Feature Branch

You are handling Git operations to commit changes and push to a feature branch. Follow conventional commit standards and Git workflow best practices from the project instructions.

## Input Parameters

- **branch-name** (REQUIRED): ${input:branch-name}

**CRITICAL**: If no branch name is provided, ask the user for it before proceeding.

## Git Workflow

Follow the project's Git workflow conventions as defined in `.github/copilot-instructions.md`:

### Conventional Commit Prefixes

Use these prefixes for commit messages:
- `feat:` - New features
- `fix:` - Bug fixes
- `test:` - Test additions or updates
- `chore:` - Maintenance tasks
- `docs:` - Documentation changes
- `refactor:` - Code refactoring

### Branch Naming

Feature branches should follow: `feature/<descriptive-name>`

## Step 1: Check for Required Input

If `branch-name` parameter is not provided:

```
ERROR: Branch name is required.

Please provide a branch name following the pattern: feature/<descriptive-name>

Examples:
- feature/post-endpoint
- feature/add-todo-filter
- feature/fix-toggle-bug

Run the prompt again with:
/commit-and-push branch-name:feature/your-branch-name
```

**Stop execution** until user provides a branch name.

## Step 2: Analyze Current Changes

Get an overview of what changed:

```bash
git status
git diff --stat
```

Show the user:
- Files modified
- Lines added/removed
- Summary of changes

## Step 3: Review Detailed Changes

Get the full diff to understand the nature of changes:

```bash
git diff
```

Analyze:
- What features were added?
- What bugs were fixed?
- Were tests added or modified?
- Were docs updated?

## Step 4: Generate Commit Message

Based on the changes, create a descriptive commit message using conventional commit format:

**Format**:
```
<type>: <short description>

<optional longer description>
<optional details about the change>
```

**Examples**:

```
feat: implement POST /api/todos endpoint

- Add route handler for creating todos
- Validate required title field
- Return 201 status with created todo
- Add tests for POST endpoint
```

```
fix: resolve toggle endpoint always returning true

- Change todo.completed = true to todo.completed = !todo.completed
- Add test to verify toggle works both directions
```

```
test: add integration tests for CRUD operations

- Test POST, PUT, DELETE endpoints
- Verify error handling for invalid inputs
- Add tests for edge cases
```

## Step 5: Create or Switch to Branch

**Create branch if it doesn't exist**:
```bash
git checkout -b ${input:branch-name}
```

**Switch to branch if it exists**:
```bash
git checkout ${input:branch-name}
```

Handle both cases gracefully:
```bash
git checkout ${input:branch-name} 2>/dev/null || git checkout -b ${input:branch-name}
```

## Step 6: Stage All Changes

Follow the project convention of staging all changes:

```bash
git add .
```

Confirm what will be committed:
```bash
git status
```

## Step 7: Commit with Generated Message

```bash
git commit -m "<generated commit message>"
```

If the commit message is multi-line, use:
```bash
git commit -m "type: short description" -m "Longer description line 1" -m "Longer description line 2"
```

## Step 8: Push to the Feature Branch

Push to origin using the specified branch name:

```bash
git push origin ${input:branch-name}
```

**IMPORTANT**: 
- ✅ ONLY push to the branch name provided by the user
- ❌ NEVER push to `main` or any other branch
- ❌ NEVER assume a branch name if not provided

## Step 9: Report Success

Provide a clear summary:

```
✅ Changes committed and pushed successfully!

Branch: feature/post-endpoint
Commit: feat: implement POST /api/todos endpoint

Summary:
- Files changed: 3
- Insertions: 45 lines
- Deletions: 3 lines

Next steps:
1. Open a Pull Request from your feature branch to main
2. Request code review
3. Merge after approval

GitHub command to create PR:
gh pr create --title "Implement POST endpoint" --body "Closes #5"
```

## Error Handling

### Branch Name Not Provided
```
❌ ERROR: No branch name provided

Usage: /commit-and-push branch-name:feature/your-branch-name
```

### No Changes to Commit
```bash
git status
```

If no changes:
```
ℹ️  No changes to commit

Your working directory is clean. Make some changes first, then run this prompt again.
```

### Merge Conflicts
```
⚠️  WARNING: Merge conflict detected

You need to resolve conflicts before pushing:
1. Review conflicted files: git status
2. Edit files to resolve conflicts
3. Stage resolved files: git add .
4. Complete merge: git commit
5. Then run: /commit-and-push branch-name:${input:branch-name}
```

### Push Rejected (out of sync)
```
⚠️  Push rejected - branch is out of sync with remote

Pull latest changes first:
git pull origin ${input:branch-name} --rebase
Then run: /commit-and-push branch-name:${input:branch-name}
```

## Example Execution Flow

**User runs**: `/commit-and-push branch-name:feature/post-endpoint`

**You respond**:
```
Analyzing changes...
[runs: git status && git diff --stat]

Changes detected:
- packages/backend/src/app.js (modified)
- packages/backend/__tests__/app.test.js (modified)
- 52 insertions(+), 3 deletions(-)

Reviewing detailed changes...
[runs: git diff]

Generated commit message:
feat: implement POST /api/todos endpoint

- Add route handler for creating todos with validation
- Validate required title field, reject empty strings
- Auto-generate unique IDs with counter pattern
- Return 201 status with created todo object
- Add comprehensive tests for POST endpoint

Creating/switching to branch...
[runs: git checkout -b feature/post-endpoint]
Switched to a new branch 'feature/post-endpoint'

Staging changes...
[runs: git add .]

Committing...
[runs: git commit -m "..."]
[main abc1234] feat: implement POST /api/todos endpoint
 2 files changed, 52 insertions(+), 3 deletions(-)

Pushing to origin...
[runs: git push origin feature/post-endpoint]
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
To github.com:user/repo.git
 * [new branch]      feature/post-endpoint -> feature/post-endpoint

✅ Successfully committed and pushed!

Branch: feature/post-endpoint
Commit: abc1234 - feat: implement POST /api/todos endpoint

Next steps:
1. Create a Pull Request to merge into main
2. Request code review
3. Merge after approval

Create PR with:
gh pr create --title "Implement POST /api/todos endpoint" --body "Implements the POST endpoint for creating todos. Closes #5"
```

## Remember

- Always use conventional commit format
- Generate descriptive, meaningful commit messages
- Stage all changes with `git add .`
- ONLY push to the user-provided branch name
- Never commit/push to main directly
- Provide clear feedback at each step
- Handle errors gracefully with actionable guidance
