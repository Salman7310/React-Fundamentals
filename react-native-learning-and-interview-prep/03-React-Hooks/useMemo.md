# `useMemo`

`useMemo` caches a calculated value between renders while its dependencies remain unchanged. It can help with expensive calculations or stable values passed to memoized children, but it is not a correctness mechanism and has its own cost.

```js
const visibleItems = useMemo(
  () => items.filter(item => item.title.includes(query)),
  [items, query],
);
```

Measure before adding memoization. Keep the dependency list complete, and do not use memoization to hide mutation or unclear data flow. React may discard cached values in some circumstances.

**Exercise:** Profile a list filter before and after memoization with representative data.