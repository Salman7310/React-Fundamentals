# `useCallback`

`useCallback` returns a cached function identity while its dependencies remain unchanged. It is useful when stable function identity matters, for example when passing a callback to a memoized child or using it as an effect dependency.

```js
const handleSelect = useCallback((id) => {
  setSelectedId(id);
}, []);
```

Every reactive value used by the callback belongs in its dependency list. A callback cache does not make the callback itself faster, and wrapping every handler can make code harder to read without improving rendering.

**Exercise:** Pass a callback to a memoized row and use the profiler to check whether identity stability changes rendering.