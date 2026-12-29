# Project Structure

A React Native project contains application source, platform configuration, assets, and tooling. Keep feature code understandable and group files by responsibility rather than allowing screens and shared logic to become tangled.

A small app might use:

```text
src/
  components/   reusable UI
  features/     domain-focused screens and logic
  navigation/   route and navigator configuration
  hooks/        reusable React hooks
  services/     API and platform integrations
  theme/        shared colors, spacing, and typography
  types/        shared TypeScript types
```

Expo and Community CLI projects have different native folders and configuration files. Avoid moving generated files or editing native configuration without understanding how your build workflow regenerates them. Keep secrets out of source control; client-embedded values are not truly secret.

**Exercise:** Add a feature folder with a screen, a small reusable component, and a service module. Explain why each file belongs where it does.