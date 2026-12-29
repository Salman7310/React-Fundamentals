# TurboModules

TurboModules are the New Architecture's native-module system. They use JSI-based integration and can support lazy loading and stronger typed interfaces through code generation.

A module still needs a native implementation, correct lifecycle handling, platform-specific setup, and compatibility with the app's build system. Codegen contracts should stay aligned with their native implementations. Most application teams should consume maintained modules instead of writing one unless a real native requirement exists.

**Interview prompt:** Describe how a typed module specification connects JavaScript calls to native implementations, and what can go wrong when versions drift.