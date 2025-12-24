---
description: Run database migrations (local or Railway production)
---

# Database Migration Command

Run Django database migrations in local development or Railway production environment.

## Usage

```
/migrate local [app_name]
/migrate production [app_name]
/migrate railway [app_name]
```

**Examples:**
- `/migrate local` - Run all local migrations
- `/migrate local orders` - Run local migrations for orders app
- `/migrate production` - Run all production migrations on Railway
- `/migrate railway orders` - Run Railway migrations for orders app

## Workflow

### For Local Environment

When `$ARGUMENTS` starts with "local":

1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Activate virtual environment:
   ```bash
   source venv/bin/activate
   ```

3. Run migration:
   ```bash
   # If no app specified
   python manage.py migrate

   # If app specified (extract from $ARGUMENTS)
   python manage.py migrate <app_name>
   ```

**Example:**
```bash
cd backend
source venv/bin/activate
python manage.py migrate orders
```

### For Production Environment (Railway)

When `$ARGUMENTS` starts with "production" or "railway":

**Use Railway SSH (correct method):**

```bash
# If no app specified
railway ssh /opt/venv/bin/python manage.py migrate

# If app specified (extract from $ARGUMENTS)
railway ssh /opt/venv/bin/python manage.py migrate <app_name>
```

**Example:**
```bash
railway ssh /opt/venv/bin/python manage.py migrate orders
```

**NEVER use railway run:**
```bash
# ❌ WRONG - Causes DNS issues
railway run python manage.py migrate
```

## Argument Parsing

Extract environment and app name from `$ARGUMENTS`:

**Format:** `<environment> [app_name]`

**Examples:**
- `"local"` → env=local, app=None
- `"local orders"` → env=local, app=orders
- `"production"` → env=production, app=None
- `"railway wallet"` → env=railway, app=wallet

## Pre-Migration Checks

Before running migrations, optionally show migration status:

```bash
# Local
python manage.py showmigrations

# Production
railway ssh /opt/venv/bin/python manage.py showmigrations
```

Ask user: "Show migration status first? (y/n)"

If yes, display status and ask for confirmation to proceed.

## Post-Migration Actions

After successful migration:

1. Confirm migrations applied:
   ```bash
   # Local
   python manage.py showmigrations <app_name>

   # Production
   railway ssh /opt/venv/bin/python manage.py showmigrations <app_name>
   ```

2. Report to user:
   - Environment: local/production
   - App: all apps / specific app
   - Status: ✅ Success / ❌ Failed
   - Applied migrations count

## Error Handling

### Common Errors and Solutions

**Error: "Host not found" (Railway)**
```
psycopg2.OperationalError: could not translate host name
```
**Solution:** User tried `railway run`. Guide them:
"Using `railway ssh` instead (railway run has DNS issues)"

**Error: "No module named django"**
```
ImportError: No module named django
```
**Solution:** Using system Python instead of venv
- Local: Ensure venv activated
- Railway: Use `/opt/venv/bin/python` not just `python`

**Error: "Migration conflict"**
```
Conflicting migrations detected
```
**Solution:**
1. Show migrations: `showmigrations`
2. Identify conflict
3. Ask user how to resolve (usually merge migrations)

## Safety Checks

Before production migrations:

1. **Confirm with user:**
   ```
   ⚠️  You are about to run migrations on PRODUCTION.
   Environment: Railway
   App: <app_name or "all apps">

   Continue? (y/n)
   ```

2. **Check for destructive migrations:**
   - Look for migrations with "drop", "delete", "remove" in name
   - Warn if found: "This migration may delete data. Review carefully."

3. **Suggest backup:**
   ```
   💡 Tip: Consider backup first:
   railway ssh /opt/venv/bin/python manage.py dumpdata > backup.json
   ```

## Examples

**Example 1: Local all apps**
```
User: /migrate local
```

Expected flow:
1. cd backend
2. source venv/bin/activate
3. python manage.py migrate
4. Report: "✅ Local migrations applied successfully (all apps)"

**Example 2: Production specific app**
```
User: /migrate production orders
```

Expected flow:
1. Show confirmation: "Run migrations on PRODUCTION for orders app?"
2. If confirmed: railway ssh /opt/venv/bin/python manage.py migrate orders
3. Report: "✅ Production migrations applied for orders app"

**Example 3: With pre-check**
```
User: /migrate railway wallet
```

Expected flow:
1. Ask: "Show migration status first? (y/n)"
2. If yes: railway ssh /opt/venv/bin/python manage.py showmigrations wallet
3. Display status, ask confirmation
4. Run: railway ssh /opt/venv/bin/python manage.py migrate wallet
5. Report: "✅ Production migrations applied for wallet app (3 new migrations)"

## Important Notes

- **Always** use `railway ssh` for production (never `railway run`)
- **Always** use full venv path on Railway: `/opt/venv/bin/python`
- **Always** confirm before production migrations
- Check for conflicts with `showmigrations` if migration fails
- Migrations are applied in dependency order automatically
