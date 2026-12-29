# FlatList Optimization

`FlatList` virtualizes rows so a long collection does not need every item mounted at once. Start with correct keys and a lightweight row component, then profile before tuning virtualization settings.

- Provide stable, unique `keyExtractor` values.
- Keep `renderItem` and item props stable when that enables useful memoization.
- Avoid expensive work inside every row render; precompute or select only needed data.
- Use `getItemLayout` only when row dimensions are predictable.
- Tune windowing and batch props based on measured memory, blanking, and responsiveness.

**Exercise:** Compare scrolling performance with realistic data and images. Confirm that optimization does not break dynamic row heights or accessibility.