---
description: Execute zero-regression refactoring with 4-phase protocol
---

# Refactor Command - Safe Code Evolution

Execute comprehensive refactoring workflow following REFACTOR_PROTOCOL with zero-regression guarantee.

## Usage

```
/refactor <file_or_component>
/refactor <file_or_component> <reason>
```

**Examples:**
- `/refactor src/pages/UserProducts.jsx`
- `/refactor useListingManager Too complex (896 lines)`
- `/refactor ProductCard Split into smaller components`

## Pre-Flight Check

Before starting refactor, verify:

```markdown
## Can We Refactor?

[ ] Are ALL tests passing? (no red tests)
[ ] Is behavior working correctly? (no bugs)
[ ] Is production stable? (no ongoing incidents)
[ ] Do we have time? (deadline > 48 hours)
[ ] Is complexity high? (file >300 lines, complexity >10)
```

**If ANY answer is NO → Use /fix first, then refactor**

## Workflow

### Phase 1: Isolation (Baseline & Document)

#### Step 1.1: Analyze Current State

```bash
# Get file stats
FILE="$ARGUMENTS"
wc -l $FILE
grep -c "useState" $FILE
grep -c "useEffect" $FILE

# Run tests with coverage
npm run test -- --testNamePattern="$(basename $FILE .jsx)" --coverage

# Check complexity (if eslint configured)
npx eslint $FILE --format json | jq '.[] | .messages | length'
```

Report to user:
```
File: src/pages/UserProducts.jsx
Lines: 896
State hooks: 15
Effects: 8
Complexity: High (multiple responsibilities)

Refactor signals detected:
⚠️  File > 500 lines (896)
⚠️  10+ useState (15 found)
⚠️  Complexity likely > 10
```

#### Step 1.2: Document Behaviors to Preserve

```bash
mkdir -p .refactor

cat > .refactor/BEHAVIORS.md << 'EOF'
# Behaviors to Preserve: <Component Name>

## User Interactions
- [ ] Click "Add Product" → Opens modal
- [ ] Upload image → Shows preview, max 3 images
- [ ] Submit form → Loading state, success toast

## Business Logic
- [ ] 3-Slot Rule: Cannot create if slots full
- [ ] Credit deduction: Atomic, persistent unlock
- [ ] UNIVERSAL_CREDIT_RULE: Check unlock flag first

## UI States
- [ ] Loading: Spinner visible
- [ ] Error: Toast message (3 seconds)
- [ ] Success: Toast + redirect
- [ ] Empty state: "No products" message

## Internationalization
- [ ] Turkish language working
- [ ] English language working
- [ ] No hardcoded text

## Accessibility
- [ ] Keyboard navigation (Tab, Enter, Esc)
- [ ] Screen reader announcements
- [ ] Focus management
EOF
```

#### Step 1.3: Create Baseline

```bash
# Create rollback tag
TAG="REFACTOR-BASELINE-$(date +%Y%m%d-%H%M)"
git tag $TAG
git push origin $TAG

echo "✅ Baseline tagged: $TAG"

# Commit current state
git add .
git commit -m "refactor: Baseline before refactoring <Component>

Current state:
- Lines: <count>
- Complexity: <score>
- Tests: <passing/total>

Baseline tag: $TAG"
```

### Phase 2: Parallel Development

#### Step 2.1: Plan Refactor Strategy

Ask user:
```
How should we refactor this?

Options:
1. Feature Slices (split into hooks + components)
2. Component Composition (split into smaller components)
3. Hook Extraction (extract custom hooks)
4. Utility Functions (extract pure functions)

Recommended: <based on analysis>
```

#### Step 2.2: Create v2 Structure

**For hooks (Feature Slices):**
```bash
mkdir -p src/hooks/<feature-name>

# Create orchestrator hook
cat > src/hooks/<feature-name>/use<Feature>Manager.js << 'EOF'
import { use<Feature>Data } from './use<Feature>Data';
import { use<Feature>Actions } from './use<Feature>Actions';
import { use<Feature>Filters } from './use<Feature>Filters';

export function use<Feature>Manager(<params>) {
  const data = use<Feature>Data(<params>);
  const actions = use<Feature>Actions(<params>);
  const filters = use<Feature>Filters(data.items);

  return {
    ...data,
    ...actions,
    ...filters,
  };
}
EOF

# Create barrel export
cat > src/hooks/<feature-name>/index.js << 'EOF'
export { use<Feature>Manager } from './use<Feature>Manager';
export { use<Feature>Data } from './use<Feature>Data';
export { use<Feature>Actions } from './use<Feature>Actions';
export { use<Feature>Filters } from './use<Feature>Filters';
EOF
```

**For components (Composition):**
```bash
mkdir -p src/features/<feature-name>/components

# Create smaller components
touch src/features/<feature-name>/components/<Feature>Header.jsx
touch src/features/<feature-name>/components/<Feature>List.jsx
touch src/features/<feature-name>/components/<Feature>Card.jsx
touch src/features/<feature-name>/components/<Feature>EmptyState.jsx

# Barrel export
cat > src/features/<feature-name>/components/index.js << 'EOF'
export { <Feature>Header } from './<Feature>Header';
export { <Feature>List } from './<Feature>List';
export { <Feature>Card } from './<Feature>Card';
export { <Feature>EmptyState } from './<Feature>EmptyState';
EOF
```

#### Step 2.3: Implement v2

Guide user through implementation with preservation checklist:

```markdown
## Implementation Checklist

### Extract Logic
- [ ] Data fetching → use<Feature>Data.js
- [ ] State management → useState in appropriate hook
- [ ] Event handlers → use<Feature>Actions.js
- [ ] Filters/sorting → use<Feature>Filters.js

### Extract UI
- [ ] Header section → <Feature>Header.jsx
- [ ] List rendering → <Feature>List.jsx
- [ ] Item cards → <Feature>Card.jsx
- [ ] Empty state → <Feature>EmptyState.jsx

### Preserve (CRITICAL)
- [ ] All business logic intact (credit checks, slot limits)
- [ ] All micro-interactions (loading, toasts, animations)
- [ ] All i18n calls (t('key'))
- [ ] All accessibility (aria-labels, keyboard nav)
- [ ] All data-testid attributes
```

#### Step 2.4: Write Parity Tests

```jsx
// tests/<Component>.parity.test.jsx
import { renderHook } from '@testing-library/react-hooks';
import { render, screen } from '@testing-library/react';
import { <Original> } from '../<Original>';
import { <Refactored> } from '../<Refactored>';

describe('<Component> parity', () => {
  it('v2 renders same output as v1', () => {
    const { container: v1 } = render(<Original {...props} />);
    const { container: v2 } = render(<Refactored {...props} />);

    // Compare key elements
    expect(v2.querySelector('[data-testid="header"]')).toBeTruthy();
    expect(v2.querySelectorAll('[data-testid="item"]').length)
      .toBe(v1.querySelectorAll('[data-testid="item"]').length);
  });

  it('v2 handles same interactions as v1', async () => {
    const onSubmit = jest.fn();
    const { getByRole } = render(<Refactored onSubmit={onSubmit} />);

    fireEvent.click(getByRole('button', { name: /submit/i }));

    await waitFor(() => {
      expect(onSubmit).toHaveBeenCalledTimes(1);
    });
  });
});
```

### Phase 3: Canary Deployment

#### Step 3.1: Add Feature Flag

```jsx
// In component file
import { useFeatureFlag } from '@/hooks/useFeatureFlag';
import { <Original> } from './<Original>';
import { <Refactored> } from './<Refactored>';

export default function <Component>Wrapper(props) {
  const useV2 = useFeatureFlag('<component>-refactor-v2', {
    percentage: 10,  // Start with 10%
  });

  return useV2
    ? <Refactored {...props} />
    : <Original {...props} />;
}
```

#### Step 3.2: Gradual Rollout Schedule

```
Day 1:  10% → Deploy, monitor metrics
Day 3:  25% → Check error rates, user feedback
Day 5:  50% → Validate performance, business metrics
Day 7: 100% → Full rollout (if all passing)
```

### Phase 4: Validation & Cleanup

#### Step 4.1: Success Criteria Check

```markdown
## Refactor Success Criteria

### Tests (30%)
- [ ] All tests passing (100%)
- [ ] Coverage ≥ 95%
- [ ] Parity tests passing
- [ ] No new console warnings

### Performance (20%)
- [ ] Render time ≤ +10% (vs baseline)
- [ ] Bundle size ≤ +5%
- [ ] Memory usage ≤ +10%

### Business Metrics (20%)
- [ ] Conversion rate ≤ ±1%
- [ ] User engagement stable
- [ ] Feature usage unchanged

### Error Monitoring (20%)
- [ ] Error rate ≤ 0.5%
- [ ] No new error types
- [ ] Sentry quiet

### User Experience (10%)
- [ ] Loading states work
- [ ] Error messages clear
- [ ] Micro-interactions preserved
- [ ] i18n working (tr + en)
- [ ] Keyboard navigation intact
```

#### Step 4.2: Calculate Confidence Score

```python
confidence = (
    test_coverage * 0.3 +
    parity_tests * 0.3 +
    error_rate_improvement * 0.2 +
    performance * 0.2
)

# Thresholds:
# ≥ 90%: Full rollout immediately
# 85-89%: Canary only, monitor 7 days
# < 85%: Rollback required
```

#### Step 4.3: Cleanup (If Successful)

```bash
# After 7 days of 100% stability

# Remove old version
git rm src/components/<Original>.jsx

# Rename v2 to main
git mv src/components/<Refactored>.jsx src/components/<Component>.jsx

# Remove feature flag
# (edit component to remove wrapper)

# Clean up test files
git rm tests/<Component>.parity.test.jsx

# Update vite.config.js entry points if needed

# Commit cleanup
git add .
git commit -m "refactor: Complete <Component> refactoring cleanup

- Removed old version
- Feature flag removed
- Parity tests removed (no longer needed)
- Confidence: <score>%

Results:
- Lines: <old> → <new> (<percent>% reduction)
- Complexity: <old> → <new>
- Tests: All passing

Baseline tag: $TAG"
```

## Rollback Protocol

### When to Rollback

```
Confidence < 85%
OR Error rate > 2%
OR Business metric drop > 5%
OR User complaints > 10
OR Production incident
```

### Immediate Rollback

```bash
#!/bin/bash
# .refactor/rollback.sh

echo "🔄 Initiating rollback..."

# 1. Disable feature flag
curl -X POST $FEATURE_FLAG_API -d '{
  "feature": "<component>-refactor-v2",
  "enabled": false
}'

# 2. Restore baseline
git checkout REFACTOR-BASELINE-YYYYMMDD-HHMM

# 3. Reinstall & rebuild
npm install
npm run build

# 4. Monitor metrics
echo "⏳ Monitoring metrics..."
for i in {1..3}; do
  METRICS=$(curl -s $MONITORING_API)
  ERROR_RATE=$(echo $METRICS | jq '.error_rate')

  if (( $(echo "$ERROR_RATE < 2" | bc -l) )); then
    echo "✅ Stable (iteration $i/3)"
  else
    echo "❌ Still unstable"
    exit 1
  fi

  sleep 300
done

echo "✅ Rollback successful"
```

## Final Report

```markdown
## Refactor Complete ✅

**Component:** <name>
**Confidence:** <score>%

### Metrics
- Lines: <old> → <new> (<percent>% reduction)
- Complexity: <old> → <new>
- Test coverage: <percent>%

### Files Changed
- Created: <list>
- Modified: <list>
- Deleted: <list>

### Rollback
- **Tag:** REFACTOR-BASELINE-YYYYMMDD-HHMM
- **Script:** .refactor/rollback.sh
- **Command:** `git checkout REFACTOR-BASELINE-YYYYMMDD-HHMM`

### Next Steps
- [ ] Monitor metrics for 7 days
- [ ] Remove feature flag after stability
- [ ] Clean up old version
- [ ] Update documentation
```

## Important Notes

- **NEVER** change behavior during refactor (structure only)
- **ALWAYS** use feature flags for gradual rollout
- **ALWAYS** write parity tests
- **ALWAYS** preserve business rules (UNIVERSAL_CREDIT_RULE, 3-Slot Rule)
- **TARGET** minimum 85% confidence score
- If confidence < 85%, rollback and re-plan
