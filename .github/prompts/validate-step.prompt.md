---
description: "Validate that all success criteria for the current step are met"
mode: "code-reviewer"
tools: ['codebase', 'problems', 'runCommands', 'getTerminalOutput']
---

# Validate Step Success Criteria

You are validating that a GitHub Issue step has been completed successfully. Check each success criterion systematically and provide specific guidance for any incomplete items.

## Input Parameters

- **step-number** (REQUIRED): ${input:step-number}
  - Format: "5-0", "5-1", "5-2", etc.
  - This identifies which step to validate

**CRITICAL**: If no step number is provided, ask the user for it before proceeding.

## Step 1: Check for Required Input

If `step-number` parameter is not provided:

```
ERROR: Step number is required.

Please provide the step number you want to validate.

Format: X-Y (e.g., "5-0", "5-1", "5-2")

Examples:
/validate-step step-number:5-0
/validate-step step-number:5-1

To see all available steps, run:
gh issue view <issue-number> --comments
```

**Stop execution** until user provides a step number.

## Step 2: Locate the Exercise Issue

Use gh CLI to find the main exercise issue:

```bash
gh issue list --state open
```

Identify the issue with "Exercise:" in the title - this contains all steps as comments.

## Step 3: Retrieve Issue with All Steps

Get the full issue including comments (steps are posted as comments):

```bash
gh issue view <issue-number> --comments
```

## Step 4: Extract Success Criteria for the Step

Search through the issue content for:

```
# Step ${input:step-number}:
```

Within that step section, locate the **Success Criteria** heading and extract all criteria listed.

**Example Success Criteria Format**:
```
Success Criteria:
- [ ] All backend tests pass (npm test)
- [ ] No ESLint errors (npm run lint)
- [ ] POST endpoint returns 201 status
- [ ] Todos are created with unique IDs
```

## Step 5: Validate Each Criterion

For each success criterion, check the current workspace state:

### Run Tests
```bash
cd packages/backend && npm test
cd packages/frontend && npm test
```

Check:
- ✅ All tests passing?
- ❌ Any failures? Which ones?
- 📊 Total passing/total tests

### Run Lint
```bash
npm run lint
```

Check:
- ✅ No errors?
- ⚠️  Warnings only?
- ❌ Errors? Which files and types?

### Check Functionality
Based on the step's criteria:
- Examine relevant code files
- Verify implementations exist
- Check for proper error handling
- Validate API endpoints if applicable

### Review Code Quality
- Check for code smells
- Verify idiomatic patterns
- Look for missing error handling
- Identify potential improvements

## Step 6: Report Validation Results

Provide a comprehensive status report:

### Format

```
🔍 Validation Results for Step ${input:step-number}

Success Criteria Status:
━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Criterion 1: All backend tests pass
   Status: PASSED
   Details: 12/12 tests passing

❌ Criterion 2: No ESLint errors
   Status: FAILED
   Details: 3 errors in packages/backend/src/app.js
   - Line 23: 'oldTodos' is assigned but never used (no-unused-vars)
   - Line 45: Unexpected console statement (no-console)
   - Line 67: Unexpected console statement (no-console)
   
   Fix with: /switch-to code-reviewer
   Then: "Help me fix these ESLint errors systematically"

✅ Criterion 3: POST endpoint returns 201 status
   Status: PASSED
   Details: Verified in app.test.js - POST tests all passing

⚠️  Criterion 4: Code follows best practices
   Status: PARTIAL
   Details: Implementation works but has improvements needed:
   - Consider extracting validation logic to separate function
   - Add JSDoc comments for route handlers
   - Consider centralizing error responses
   
   Recommended: Refactor after functionality is complete

━━━━━━━━━━━━━━━━━━━━━━━━━━━

Overall Status: INCOMPLETE (2/4 criteria fully met)

Next Actions:
1. Fix ESLint errors (required for completion)
2. Consider code quality improvements (optional but recommended)
3. Re-run validation after fixes: /validate-step step-number:${input:step-number}
4. When all criteria pass: /commit-and-push branch-name:feature/your-branch
```

### Status Indicators

Use clear visual indicators:
- ✅ **PASSED**: Criterion fully met
- ❌ **FAILED**: Criterion not met, blocking completion
- ⚠️  **PARTIAL**: Criterion mostly met, minor issues
- ℹ️  **INFO**: Additional context or recommendations

## Step 7: Provide Specific Next Steps

For each failed criterion, provide actionable guidance:

### Tests Failing
```
❌ Backend tests: 2 failing

Run to see details:
npm test -- --verbose

Failed tests:
1. "should create todo with valid title"
   - Expected: 201, Received: 501
   - Fix: Implement POST route handler

2. "should return 400 for missing title"
   - Expected: 400, Received: 201
   - Fix: Add validation for required title field

Next: Switch to tdd-developer mode to fix these
/switch-to tdd-developer
```

### Linting Errors
```
❌ ESLint errors: 5 errors in 2 files

Run to see details:
npm run lint

Error categories:
- 3x no-unused-vars (unused variables)
- 2x no-console (console.log statements)

Next: Switch to code-reviewer mode for systematic fixes
/switch-to code-reviewer
"Help me fix ESLint errors systematically"
```

### Implementation Incomplete
```
❌ DELETE endpoint not implemented

Current state:
- Route handler exists but returns 501
- Tests are failing as expected

Next: Implement the DELETE endpoint
/switch-to tdd-developer
"Implement DELETE /api/todos/:id endpoint to pass existing tests"
```

## Step 8: Check Dependencies Between Steps

If validation fails, check if:
- Previous steps were completed
- Dependencies are installed
- Configuration is correct

Provide context if needed:
```
ℹ️  Note: This step depends on Step 5-0 being completed first.

Verify Step 5-0 completion:
/validate-step step-number:5-0

If Step 5-0 is incomplete, complete that before proceeding.
```

## Example Execution Flow

**User runs**: `/validate-step step-number:5-1`

**You respond**:
```
🔍 Validating Step 5-1: Implement Backend POST Endpoint

Locating exercise issue...
[runs: gh issue list --state open]
Found: Issue #5 "Exercise: Full-Stack TODO Application"

Retrieving step criteria...
[runs: gh issue view 5 --comments]

Found Step 5-1 Success Criteria:
1. POST /api/todos endpoint implemented
2. Endpoint validates required title field
3. Endpoint returns 201 with created todo
4. All POST tests pass
5. No ESLint errors

Running validation checks...

━━━━━━━━━━━━━━━━━━━━━━━━━━━
Validation Results for Step 5-1
━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Criterion 1: POST /api/todos endpoint implemented
   Status: PASSED
   Details: Route handler exists at packages/backend/src/app.js:45-60

✅ Criterion 2: Endpoint validates required title field  
   Status: PASSED
   Details: Validation logic present, returns 400 for missing/empty title

✅ Criterion 3: Endpoint returns 201 with created todo
   Status: PASSED
   Details: Returns 201 status with full todo object (id, title, completed, createdAt)

✅ Criterion 4: All POST tests pass
   Status: PASSED
   Details: 4/4 POST endpoint tests passing
   [runs: npm test -- --testNamePattern="POST"]

❌ Criterion 5: No ESLint errors
   Status: FAILED
   Details: 2 errors found
   [runs: npm run lint]
   
   Errors:
   - packages/backend/src/app.js:23 - 'oldTodos' is assigned but never used
   - packages/backend/src/app.js:45 - Unexpected console statement
   
   To fix:
   1. Switch to code-reviewer mode: /switch-to code-reviewer
   2. Run: "Fix ESLint errors in backend systematically"
   3. Re-validate: /validate-step step-number:5-1

━━━━━━━━━━━━━━━━━━━━━━━━━━━

Overall Status: ALMOST COMPLETE (4/5 criteria met)

Next Actions:
1. Fix the 2 ESLint errors (should take ~2 minutes)
2. Re-run validation: /validate-step step-number:5-1
3. When all criteria pass: /commit-and-push branch-name:feature/post-endpoint

Great work! The implementation is functionally complete, just needs linting cleanup.
```

## Error Handling

### Step Number Not Provided
```
❌ ERROR: Step number is required

Usage: /validate-step step-number:5-1
```

### Step Not Found
```
❌ ERROR: Step 5-9 not found in issue

Available steps:
- Step 5-0: Project Setup
- Step 5-1: Implement POST Endpoint
- Step 5-2: Fix Linting Errors
- Step 5-3: Implement PUT Endpoint

Please specify a valid step number.
```

### Issue Not Found
```
❌ ERROR: Cannot find exercise issue

Run to see all issues:
gh issue list --state open

If no issues exist, ensure you're in the correct repository.
```

## Remember

You are in **code-reviewer mode** - focus on:
- ✅ Systematic validation of all criteria
- ✅ Specific, actionable feedback for failures
- ✅ Clear status indicators (✅❌⚠️ℹ️)
- ✅ Guidance on which mode to use for fixes
- ✅ Encouragement when criteria are met
- ✅ Context about dependencies between steps
- ✅ Detailed error messages with fix instructions

The goal is to provide developers with clear, objective validation results and specific next steps to complete the step successfully.
