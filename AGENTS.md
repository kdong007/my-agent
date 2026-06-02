# AGENTS.md

This document defines coding standards and preferred patterns for this repository.

When making changes, follow these guidelines unless there is a strong reason not to.

---

# General Principles

* Prefer simple, readable code over clever abstractions.
* Prioritize correctness before optimization.
* Profile before introducing performance optimizations.
* Keep changes focused and scoped to the task.
* Follow existing patterns within the codebase unless they conflict with this document.
* Avoid introducing new dependencies without clear justification.
* Prefer maintainability over cleverness.
* Make invalid states impossible where practical.

---

# Framework Preference Order

When working in this repository:

1. Follow framework conventions.
2. Follow repository conventions.
3. Follow AGENTS.md.
4. Fall back to general React best practices.

Do not introduce patterns that conflict with the framework.

---

# Code Changes

* Make the smallest change that satisfies the requirement.
* Avoid unrelated refactors.
* Preserve existing behavior unless explicitly requested.
* Prefer incremental improvements over large rewrites.
* Do not change coding patterns solely for personal preference.

---

# Dependency Management

* Prefer existing dependencies before introducing new ones.
* Do not add a new library if the problem can be solved reasonably with existing tooling.
* Justify all new dependencies.
* Remove unused dependencies when encountered.
* Favor widely adopted, actively maintained libraries.

---

# Commits

Use Conventional Commits:

```text
feat(scope): add user search
fix(auth): handle token refresh failure
refactor(api): simplify query key generation
chore(deps): upgrade react-router
```

---

# React Components

## Preferred Component Style

Use named function declarations.

```tsx
function UserProfilePage() {
  return <div />;
}
```

Avoid:

```tsx
const UserProfilePage = () => {
  return <div />;
};
```

## Props

Use destructuring defaults.

```tsx
function Button({ disabled = false }: Props) {
  ...
}
```

Do not use `defaultProps`.

## Component Design

* Keep components focused on a single responsibility.
* Prefer composition over inheritance.
* Extract reusable logic into custom hooks.
* Avoid deeply nested component trees when possible.
* Keep business logic out of presentation components when practical.

---

# React Performance

Do not add `useMemo` or `useCallback` by default.

Only use them when:

* Profiling identifies a bottleneck.
* Referential stability is required.
* A memoized child depends on them.

Avoid:

```tsx
const value = useMemo(() => ({ foo }), [foo]);
```

unless a measurable performance issue exists.

---

# Data Fetching

## Client-Side Data Fetching

Prefer TanStack Query (React Query) for client-side data fetching and mutations.

```tsx
const { data } = useSuspenseQuery(...);
```

Use Suspense and Error Boundaries for loading and error handling when appropriate.

## Query Keys

Always include all request parameters in query keys.

```tsx
['users', userId]
['projects', filters]
```

Centralize query keys in a dedicated `queryKeys.ts`.

## Conditional Queries

Avoid:

```tsx
enabled: !!id
```

for required route parameters.

Validate required inputs at the boundary and trust the type downstream.

Use `enabled` only for genuinely conditional fetching.

Examples:

* User-triggered searches
* Feature flags
* Dependent queries

## Mutations

Handle success and error behavior within mutation hooks.

```tsx
useMutation({
  mutationFn,
  onSuccess,
  onError,
});
```

Avoid scattering mutation side effects throughout UI components.

---

# Routing

## SPA Applications

For SPA applications, prefer React Router.

Use React Router navigation APIs.

```tsx
navigate('/users');
```

Avoid:

```tsx
window.location.assign('/users');
```

for internal navigation.

## SSR Frameworks

When using SSR frameworks such as Remix or Next.js, follow framework conventions and best practices instead of forcing SPA patterns.

## Route Parameters

Validate required route parameters early.

Throw immediately when required parameters are missing.

```tsx
if (!userId) {
  throw new Error('Missing userId');
}
```

## Redirects

* Use route configuration, loaders, or framework-native mechanisms for static redirects.
* Use component-level redirects only when redirect behavior depends on runtime state.

## Code Splitting

Use route-level code splitting.

Bundle boundaries should align with route boundaries.

---

# TypeScript

* Enable strict mode.
* Avoid `any`.
* Prefer type inference when obvious.
* Prefer discriminated unions over boolean state flags.
* Model impossible states as impossible types.
* Validate external or untrusted data at runtime.
* Prefer explicit types at API boundaries.

Prefer:

```ts
type State =
  | { status: 'loading' }
  | { status: 'success'; data: User }
  | { status: 'error'; message: string };
```

over:

```ts
type State = {
  loading: boolean;
  error: boolean;
};
```

---

# State Management

## Local State

Use:

* `useState`
* `useReducer`

for component state.

## Shared State

Use Jotai for client state.

Do not store server state in Jotai.

React Query is the source of truth for server state.

Avoid duplicating the same data across multiple stores.

Keep global state minimal.

---

# Styling

* Keep styles close to components.
* Prefer design tokens over hardcoded values.
* Extract shared styles only when reuse is demonstrated.
* Avoid magic numbers for spacing and sizing.

---

# Error Handling

* Use Error Boundaries for unexpected UI failures.
* Fail fast on invalid application state.
* Log unexpected errors through the project's monitoring solution.
* Do not silently swallow exceptions.
* Prefer handling errors at boundaries rather than deep within component trees.

---

# Testing

* Test behavior, not implementation details.
* Prefer integration tests over excessive mocking.
* Mock network boundaries, not application logic.
* Keep tests readable and maintainable.
* Add tests for bug fixes when practical.

---

# Preferred Libraries

| Concern              | Preferred Library  |
| -------------------- | ------------------ |
| Client Data Fetching | TanStack Query     |
| State Management     | Jotai              |
| Forms                | React Hook Form    |
| Routing (SPA)        | React Router       |
| Date & Time          | day.js             |
| Utility Helpers      | lodash             |
| Reusable Hooks       | @uidotdev/usehooks |
| Monitoring           | Sentry             |

---

# When Unsure

Choose the solution that is:

1. Easier to understand.
2. Easier to maintain.
3. Consistent with existing code.
4. Backed by measurement rather than assumptions.
5. Aligned with framework conventions.
