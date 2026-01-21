# GitHub Copilot Instructions

Global instructions for the TODO application workspace.

## Project Context

This is a full-stack TODO application with:
- **Frontend**: React application with modern UI components
- **Backend**: Express.js REST API
- **Development Approach**: Iterative, feedback-driven development
- **Current Phase**: Backend stabilization and frontend feature completion

## Documentation References

Refer to these documentation files for detailed guidance:

- [docs/project-overview.md](../docs/project-overview.md) - Architecture, tech stack, and project structure
- [docs/testing-guidelines.md](../docs/testing-guidelines.md) - Test patterns and standards
- [docs/workflow-patterns.md](../docs/workflow-patterns.md) - Development workflow guidance

## Development Principles

Follow these core principles when working on this project:

1. **Test-Driven Development**: Follow the Red-Green-Refactor cycle
2. **Incremental Changes**: Make small, testable modifications
3. **Systematic Debugging**: Use test failures as guides for fixes
4. **Validation Before Commit**: Ensure all tests pass and no lint errors exist

## Testing Scope

This project uses **unit tests and integration tests ONLY**:

- **Backend**: Jest + Supertest for API endpoint testing
- **Frontend**: React Testing Library for component unit/integration tests
- **Manual Testing**: Browser testing for full UI verification

**Important Constraints**:
- DO NOT suggest or implement e2e test frameworks (Playwright, Cypress, Selenium)
- DO NOT suggest browser automation tools
- Reason: Keep the lab focused on unit/integration tests without e2e complexity

### Testing Approach by Context

**Backend API Changes**:
- Write Jest tests FIRST (RED phase)
- Run tests to see them fail
- Implement the feature (GREEN phase)
- Refactor as needed
- This is true TDD: Test first, then code to pass the test

**Frontend Component Features**:
- Write React Testing Library tests FIRST for component behavior (RED phase)
- Run tests to see them fail
- Implement the feature (GREEN phase)
- Refactor as needed
- Follow with manual browser testing for full UI flows

## Workflow Patterns

Follow these standardized workflows:

### 1. TDD Workflow
Write/fix tests → Run tests → Watch fail (RED) → Implement code → Watch pass (GREEN) → Refactor → Verify

### 2. Code Quality Workflow
Run lint → Categorize issues → Fix systematically → Re-validate → Commit clean code

### 3. Integration Workflow
Identify issue → Debug systematically → Write/update tests → Implement fix → Verify end-to-end

## Chat Mode Usage

Use specialized chat modes for specific workflows:

- **tdd-developer**: For test-related work and Red-Green-Refactor cycles
- **code-reviewer**: For addressing lint errors and code quality improvements

## Memory System

- **Persistent Memory**: This file (.github/copilot-instructions.md) contains foundational principles and workflows
- **Working Memory**: .github/memory/ directory contains discoveries and patterns
- During active development, take notes in .github/memory/scratch/working-notes.md (not committed)
- At end of session, summarize key findings into .github/memory/session-notes.md (committed)
- Document recurring code patterns in .github/memory/patterns-discovered.md (committed)
- Reference these files when providing context-aware suggestions

## Workflow Utilities

GitHub CLI commands are available for workflow automation:

```bash
# List open issues
gh issue list --state open

# Get issue details
gh issue view <issue-number>

# Get issue with comments
gh issue view <issue-number> --comments
```

**Key Points**:
- The main exercise issue will have "Exercise:" in the title
- Steps are posted as comments on the main issue
- Use these commands when `/execute-step` or `/validate-step` prompts are invoked

## Git Workflow

Follow these Git practices:

### Conventional Commits
Use conventional commit prefixes:
- `feat:` - New features
- `fix:` - Bug fixes
- `chore:` - Maintenance tasks
- `docs:` - Documentation changes
- `test:` - Test additions or updates
- `refactor:` - Code refactoring

### Branch Strategy
- **Feature branches**: `feature/<descriptive-name>`
- Always stage all changes before committing: `git add .`
- Push to the correct branch: `git push origin <branch-name>`

### Example Workflow
```bash
git checkout -b feature/add-todo-filter
# Make changes
git add .
git commit -m "feat: add filter functionality to todo list"
git push origin feature/add-todo-filter
```
