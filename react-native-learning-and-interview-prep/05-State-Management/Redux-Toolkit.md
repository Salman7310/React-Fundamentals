# Redux Toolkit

Redux Toolkit (RTK) is the recommended standard way to write Redux. `configureStore` sets up common middleware and development checks; `createSlice` generates action creators and reducers; RTK Query can manage server data and caching.

```js
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment(state) { state.value += 1; },
  },
});
```

The apparent mutation syntax is handled by Immer to produce immutable updates. Use typed hooks with TypeScript and select narrow state slices. Compare RTK Query with the app's existing networking approach before introducing a second cache.

**Exercise:** Add a slice and a typed selector, then test a reducer independently.