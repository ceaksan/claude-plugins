---
name: react-patterns
description: React 19 development, Zustand state management, Tailwind CSS styling, custom hooks patterns, and internationalization. Use when working with React components, hooks, state management, Zustand stores, Tailwind classes, or i18n translations.
allowed-tools: Read, Edit, Write, Glob, Grep
---

# React Development Patterns

Expert guidance for modern React development with Zustand, Tailwind, and best practices.

## Project Structure

### Feature Slices Architecture

**When to apply:** Pages exceeding 300+ lines, complex state management, or components with 10+ useState hooks.

**Directory structure:**
```
src/
├── pages/{Feature}/
│   └── index.jsx                    # Thin orchestrator (~200-300 lines)
│
├── hooks/{feature}/
│   ├── index.js                     # Barrel export
│   ├── use{Feature}Manager.js       # Orchestrator hook
│   ├── use{Feature}Data.js          # Data fetching & API calls
│   ├── use{Feature}Filters.js       # Filter/sort/pagination logic
│   └── use{Feature}Actions.js       # CRUD operations & handlers
│
├── features/{feature}/components/
│   ├── index.js                     # Barrel export
│   ├── {Feature}Card.jsx
│   ├── {Feature}List.jsx
│   └── {Feature}EmptyState.jsx
│
└── utils/
    └── {feature}Helpers.js          # Pure utility functions
```

**Hook hierarchy:**
```
useFeatureManager (Orchestrator)
├── useFeatureData        → API calls, loading states
├── useFeatureFilters     → Filter state, computed lists
└── useFeatureActions     → Handlers with side effects
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Orchestrator Hook | `use{Feature}Manager` | `useUserProfileManager` |
| Data Hook | `use{Feature}Data` | `useUserProductsData` |
| Filter Hook | `use{Feature}Filters` | `useProfileFilters` |
| Actions Hook | `use{Feature}Actions` | `useProductActions` |
| Component Folder | `features/{feature}/components` | `features/user-profile/components` |

## React 19 Best Practices

### Component Patterns

**Presentational component:**
```jsx
export default function ProductCard({ product, onAddToCart }) {
  const { t } = useLanguage();

  return (
    <div
      className="rounded-lg border bg-white p-4"
      data-testid="product-card-item"
    >
      <h3 className="text-lg font-semibold">{product.name}</h3>
      <p className="text-gray-600">{t('product.price', { price: product.price })}</p>
      <button
        onClick={() => onAddToCart(product.id)}
        className="mt-4 rounded bg-indigo-600 px-4 py-2 text-white hover:bg-indigo-700"
      >
        {t('product.add_to_cart')}
      </button>
    </div>
  );
}
```

**Custom hook for data fetching:**
```jsx
import { useState, useEffect } from 'react';
import api from '../services/api';

export function useProducts() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchProducts() {
      try {
        const data = await api.get('/products');
        setProducts(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }
    fetchProducts();
  }, []);

  return { products, loading, error };
}
```

## Zustand State Management

### Store Structure

**Global auth store:**
```jsx
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useAuthStore = create(
  persist(
    (set, get) => ({
      user: null,
      token: null,

      login: (user, token) => {
        set({ user, token });
      },

      logout: () => {
        set({ user: null, token: null });
      },

      updateUser: (userData) => {
        set((state) => ({
          user: { ...state.user, ...userData }
        }));
      },

      isAuthenticated: () => !!get().token,
    }),
    {
      name: 'auth-storage',
      partialize: (state) => ({ token: state.token, user: state.user }),
    }
  )
);
```

**Feature-specific store:**
```jsx
import { create } from 'zustand';

export const useCartStore = create((set, get) => ({
  items: [],

  addItem: (product) => {
    set((state) => {
      const existing = state.items.find((item) => item.id === product.id);
      if (existing) {
        return {
          items: state.items.map((item) =>
            item.id === product.id
              ? { ...item, quantity: item.quantity + 1 }
              : item
          ),
        };
      }
      return { items: [...state.items, { ...product, quantity: 1 }] };
    });
  },

  removeItem: (productId) => {
    set((state) => ({
      items: state.items.filter((item) => item.id !== productId),
    }));
  },

  clearCart: () => set({ items: [] }),

  total: () => {
    const items = get().items;
    return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  },
}));
```

### Using Stores in Components

```jsx
import { useAuthStore } from '../stores/authStore';
import { useCartStore } from '../stores/cartStore';

export default function Header() {
  const { user, logout } = useAuthStore();
  const { items } = useCartStore();
  const { t } = useLanguage();

  return (
    <header>
      <span>{t('header.welcome', { name: user?.name })}</span>
      <span>{t('header.cart_items', { count: items.length })}</span>
      <button onClick={logout}>{t('header.logout')}</button>
    </header>
  );
}
```

## Tailwind CSS Patterns

### Core Rules
- **NO** text separators → Use CSS divider
- **NO** hardcoded text → Use i18n keys
- **ALWAYS** use `data-testid` for divs and sections

**Divider (NOT text separator):**
```jsx
// ❌ WRONG
<span className="text-gray-400">•</span>

// ✅ CORRECT
<div className="h-1 w-1 rounded-full bg-gray-300" />
```

### Common Patterns

**Card:**
```jsx
<div className="rounded-lg border border-gray-200 bg-white p-6 shadow-sm">
  {/* Content */}
</div>
```

**Button Primary (Electric Indigo):**
```jsx
<button className="rounded-lg bg-indigo-600 px-4 py-2 text-white hover:bg-indigo-700 active:bg-indigo-800">
  {t('button.submit')}
</button>
```

**Button Success (Emerald):**
```jsx
<button className="rounded-lg bg-emerald-500 px-4 py-2 text-white hover:bg-emerald-600">
  {t('button.approve')}
</button>
```

**Button Danger (Rose):**
```jsx
<button className="rounded-lg bg-rose-500 px-4 py-2 text-white hover:bg-rose-600">
  {t('button.delete')}
</button>
```

**Input field:**
```jsx
<input
  type="text"
  className="w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
  placeholder={t('form.placeholder_email')}
/>
```

**Loading spinner:**
```jsx
<div className="flex items-center justify-center">
  <div className="h-8 w-8 animate-spin rounded-full border-4 border-gray-200 border-t-indigo-600" />
</div>
```

### Dark Mode Support

```jsx
// Tailwind config: darkMode: 'class'

<div className="bg-white text-gray-900 dark:bg-slate-900 dark:text-gray-100">
  <p className="text-gray-600 dark:text-gray-400">
    {t('content.description')}
  </p>
</div>
```

## Internationalization (i18n)

### Using useLanguage Hook

```jsx
import { useLanguage } from '../hooks/useLanguage';

export default function ProductPage() {
  const { t, language, setLanguage } = useLanguage();

  return (
    <div data-testid="product-page-wrapper">
      <h1>{t('product.title')}</h1>
      <p>{t('product.description')}</p>

      {/* With interpolation */}
      <span>{t('product.price_display', { price: 99.99 })}</span>

      {/* Language switcher */}
      <button onClick={() => setLanguage('tr')}>TR</button>
      <button onClick={() => setLanguage('en')}>EN</button>
    </div>
  );
}
```

### Translation Keys Pattern

**File: `src/lang.json`**
```json
{
  "tr": {
    "product": {
      "title": "Ürün Detayı",
      "description": "Ürün açıklaması",
      "price_display": "{price} TL",
      "add_to_cart": "Sepete Ekle"
    }
  },
  "en": {
    "product": {
      "title": "Product Details",
      "description": "Product description",
      "price_display": "${price}",
      "add_to_cart": "Add to Cart"
    }
  }
}
```

## Critical Rules

### NO Emojis in Code
```jsx
// ❌ WRONG
<div>📦 Shipping</div>

// ✅ CORRECT
import { Package } from 'lucide-react';
<div className="flex items-center gap-2">
  <Package className="h-4 w-4" />
  <span>{t('shipping.title')}</span>
</div>
```

### NO Hardcoded Text
```jsx
// ❌ WRONG
<button>Load More</button>

// ✅ CORRECT
<button>{t('common.load_more')}</button>
```

### UNIQUE data-testid
```jsx
// ✅ CORRECT
<div data-testid="user-profile-wrapper-seller">
  <section data-testid="user-profile-stats-section">
    <div data-testid="user-profile-stats-sales">{sales}</div>
  </section>
</div>
```

## Performance Optimization

### Memoization

**useMemo for expensive calculations:**
```jsx
import { useMemo } from 'react';

export default function ProductList({ products, filters }) {
  const filteredProducts = useMemo(() => {
    return products.filter((p) => {
      // Expensive filtering logic
      return p.category === filters.category && p.price <= filters.maxPrice;
    });
  }, [products, filters]);

  return <>{/* Render filteredProducts */}</>;
}
```

**useCallback for event handlers:**
```jsx
import { useCallback } from 'react';

export default function ProductCard({ product, onUpdate }) {
  const handleClick = useCallback(() => {
    onUpdate(product.id);
  }, [product.id, onUpdate]);

  return <button onClick={handleClick}>{t('product.update')}</button>;
}
```

**React.memo for components:**
```jsx
import { memo } from 'react';

const ProductCard = memo(function ProductCard({ product }) {
  return <div>{product.name}</div>;
});

export default ProductCard;
```

## Error Handling

### Error Boundary

```jsx
import { Component } from 'react';

export class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="flex min-h-screen items-center justify-center">
          <div className="text-center">
            <h1 className="text-2xl font-bold text-red-600">
              Something went wrong
            </h1>
            <p className="text-gray-600">{this.state.error?.message}</p>
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}
```

## Testing Patterns

### Component Testing

```jsx
import { render, screen, fireEvent } from '@testing-library/react';
import ProductCard from './ProductCard';

test('renders product and handles add to cart', () => {
  const product = { id: 1, name: 'Test Product', price: 99 };
  const onAddToCart = jest.fn();

  render(<ProductCard product={product} onAddToCart={onAddToCart} />);

  // Find by data-testid
  const card = screen.getByTestId('product-card-item');
  expect(card).toBeInTheDocument();

  // Find button and click
  const button = screen.getByRole('button');
  fireEvent.click(button);

  expect(onAddToCart).toHaveBeenCalledWith(1);
});
```

## Quick Reference

**Create custom hook:**
```bash
# Template
export function use{Feature}() {
  const [state, setState] = useState();
  return { state, setState };
}
```

**Icons from Lucide:**
```jsx
import { Package, MapPin, User, ShoppingCart } from 'lucide-react';
<Package className="h-5 w-5" strokeWidth={1.5} />
```

**Conditional classes:**
```jsx
import clsx from 'clsx';

<div className={clsx(
  'base-class',
  isActive && 'active-class',
  { 'conditional-class': someCondition }
)}>
```
