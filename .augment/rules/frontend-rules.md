# Frontend Development Rules

## TypeScript Best Practices

### Rule 1: Enable Strict Mode and Avoid `any`
Always use TypeScript in strict mode and avoid using `any` type. Use `unknown` for truly unknown types and narrow them with type guards.

**Example:**
```typescript
// ❌ Bad
function processData(data: any) {
  return data.value;
}

// ✅ Good
function processData(data: unknown) {
  if (typeof data === 'object' && data !== null && 'value' in data) {
    return (data as { value: string }).value;
  }
  throw new Error('Invalid data structure');
}
```

**Configuration:**
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true
  }
}
```

### Rule 2: Use Explicit Type Annotations for Public APIs
Always provide explicit type annotations for function parameters, return types, and exported interfaces.

**Example:**
```typescript
// ❌ Bad
export function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// ✅ Good
interface Item {
  price: number;
  name: string;
}

export function calculateTotal(items: Item[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}
```

## ReactJS Conventions

### Rule 3: Use Functional Components with TypeScript Interfaces
Prefer functional components with proper TypeScript interfaces for props. Use `React.FC` sparingly and prefer explicit typing.

**Example:**
```typescript
// ❌ Bad
const UserCard = (props) => {
  return <div>{props.name}</div>;
};

// ✅ Good
interface UserCardProps {
  name: string;
  email: string;
  onEdit?: (userId: string) => void;
}

const UserCard = ({ name, email, onEdit }: UserCardProps) => {
  return (
    <div>
      <h3>{name}</h3>
      <p>{email}</p>
      {onEdit && <button onClick={() => onEdit(email)}>Edit</button>}
    </div>
  );
};
```

### Rule 4: Follow Hooks Rules and Custom Hook Patterns
Always follow React Hooks rules. Extract complex logic into custom hooks with clear naming (use `use` prefix).

**Example:**
```typescript
// ✅ Good - Custom Hook
function useUserData(userId: string) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;
    
    async function fetchUser() {
      try {
        const data = await api.getUser(userId);
        if (!cancelled) {
          setUser(data);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err as Error);
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    }

    fetchUser();
    return () => { cancelled = true; };
  }, [userId]);

  return { user, loading, error };
}
```

## CSS Standards

### Rule 5: Use BEM Naming Convention and CSS Modules
Use BEM (Block Element Modifier) naming convention with CSS Modules for component-scoped styles.

**Example:**
```css
/* UserCard.module.css */
.userCard {
  padding: 1rem;
  border: 1px solid #ddd;
}

.userCard__header {
  font-size: 1.5rem;
  font-weight: bold;
}

.userCard__email {
  color: #666;
}

.userCard--highlighted {
  border-color: #007bff;
  background-color: #f0f8ff;
}
```

```typescript
// UserCard.tsx
import styles from './UserCard.module.css';

const UserCard = ({ name, email, highlighted }: UserCardProps) => {
  const cardClass = highlighted 
    ? `${styles.userCard} ${styles['userCard--highlighted']}`
    : styles.userCard;
    
  return (
    <div className={cardClass}>
      <h3 className={styles.userCard__header}>{name}</h3>
      <p className={styles.userCard__email}>{email}</p>
    </div>
  );
};
```

### Rule 6: Implement Mobile-First Responsive Design
Always design mobile-first using responsive breakpoints. Use CSS custom properties for theming.

**Example:**
```css
/* Mobile-first approach */
:root {
  --spacing-unit: 0.5rem;
  --max-width: 1200px;
}

.container {
  padding: var(--spacing-unit);
  width: 100%;
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    padding: calc(var(--spacing-unit) * 2);
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    max-width: var(--max-width);
    margin: 0 auto;
    padding: calc(var(--spacing-unit) * 3);
  }
}
```

