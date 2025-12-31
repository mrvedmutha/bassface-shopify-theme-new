# JavaScript Development Best Practices

## ESLint Workflow

### Step 1: Check ESLint Installation

Before writing JavaScript, verify ESLint is installed:

```bash
npm list eslint
# or
npx eslint --version
```

If not installed, inform the human and request installation.

### Step 2: Run ESLint After Writing Code

After completing any JavaScript code:

```bash
npx eslint assets/section-hero-image.js
```

### Step 3: Fix Linting Errors

- Fix all reported errors
- Do NOT change the functionality while refactoring
- Preserve the original use case of every function
- If unsure about a fix, ask the human

### Step 4: Re-run ESLint

Verify all issues are resolved before finalizing.

---

## Module Pattern

All JavaScript must follow a module pattern to avoid global scope pollution.

### Basic Structure

```javascript
(function() {
  'use strict';

  // Private variables
  const SELECTORS = {
    container: '.hero',
    button: '.hero__button',
    image: '.hero__image'
  };

  // Private functions
  function init() {
    const containers = document.querySelectorAll(SELECTORS.container);
    containers.forEach(setupContainer);
  }

  function setupContainer(container) {
    const button = container.querySelector(SELECTORS.button);
    if (button) {
      button.addEventListener('click', handleButtonClick);
    }
  }

  function handleButtonClick(event) {
    // Handle click logic
  }

  // Initialize when DOM is ready
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
```

### For Shopify Section Events

```javascript
(function() {
  'use strict';

  const SECTION_TYPE = 'hero-image';

  function init(container) {
    // Initialize component
  }

  function destroy(container) {
    // Clean up event listeners
  }

  // Handle Shopify theme editor events
  document.addEventListener('shopify:section:load', function(event) {
    if (event.detail.sectionId && event.target.dataset.sectionType === SECTION_TYPE) {
      init(event.target);
    }
  });

  document.addEventListener('shopify:section:unload', function(event) {
    if (event.target.dataset.sectionType === SECTION_TYPE) {
      destroy(event.target);
    }
  });

  // Initial load
  document.querySelectorAll(`[data-section-type="${SECTION_TYPE}"]`).forEach(init);
})();
```

---

## Debugging with Console Logs

### When Adding Debug Logs

Always prefix with `// TODO:` comment so they can be found later:

```javascript
// TODO: Remove debug log
console.log('Button clicked:', event.target);

// TODO: Remove debug log
console.log('API response:', data);
```

### Important: Console Log Removal Policy

**Do NOT remove console logs on your own.**

Console logs should only be removed when:
1. The human explicitly tells you to remove them
2. The human confirms that everything is working correctly
3. The human gives clear instruction to clean up debug code

Until then, keep all `// TODO:` prefixed console logs in place.

### When Human Requests Cleanup

Once the human confirms everything works and asks to remove logs:

1. Search for all `// TODO:` comments
2. Remove those console.log statements
3. Run ESLint again to verify clean code

```bash
# Find all TODO comments
grep -r "// TODO:" assets/*.js
```

---

## Event Delegation

For dynamic content, use event delegation instead of direct binding:

```javascript
// Bad - won't work for dynamically added elements
document.querySelectorAll('.hero__button').forEach(button => {
  button.addEventListener('click', handleClick);
});

// Good - works for all current and future elements
document.addEventListener('click', function(event) {
  if (event.target.matches('.hero__button')) {
    handleClick(event);
  }
});
```

---

## API Interactions

When working with Shopify APIs or any external APIs:

1. **Always ask the human** for API documentation or expected behavior
2. Document the API endpoint being used
3. Handle errors gracefully
4. Show loading states to users

```javascript
async function fetchProductData(handle) {
  // API endpoint: /products/{handle}.js
  // Returns: Product JSON object
  // Note: Discuss with human if different endpoint needed

  try {
    const response = await fetch(`/products/${handle}.js`);
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    return await response.json();
  } catch (error) {
    // TODO: Remove debug log
    console.error('Failed to fetch product:', error);
    throw error;
  }
}
```

---

## File Naming Convention

JavaScript files in `assets/` must match their corresponding component:

| Liquid File | JavaScript File |
|-------------|-----------------|
| `section-hero-image.liquid` | `section-hero-image.js` |
| `block-product-card.liquid` | `block-product-card.js` |

---

## Refactoring Rules

When refactoring code (for linting or optimization):

### Do
- Fix syntax errors
- Improve variable naming for clarity
- Add missing semicolons
- Fix indentation
- Convert `var` to `const`/`let`

### Do NOT
- Change function logic
- Alter return values
- Modify parameter handling
- Remove or add functionality
- Change the use case of any function

### If Functionality Must Change

1. Stop and inform the human
2. Explain what needs to change and why
3. Wait for approval before proceeding

---

## Loading JavaScript

### In Liquid Files

```liquid
{{ 'section-hero-image.js' | asset_url | script_tag }}
```

### With Defer (Recommended)

```liquid
<script src="{{ 'section-hero-image.js' | asset_url }}" defer></script>
```

### For Theme Editor Support

Add data attributes for section identification:

```liquid
<section
  class="hero"
  data-section-type="hero-image"
  data-section-id="{{ section.id }}"
>
```

---

## Common Mistakes to Avoid

### Don't Pollute Global Scope

```javascript
// Bad
var heroButton = document.querySelector('.hero__button');
function handleClick() {}

// Good
(function() {
  const heroButton = document.querySelector('.hero__button');
  function handleClick() {}
})();
```

### Don't Forget Null Checks

```javascript
// Bad
document.querySelector('.hero__button').addEventListener('click', handleClick);

// Good
const button = document.querySelector('.hero__button');
if (button) {
  button.addEventListener('click', handleClick);
}
```

### Don't Remove Console Logs Without Permission

```javascript
// Keep debug logs until human confirms removal
// TODO: Remove debug log
console.log('test');

// Only remove when human explicitly requests cleanup
```
