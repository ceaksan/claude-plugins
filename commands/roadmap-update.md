---
description: Update GitHub Project Roadmap based on recent commits
---

# Roadmap Update Command

Update the GitHub Project Roadmap based on recent git commits. This command analyzes commits, identifies significant changes, and creates or updates issues in the `ceaksan/django-react-railway-stack` repository.

## Usage

```
/roadmap-update <commit_count>
/roadmap-update <time_range>
```

**Examples:**
- `/roadmap-update 10` - Analyze last 10 commits
- `/roadmap-update "1 day ago"` - Analyze commits from last 24 hours
- `/roadmap-update "1 week ago"` - Analyze commits from last week

## Workflow

### Step 1: Fetch Recent Commits

Based on `$ARGUMENTS`, fetch commits using git log:

```bash
# For commit count (e.g., "10")
git log -n $ARGUMENTS --oneline

# For time range (e.g., "1 day ago")
git log --since="$ARGUMENTS" --oneline
```

### Step 2: Fetch Existing Project Items

Retrieve current roadmap items to avoid duplicates:

```bash
gh project item-list <PROJECT_ID> --owner your-username --format json --limit 100 > project_items.json
```

### Step 3: Analyze and Compare

1. Read `project_items.json` to see tracked items
2. Review git log output
3. Identify significant changes:
   - New features (feat:)
   - Major fixes (fix:)
   - Breaking changes
   - Improvements
4. Check for duplicates or items needing status updates

**SECURITY & PRIVACY CHECK:**
- ❌ Never include: API keys, internal endpoints, user PII, infrastructure secrets
- ✅ Use general terms: "Payment Integration" not "Specific Vendor Secret Key Update"
- ✅ Public-safe descriptions only

### Step 4: Execute Updates

#### For NEW Items:

Create issue in roadmap repository:

```bash
gh issue create \
  --repo your-username/your-repo \
  --title "English Title" \
  --body "English Description

TR: Türkçe Açıklama" \
  --project "Roadmap"
```

**Format Requirements:**
- **Title:** English only, concise
- **Body:** English description first, then Turkish translation with "TR:" prefix

**Example:**
```bash
gh issue create \
  --repo your-username/your-repo \
  --title "Add Shipping Integration" \
  --body "Integrate Shipping Provider API for automated order fulfillment and tracking.

TR: Otomatik sipariş karşılama ve takip için Kargo API entegrasyonu." \
  --project "Roadmap"
```

#### For EXISTING Items:

Update status if commit reflects completion:

1. Find Item ID from project_items.json
2. Get field IDs:
   ```bash
   gh project field-list <PROJECT_ID> --owner your-username
   ```
3. Update status:
   ```bash
   gh project item-edit \
     --id <ITEM_ID> \
     --field-id <STATUS_FIELD_ID> \
     --project-id <PROJECT_ID> \
     --single-select-option-id <OPTION_ID>
   ```

**Common Status Updates:**
- `feat: completed` → Move to "Done"
- `fix: deployed` → Move to "Done"
- `wip: ...` → Move to "In Progress"

### Step 5: Clean Up

Remove temporary files:

```bash
rm project_items.json
```

### Step 6: Report

Summarize to user:
- Number of commits analyzed
- New issues created (with links)
- Existing issues updated (with status changes)
- Any items skipped (with reasons)

## Examples

**Example 1: Last 10 commits**
```
User: /roadmap-update 10
```

Expected actions:
1. Run: `git log -n 10 --oneline`
2. Fetch existing items
3. Identify 2 new features from commits
4. Create 2 new issues in roadmap
5. Report: "Analyzed 10 commits. Created 2 new roadmap items: #45 (Payment Webhook), #46 (Email Notifications)"

**Example 2: Yesterday's work**
```
User: /roadmap-update "1 day ago"
```

Expected actions:
1. Run: `git log --since="1 day ago" --oneline`
2. Find 1 completed feature
3. Update existing issue #40 to "Done"
4. Report: "Analyzed 5 commits from last 24h. Updated issue #40 (AI Image Generation) to Done"

## Important Notes

- Always check for duplicates before creating new issues
- Use consistent English-first, Turkish-second format
- Validate all issue links before reporting
- If no significant changes found, report: "No roadmap-worthy changes in the specified range"
- Group related commits into single issue (don't create duplicate issues for related work)

## Error Handling

If `gh` command fails:
- Check GitHub CLI authentication: `gh auth status`
- Verify project exists: `gh project list --owner your-username`
- Ensure repo access: `gh repo view your-username/your-repo`
