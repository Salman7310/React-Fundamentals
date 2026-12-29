# Styling in React Native

Styles are JavaScript objects, commonly created with `StyleSheet.create`. Properties are generally camel-cased, and most dimensions are density-independent units rather than CSS pixels. React Native supports a useful subset of CSS concepts, not the browser stylesheet model.

```js
import { StyleSheet, Text, View } from 'react-native';

export function Card({ title }) {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>{title}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, borderRadius: 12, backgroundColor: '#fff' },
  title: { fontSize: 18, fontWeight: '600', color: '#172033' },
});
```

Prefer reusable design tokens for repeated colors and spacing. Style arrays are applied left to right, so later styles override earlier ones. Check platform-specific differences and accessibility text scaling rather than assuming browser behavior.