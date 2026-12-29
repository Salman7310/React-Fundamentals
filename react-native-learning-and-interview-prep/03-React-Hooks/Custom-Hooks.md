# Custom Hooks

A custom hook is a function whose name starts with `use` and that composes built-in hooks to reuse stateful behavior. It shares logic, not component state: each call normally has its own hook state.

```js
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue(current => !current), []);
  return [value, toggle];
}
```

Keep a hook focused, document its inputs and returned values, and follow the Rules of Hooks. Avoid hiding unrelated side effects behind a generic hook API.

**Exercise:** Extract a debounced search-query hook and test rapid updates and unmount cleanup.