---
name: django-ops
description: Django deployment, Railway operations, production database management, and migration workflows. Use when working with Django projects, Railway deployment, production troubleshooting, manage.py commands, or PostgreSQL database operations.
allowed-tools: Bash, Read, Grep, Glob
---

# Django Operations & Railway Deployment

Expert guidance for Django development, Railway deployment, and production operations.

## Railway Deployment Protocol

### Critical Paths
- **Virtual Environment:** `/opt/venv/bin/python`
- **App Directory:** `/app`
- **Never use:** `railway run` for migrations (creates ephemeral container with DNS issues)

### Database Migrations

#### Local Development Migrations

**Standard workflow:**
```bash
# Activate virtual environment
source backend/venv/bin/activate

# Navigate to backend
cd backend

# Run migrations
python manage.py migrate

# Migrate specific app
python manage.py migrate <app_name>
```

**Example:**
```bash
python manage.py migrate orders
```

#### Production Migrations (Railway)

**CORRECT - Execute inside running container:**
```bash
railway ssh /opt/venv/bin/python manage.py migrate
railway ssh /opt/venv/bin/python manage.py migrate <app_name>
```

**Example:**
```bash
railway ssh /opt/venv/bin/python manage.py migrate orders
```

**WRONG - Ephemeral container (DO NOT USE):**
```bash
railway run python manage.py migrate  # ❌ DNS issues
```

**Why railway run fails:**
- Spins up ephemeral container (not on same private network)
- Cannot resolve internal DNS (postgres.railway.internal)
- Missing environment paths

**Why railway ssh works:**
- Executes inside running backend instance
- Has access to private network mesh
- All environment variables available

### Production Database Inspection

**Interactive Django shell:**
```bash
railway ssh /opt/venv/bin/python manage.py shell
```

**One-off query (write script to temp file):**
```bash
railway ssh "cat > /app/check_data.py << 'SCRIPT_EOF'
from myapp.models import MyModel
obj = MyModel.objects.get(id=123)
print(f'Object: {obj.status}')
SCRIPT_EOF
/opt/venv/bin/python manage.py shell < /app/check_data.py"
```

**View logs:**
```bash
railway logs
railway logs --follow  # Real-time
```

## Django Development Best Practices

### Atomic Database Operations

**ALWAYS use select_for_update for critical operations:**
```python
from django.db import transaction

@transaction.atomic
def deduct_credit(user_id, amount):
    user = User.objects.select_for_update().get(id=user_id)
    if user.credits >= amount:
        user.credits -= amount
        user.save()
        return True
    return False
```

### Model Design Patterns

**Status fields with choices:**
```python
class Order(models.Model):
    class Status(models.TextChoices):
        PENDING = 'pending', 'Pending'
        PROCESSING = 'processing', 'Processing'
        COMPLETED = 'completed', 'Completed'

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.PENDING,
        db_index=True  # Always index status fields
    )
```

**Timestamp tracking:**
```python
class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

### DRF Serializers

**Nested serializers for read vs write:**
```python
class OrderReadSerializer(serializers.ModelSerializer):
    user = UserSerializer(read_only=True)  # Nested for read

    class Meta:
        model = Order
        fields = ['id', 'user', 'total', 'status']

class OrderWriteSerializer(serializers.ModelSerializer):
    user_id = serializers.IntegerField()  # ID only for write

    class Meta:
        model = Order
        fields = ['user_id', 'total']
```

## Migration Strategies

### Safe Migrations

**Always check:**
```bash
# Check pending migrations
./manage.py showmigrations

# Create migrations
./manage.py makemigrations

# Review SQL before applying
./manage.py sqlmigrate app_name migration_number

# Apply
./manage.py migrate
```

**Zero-downtime migrations:**
1. Add new column as nullable
2. Deploy code to populate it
3. Backfill data
4. Make column non-nullable (separate migration)
5. Remove old column (separate migration)

### Rollback Strategy

**Undo last migration:**
```bash
./manage.py migrate app_name <previous_migration_name>
```

## Environment Variables

**Settings pattern:**
```python
import os
from pathlib import Path

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get('SECRET_KEY')

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = os.environ.get('DEBUG', 'False') == 'True'

DATABASE_URL = os.environ.get('DATABASE_URL')
```

## Common Production Issues

### Issue: Django can't connect to database
**Solution:** Check DATABASE_URL format and Railway service linking
```bash
railway variables  # List all variables
railway link  # Ensure service is linked
```

### Issue: Static files not loading
**Solution:** Ensure collectstatic ran and Cloudflare R2 is configured
```bash
railway ssh /opt/venv/bin/python manage.py collectstatic --noinput
```

### Issue: Migration stuck
**Solution:** Check for conflicting migrations
```bash
railway ssh /opt/venv/bin/python manage.py showmigrations
# Look for [ ] (unapplied) before [X] (applied) in same app
```

### Issue: "Host not found" error with railway run
**Symptom:** `psycopg2.OperationalError: could not translate host name "postgres.railway.internal"`

**Solution:** Use `railway ssh` instead of `railway run`
```bash
# ❌ WRONG - Ephemeral container, DNS issues
railway run python manage.py migrate

# ✅ CORRECT - Runs in actual backend instance
railway ssh /opt/venv/bin/python manage.py migrate
```

### Issue: "Django not found" or ImportError via railway ssh
**Symptom:** `ImportError: No module named django`

**Solution:** Use full venv path, not default python
```bash
# ❌ WRONG - Uses system Python
railway ssh python manage.py migrate

# ✅ CORRECT - Uses virtual environment Python
railway ssh /opt/venv/bin/python manage.py migrate
```

## Performance Optimization

### Query Optimization

**Use select_related for ForeignKey:**
```python
# BAD - N+1 queries
orders = Order.objects.all()
for order in orders:
    print(order.user.name)  # Queries DB for each user

# GOOD - Single JOIN query
orders = Order.objects.select_related('user').all()
for order in orders:
    print(order.user.name)
```

**Use prefetch_related for ManyToMany:**
```python
# GOOD
orders = Order.objects.prefetch_related('items').all()
```

### Database Indexing

**Add indexes for filtered/ordered fields:**
```python
class Product(models.Model):
    status = models.CharField(max_length=20, db_index=True)
    created_at = models.DateTimeField(db_index=True)

    class Meta:
        indexes = [
            models.Index(fields=['status', 'created_at']),  # Composite
        ]
```

## Testing

**Run tests with PostgreSQL:**
```bash
DJANGO_SETTINGS_MODULE=config.settings python manage.py test
```

**Test coverage:**
```bash
coverage run --source='.' manage.py test
coverage report
```

## Security Checklist

- [ ] DEBUG = False in production
- [ ] Strong SECRET_KEY (50+ random chars)
- [ ] ALLOWED_HOSTS configured
- [ ] CSRF protection enabled
- [ ] Use select_for_update for race conditions
- [ ] Validate user input in serializers
- [ ] Rate limiting on API endpoints
- [ ] SQL injection protection (use ORM, not raw queries)

## Quick Reference

**Check Django version:**
```bash
python manage.py --version
```

**Create superuser:**
```bash
railway ssh /opt/venv/bin/python manage.py createsuperuser
```

**Database shell:**
```bash
railway ssh /opt/venv/bin/python manage.py dbshell
```

**Flush database (DANGEROUS):**
```bash
railway ssh /opt/venv/bin/python manage.py flush  # ⚠️ Deletes all data
```
