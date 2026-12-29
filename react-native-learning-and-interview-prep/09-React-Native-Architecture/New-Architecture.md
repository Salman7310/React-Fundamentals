# React Native New Architecture

The New Architecture groups several related pieces: JSI, Fabric, TurboModules, and the infrastructure needed for React concurrent features. It replaces key limitations of the legacy serialized bridge and improves opportunities for typed, synchronous, and more direct native interactions where appropriate.

It is not a single switch that makes every app faster. Migration and compatibility depend on the React Native release, Expo or native build configuration, and third-party libraries. Check official release notes and library support before changing project settings; measure the production app after migration.

**Review checklist:** Identify your renderer and module system, audit dependency compatibility, validate both platforms, and compare startup, responsiveness, and stability before and after.