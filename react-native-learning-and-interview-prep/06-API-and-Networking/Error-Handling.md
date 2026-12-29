# Error Handling

Reliable apps treat failures as normal states. Separate transport failures, HTTP errors, invalid response data, and user cancellation; each may need different retry or display behavior.

A screen should communicate progress, show useful recovery actions, and avoid replacing an error with an empty success state. Preserve enough diagnostics for debugging while excluding credentials and sensitive personal data. Retry only operations that are safe to retry, use bounded backoff where appropriate, and avoid retrying user cancellation.

**Exercise:** Simulate offline, timeout, server-error, malformed-data, and empty-success responses. Write down what the user sees and what can be retried.