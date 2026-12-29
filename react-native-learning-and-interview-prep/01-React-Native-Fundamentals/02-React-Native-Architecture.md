# React Native Architecture

A React Native app combines a JavaScript application runtime with native platform code. React renders the component tree; platform views, native modules, and the host application provide device UI and capabilities.

## Mental model

- **JavaScript / React:** component logic, event handlers, and most application state.
- **Renderer:** translates React updates into native view operations. Fabric is the modern renderer.
- **Native modules:** expose platform capabilities such as storage or sensors to JavaScript. TurboModules are the modern module system.
- **JSI:** a C++ interface that enables direct, efficient communication between JavaScript and native code.
- **Hermes:** an optimized JavaScript engine commonly used by React Native.

The legacy architecture relied on an asynchronous serialized bridge. The New Architecture replaces that model with JSI-based interfaces and concurrent-rendering support. Details depend on the React Native version and library compatibility.

**Exercise:** Trace a button tap from the native touch system to a JavaScript handler and back to a visible state update.