# Fabric

Fabric is React Native's modern rendering system. It is designed to integrate more closely with React, support concurrent rendering capabilities, and improve communication with native views through shared C++ infrastructure.

Fabric changes renderer internals; it does not mean components become browser DOM elements. Apps still need to understand native layout, platform behavior, and library compatibility. The exact rollout and defaults depend on the React Native version and project configuration.

**Exercise:** Explain a UI update from a React state change through rendering to a visible native view, noting where Fabric participates.