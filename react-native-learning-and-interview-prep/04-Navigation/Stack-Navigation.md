# Stack Navigation

A stack navigator models screens pushed onto and popped from a navigation history. It is commonly used for flows such as a list, item details, and an edit screen. React Navigation is a widely used option; install and configure packages according to its current documentation and your Expo or native workflow.

```js
<Stack.Screen name="Details" component={DetailsScreen} />

navigation.navigate('Details', { itemId });
```

Declare route parameter types in TypeScript, validate data when appropriate, and avoid passing large mutable objects through route params. Prefer passing a stable identifier and loading current data at the destination.

**Exercise:** Implement a list-to-details flow and define a typed route parameter.