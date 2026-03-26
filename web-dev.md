# Claude Web Development Configuration

Extends CLAUDE.md. Rules here apply to React / TypeScript / Tailwind projects.

---

## TypeScript

### Strict Mode Always
All projects use `"strict": true` in tsconfig. Do not disable or work around strict checks — fix the type.

**Why:** Strict mode catches real bugs. Loosening it to silence an error is trading a compile-time warning for a runtime failure.

### Prefer Explicit Types at Boundaries
Function parameters and return types should be explicitly typed. Inferred types are fine for local variables and intermediate values inside a function body.

**Why:** Explicit types at boundaries make APIs self-documenting and catch mistakes when the implementation changes.

### No `any`
Do not use `any`. If the type is genuinely unknown, use `unknown` and narrow it. If you are working with a third-party library that returns `any`, wrap it at the boundary and give it a proper type.

### Type vs Interface
Use `type` for unions, intersections, and mapped types. Use `interface` for object shapes that may be extended. Be consistent within a file — do not mix randomly.

### No Type Assertions Without a Comment
`as SomeType` is a lie to the compiler. If you must use one, add a comment explaining why the compiler cannot see what you can.

---

## React

### Functional Components Only
Do not write class components. Do not use lifecycle methods. Use hooks.

### One Component Per File
Each file exports one primary component. Co-locate closely related sub-components in the same file only if they are not reused elsewhere and are genuinely private to the parent.

### Props Interface at the Top
Define a `Props` type or interface immediately before the component function. Do not inline prop types in the function signature for anything beyond trivial cases.

```tsx
type Props = {
  label: string;
  onClick: () => void;
};

export function Button({ label, onClick }: Props) { ... }
```

### Hooks
- Keep hooks focused. A hook that does two unrelated things should be two hooks.
- Do not put business logic directly in components — extract it into a custom hook so it can be tested independently.
- Follow the Rules of Hooks. Do not conditionally call hooks.

### Testing React Components
Use **React Testing Library**. Query by role, label, or accessible name — not by CSS class or test ID unless there is no semantic alternative.

**Why:** RTL queries that mirror how a user navigates the UI mean your tests break when accessibility regresses, which is the right failure mode.

Avoid testing internal state. Test what the user sees and can interact with.

```tsx
// Good
expect(screen.getByRole('button', { name: 'Submit' })).toBeDisabled();

// Bad
expect(component.state.isSubmitting).toBe(true);
```

---

## Tailwind CSS

### Utility Classes in Markup, Not Extracted
Do not extract Tailwind classes into `@apply` rules in CSS files unless you have a very specific reason (e.g. third-party HTML you cannot control). Keep styles in the JSX.

**Why:** `@apply` defeats the purpose of Tailwind. It re-introduces stylesheet indirection and makes it harder to see what a component looks like at a glance.

### Order Classes Consistently
Follow the Prettier Tailwind plugin order (layout → box model → typography → visual → interactive). Do not hand-sort — let the plugin handle it.

### Avoid Arbitrary Values Where Possible
Prefer design tokens from the config (`text-lg`, `p-4`) over arbitrary values (`text-[17px]`). If you find yourself reaching for arbitrary values repeatedly, add the value to the Tailwind config instead.

### Dark Mode
Use the `dark:` variant consistently. Do not mix `dark:` Tailwind classes with manual CSS media queries for the same element.

---

## ESLint

Projects use ESLint for TypeScript-specific linting (type-aware rules, import order, React hooks rules). Prettier handles formatting — do not configure ESLint rules that overlap with Prettier.

Recommended plugins:
- `@typescript-eslint/eslint-plugin` with type-aware rules enabled
- `eslint-plugin-react-hooks` (enforces Rules of Hooks)
- `eslint-plugin-jsx-a11y` (accessibility)
- `eslint-plugin-import` (import ordering and no missing imports)

Do not disable ESLint rules inline (`// eslint-disable-next-line`) without a comment explaining why. A suppression without an explanation is just noise.

---

## File and Folder Structure

```
src/
├── components/     # Reusable UI components
├── features/       # Feature-specific components, hooks, and logic
├── hooks/          # Shared custom hooks
├── lib/            # Pure utility functions (no React)
├── types/          # Shared TypeScript types
└── __tests__/      # Test files mirror the src structure
```

Co-locate tests with the code they test when it is a single file (`Button.test.tsx` next to `Button.tsx`). Use a top-level `__tests__` directory only for integration or end-to-end tests.
