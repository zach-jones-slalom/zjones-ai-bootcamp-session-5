# Patterns Discovered

Catalog of recurring code patterns, solutions, and conventions discovered during development. These patterns help AI provide consistent, project-specific suggestions.

**Purpose**: Accumulated learnings that guide future implementation decisions.

---

## Pattern Template

Use this template when documenting new patterns:

```markdown
## Pattern: [Name]

**Context**: When and where this pattern applies

**Problem**: What issue this pattern solves

**Solution**: How to implement this pattern

**Example**:
\`\`\`javascript
// Code example showing the pattern
\`\`\`

**Related Files**: Files that use or demonstrate this pattern

**Alternatives Considered**: Other approaches tried and why this was chosen

---
```

---

## Documented Patterns

## Pattern: Service Array Initialization

**Context**: When initializing in-memory data structures for REST APIs (backend services)

**Problem**: Initializing arrays as `null` or leaving them undefined causes runtime errors when array methods (map, filter, find) are called before any data is added.

**Solution**: Always initialize service arrays as empty arrays `[]`, never as `null` or `undefined`.

**Example**:
```javascript
// ✅ CORRECT: Initialize as empty array
let todos = [];

// ❌ WRONG: Initialize as null
let todos = null; // Will cause: Cannot read property 'map' of null

// ❌ WRONG: Leave undefined
let todos; // Will cause: Cannot read property 'map' of undefined
```

**Related Files**:
- [packages/backend/src/app.js](../../packages/backend/src/app.js) - Todo service implementation

**Alternatives Considered**:
- **Null with defensive checks**: Could initialize as null and add `if (!todos)` checks everywhere, but this adds unnecessary complexity and is error-prone
- **Lazy initialization**: Could initialize on first use, but empty array is simpler and clearer

**Why This Matters**: This pattern prevents a common class of initialization bugs and makes code more predictable. Empty arrays are the natural "no data" state for collections.

---

*Add new patterns above this line, most recent first*
