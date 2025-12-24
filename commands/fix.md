---
description: Execute bug fix workflow with root cause analysis and rollback plan
---

# Fix Command - Bug Resolution Workflow

Execute comprehensive bug fix workflow following FIX_PROTOCOL standards.

## Usage

```
/fix <issue_description>
/fix <file_path> <issue_description>
```

**Examples:**
- `/fix Credit deduction not persisting`
- `/fix src/components/Product.jsx Image upload fails`
- `/fix TypeError: Cannot read property 'credits' of undefined`

## Workflow

This command implements the complete FIX_PROTOCOL with root cause analysis, architectural compliance, and rollback documentation.

### Step 1: Parse Input

Extract issue details from `$ARGUMENTS`:
- File path (if provided)
- Issue description
- Error message (if included)

### Step 2: Deep Investigation

#### Git History Analysis

```bash
# If file path provided
git log --oneline -- <file_path>
git log --since="1 week ago" --grep="<keyword>"

# Find when bug was introduced
git bisect start
git bisect bad HEAD
git bisect good <last_known_good_commit>

# Show changes in suspicious commit
git show <commit_hash>

# Find who last touched related code
git blame <file_path> | grep "<keyword>"
```

#### Pattern Search

```bash
# Search for related code
grep -r "<pattern>" src/

# Find usage of function/component
grep -r "import.*<name>" src/

# Check for similar issues
grep -r "<error_message>" src/
```

#### Root Cause Questions

Ask user and investigate:

1. **Origin:**
   - Where does error come from? (Import, state, prop, API, lifecycle)
   - When did this break? (Was it working before?)
   - Which commit introduced it?

2. **Scope:**
   - Is this pattern used elsewhere?
   - Are other components affected?
   - What's the production impact?

3. **Type:**
   - Visual (UI) or behavioral (logic)?
   - Data-driven (API) or state-driven (React)?
   - Race condition or deterministic error?
   - Regression or new feature bug?

### Step 3: Architectural Compliance Check

Before proposing fix, verify:

```markdown
## Compliance Checklist

[ ] Pattern Compliance: Fits current architecture (hooks, composition)?
[ ] Best Practice: Recommended by React/Django community?
[ ] Authority Approval: Would Kent C. Dodds/Dan Abramov approve?
[ ] Component Relations: All related components checked?
[ ] Legacy Avoidance: No legacy patterns (class components, old Redux)?
[ ] Completeness: ALL related files will be updated?
```

### Step 4: Create Rollback Plan

**Before making ANY changes:**

```bash
# 1. Create baseline tag
TAG="FIX-BASELINE-$(date +%Y%m%d-%H%M)"
git tag $TAG
git push origin $TAG

echo "✅ Baseline tagged: $TAG"

# 2. Create rollback document
mkdir -p .rollback
cat > .rollback/$(date +%Y%m%d)_<ISSUE_NAME>.md << 'EOF'
# Rollback: <Issue Name>

**Date:** $(date +%Y-%m-%d)
**Commit:** <will be filled after fix>
**Confidence:** ??%

## Problem
<User-provided issue description>

## Root Cause
<Findings from investigation>

## Changes Made
<Will be filled after implementation>

## Rollback Instructions
```bash
# Revert to baseline
git checkout $TAG

# Or revert specific commit (after fix)
git revert <commit_hash>

# Verify
npm test
npm run build
```

## Verification
- [ ] Tests passing
- [ ] No console errors
- [ ] Business logic intact
EOF
```

### Step 5: Propose Fix

Present fix proposal to user:

```markdown
## Fix Proposal

### Root Cause
<Detailed explanation>

### Proposed Solution
<What will be changed>

### Files Affected
- src/components/Product.jsx (lines 45-67)
- src/hooks/useProduct.js (add null check)

### Architectural Compliance
- ✅ Follows hook composition pattern
- ✅ Preserves micro-interactions
- ✅ No legacy patterns introduced

### Business Rules Preserved
- ✅ UNIVERSAL_CREDIT_RULE intact
- ✅ 3-Slot Rule unaffected
- ✅ i18n working

### Confidence Score: 85%

**Proceed with fix? (y/n)**
```

### Step 6: Implement Fix (If Approved)

Apply surgical targeting:

```jsx
// ❌ BAD - Rewriting entire function
function processRequest() {
  // Complete rewrite
}

// ✅ GOOD - Pinpoint fix
function processRequest() {
  // ... existing code ...

  // FIX: Add null check (lines 45-47)
  if (!user?.credits) {
    throw new InsufficientCreditsError();
  }

  // ... rest unchanged ...
}
```

### Step 7: Validation

```bash
# 1. Compile
npm run build

# 2. Run tests
npm test

# 3. Check for console errors
# (manual browser test if needed)

# 4. Verify business logic
# - Credit deduction working?
# - Loading states correct?
# - Error messages clear?
```

### Step 8: Calculate Confidence Score

```
Confidence = (
  root_cause_certainty * 0.3 +
  test_coverage * 0.3 +
  architectural_compliance * 0.2 +
  peer_review * 0.2
)

Target: ≥ 80%
```

### Step 9: Complete Documentation

```bash
# Update rollback doc with actual changes
cat >> .rollback/$(date +%Y%m%d)_<ISSUE_NAME>.md << 'EOF'

## Changes Made
- File: src/components/Product.jsx
  - Line 45: Added null check for user.credits
  - Line 67: Fixed useEffect dependency array

**Commit:** <commit_hash>
**Confidence:** <score>%
EOF

# Commit with proper message
git add .
git commit -m "fix: <issue_description>

Root cause: <brief explanation>

- Surgical fix to <file>
- Preserves business rules
- Tests passing

Confidence: <score>%
Rollback tag: $TAG

🤖 Generated with Claude Code

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

### Step 10: Report to User

```markdown
## Fix Complete ✅

**Issue:** <description>
**Root Cause:** <explanation>
**Confidence:** <score>%

### Changes
- src/components/Product.jsx (lines 45-47)
  - Added null check for user.credits

### Verification
- ✅ Tests passing (npm test)
- ✅ Build successful (npm run build)
- ✅ Business rules preserved
- ✅ No console errors

### Rollback
- **Tag:** FIX-BASELINE-YYYYMMDD-HHMM
- **Doc:** .rollback/YYYYMMDD_issue.md
- **Command:** `git checkout FIX-BASELINE-YYYYMMDD-HHMM`

### Next Steps
- [ ] Manual testing in browser
- [ ] Deploy to staging
- [ ] Monitor error rates
```

## Anti-Patterns to Reject

**NEVER accept these "quick fixes":**

| "Solution" | Real Problem |
|-----------|--------------|
| ❌ "Just add the import" | Hook composition issue |
| ❌ "Just forward the prop" | State management issue |
| ❌ "Just add className" | Layout architecture |
| ❌ "Just add useEffect" | Lifecycle design |
| ❌ "Just move the file" | Architecture issue |

**Question every "just":**
- Why will this work? (Kent C. Dodds)
- Why improve DX? (Saron Yitbarek)
- Why improve UX? (Dan Saffer)
- Why preserve business rules? (Erika Hall)

## Important Notes

- **Always** investigate root cause first (no shortcuts)
- **Always** create rollback plan before changes
- **Always** use surgical targeting (minimal changes)
- **Always** verify business rules preserved
- **Target** minimum 80% confidence score
- If confidence < 80%, investigate more before implementing

## Error Handling

If fix fails or tests break:
1. Immediately rollback: `git checkout $TAG`
2. Re-investigate with more depth
3. Consider if this is refactor (not fix)
4. Ask for help if stuck
