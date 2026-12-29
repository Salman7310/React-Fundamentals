# Push Notifications

Push notifications involve app permission, a platform push provider, a device token, and a trusted server that sends messages. A client should not contain provider credentials used to send notifications.

Ask permission at a meaningful point, handle denied or provisional states, and route notification taps to destinations safely. Treat notification payloads as untrusted input and validate route identifiers before use. Plan token rotation, logout, delivery failures, and notification preferences.

**Exercise:** Document the end-to-end flow from permission request to server delivery and tap handling. Check current Expo and platform requirements; simulators may not behave like physical devices.