# Flexbox

React Native layouts use Flexbox by default, with `flexDirection: 'column'` unless changed. A parent lays out its children along a main axis and a cross axis.

- `flexDirection` chooses row or column direction.
- `justifyContent` distributes children along the main axis.
- `alignItems` aligns children along the cross axis.
- `flex`, `flexGrow`, and `flexShrink` control how children use available space.
- `gap` can space children in supported React Native versions; verify the version you target.

```js
const styles = StyleSheet.create({
  row: { flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between' },
  content: { flex: 1 },
});
```

**Exercise:** Make a header with a flexible title between two fixed-size actions, then test long translated text.