# `useEffect`

`useEffect` synchronizes a component with an external system, such as a subscription, timer, or network request. It is not a general-purpose way to compute values that can be derived during render.

```js
useEffect(() => {
  const subscription = source.subscribe(handleChange);
  return () => subscription.unsubscribe();
}, [source]);
```

The dependency list describes reactive values read by the effect. Cleanup runs before a changed effect is set up again and when the component unmounts. For async work, handle stale results or cancellation so an older request cannot overwrite newer screen state. Follow the exhaustive-deps lint rule rather than suppressing it without a reason.

**Exercise:** Subscribe to a changing value and verify cleanup when the screen loses focus or unmounts.