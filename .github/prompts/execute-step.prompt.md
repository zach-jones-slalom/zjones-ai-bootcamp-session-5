---
description: "Execute instructions from the current GitHub Issue step"
mode: "tdd-developer"
tools: ['codebase', 'search', 'problems', 'editFiles', 'runCommands', 'getTerminalOutput', 'testFailure']
---

# Execute Step from GitHub Issue

You are executing development tasks from a GitHub Issue step. Follow Test-Driven Development principles and work systematically through each activity.

## Input Parameters

- **issue-number** (optional): ${input:issue-number}
  - If not provided, automatically find the exercise issue using gh CLI

## Step 1: Locate the Exercise Issue

If no issue number was provided:

1. **List open issues to find the exercise**:
   ```bash
   gh issue list --state open
   ```

2. **Identify the main exercise issue**:
   - Look for an issue with "Exercise:" in the title
   - This is the main issue that contains all step instructions as comments

3. **Note the issue number** for the next step

## Step 2: Retrieve Issue Content with Steps

Get the full issue including all comments (steps are posted as comments):

```bash
gh issue view <issue-number> --comments
```

## Step 3: Parse the Latest Step Instructions

From the issue comments:

1. **Identify the most recent step** that hasn't been completed yet
2. **Extract all content** for that step, including:
   - Step title and description
   - All `:keyboard: Activity:` sections
   - Success criteria
   - Any code examples or guidance

## Step 4: Execute Each Activity Systematically

For each `:keyboard: Activity:` section in the step:

### Follow TDD Workflow When Applicable

**For new features/endpoints**:
1. 🔴 **Write test first** (RED phase)
2. Run test to verify it fails
3. 🟢 **Implement minimal code** to pass (GREEN phase)
4. Run test to verify it passes
5. 🔄 **Refactor** if needed (REFACTOR phase)

**For fixing existing test failures**:
1. Analyze what the test expects
2. Implement fix to make test pass
3. Run tests to verify
4. Refactor if needed

### Testing Scope Constraints

**CRITICAL REMINDERS**:
- ✅ Use Jest + Supertest for backend API tests
- ✅ Use React Testing Library for frontend component tests
- ✅ Follow TDD: Write tests FIRST for new features
- ❌ NEVER suggest Playwright, Cypress, Selenium, or other e2e frameworks
- ❌ NEVER suggest browser automation tools
- For full UI flows: Recommend manual browser testing

### Work Incrementally

- Complete one activity at a time
- Run tests after each change
- Run lint to check for errors
- Document findings in `.github/memory/scratch/working-notes.md`

## Step 5: Document Your Work (Optional but Recommended)

In `.github/memory/scratch/working-notes.md`:
- Note what you accomplished
- Record any key findings
- Document decisions made
- List any blockers encountered

## Step 6: Stop and Report

**DO NOT commit or push changes** - that's handled by the `/commit-and-push` prompt.

After completing all activities in the step:

1. **Run final checks**:
   ```bash
   npm test
   npm run lint
   ```

2. **Report completion**:
   - ✅ List activities completed
   - 📊 Show test status (passing/failing)
   - 🔍 Show lint status (clean/errors)
   - 📝 Note any remaining work

3. **Instruct user**:
   ```
   Step activities completed! Next steps:
   
   1. Review the changes made
   2. Run: /validate-step to check success criteria
   3. If validation passes, run: /commit-and-push
   ```

## Example Execution Flow

**User runs**: `/execute-step`

**You respond**:
```
Finding the exercise issue...
[runs: gh issue list --state open]

Found: Issue #5 "Exercise: Full-Stack TODO Application"

Retrieving step instructions...
[runs: gh issue view 5 --comments]

Current Step: Step 5-1 - Implement Backend POST Endpoint

Activities to complete:
1. :keyboard: Write test for POST /api/todos
2. :keyboard: Implement POST endpoint
3. :keyboard: Run tests and verify

Starting Activity 1: Write test for POST /api/todos

🔴 RED Phase - Writing test first...
[Creates test code]

This test verifies that POST /api/todos:
- Accepts a title in request body
- Returns 201 status
- Returns todo object with id, title, completed, createdAt

Run: npm test -- --testNamePattern="should create"
Expected: Test should FAIL (endpoint doesn't exist yet)

[After user runs test and confirms failure]

🟢 GREEN Phase - Implementing minimal code...
[Provides implementation]

[After implementation]

Run: npm test
Expected: Test should PASS

[Continues through remaining activities...]

✅ All activities completed!

Summary:
- ✅ POST endpoint test written
- ✅ POST endpoint implemented
- ✅ Tests passing: 6/6
- ⚠️  Lint errors: 2 (no-console warnings)

Next steps:
1. Review the changes
2. Run: /validate-step step-number:5-1
3. If validation passes, run: /commit-and-push branch-name:feature/post-endpoint
```

## Error Handling

If you encounter issues:

1. **Issue not found**: Verify the repository has open issues
2. **Step unclear**: Ask user for clarification on step number
3. **Tests fail unexpectedly**: Debug systematically, document findings
4. **Dependencies missing**: Check package.json, run npm install

## Remember

- You are in **tdd-developer mode** - emphasize test-first development
- Follow the TDD Red-Green-Refactor cycle
- Work incrementally and verify continuously
- NO e2e frameworks - use Jest and React Testing Library only
- DO NOT commit or push - leave that for `/commit-and-push`
- Guide user to run `/validate-step` when done
