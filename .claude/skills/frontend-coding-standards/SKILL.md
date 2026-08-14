---
name: frontend-coding-standards
description: Use when writing or reviewing React/TypeScript frontend code — component structure, state management, hooks patterns, folder structure, prop typing, design consistency, accessibility (semantic HTML, labels, keyboard operability, focus management, WCAG). Trigger whenever the user writes a component, hook, or any frontend production code (not test code).
---

# Frontend Coding Standards (React / TypeScript)

For SOLID principles, design patterns, anti-patterns, DRY/YAGNI, and general code-quality review, see `/.claude/skills/code-review-standards/SKILL.md` — this file covers React/TypeScript-specific conventions only.

## 1. Component Structure

- Functional components with hooks only — no class components in new code.
- One component per file, file name matches component name (`UserCard.tsx` exports `UserCard`).
- Single responsibility: if a component's JSX exceeds ~150 lines or mixes unrelated concerns (data fetching + complex layout + business logic), split it.

```tsx
// ✅ Container handles data, presentational component handles rendering
function UserProfileContainer({ userId }: { userId: string }) {
  const { data: user, isLoading } = useUser(userId);
  if (isLoading) return <Spinner />;
  return <UserProfile user={user} />;
}

function UserProfile({ user }: { user: User }) {
  return <div>{user.name}</div>;
}
```

## 2. Prop Typing

Always type props with an explicit `interface` or `type` — never `any`, rarely implicit.

```tsx
// ❌ Bad
function Button(props: any) { ... }

// ✅ Good
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

function Button({ label, onClick, variant = 'primary', disabled = false }: ButtonProps) { ... }
```

- Use `interface` for props (extendable, better error messages); `type` for unions/utility compositions.
- No optional prop should silently change behavior without a sensible default — set defaults in destructuring, not scattered `??` checks in the body.
- Enable `strict: true` in `tsconfig.json`. Treat any new `any` in review as something to justify, not wave through.

## 3. State Management

Decision order — use the lightest tool that solves the problem:

1. **Local state** (`useState`/`useReducer`) — state used by one component and its direct children via props.
2. **Lifted state** — shared by a few nearby components; lift to their common parent, don't reach for global state yet.
3. **Context** — state needed across a subtree without prop-drilling (theme, auth user, feature flags) — not for high-frequency-updating state (causes re-render storms).
4. **Global store** (Redux/Zustand/etc.) — genuinely cross-cutting app state (cart contents, multi-page wizard state, real-time data shared across unrelated routes).

Don't default to global state for everything — most component state should stay local. Reach for Context/global store only when prop-drilling or genuine cross-tree sharing actually becomes a problem.

## 4. Hooks Patterns

- Follow the Rules of Hooks (top-level only, no conditional calls) — let the ESLint `react-hooks` plugin enforce this, don't rely on manual review alone.
- Extract reusable stateful logic into custom hooks (`useDebounce`, `useLocalStorage`, `useUser`) rather than duplicating `useEffect` logic across components.

```tsx
// ✅ Custom hook — reusable, testable in isolation (see /.claude/skills/frontend-unit-testing/SKILL.md §8)
function useUser(userId: string) {
  return useQuery({ queryKey: ['user', userId], queryFn: () => fetchUser(userId) });
}
```

- Avoid `useEffect` for things that don't need it: deriving state from props/state should just be a computed value or `useMemo`, not an effect that sets state.

```tsx
// ❌ Bad — unnecessary effect + extra render
const [fullName, setFullName] = useState('');
useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// ✅ Good — plain computation
const fullName = `${firstName} ${lastName}`;
```

- Always specify the full dependency array — don't suppress the exhaustive-deps lint rule without a documented reason.

## 5. Folder Structure

Feature-based, not type-based, once the app grows past a handful of components:

```
✅ Preferred (by feature)              ⚠️ Avoid at scale (by type)
src/features/orders/                   src/components/
  OrderList.tsx                          OrderList.tsx
  OrderList.test.tsx                     UserProfile.tsx
  useOrders.ts                         src/hooks/
  orders.api.ts                          useOrders.ts
src/features/users/                      useUser.ts
  UserProfile.tsx                      src/api/
  useUser.ts                             orders.api.ts
                                          users.api.ts
```

Shared, cross-feature UI primitives (buttons, inputs, layout) live in `src/components/ui/` or similar — genuinely reusable, not feature-specific.

## 6. Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Component | PascalCase | `UserCard.tsx` |
| Hook | camelCase, `use` prefix | `useDebounce.ts` |
| Utility function | camelCase | `formatCurrency.ts` |
| Type/Interface | PascalCase | `UserProps`, `OrderStatus` |
| Constant | UPPER_SNAKE_CASE for true constants | `MAX_RETRY_COUNT` |

## 7. Type Safety

- No `any`. Use `unknown` when the type genuinely isn't known yet, and narrow it before use.
- No non-null assertion (`!`) as a habit — only when you can justify why TypeScript can't infer what you already know to be true, and prefer a proper guard/check instead where possible.
- Prefer discriminated unions over boolean flag soup for representing state:

```tsx
// ❌ Bad — invalid states are representable (loading + error both true?)
interface State { isLoading: boolean; isError: boolean; data?: User; }

// ✅ Good — only valid states are representable
type State =
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: User };
```

## 8. Error Boundaries

Wrap route-level or feature-level trees in an `ErrorBoundary` so one component's render error doesn't blank the whole app. Don't rely on try/catch inside render — it doesn't catch render errors; use a class-based `ErrorBoundary` or a library like `react-error-boundary`.

## 9. Code Splitting

Lazy-load route-level components with `React.lazy` + `Suspense` for anything not needed on initial paint — don't ship the entire app in one bundle.

```tsx
const OrdersPage = lazy(() => import('./features/orders/OrdersPage'));
```

## 10. Common Anti-Patterns to Reject in Review

- Prop drilling more than 2–3 levels deep — lift to Context instead.
- Inline object/array literals passed as props to memoized children (breaks `React.memo`, causes unnecessary re-renders) — hoist or `useMemo` them.
- Business logic (API calls, data transformation) directly inside JSX event handlers instead of extracted, testable functions/hooks.
- Mixing styling approaches within one codebase (e.g. CSS Modules in one folder, styled-components in another) — pick one convention per project and stay consistent.

## 11. Design Consistency (Avoiding Generic AI Output)

An AI coding agent left to guess at styling defaults to generic, interchangeable-looking UI — default Tailwind spacing/color scales, unstyled default form elements, layouts that don't match the rest of the app. This is a code-quality issue, not just an aesthetic one: it means the change doesn't actually look like it belongs to this product.

- **Use the project's existing design tokens/theme and component library before writing new styling.** If a `Button`, `Card`, or `Input` already exists in `src/components/ui/` (§5), use it — don't hand-roll an equivalent with raw Tailwind classes because it's faster in the moment.
- **Don't invent a new spacing/color/typography scale ad hoc.** If the project has a theme config (Tailwind config, design tokens file, CSS variables), pull values from it; a one-off `mt-[13px]` or hex color that isn't in the palette is a sign of guessing rather than checking.
- **Match existing patterns in the surrounding feature**, not a generic "best practice" layout — a new form in the `orders` feature should look like the other forms in `orders`, not like a fresh Tailwind UI tutorial example.
- Before declaring a UI change done, visually confirm it (see `/.claude/skills/feature-development-workflow/SKILL.md` §6) rather than trusting that reasonable-looking class names produced a reasonable-looking result.

## 12. Accessibility

Accessibility is a functional requirement, not a polish pass — in many jurisdictions it's also a legal one. Target WCAG 2.2 level AA unless the project specifies otherwise. Most of it is free if you build with the right elements from the start and expensive to retrofit later, which is exactly why it belongs in coding standards rather than a pre-launch checklist.

**Semantic HTML first, ARIA only when no native element fits.** A native element brings keyboard behavior, focus handling, and assistive-technology semantics for free; a `div` with an `onClick` brings none of it and needs all three added back manually.

```tsx
// ❌ Not focusable, not keyboard-activatable, announced as nothing
<div className="btn" onClick={handleSave}>Save</div>

// ✅ Focusable, Enter/Space work, announced as a button — no extra code
<button type="button" onClick={handleSave}>Save</button>
```

The first rule of ARIA is not to use ARIA: `role="button"` on a `div` is strictly worse than a `<button>`, and a wrong ARIA attribute is worse than none at all.

- **Every input has a real label.** A `<label htmlFor>` (or wrapping label) — placeholder text is not a label; it disappears on focus and isn't reliably announced. Associate error messages with their field (`aria-describedby`) so the reason for a rejection is available to a screen-reader user, not just visible in red next to it.
- **Everything operable by mouse is operable by keyboard**, in a logical tab order. Never remove focus outlines without replacing them with an equally visible custom `:focus-visible` style — "it looked cleaner" is not a reason to make the app unusable without a mouse.
- **Manage focus on anything that moves it.** Opening a modal moves focus into it and traps it there; closing returns focus to the trigger. Client-side route changes should move focus to the new view's heading — otherwise a screen-reader user is silently left where the old page was.
- **Images:** meaningful `alt` describing purpose, or `alt=""` for purely decorative images so they're skipped rather than announced as noise. Icon-only buttons need an accessible name (`aria-label`).
- **Never convey meaning by color alone** — pair color with text, an icon, or a pattern, and check contrast ratios (4.5:1 for body text at AA).
- **Respect `prefers-reduced-motion`** for non-essential animation.

This connects directly to the testing discipline already in place: `/.claude/skills/frontend-unit-testing/SKILL.md` §3 puts `getByRole`/`getByLabelText` at the top of the query priority precisely because a component that can't be queried that way usually can't be *used* that way either. Reaching for `getByTestId` is a signal to fix the component, not the test. `eslint-plugin-jsx-a11y` (`/.claude/skills/ci-quality-gates/SKILL.md`) catches the mechanical subset automatically — it does not catch focus management or whether an `alt` string is actually meaningful, so it's a floor, not a substitute for review.
