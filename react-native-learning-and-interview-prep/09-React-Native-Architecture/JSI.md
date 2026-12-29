# JSI

The JavaScript Interface (JSI) is a C++ interface between a JavaScript engine and native code. It enables JavaScript and C++ objects to interact without routing every call through the old serialized bridge model.

JSI is a foundation used by parts of the New Architecture, not an app-level API that most feature code should call directly. Direct native integration has lifecycle, threading, ownership, and compatibility concerns; prefer maintained libraries and supported module APIs.

**Interview prompt:** Explain how JSI differs from the legacy bridge, then describe one benefit and one responsibility it introduces.