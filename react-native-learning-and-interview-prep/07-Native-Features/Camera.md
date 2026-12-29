# Camera

Camera integration requires a library compatible with the project's React Native or Expo workflow, device permissions, and a clear capture or selection UX. A camera preview and choosing a photo from the library are separate capabilities.

Request permission in context and explain why it is needed. Handle denial and limited access gracefully, avoid assuming a camera exists, and decide how captured media is stored or uploaded. Native module availability can differ between Expo Go, development builds, simulators, and production builds.

**Exercise:** Build a permission-aware photo selection flow, then test granted, denied, and unavailable states. Follow the current library's platform setup instructions.