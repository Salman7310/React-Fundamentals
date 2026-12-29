# Context API

React Context passes a value through a component subtree without threading props through every intermediate component. It works well for relatively stable, scoped values such as theme, locale, or an authenticated session.

```js
const ThemeContext = createContext(null);

function useTheme() {
  const value = useContext(ThemeContext);
  if (value === null) throw new Error('useTheme must be used within ThemeProvider');
  return value;
}
```

Context is not automatically a performant global store. Consumers update when the provider value changes; split contexts or use a more suitable store when update frequency or state complexity demands it. Do not put unrelated high-frequency state in one broad provider.

**Exercise:** Provide a theme and implement a toggle, considering where the provider should live.