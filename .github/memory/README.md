# Working Memory System

## Purpose

This directory provides a **working memory system** for tracking patterns, decisions, and lessons discovered during iterative development. Think of it as the project's "lab notebook" - a place to document what you learn as you learn it.

## Why We Need This

During agentic development workflows (TDD cycles, debugging, refactoring), you discover important patterns and make critical decisions. Without documentation, these insights are lost. The memory system ensures:

- **Context Preservation**: Future AI assistance leverages past discoveries
- **Pattern Recognition**: Recurring issues become documented solutions
- **Decision Tracking**: Why certain approaches were chosen
- **Learning Accumulation**: Knowledge builds over time instead of resetting each session

## Two Types of Memory

### 1. Persistent Memory (Foundation)
**Location**: `.github/copilot-instructions.md`

Contains foundational principles that rarely change:
- Project architecture and tech stack
- Core development workflows (TDD, linting, integration)
- Testing philosophy and constraints
- Git workflow conventions

**When to update**: Only when fundamental project principles change.

### 2. Working Memory (Discovery)
**Location**: `.github/memory/` (this directory)

Contains evolving discoveries and patterns:
- Session summaries of completed work
- Code patterns discovered during implementation
- Active session notes (scratch directory)

**When to update**: Continuously during and after development sessions.

## Directory Structure

```
.github/memory/
├── README.md                    # This file - explains the system
├── session-notes.md             # Historical summaries (COMMITTED)
├── patterns-discovered.md       # Accumulated code patterns (COMMITTED)
└── scratch/
    ├── .gitignore              # Ignores all scratch files
    └── working-notes.md        # Active session notes (NOT COMMITTED)
```

## File Usage Guide

### session-notes.md (Committed)
**Purpose**: Historical record of completed development sessions

**When to use**:
- At the END of a development session
- When closing out a feature branch
- After completing a milestone

**What to document**:
- Session name and date
- What was accomplished
- Key findings and decisions made
- Outcomes (tests passing, features working)

**Example workflow**:
1. Complete your development session
2. Review scratch/working-notes.md
3. Extract key findings and decisions
4. Add a new session entry to session-notes.md
5. Commit both files together

### patterns-discovered.md (Committed)
**Purpose**: Catalog of recurring code patterns and solutions

**When to use**:
- When you discover a pattern that might recur
- After solving a tricky bug that could happen again
- When establishing a new coding convention

**What to document**:
- Pattern name and context
- Problem it solves
- Solution with code examples
- Related files that use this pattern

**Example workflow**:
1. Identify a recurring pattern during development
2. Document it immediately in patterns-discovered.md
3. Reference it in session-notes.md
4. AI will apply this pattern in future suggestions

### scratch/working-notes.md (NOT Committed)
**Purpose**: Active workspace for current development session

**When to use**:
- During active TDD cycles
- While debugging issues
- When fixing lint errors
- Throughout integration work

**What to document**:
- Current task and approach
- Real-time findings as you discover them
- Decisions you make and why
- Blockers you encounter
- Next steps to take

**Example workflow**:
1. Start development session
2. Open scratch/working-notes.md
3. Document as you work (live notes)
4. Update findings when tests fail/pass
5. At session end, don't commit this file
6. Instead, extract summaries to session-notes.md

## Integration with Development Workflows

### TDD Workflow Integration

**RED Phase (Tests Failing)**:
```
In scratch/working-notes.md:
- Document which test is failing
- Note the expected vs actual behavior
- Hypothesize about the cause
```

**GREEN Phase (Tests Passing)**:
```
In scratch/working-notes.md:
- Document what fix made tests pass
- Note if approach was different than expected
```

**REFACTOR Phase**:
```
If you discover a reusable pattern:
→ Document in patterns-discovered.md

At session end:
→ Summarize TDD cycle outcomes in session-notes.md
```

### Code Quality Workflow Integration

**During Linting**:
```
In scratch/working-notes.md:
- List categories of lint errors found
- Document systematic fix approach
- Note any patterns in the errors
```

**After Linting**:
```
If you discover a common mistake pattern:
→ Document in patterns-discovered.md

At session end:
→ Summarize linting outcomes in session-notes.md
```

### Integration Workflow Integration

**During Debugging**:
```
In scratch/working-notes.md:
- Document the issue symptoms
- List debugging steps taken
- Track hypotheses tested
- Record what actually fixed it
```

**After Debugging**:
```
If you discover a recurring bug pattern:
→ Document in patterns-discovered.md

At session end:
→ Summarize debugging findings in session-notes.md
```

## How AI Uses This Memory

When you ask GitHub Copilot for help, it can read these files to provide better suggestions:

### Example: Using Session Notes
```
You: "How did we handle API error responses before?"

AI reads session-notes.md:
"In Session 2024-01-15, you implemented centralized error handling 
middleware that returns consistent error formats..."
```

### Example: Using Discovered Patterns
```
You: "I need to initialize a new service array"

AI reads patterns-discovered.md:
"Based on the 'Service Initialization' pattern you documented, 
initialize as empty array [] not null..."
```

### Example: Continuing Active Work
```
You: "What was I working on and what's next?"

AI reads scratch/working-notes.md:
"You were fixing the toggle bug. Key finding: it always sets true 
instead of toggling. Next step: implement !todo.completed..."
```

## Best Practices

### ✅ DO:
- Write notes as you work (real-time in scratch/)
- Be specific about what worked and what didn't
- Include code snippets in pattern documentation
- Commit session-notes.md and patterns-discovered.md regularly
- Keep scratch/working-notes.md as active workspace
- Summarize at end of session

### ❌ DON'T:
- Wait until end of day to document findings
- Copy/paste entire files into notes
- Commit scratch/working-notes.md to git
- Document obvious patterns everyone knows
- Write vague notes like "fixed bug" without details
- Let session notes accumulate without summarizing

## Getting Started

1. **Start Your Session**:
   - Open `scratch/working-notes.md`
   - Fill in "Current Task" section
   - Document your approach

2. **During Development**:
   - Update "Key Findings" as you discover things
   - Record "Decisions Made" and why
   - Track "Blockers" you encounter

3. **End Your Session**:
   - Review scratch/working-notes.md
   - Extract key findings → session-notes.md
   - Document any patterns → patterns-discovered.md
   - Commit the historical files (not scratch)
   - Clear or leave scratch/ for next session

## Memory as a Learning Tool

This system turns development from a series of isolated tasks into a **cumulative learning experience**:

- **Week 1**: Discover patterns, document in real-time
- **Week 2**: Reference patterns, build on previous learnings
- **Week 3**: Patterns become second nature, documentation becomes reference
- **Week N**: New team members read memory to understand project evolution

The memory system makes AI assistance progressively better because it learns from your project's specific context and history.

---

**Remember**: The goal isn't perfect documentation—it's useful documentation that helps you and AI work better together tomorrow than you did today.
