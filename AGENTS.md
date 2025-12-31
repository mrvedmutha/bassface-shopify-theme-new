# Project Documentation

🚨 **MANDATORY**: YOU MUST CALL "learn_shopify_api" ONCE WHEN WORKING WITH LIQUID THEMES.

---

## Agent Workflow

This project uses a 4-agent workflow for development. Each agent has strict boundaries and must not deviate from their role.

### Agent Flow

```
┌──────────┐    ┌───────────┐    ┌──────────┐    ┌─────────────┐
│ PLANNER  │ -> │ DEVELOPER │ -> │  TESTER  │ -> │ INTERPRETER │
└──────────┘    └───────────┘    └──────────┘    └─────────────┘
```

### How to Use Agents

Run agents using slash commands:

```
/planner [task description]
/developer [component name]
/tester [component name]
/interpreter [component name]
```

### Agent Responsibilities

| Agent | Does | Does NOT |
|-------|------|----------|
| **Planner** | Talks with human, writes technical docs in `docs/prototype/` | Write code, test, version control |
| **Developer** | Reads planner docs, writes Liquid/JS/CSS code, writes testing-notes.md | Gather requirements, write tests, version control |
| **Tester** | Reads testing-notes.md, writes Playwright test cases | Write app code, execute tests, version control |
| **Interpreter** | Executes tests, talks with human, writes fix requests, handles git | Write app code, write test cases, gather initial requirements |

### Documentation Structure

All planning documents go in `docs/prototype/` with this naming:
- Sections: `docs/prototype/section-[name]/`
- Snippets: `docs/prototype/snippet-[name]/`
- Blocks: `docs/prototype/block-[name]/`

Each folder contains:
- `overview.md` - What is being built
- `design.md` - Visual specifications
- `implementation.md` - Technical approach
- `acceptance-criteria.md` - Definition of done
- `testing-notes.md` - What to test (written by Developer)
- `test-cases.md` - Playwright tests (written by Tester)
- `test-results.md` - Execution results (written by Interpreter)
- `fix-requests.md` - Bug fixes needed (written by Interpreter if issues found)

### Version Control

The Interpreter handles version control ONLY after human approval:
- Branch naming: `feature/section-[name]`, `feature/snippet-[name]`, `feature/block-[name]`
- Commits go to feature branch first
- Merge to main after approval

---

## Shopify Theme Development References

All Shopify-specific documentation has been organized into focused reference files:

### 📁 `.claude/references/shopify/`

- **[architecture.md](./.claude/references/shopify/architecture.md)** - Theme structure, directory organization, and component types (sections, blocks, snippets, layouts)

- **[liquid-reference.md](./.claude/references/shopify/liquid-reference.md)** - Complete Liquid syntax reference including delimiters, operators, filters, objects, and tags

- **[schema-best-practices.md](./.claude/references/shopify/schema-best-practices.md)** - Guidelines for defining `{% schema %}` tags in sections and blocks

- **[translations.md](./.claude/references/shopify/translations.md)** - Translation development standards and best practices for internationalization

- **[localization.md](./.claude/references/shopify/localization.md)** - Localization file structure and locale file organization

- **[code-examples.md](./.claude/references/shopify/code-examples.md)** - Example implementations of snippets, blocks, and sections

### Quick Reference

When working on Shopify theme development:
- Building components? → See `architecture.md` and `code-examples.md`
- Writing Liquid code? → See `liquid-reference.md`
- Adding settings? → See `schema-best-practices.md`
- Adding text? → See `translations.md` and `localization.md`

---

## Additional References

Other development references are available in `.claude/references/`:
- `css.md` - CSS guidelines and best practices
- `general.md` - General development standards
- `javascript.md` - JavaScript guidelines
- `liquid.md` - Additional Liquid documentation
