# Developer References - General

This folder contains best practice guidelines for Shopify theme development. Read only the files relevant to your current task.

## When to Read Each File

| File | Read When |
|------|-----------|
| [liquid.md](liquid.md) | Creating sections, blocks, snippets, or working with Liquid templates |
| [css.md](css.md) | Writing styles, creating CSS files, or fixing styling issues |
| [javascript.md](javascript.md) | Writing JS functionality, debugging, or fixing JS-related bugs |

## Code Review Checklist

Before considering any task complete, verify:

### Liquid
- [ ] File naming follows 3-word convention
- [ ] Schema uses translation keys (`t:`)
- [ ] Appropriate component type chosen (section/block/snippet)
- [ ] LiquidDoc header included where required

### CSS
- [ ] BEM classes used consistently
- [ ] External CSS file created in `assets/` if needed
- [ ] CSS custom properties follow naming convention
- [ ] No inline styles unless absolutely necessary

### JavaScript
- [ ] ESLint passes with no errors
- [ ] Debug `console.log` statements have `// TODO:` prefix
- [ ] No functionality changes during refactoring
- [ ] Module pattern followed

### Performance
- [ ] Images use appropriate `image_url` widths
- [ ] Critical styles in `{% stylesheet %}` tags
- [ ] Non-critical CSS in external files
- [ ] Lazy loading implemented where appropriate
