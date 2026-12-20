# Give fetch a timeout

```js
const res = await fetch(url, { signal: AbortSignal.timeout(5000) });
```

The request is aborted after 5 seconds and throws a `TimeoutError`. Combine it with a user-cancel signal using `AbortSignal.any([userSignal, AbortSignal.timeout(5000)])`.
