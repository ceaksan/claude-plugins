---
description: Comprehensive code review with coding standards and best practices
---

# Review Command - Code Quality Review

Perform comprehensive code review following CODING_STANDARDS and quality metrics.

## Usage

```
/review <file_path>
/review <file_path> <focus_area>
```

**Examples:**
- `/review src/components/ProductCard.jsx`
- `/review src/hooks/useProduct.js Performance`
- `/review src/pages/UserProfile.jsx All`

## Review Checklist

### 1. P0 Rules Compliance

```markdown
## P0 Rules (NEVER BREAK)

[ ] NO hardcoded text
    - All text uses t('key')
    - No fallback values: t('key') || 'text'

[ ] NO emojis in code
    - Using Lucide React icons instead
    - No emoji characters (🎉, 📦, etc.)

[ ] NO text separators
    - No '•' or '|' characters
    - Using CSS dividers: <div className="h-1 w-1 rounded-full bg-gray-300" />

[ ] NO invalid HTML
    - No <p><div> (block in inline)
    - Proper element nesting

[ ] UNIQUE data-testid
    - All divs have data-testid
    - All sections have data-testid
    - Format: {component}-{purpose}-{identifier}
```

### 2. Code Quality Metrics

```markdown
## Metrics Check

[ ] Line Length
    - Python: ≤ 88 characters
    - JavaScript/React: ≤ 100 characters

[ ] Function Complexity
    - Lines: 20-50 (Python), 50-150 (JavaScript)
    - Cyclomatic complexity: ≤ 10

[ ] Component Size
    - React components: ≤ 300 lines
    - Hooks: ≤ 60 lines
    - Files: ≤ 500 lines

[ ] State Management
    - useState count: < 10 per component
    - useEffect count: < 5 per component
```

### 3. Component Structure (React)

```markdown
## React Component Checklist

[ ] Import Organization
    - React imports first
    - Third-party libraries second
    - Local imports last
    - Alphabetically sorted within groups

[ ] Props Destructuring
    - Destructured in function parameters
    - Default values provided
    - Example: ({ title, onClick, isLoading = false })

[ ] Hook Ordering
    - useLanguage/useTranslation at top
    - useState declarations
    - useEffect hooks
    - useCallback/useMemo
    - Custom hooks last

[ ] Event Handlers
    - Named with 'handle' prefix
    - Using useCallback for optimization
    - Example: const handleClick = useCallback(() => {...}, [deps])

[ ] Computed Values
    - Using useMemo for expensive calculations
    - Dependencies array correct
```

### 4. Styling (Tailwind CSS)

```markdown
## Tailwind Checklist

[ ] Class Order
    - Layout (flex, grid)
    - Spacing (p-, m-, gap-)
    - Sizing (w-, h-)
    - Typography (text-, font-)
    - Colors (bg-, text-)
    - Effects (rounded-, shadow-, hover:, dark:)

[ ] Dark Mode
    - All colors have dark: variants
    - Example: bg-white dark:bg-slate-900

[ ] Responsive
    - Mobile-first approach
    - Using sm:, md:, lg: breakpoints

[ ] Brand Colors
    - Primary CTA: bg-indigo-600
    - Success: bg-emerald-500
    - Error: bg-rose-500
    - Warning: bg-yellow-400
```

### 5. Icons (Lucide)

```markdown
## Icon Checklist

[ ] Import from lucide-react
    - Example: import { Save, Trash2 } from 'lucide-react'

[ ] Size Classes
    - Small: w-4 h-4 (16px)
    - Default: w-5 h-5 (20px)
    - Large: w-6 h-6 (24px)

[ ] Stroke Width
    - Default: 1.5px (implicit)
    - Explicit: strokeWidth={1.5}
```

### 6. Internationalization

```markdown
## i18n Checklist

[ ] All text translated
    - Using t('key') everywhere
    - No hardcoded strings

[ ] Translation Keys
    - Namespaced: 'component.action'
    - Descriptive: 'product.add_to_cart' not 'button1'

[ ] Interpolation
    - Using template: t('key', { variable })
    - Example: t('cart.items_count', { count })

[ ] Turkish Character Handling
    - Using toTurkishTitleCase for city names
    - Proper İ/i, I/ı conversion
```

### 7. Error Handling

```markdown
## Error Handling Checklist

[ ] Try-Catch Blocks
    - Async operations wrapped
    - Error messages translated
    - Toast notifications shown

[ ] Loading States
    - useState for loading
    - Button disabled during load
    - Loader icon shown

[ ] Error States
    - Error messages user-friendly
    - Fallback UI provided
    - No silent failures
```

### 8. Performance

```markdown
## Performance Checklist

[ ] Memoization
    - useMemo for expensive calculations
    - useCallback for stable function refs
    - React.memo for pure components

[ ] Code Splitting
    - Large pages lazy loaded
    - Route-level splitting

[ ] Bundle Size
    - No unnecessary dependencies
    - Tree-shaking friendly imports
    - Example: import { Button } from '@/components' not import * as Components
```

### 9. Security

```markdown
## Security Checklist

[ ] IDOR Prevention
    - Backend checks ownership
    - No user-controlled IDs in URLs without validation

[ ] Input Sanitization
    - Controlled components
    - No dangerouslySetInnerHTML without sanitization

[ ] Sensitive Data
    - No console.log(user.email)
    - No exposing API keys
    - No logging PII
```

### 10. Accessibility

```markdown
## Accessibility Checklist

[ ] Keyboard Navigation
    - Tab order logical
    - Enter/Space on buttons
    - Esc to close modals

[ ] Screen Reader
    - aria-label on icon-only buttons
    - aria-describedby for errors
    - Semantic HTML (button, not div onclick)

[ ] Focus Management
    - Focus visible on interactive elements
    - Focus trap in modals
    - Focus returns after modal close
```

## Review Workflow

### Step 1: Read File

```bash
# Read the file
cat <file_path>

# Get stats
wc -l <file_path>
grep -c "useState" <file_path>  # For React
grep -c "useEffect" <file_path>  # For React
```

### Step 2: Run Analysis

```bash
# ESLint check (JavaScript/React)
npx eslint <file_path>

# Complexity check
npx eslint <file_path> --rule 'complexity: ["error", 10]'

# TypeScript check (if .ts/.tsx)
npx tsc --noEmit <file_path>
```

### Step 3: Review Against Checklist

Go through each section of review checklist and report findings:

```markdown
## Code Review: <file_path>

### P0 Rules ✅/❌
- ✅ NO hardcoded text (all using t())
- ❌ Found 2 emojis on lines 45, 67 → Use Lucide icons
- ✅ NO text separators
- ✅ Valid HTML nesting
- ⚠️  Missing data-testid on div (line 34)

### Code Quality ✅/❌
- Lines: 287 (within limit ✅)
- Complexity: 12 (exceeds 10 ⚠️)
- useState count: 8 (acceptable ✅)

### Component Structure ✅/❌
- ✅ Imports organized correctly
- ⚠️  Props not destructured (line 12)
- ✅ Hook ordering correct
- ❌ Missing useCallback on handleClick (line 45)

### Performance ✅/❌
- ⚠️  Expensive calculation not memoized (line 78)
- ✅ Component uses React.memo
- ✅ No unnecessary re-renders

### Accessibility ✅/❌
- ✅ Keyboard navigation works
- ❌ Missing aria-label on icon button (line 123)
- ✅ Focus management correct
```

### Step 4: Provide Recommendations

```markdown
## Recommendations

### Critical (Fix Immediately)
1. **Remove emojis (lines 45, 67)**
   ```jsx
   // ❌ WRONG
   <span>🎉 Success!</span>

   // ✅ CORRECT
   import { CheckCircle } from 'lucide-react';
   <span><CheckCircle className="h-4 w-4" /> {t('common.success')}</span>
   ```

2. **Add aria-label (line 123)**
   ```jsx
   <button onClick={handleDelete} aria-label={t('common.delete')}>
     <Trash2 className="h-4 w-4" />
   </button>
   ```

### Important (Fix Soon)
1. **Reduce complexity (line 78-95)**
   - Extract to separate function
   - Use early returns
   - Simplify conditional logic

2. **Add useCallback (line 45)**
   ```jsx
   const handleClick = useCallback(() => {
     setOpen(true);
   }, []);
   ```

### Nice to Have (Optimize)
1. **Memoize calculation (line 78)**
   ```jsx
   const total = useMemo(() => {
     return items.reduce((sum, item) => sum + item.price, 0);
   }, [items]);
   ```
```

### Step 5: Calculate Score

```
Score = (
  P0_compliance * 0.4 +
  code_quality * 0.2 +
  performance * 0.2 +
  accessibility * 0.2
)

Rating:
90-100: Excellent ⭐⭐⭐⭐⭐
80-89: Good ⭐⭐⭐⭐
70-79: Acceptable ⭐⭐⭐
60-69: Needs Improvement ⭐⭐
<60: Major Issues ⭐
```

### Step 6: Summary Report

```markdown
## Review Summary

**File:** src/components/ProductCard.jsx
**Score:** 78/100 ⭐⭐⭐ (Acceptable)
**Priority:** Medium

### Issues Found
- 🔴 Critical: 2 (emojis, missing aria-label)
- 🟡 Important: 2 (complexity, useCallback)
- 🔵 Nice to Have: 1 (memoization)

### Strengths
- ✅ Clean component structure
- ✅ Good import organization
- ✅ Proper i18n usage
- ✅ Dark mode support

### Action Items
1. Remove emojis (lines 45, 67) → Replace with Lucide icons
2. Add aria-label to icon button (line 123)
3. Reduce complexity in processData function (lines 78-95)
4. Add useCallback to event handlers

**Estimated Time:** 30 minutes
```

## Focus Areas

If user specifies focus area in `$ARGUMENTS`, prioritize that section:

- **Performance:** Memoization, code splitting, bundle size
- **Accessibility:** Keyboard nav, screen readers, ARIA
- **Security:** IDOR, input sanitization, sensitive data
- **i18n:** Translation keys, Turkish handling
- **P0 Rules:** Emojis, hardcoded text, HTML validity
- **All:** Complete review (default)

## Important Notes

- Review is **non-blocking** (informational only)
- Prioritize P0 rules (critical)
- Provide specific line numbers
- Include code examples in recommendations
- Calculate objective score
- Be constructive, not critical
