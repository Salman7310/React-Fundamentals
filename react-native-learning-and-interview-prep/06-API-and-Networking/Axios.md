# Axios

Axios is an HTTP client with request and response interceptors, configurable instances, and convenient JSON handling. It is an alternative to the built-in `fetch`; choose one deliberately and avoid duplicating networking abstractions.

```js
const api = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10_000,
});
```

Handle errors based on the Axios version and runtime: distinguish server responses, requests without a response, and setup errors. Do not log authorization headers or sensitive response bodies. Configure cancellation and authentication refresh carefully to prevent duplicate requests or retry loops.

**Exercise:** Build a small API client module and map expected HTTP failures to user-facing states.