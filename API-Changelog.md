# API Changelog

Behaviour and API changes that can affect your code. The full list is in the [CHANGELOG](https://github.com/ArunPrakashG/wordpress_client/blob/master/CHANGELOG.md).

## v10 migration checklist

1. Absolute `RequestUrl`s must be on the client's origin, or the request fails with `originMismatch`.
2. After `reconfigure(baseUri: <other origin>)`, set credentials again.
3. Middlewares: read `request.extra[WordpressRequest.metaUrl]` (and `metaMethod`, `metaQuery`) instead of the old `request-url` / `method` / `request-query` headers.
4. Replace global `serialize<T>()` / `deserialize<T>()` and static `CodableMap` calls with instance methods.
5. Timeouts, connection errors and cancellations are no longer `internalGenericError`; match `RequestErrorType.timeout`, `connectionFailed`, `requestCancelled`, or switch over `response.failure`.
6. If you wrote a cache store, nothing changes unless you want resource-level eviction: implement `ISelectiveCache`.

---

## v10.2.0

- 🟢 **Abilities API** (WordPress 6.9+): `client.abilities`. See [Abilities](Abilities).
- 🟢 **GraphQL**: `execute` (data + errors), `useGet`, `paginate` / `queryAll`, `batch`, Automatic Persisted Queries. See [GraphQL](GraphQL).
- 🟡 GraphQL requests now pass through middlewares, and transport errors are failures instead of exceptions.
- 🟡 `mutate` rejects non-mutation documents (`ArgumentError`), always uses `POST` and clears the cache; `POST` queries no longer clear the cache.

## v10.1.0

- 🟢 **Retries**: `withRetryPolicy`, `RetryPolicy`, `WordpressRequest.retryPolicy`. See [Retries](Retries).
- 🟢 **Auto-pagination**: `listPages`, `listAll` on every list interface. See [Pagination and Finders](Pagination-and-Finders).
- 🟢 **Cache**: resource-level invalidation (default), `ISelectiveCache`, `ttlFor`, `shouldCache`, ETag / Last-Modified revalidation, `MiddlewareRawResponse.requestHeaders`. See [Caching](Caching).
- 🟡 Only `2xx` responses are cached (3xx used to be). A write now evicts only its own resource; use `CacheInvalidation.all` for the old behaviour.

## v10.0.0

Breaking

- 🔴 **Origin lock**: an absolute `RequestUrl` is used only when scheme, host and port match the base URL; otherwise `RequestErrorType.originMismatch`.
- 🔴 **Credentials follow the origin**: `reconfigure(baseUri:)` to another origin drops the default authorization and discovery cache. `clearDefaultAuthorization()` survives later `reconfigure` calls. New: `withoutDefaultAuthorization()`.
- 🔴 **Request metadata** moved from pseudo HTTP headers to `WordpressRequest.extra` (`metaMethod`, `metaUrl`, `metaQuery`), copied onto `WordpressRawResponse.extra`.
- 🔴 **No process-wide state**: `CodableMap` and endpoint statistics are per client. `CodableMap.getDecoder` / `getEncoder` are instance methods; `serialize<T>()` / `deserialize<T>()` are removed.
- 🔴 **Classified transport errors**: `RequestErrorType.timeout`, `connectionFailed`, `requestCancelled`, `invalidResponse`, `originMismatch` (appended; existing indices unchanged). The exception and stack trace are in `extra`.

Fixed / added

- 🟢 Typed failures: `response.failure` returns a sealed `WordpressFailure` (`NetworkFailure`, `AuthFailure`, `ApiFailure`, `DecodeFailure`, `MiddlewareFailure`, `ClientFailure`). `errorType` on failure responses. See [Error Handling and Responses](Error-Handling-and-Responses).
- 🟢 `package:wordpress_client/testing.dart`: `MockWordpressAdapter`, `MockResponse`, `RecordedRequest`. See [Testing](Testing).
- 🟢 Cache hits now work (lookup and store keys differed before); keys hold a SHA-256 digest of `Authorization`, not the header.
- 🟢 `duration` covers the whole round trip. A 2xx body that cannot be decoded is an `invalidResponse` failure instead of a thrown cast error.

## v9.4.0

- 🟢 GraphQL registered queries (`RegisteredQuery`, `register`, `executeRegistered`).

## v9.3.0

- 🟢 `retrieveStream` / `requestStream`: polling streams. See [Streaming and Polling](Streaming-and-Polling).

## v9.0.0

- 🟢 Fluent builder `client.<interface>.query`. See [Fluent Queries](Fluent-Queries).
- 🟢 `client.<interface>.extensions`: `getById`, `findBySlug`, `listAll`. See [Interfaces and Extensions](Interfaces-and-Extensions).

## v8.0.0

- 🔴 Minimum Dart `>=3.0.0`.
- 🔴 Dependencies updated, deprecated members removed, API overhauled (setup and usage changed).

## v5.2.1

- 🔴 Interface API reworked: a standard way to define custom endpoint requests. See [Using Custom Requests](Using-Custom-Requests).

## v5.1.0

- 🔴 Authorization API reworked; custom authorization became simpler. See [Authorization](Authorization).

---

🔴 breaking · 🟡 behaviour change · 🟢 additive
