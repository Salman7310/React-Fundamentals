# Core Components

React Native's core components map React concepts to native UI. Import them from `react-native`; HTML elements such as `div` and `button` are not used in native screens.

- `View`: layout container, analogous to a general-purpose block.
- `Text`: renders text; nested text can be styled within a text block.
- `Image`: displays local or remote images; remote images need dimensions.
- `TextInput`: editable text with platform keyboard behavior.
- `ScrollView`: scrolls a bounded collection of children; it renders all children at once.
- `FlatList`: virtualized list for larger or changing collections.
- `Pressable`: flexible touch interaction with pressed-state styling and accessibility props.

Use semantic accessibility labels and roles where needed. Choose a list component based on data size, and verify touch targets and text scaling on devices.

**Exercise:** Build a profile card with an image, text, and an accessible `Pressable` action.