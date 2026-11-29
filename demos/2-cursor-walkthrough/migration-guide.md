# Migrating from .cursorrules to Modern Project Rules

## Why Migrate?
- `.cursorrules` is the legacy format: Cursor's current rules documentation no longer mentions it
- Project Rules (`.cursor/rules/*.mdc`) and `AGENTS.md` offer more flexibility and organization
- Better team collaboration with clearer structure
- More granular control over AI assistance

## Migration Steps

### Step 1: Understand Your Current .cursorrules
Review your existing `.cursorrules` file and categorize the rules:
- Code style guidelines
- Project-specific patterns
- Security requirements
- Architecture decisions

### Step 2: Create the New Structure
Pick one of two current options:

**Option A — Project Rules** (one `.mdc` file per topic, each with frontmatter):
```bash
mkdir -p .cursor/rules
touch .cursor/rules/project.mdc
```
You can also create a rule from Cursor: **Customize → Rules → New**.

**Option B — `AGENTS.md`** (plain markdown, no frontmatter): put an `AGENTS.md` file in the project root. Use this when you just want a list of instructions. See [`AGENTS.md`](AGENTS.md) in this folder for an example.

Note: a plain `.md` file inside `.cursor/rules/` is ignored. Rules there must be `.mdc` files with frontmatter.

### Step 3: Convert Your Rules

#### Old Format (.cursorrules):
```markdown
# Project Guidelines
style:
  indentation: 2 spaces
  quotes: single
  
architecture:
  - Use modular components
  - Implement error handling
  
security:
  - Never expose API keys
```

#### New Format (.cursor/rules/*.mdc):

`.cursor/rules/project.mdc` — applies to every request:
```markdown
---
description: Educational web development project guidelines
alwaysApply: true
---

You are working on an educational web development project.
Apply these guidelines to all code generation.

## Code Style
- Use 2-space indentation consistently
- Prefer single quotes for strings
- Use const/let, never var
- Add descriptive comments for learning

## Architecture
- Implement modular component structure
- Separate concerns (HTML, CSS, JS)
- Always include error handling
- Use progressive enhancement

## Security
- Never expose API keys in frontend code
- Validate all user inputs
- Use HTTPS for external requests
- Implement proper CORS handling
```

`.cursor/rules/javascript.mdc` — attached only when JavaScript files are in play:
```markdown
---
description: JavaScript conventions
globs: **/*.js
alwaysApply: false
---

- Use modern ES6+ syntax
- Include error boundaries
- Add JSDoc comments
```

`.cursor/rules/css.mdc` — attached only for CSS files:
```markdown
---
description: CSS conventions
globs: **/*.css
alwaysApply: false
---

- Use CSS custom properties
- Implement mobile-first design
```

### Step 4: Test the Migration
1. Open your project in Cursor
2. Test code generation with the new rules
3. Verify AI suggestions follow your guidelines
4. Adjust rules as needed

### Step 5: Remove Old File
Once satisfied with the new setup:
```bash
git rm .cursorrules
git add .cursor/rules   # or: git add AGENTS.md
git commit -m "Migrate to modern Cursor Project Rules"
```

## Advanced Features

### Multiple Rule Files
Organize rules by topic, one `.mdc` file each:
```
.cursor/
└── rules/
    ├── project.mdc    # Always applied
    ├── security.mdc   # Security-specific rules
    ├── style.mdc      # Code style guidelines
    └── testing.mdc    # Testing requirements
```
See [`modern-project-rules-example/.cursor/rules/`](modern-project-rules-example/.cursor/rules/) in this folder for two working rules.

### Rule Types
The frontmatter decides when a rule is used. Cursor shows four types:

| Type | Frontmatter |
|---|---|
| **Always Apply** | `alwaysApply: true` |
| **Apply Intelligently** (the agent decides from the description) | `description: ...`, `alwaysApply: false`, no `globs` |
| **Apply to Specific Files** | `globs: ...` (several patterns as one comma-separated value) |
| **Apply Manually** (only when you @-mention it) | no `description`, no `globs`, `alwaysApply: false` |

#### Always Apply
Rules that apply to every interaction:
```markdown
---
description: Core project principles
alwaysApply: true
---

Focus on educational value and code clarity.
Prefer simplicity over premature optimization.
```

#### Apply Intelligently
Context-specific rules the agent pulls in when the description matches the task:
```markdown
---
description: Rules for API integrations and handling API keys
alwaysApply: false
---

When working on API integrations:
- Never expose API keys
- Use environment variables
- Implement proper error handling
```

## Best Practices

1. **Start Simple**: Add a rule only when the agent keeps making the same mistake
2. **Keep Rules Concise**: Each rule should be actionable
3. **Use Clear Categories**: One topic per `.mdc` file
4. **Reference, Don't Copy**: Point to example files instead of pasting their contents
5. **Update Regularly**: Evolve rules with your project
6. **Document Why**: Explain the reasoning behind rules

## Rollback Plan
If you need to revert:
1. Keep a backup of your original `.cursorrules` file
2. Restore it with `git revert` on the migration commit
3. Don't rely on `.cursorrules` long-term: it is legacy and absent from Cursor's current docs

## Common Migration Issues

### Issue: Rules Not Being Applied
**Solution**: Make sure each rule is a `.mdc` file inside `.cursor/rules/` (in the project root) and starts with a `---` frontmatter block. Plain `.md` files there are ignored; use a root `AGENTS.md` for plain markdown.

### Issue: Too Many Rules
**Solution**: Split into multiple files by category

### Issue: Conflicting Rules
**Solution**: Move context-specific rules into their own `.mdc` files with `globs` (Apply to Specific Files) or a clear `description` (Apply Intelligently)

## Example: Complete Migration

### Before (.cursorrules):
```markdown
# Quiz App Rules
- Use vanilla JavaScript only
- Mobile-first design
- Save data locally
- Descriptive variable names
```

### After (.cursor/rules/quiz-app.mdc):
```markdown
---
description: Educational quiz application in vanilla JavaScript
alwaysApply: true
---

You are helping build an educational quiz application.
This is a learning project using vanilla JavaScript.

## Technical Requirements
- Use only HTML, CSS, and vanilla JavaScript
- No external dependencies or frameworks
- Implement local storage for data persistence
- Ensure mobile-first responsive design

## Code Quality
- Use descriptive variable and function names
- Add comments explaining complex logic
- Follow consistent indentation (2 spaces)
- Implement proper error handling
```

### After (.cursor/rules/quiz-questions.mdc):
```markdown
---
description: Rules for creating and validating quiz questions
alwaysApply: false
---

When creating quiz questions:
- Validate all user inputs
- Provide clear feedback
- Include accessibility features
```

### Or, the same thing as a root AGENTS.md:
```markdown
# Quiz App Rules
- Use only HTML, CSS, and vanilla JavaScript (no frameworks)
- Mobile-first responsive design
- Save data locally with localStorage
- Descriptive variable names, 2-space indentation
- When creating quiz questions: validate inputs, give clear feedback, include accessibility features
```

## Next Steps
1. Start with a simple migration
2. Test thoroughly
3. Gradually add more sophisticated rules
4. Share successful patterns with your team