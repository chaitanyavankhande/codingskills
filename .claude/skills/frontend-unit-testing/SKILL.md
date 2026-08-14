---
name: frontend-unit-testing
description: Use when writing or reviewing React/TypeScript component unit tests — Vitest or Jest, React Testing Library, mocking hooks/API calls, query priority, avoiding implementation-detail testing. Trigger whenever the user asks to write, fix, or review a unit test for a React component, hook, or utility function.
---

# Frontend Unit Testing (React / TypeScript)

Prerequisite: read `/.claude/skills/testing-overview/SKILL.md` first for naming, coverage, and CI rules shared across all test types. This file covers what's specific to frontend **unit** tests — a single component, hook, or function in isolation, no real network, no browser automation.

## 1. Toolchain

| Purpose | Tool |
|---|---|
| Test runner | Vitest (preferred for Vite projects) or Jest — pick one per project, don't mix |
| Rendering / querying | React Testing Library (RTL) |
| User interaction | `@testing-library/user-event` — not `fireEvent` directly |
| API/network mocking | MSW (Mock Service Worker) — not manual `fetch`/`axios` mocks |
| Assertions | `@testing-library/jest-dom` matchers (`toBeInTheDocument`, `toHaveTextContent`, etc.) |

## 2. Core Principle: Test Behavior, Not Implementation

Test what the user sees and does, not internal component state or private methods.

```tsx
// ❌ Bad — testing implementation details
const wrapper = shallow(<Counter />);
expect(wrapper.state('count')).toBe(0);

// ✅ Good — testing what the user actually experiences
render(<Counter />);
expect(screen.getByText('Count: 0')).toBeInTheDocument();
```

If a refactor that doesn't change user-visible behavior breaks the test, the test was testing the wrong thing.

## 3. Query Priority (RTL)

Use queries in this priority order — higher = closer to how a real user/assistive tech finds the element:

1. `getByRole` (with `name` option) — best default, mirrors accessibility tree
2. `getByLabelText` — form fields
3. `getByPlaceholderText`
4. `getByText`
5. `getByDisplayValue`
6. `getByTestId` — **last resort only**, when no accessible query works

```tsx
// ✅ Preferred
screen.getByRole('button', { name: /submit/i });

// ⚠️ Only when nothing else applies
screen.getByTestId('submit-btn');
```

Reaching for `getByTestId` as a default is a signal the component may have an accessibility gap worth flagging, not just a testing shortcut.

## 4. User Interactions

Always use `user-event`, not `fireEvent`, for realistic interaction simulation (it fires the full sequence of real browser events):

```tsx
import userEvent from '@testing-library/user-event';

test('submits form when button clicked', async () => {
  const user = userEvent.setup();
  render(<LoginForm onSubmit={mockSubmit} />);

  await user.type(screen.getByRole('textbox', { name: /email/i }), 'test@example.com');
  await user.click(screen.getByRole('button', { name: /log in/i }));

  expect(mockSubmit).toHaveBeenCalledWith({ email: 'test@example.com' });
});
```

## 5. Async Assertions

Use `findBy*` (async, waits + retries) for elements that appear after an async action, and `waitFor` for arbitrary async conditions. Never use manual `setTimeout`-based waits.

```tsx
test('shows success message after save', async () => {
  render(<SaveButton />);
  await userEvent.click(screen.getByRole('button', { name: /save/i }));

  expect(await screen.findByText(/saved successfully/i)).toBeInTheDocument();
});
```

## 6. Mocking API Calls — Use MSW, Not Manual Mocks

```tsx
// mocks/handlers.ts
export const handlers = [
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'Jane Doe' });
  }),
];
```

Manual `vi.mock('./api')` / `jest.mock('./api')` is acceptable for simple cases (mocking a single imported function), but prefer MSW when the component makes real fetch/axios calls — it tests the actual request-handling code path instead of bypassing it.

## 7. Mocking Hooks

Mock only what's necessary — prefer providing real context/providers over mocking hooks wholesale when feasible:

```tsx
// ✅ Preferred — wrap with real provider, use real hook behavior
render(
  <AuthProvider value={{ user: mockUser }}>
    <ProfilePage />
  </AuthProvider>
);

// ⚠️ Use only when the real provider is impractical to set up
vi.mock('../hooks/useAuth', () => ({
  useAuth: () => ({ user: mockUser }),
}));
```

## 8. Custom Hook Testing

Use `renderHook` from RTL, not by mounting a throwaway component manually:

```tsx
import { renderHook, act } from '@testing-library/react';

test('useCounter increments count', () => {
  const { result } = renderHook(() => useCounter());

  act(() => result.current.increment());

  expect(result.current.count).toBe(1);
});
```

## 9. Snapshot Testing — Use Sparingly

Avoid full-component snapshot tests as a default — they're low-signal (any markup change breaks them) and reviewers rubber-stamp large diffs. Acceptable for small, stable, presentational output (e.g. a formatted string, a small SVG icon), not for entire component trees.

## 10. Test File Location & Naming

- Co-located: `Button.tsx` next to `Button.test.tsx` (or `.spec.tsx` — pick one convention per repo)
- One `describe` block per component/hook, one `it`/`test` per behavior (see `/.claude/skills/testing-overview/SKILL.md` §2)

## 11. Common Anti-Patterns to Reject in Review

- Asserting on class names or CSS instead of visible text/role/accessible name
- Testing that a mocked function was called without asserting anything about resulting UI/behavior
- Giant snapshot files nobody actually reviews line-by-line
- `fireEvent.click` when `user-event` would exercise the real event sequence
- Wrapping every test in unnecessary `act()` calls "just in case" — RTL's async utilities already handle this correctly
