---
name: frontend
description: "React/TypeScript frontend patterns for files in src/components, src/pages, src/hooks, src/stores, src/api, src/types, and .tsx/.ts files"
user-invocable: false
disable-model-invocation: false
---

# Frontend Development

## Architecture Patterns

- **Component-based**: Small, focused components with typed props
- **State management**: Zustand stores for global state
- **Data fetching**: React Query for all API calls, never fetch in components directly

## Code Patterns

### Component Structure
```tsx
interface UserCardProps {
  user: User;
  onEdit: (id: string) => void;
}

export function UserCard({ user, onEdit }: UserCardProps) {
  return (
    <div className="rounded-lg border p-4">
      <h3>{user.name}</h3>
      <button onClick={() => onEdit(user.id)}>Edit</button>
    </div>
  );
}
```

### API Integration
```tsx
function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: () => api.users.list(),
  });
}
```

## Implementation Checklist

1. **Read specs**: PRD for user stories, API spec for endpoints, wireframes/designs
2. **Create/update files**: Page component -> feature components -> API hooks -> routing -> store
3. **Test**: Component tests, user interactions, error states, loading states

## Don't
- Use `any` type
- Fetch data in components directly
- Put business logic in components
- Skip loading/error states

## References
- [Architecture](docs/02-ARCHITECTURE.md)
- [API Spec](docs/03-API-SPECIFICATION.md)
