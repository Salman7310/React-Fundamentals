# `useState`

`useState` adds local state to a function component. Updating state schedules a render; it does not mutate the existing value in place. Use functional updates when the next value depends on the previous value.

```js
const [count, setCount] = useState(0);

function increment() {
  setCount(current => current + 1);
}
```

For objects and arrays, create a new value when updating so React can detect the change. Keep state minimal: derive values from existing state and props when practical. Hooks must be called at the top level of a component or custom hook, not conditionally or inside loops.

**Exercise:** Build a counter with increment, decrement, and reset actions; decide whether decrementing below zero should be allowed.