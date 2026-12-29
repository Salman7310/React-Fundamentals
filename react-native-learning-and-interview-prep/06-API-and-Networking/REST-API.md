# REST APIs

A REST-style API exposes resources through HTTP methods and status codes. A mobile client sends requests, parses responses, and translates remote data into UI states such as loading, success, empty, and error.

- Use `GET` to read, `POST` to create, `PUT` or `PATCH` to update, and `DELETE` to remove resources according to the API contract.
- Check `response.ok`; `fetch` does not reject merely because the server returned a 4xx or 5xx status.
- Validate and type response data at the boundary instead of trusting arbitrary JSON.
- Consider pagination, retries, timeouts, offline behavior, and authentication explicitly.

**Exercise:** Fetch a paginated collection and implement loading, empty, retry, and error states. Never embed privileged API secrets in a mobile bundle.