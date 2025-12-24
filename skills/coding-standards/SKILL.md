---
name: coding-standards
description: React and Django coding standards, P0 rules, Tailwind patterns, component structure, and code quality guidelines. Use when writing code, reviewing code, creating components, or enforcing best practices.
allowed-tools: Read, Edit, Write, Grep, Glob
---

# Coding Standards & Best Practices

Comprehensive coding standards for React and Django development with Tailwind CSS.

## P0 Rules (NEVER BREAK)

### 1. NO Hardcoded Text

**ALWAYS use i18n keys:**

```jsx
// ❌ WRONG
<button>Save</button>
<p>Showing {count} results</p>

// ✅ CORRECT
import { useLanguage } from '@/hooks/useLanguage';

const { t } = useLanguage();

<button>{t('common.save')}</button>
<p>{t('search.results_count', { count })}</p>
```

**NO fallback values:**
```jsx
// ❌ WRONG
<span>{t('profile.title') || 'Profile'}</span>

// ✅ CORRECT
<span>{t('profile.title')}</span>
// If key missing, fix in lang.json
```

### 2. NO Emojis in Code

**Use Lucide React icons instead:**

```jsx
// ❌ WRONG
<span>🎉 Success!</span>
<div>{isShipping ? '📦' : '📍'}</div>

// ✅ CORRECT
import { CheckCircle, Package, MapPin } from 'lucide-react';

<span className="flex items-center gap-2">
  <CheckCircle className="h-4 w-4" />
  {t('common.success')}
</span>

{isShipping ? <Package className="h-4 w-4" /> : <MapPin className="h-4 w-4" />}
```

### 3. NO Text Separators

**Use CSS dividers:**

```jsx
// ❌ WRONG
<span className="text-gray-400">•</span>
<span> | </span>

// ✅ CORRECT
<div className="h-1 w-1 rounded-full bg-gray-300" />
```

### 4. NO Invalid HTML

**Block elements cannot be inside inline elements:**

```jsx
// ❌ WRONG - <p> cannot contain <div>
<p><div>Content</div></p>

// ✅ CORRECT
<div><div>Content</div></div>
```

### 5. UNIQUE data-testid

**ALL divs and sections MUST have unique data-testid:**

```jsx
// ✅ CORRECT
<div data-testid="user-profile-wrapper-seller">
  <section data-testid="user-profile-stats-section">
    <div data-testid="user-profile-stats-sales">{sales}</div>
    <div data-testid="user-profile-stats-products">{products}</div>
  </section>
</div>
```

**Format:** `{component}-{purpose}-{identifier}`

## Component Structure

### File Naming Conventions

```
PascalCase.jsx     → React Components
camelCase.js       → Hooks, utilities
kebab-case.json    → Config files, locales
SCREAMING_CASE.md  → Documentation
```

### Standard Component Template

```jsx
import React from 'react';
import { Icon } from 'lucide-react';
import { useLanguage } from '../context/LanguageContext';
// Other imports...

const ComponentName = ({ prop1, prop2 }) => {
  const { t } = useLanguage();

  // 1. Hooks first
  // 2. State declarations
  // 3. Effects
  // 4. Event handlers
  // 5. Computed values
  // 6. Render helpers

  return (
    <div data-testid="component-name-wrapper">
      {/* JSX */}
    </div>
  );
};

export default ComponentName;
```

### Props Best Practices

```jsx
// ✅ GOOD - Destructure in parameters with defaults
const Component = ({ title, onSubmit, isLoading = false }) => {

// ❌ AVOID - Destructure in body
const Component = (props) => {
  const { title, onSubmit } = props;
```

## Tailwind CSS Patterns

### Class Order Convention

**Layout → Spacing → Sizing → Typography → Colors → Effects**

```jsx
className="flex items-center gap-2 p-4 w-full text-sm font-medium text-gray-700 bg-white rounded-lg shadow-sm hover:bg-gray-50 transition-colors"
```

### Dark Mode Support

**Always include dark variants:**

```jsx
className="bg-white dark:bg-slate-900 text-gray-900 dark:text-white"
```

### Responsive Design

**Mobile-first approach:**

```jsx
className="flex-col sm:flex-row md:items-center lg:gap-4"
```

### Brand Colors

| Purpose | Color | Hex | Tailwind |
|---------|-------|-----|----------|
| Primary CTA | Electric Indigo | #4F46E5 | `bg-indigo-600` |
| Success/Affirmations | Emerald | #10B981 | `bg-emerald-500` |
| Errors/Alerts | Soft Rose | #F43F5E | `bg-rose-500` |
| Warnings | Yellow | #EAB308 | `bg-yellow-400` |
| Dark Background | Slate-900 | #0F172A | `bg-slate-900` |

**Usage:**
```jsx
// CTAs
<button className="bg-indigo-600 hover:bg-indigo-700 active:bg-indigo-800">

// Success
<div className="bg-emerald-500 text-white">

// Errors
<div className="bg-rose-500 text-white">

// Warnings
<div className="bg-yellow-400 text-gray-900">
```

## Lucide Icons

### Standard Sizes

```jsx
import { Save, Trash2, ChevronRight } from 'lucide-react';

<Save className="w-4 h-4" />  // 16px - Small icons
<Save className="w-5 h-5" />  // 20px - Default
<Save className="w-6 h-6" />  // 24px - Large icons
```

### Style Guidelines

- Thin stroke (default 1.5px)
- Rounded corners
- NO filled variants
- Use `strokeWidth={1.5}` explicitly if needed

## Error Handling

### Try-Catch with Toast Pattern

```jsx
import { useToast } from '@/hooks/useToast';

const { addToast } = useToast();
const { t } = useLanguage();

try {
  await api.post('/action/');
  addToast(t('success.message'), 'success');
} catch (error) {
  const message = error.response?.data?.error || t('error.generic');
  addToast(message, 'error');
}
```

### Loading States

```jsx
import { Loader2 } from 'lucide-react';

const [loading, setLoading] = useState(false);

const handleAction = async () => {
  setLoading(true);
  try {
    await api.post('/action/');
  } finally {
    setLoading(false);
  }
};

<button disabled={loading} className="...">
  {loading ? (
    <Loader2 className="h-4 w-4 animate-spin" />
  ) : (
    t('common.save')
  )}
</button>
```

## Performance Optimization

### Memoization Patterns

```jsx
import { useMemo, useCallback } from 'react';

// useMemo for expensive computations
const total = useMemo(() => {
  return items.reduce((sum, item) => sum + item.price, 0);
}, [items]);

// useCallback for stable function references
const handleClick = useCallback(() => {
  setOpen(true);
}, []);

// React.memo for components
const ProductCard = memo(function ProductCard({ product }) {
  return <div>{product.name}</div>;
});
```

### Code Splitting

```jsx
import { lazy, Suspense } from 'react';

// Route-level code splitting
const ProductDetail = lazy(() => import('./pages/ProductDetail'));

<Suspense fallback={<Loading />}>
  <ProductDetail />
</Suspense>
```

## Turkish Text Utilities

### Turkish Title Casing

**ALWAYS use `toTurkishTitleCase` for Turkish text:**

```jsx
import { toTurkishTitleCase } from '@/utils/textUtils';

// ❌ WRONG - JavaScript's default behavior breaks Turkish
'İSTANBUL'.toLowerCase()     // 'i̇stanbul' (incorrect)
'ESKİŞEHİR'.toLowerCase()    // 'eski̇şehi̇r' (incorrect)

// ✅ CORRECT - Proper Turkish character support
toTurkishTitleCase('İSTANBUL')     // 'İstanbul'
toTurkishTitleCase('ESKİŞEHİR')    // 'Eskişehir'
toTurkishTitleCase('MUĞLA')        // 'Muğla'
```

**Use cases:**
- City names (location display)
- User names
- Category titles
- Backend data in UPPERCASE

**Character mapping:**
```
İ → i
I → ı
Ş → ş
Ğ → ğ
Ü → ü
Ö → ö
Ç → ç
```

## Security Best Practices

### IDOR Prevention

**Always check ownership on backend:**

```python
# Django view
if instance.owner != request.user:
    raise PermissionDenied()
```

### Input Validation

**Use controlled components:**

```jsx
// React automatically escapes
<input
  value={value}
  onChange={e => setValue(e.target.value)}
/>

<div>{userContent}</div>  // Safe, auto-escaped
```

### Sensitive Data

```jsx
// ❌ NEVER log sensitive data
console.log(user.email);
console.log(user.password);

// ✅ ONLY log safe identifiers
console.log(user.id);
console.log(user.publicId);
```

## Code Quality Metrics

### Line Length Limits

| Language | Max Length | Tool |
|----------|------------|------|
| Python | 88 chars | Black, Ruff |
| React/JS | 100 chars | Prettier, ESLint |

### Complexity Limits

| Metric | Limit | Refactor Signal |
|--------|-------|-----------------|
| Function lines | 20-50 (Py), 50-150 (JS) | 150+ |
| Component lines | 100-300 | 300+ |
| File lines | 100-400 | 500+ |
| Cyclomatic complexity | ≤10 | 15+ |

### Refactor Signals

```
⚠️  Function > 150 lines
⚠️  File > 500 lines
⚠️  Component > 300 lines
⚠️  Complexity > 15
⚠️  10+ useState in one component
⚠️  Function name contains "and"
```

## Git Commit Format

```
type: Short description

- Bullet point details
- Another detail

🤖 Generated with Claude Code

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

**Commit types:**
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `docs`: Documentation
- `style`: Formatting
- `test`: Tests
- `chore`: Maintenance

## Quick Reference

**P0 Rules Checklist:**
```
[ ] NO hardcoded text (use t('key'))
[ ] NO emojis (use Lucide icons)
[ ] NO text separators (use CSS dots)
[ ] NO invalid HTML (<p><div> forbidden)
[ ] UNIQUE data-testid on all divs/sections
```

**Component Creation Checklist:**
```
[ ] Props destructured in parameters
[ ] Hooks at top of function
[ ] Event handlers use useCallback
[ ] Expensive computations use useMemo
[ ] i18n for all text
[ ] Loading states implemented
[ ] Error handling with try-catch
[ ] Dark mode classes included
[ ] Responsive breakpoints applied
[ ] data-testid attributes added
```

**Before Commit:**
```
[ ] Line length ≤ 88 (Py) / 100 (JS)
[ ] No console.log statements
[ ] No sensitive data logged
[ ] Tests passing
[ ] TypeScript/ESLint errors resolved
```
