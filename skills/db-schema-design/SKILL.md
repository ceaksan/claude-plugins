---
name: db-schema-design
description: PostgreSQL database schema design, Django model optimization, migration strategies, and query performance. Use when working with database schema, Django models, PostgreSQL queries, indexes, migrations, or database performance optimization.
allowed-tools: Read, Edit, Write, Bash, Grep, Glob
---

# Database Schema Design & PostgreSQL Optimization

Expert guidance for PostgreSQL schema design with Django ORM.

## Django Model Design Patterns

### Base Models

**Timestamp tracking (use for all models):**
```python
from django.db import models

class TimestampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

**Soft delete pattern:**
```python
from django.db import models
from django.utils import timezone

class SoftDeleteManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(deleted_at__isnull=True)

class SoftDeleteModel(models.Model):
    deleted_at = models.DateTimeField(null=True, blank=True)

    objects = SoftDeleteManager()
    all_objects = models.Manager()  # Access deleted objects

    class Meta:
        abstract = True

    def delete(self, hard=False):
        if hard:
            super().delete()
        else:
            self.deleted_at = timezone.now()
            self.save()
```

### Field Patterns

**Status fields with enum:**
```python
class Order(models.Model):
    class Status(models.TextChoices):
        PENDING = 'pending', 'Pending Payment'
        PAID = 'paid', 'Paid'
        PROCESSING = 'processing', 'Processing'
        SHIPPED = 'shipped', 'Shipped'
        DELIVERED = 'delivered', 'Delivered'
        CANCELLED = 'cancelled', 'Cancelled'

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.PENDING,
        db_index=True  # ALWAYS index status fields
    )
```

**Money fields (use DecimalField):**
```python
class Product(models.Model):
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        help_text="Price in TRY"
    )
    discount_percentage = models.DecimalField(
        max_digits=5,
        decimal_places=2,
        default=0,
        validators=[MinValueValidator(0), MaxValueValidator(100)]
    )
```

**Email fields with validation:**
```python
from django.core.validators import EmailValidator

class User(models.Model):
    email = models.EmailField(
        unique=True,
        validators=[EmailValidator()],
        db_index=True  # Index for lookups
    )
```

## Relationships

### ForeignKey Pattern

```python
class Order(models.Model):
    # Always set on_delete behavior explicitly
    user = models.ForeignKey(
        'users.User',
        on_delete=models.CASCADE,  # Delete orders when user is deleted
        related_name='orders',     # user.orders.all()
        db_index=True
    )

    seller = models.ForeignKey(
        'users.User',
        on_delete=models.PROTECT,  # Prevent seller deletion if has orders
        related_name='sold_orders',
        db_index=True
    )
```

**Common on_delete options:**
- `CASCADE`: Delete related objects
- `PROTECT`: Prevent deletion
- `SET_NULL`: Set to NULL (requires null=True)
- `SET_DEFAULT`: Set to default value
- `DO_NOTHING`: Do nothing (dangerous!)

### ManyToMany Pattern

```python
class Collection(models.Model):
    products = models.ManyToManyField(
        'products.Product',
        through='CollectionProduct',  # Custom intermediate table
        related_name='collections'
    )

class CollectionProduct(models.Model):
    """Custom through table for extra fields"""
    collection = models.ForeignKey(Collection, on_delete=models.CASCADE)
    product = models.ForeignKey('products.Product', on_delete=models.CASCADE)
    order = models.IntegerField(default=0)  # Sort order in collection
    added_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = [['collection', 'product']]
        ordering = ['order']
```

## Atomic Operations & Race Conditions

### SELECT FOR UPDATE Pattern

**CRITICAL: Always use for credit/balance updates:**
```python
from django.db import transaction

@transaction.atomic
def deduct_user_credit(user_id, amount):
    """
    Atomic credit deduction with row-level locking.
    Prevents race conditions in concurrent requests.
    """
    user = User.objects.select_for_update().get(id=user_id)

    if user.credits < amount:
        raise InsufficientCreditsError(
            f"User has {user.credits}, needs {amount}"
        )

    user.credits -= amount
    user.save()
    return user

# Usage
try:
    with transaction.atomic():
        user = deduct_user_credit(request.user.id, cost)
        # Create related records
        purchase = Purchase.objects.create(user=user, amount=cost)
except InsufficientCreditsError:
    return Response({'error': 'Insufficient credits'}, status=400)
```

**Conditional updates (check-then-update pattern):**
```python
from django.db import transaction
from django.db.models import F

@transaction.atomic
def unlock_product_content(user_id, product_id):
    """
    Unlock product content with credit check.
    Uses F() expression for atomic decrement.
    """
    user = User.objects.select_for_update().get(id=user_id)
    product = Product.objects.get(id=product_id)

    # Check unlock flag first
    access, created = ProductAccess.objects.get_or_create(
        user=user,
        product=product,
        defaults={'unlocked': False}
    )

    if access.unlocked:
        # Already unlocked, free access
        return True

    # Deduct credit and unlock
    if user.credits < product.unlock_cost:
        raise InsufficientCreditsError()

    user.credits = F('credits') - product.unlock_cost
    user.save()
    user.refresh_from_db()  # Get updated value

    access.unlocked = True
    access.save()

    return True
```

### Bulk Operations

**Bulk create:**
```python
products = [
    Product(name=f"Product {i}", price=i * 10)
    for i in range(1000)
]
Product.objects.bulk_create(products, batch_size=500)
```

**Bulk update:**
```python
products = Product.objects.filter(category='electronics')
for product in products:
    product.price *= 1.1  # 10% increase

Product.objects.bulk_update(products, ['price'], batch_size=500)
```

## Indexing Strategy

### Single-Column Indexes

```python
class Product(models.Model):
    status = models.CharField(
        max_length=20,
        db_index=True  # Index for WHERE status = 'active'
    )
    created_at = models.DateTimeField(
        auto_now_add=True,
        db_index=True  # Index for ORDER BY created_at DESC
    )
```

### Composite Indexes

```python
class Order(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    status = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            # Composite index for user's active orders
            models.Index(fields=['user', 'status']),

            # Composite index for time-series queries
            models.Index(fields=['status', '-created_at']),

            # Named index
            models.Index(
                fields=['user', '-created_at'],
                name='user_recent_orders_idx'
            ),
        ]
```

### Partial Indexes (PostgreSQL)

```python
from django.contrib.postgres.indexes import Index as PostgresIndex
from django.db.models import Q

class Product(models.Model):
    status = models.CharField(max_length=20)
    price = models.DecimalField(max_digits=10, decimal_places=2)

    class Meta:
        indexes = [
            # Index only active products (smaller, faster)
            PostgresIndex(
                fields=['price'],
                name='active_products_price_idx',
                condition=Q(status='active')
            ),
        ]
```

## Query Optimization

### N+1 Query Problem

**Bad (N+1 queries):**
```python
# 1 query to get orders + N queries for users
orders = Order.objects.all()
for order in orders:
    print(order.user.name)  # Hits DB every iteration
```

**Good (2 queries with select_related):**
```python
# 1 query with JOIN
orders = Order.objects.select_related('user').all()
for order in orders:
    print(order.user.name)  # No additional query
```

### select_related vs prefetch_related

**select_related (ForeignKey, OneToOne):**
```python
# Single SQL JOIN
products = Product.objects.select_related('category', 'seller').all()
```

**prefetch_related (ManyToMany, reverse ForeignKey):**
```python
# Separate queries, joined in Python
collections = Collection.objects.prefetch_related('products').all()

# With custom queryset
from django.db.models import Prefetch

collections = Collection.objects.prefetch_related(
    Prefetch(
        'products',
        queryset=Product.objects.filter(status='active').order_by('-created_at')
    )
).all()
```

### Aggregate Queries

```python
from django.db.models import Count, Sum, Avg, Max, Min, Q

# Aggregation
stats = Order.objects.aggregate(
    total_orders=Count('id'),
    total_revenue=Sum('total'),
    avg_order_value=Avg('total'),
    max_order=Max('total')
)

# Annotate (per-group aggregation)
users_with_stats = User.objects.annotate(
    order_count=Count('orders'),
    total_spent=Sum('orders__total'),
    active_orders=Count('orders', filter=Q(orders__status='active'))
)

for user in users_with_stats:
    print(f"{user.name}: {user.order_count} orders, ${user.total_spent}")
```

## Migration Best Practices

### Safe Schema Changes

**Adding nullable column (safe):**
```python
# migrations/0002_add_description.py
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [('myapp', '0001_initial')]

    operations = [
        migrations.AddField(
            model_name='product',
            name='description',
            field=models.TextField(null=True, blank=True),
        ),
    ]
```

**Adding non-nullable column (3-step process):**

Step 1: Add as nullable
```python
migrations.AddField(
    model_name='product',
    name='sku',
    field=models.CharField(max_length=50, null=True),
)
```

Step 2: Backfill data (separate migration)
```python
from django.db import migrations

def backfill_sku(apps, schema_editor):
    Product = apps.get_model('myapp', 'Product')
    for product in Product.objects.filter(sku__isnull=True):
        product.sku = f"SKU-{product.id}"
        product.save()

class Migration(migrations.Migration):
    dependencies = [('myapp', '0002_add_sku')]

    operations = [
        migrations.RunPython(backfill_sku),
    ]
```

Step 3: Make non-nullable (separate migration)
```python
migrations.AlterField(
    model_name='product',
    name='sku',
    field=models.CharField(max_length=50),  # Remove null=True
)
```

### Data Migrations

```python
from django.db import migrations

def populate_slug(apps, schema_editor):
    from django.utils.text import slugify

    Product = apps.get_model('products', 'Product')
    for product in Product.objects.all():
        if not product.slug:
            product.slug = slugify(product.name)
            product.save()

def reverse_populate_slug(apps, schema_editor):
    Product = apps.get_model('products', 'Product')
    Product.objects.update(slug='')

class Migration(migrations.Migration):
    dependencies = [('products', '0003_add_slug')]

    operations = [
        migrations.RunPython(populate_slug, reverse_populate_slug),
    ]
```

## PostgreSQL-Specific Features

### JSON Fields

```python
from django.contrib.postgres.fields import JSONField
from django.db import models

class Product(models.Model):
    metadata = models.JSONField(default=dict, blank=True)
    # Query: Product.objects.filter(metadata__color='red')
```

### Array Fields

```python
from django.contrib.postgres.fields import ArrayField

class Product(models.Model):
    tags = ArrayField(
        models.CharField(max_length=50),
        default=list,
        blank=True
    )
    # Query: Product.objects.filter(tags__contains=['organic'])
```

### Full-Text Search

```python
from django.contrib.postgres.search import SearchVector, SearchQuery

# Build search index
Product.objects.annotate(
    search=SearchVector('name', 'description')
).filter(search=SearchQuery('laptop'))

# With ranking
from django.contrib.postgres.search import SearchRank

Product.objects.annotate(
    rank=SearchRank(SearchVector('name', 'description'), SearchQuery('laptop'))
).order_by('-rank')
```

## Performance Monitoring

### Query Debugging

```python
from django.db import connection
from django.test.utils import override_settings

# Show all queries
with override_settings(DEBUG=True):
    list(Product.objects.all())
    print(connection.queries)

# Count queries
from django.db import reset_queries
reset_queries()
# ... your code ...
print(f"Queries executed: {len(connection.queries)}")
```

### Database Indexes Check

```bash
# Check which queries are slow
railway ssh /opt/venv/bin/python manage.py dbshell

# In PostgreSQL:
EXPLAIN ANALYZE SELECT * FROM products_product WHERE status = 'active';

# Check index usage
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

## Quick Reference

**Check pending migrations:**
```bash
./manage.py showmigrations
```

**Create migration:**
```bash
./manage.py makemigrations
```

**Preview SQL:**
```bash
./manage.py sqlmigrate app_name 0001
```

**Apply migrations:**
```bash
./manage.py migrate
```

**Rollback migration:**
```bash
./manage.py migrate app_name 0001  # Go back to migration 0001
```

**Database shell:**
```bash
./manage.py dbshell
```
