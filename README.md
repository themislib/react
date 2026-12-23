# @themislib/react

React store adapter for `@themislib/core`, powered by Preact signals. Wraps the
framework-agnostic `StoreRuntime` in a `ReactStore` whose selectors return
`ReadonlySignal` values.

## What's inside

- `ReactStore` — the React store (selectors return Preact `ReadonlySignal`).
- Signal selector helpers with `.useValue(...args)` for React components.
- React architecture ESLint rules and AI skills.

## Install

```sh
npm install @themislib/core @themislib/react
```

## Quick start

```tsx
import { ReactStore } from '@themislib/react';

const counter = (state = 0, action) =>
  action.type === 'counter/set' ? action.payload : state;

const store = new ReactStore({ counter });
store.init();

const selectCount = store.createSelector((state) => state.counter);

export function Counter() {
  const count = selectCount.useValue();
  return (
    <button onClick={() => store.dispatch({ type: 'counter/set', payload: count + 1 })}>
      {count}
    </button>
  );
}
```
