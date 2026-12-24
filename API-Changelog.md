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

## v10.4.0

- 🟢 `DirectoryCacheStore`: a cache on disk with one file per response. Use it instead of `FileCacheStore`. [Caching](Caching)
- 🟡 `JsonCacheStore` and `FileCacheStore` save in the background. Call `flush()` where you relied on the file being there, for example in a test.
- 🟡 `listAll` fetches up to four pages at the same time. `withMaxConcurrentRequests` lowers it. [Pagination and Finders](Pagination-and-Finders)
- 🟡 Connections stay open for 15 seconds, so a request soon after another skips the TLS handshake.

---

## v10.3.1

- 🟢 `WordpressClient.generic()` works again; in 10.3.0 it always threw.

---

## v10.3.0

- 🟢 `WordpressClient.connect` and `findRestApi` take whatever address a person types. Plain permalinks and a renamed `wp-json` work. [Usage](Usage)
- 🟢 `package:wordpress_client/flutter.dart`: no more `hide` next to Flutter's own names.
- 🟡 A redirect that was not followed is a failure. Before, a write sent to the `http://` or wrong `www` address looked successful although it never reached WordPress.
- 🟡 `dateGmt` and `modifiedGmt` are UTC. Remove any manual correction and use `.toLocal()`.
- 🟡 `parsedText` reads like the page: entities become characters, scripts and styles are dropped.
- 🟡 `withFields` always asks for `id` as well.
- Deprecated: `Page` is now `WordpressPage` and `Theme` is now `WordpressTheme`.

---

## v10.2.0

Nothing breaks. Three names are deprecated and will be removed in 11.0:

| Deprecated | Use |
| --- | --- |
| `Widget` | `WordpressWidget` (the old name clashed with Flutter's `Widget`) |
| `RetriveApplicationPasswordRequest` | `RetrieveApplicationPasswordRequest` |
| `register(..., overriteIfTypeExists: true)` | `register(..., overwriteIfTypeExists: true)` |

Added

- 🟢 Web and WebAssembly: the main library no longer imports `dart:io`. Use `CreateMediaRequest.fromBytes` on the web. `cookie_jar` and `dio_cookie_manager` are no longer dependencies. [Usage](Usage)
- 🟢 `WordpressClient.forWordpressCom`, `BearerTokenAuth` / `WordpressAuth.bearer`, `WordpressComOAuth`. [WordPress.com and Jetpack](WordPress-com-and-Jetpack)
- 🟢 `client.forNetworkSite` and `client.siteUrl`. [Multisite](Multisite)
- 🟢 `JsonCacheStore`, `JsonWriteQueueStore`, and in `package:wordpress_client/io.dart` `FileCacheStore`, `FileWriteQueueStore`. `WordpressRawResponse.toJson` / `fromJson`. [Caching](Caching), [Offline Write Queue](Offline-Write-Queue)
- 🟢 `metaValue<T>`, `acfValue<T>`, `acf`, and `acf:` on create and update requests; `meta:` on `UpdatePageRequest`. [Meta and ACF](Meta-and-ACF)
- 🟢 `updateIfUnmodified`. [Concurrent Edits](Concurrent-Edits)
- 🟢 `dart run wordpress_client:generate`. [Model Generator](Model-Generator)
- `WordpressRequest.metaSkipCache`, `BootstrapBuilder.withoutMiddlewares()`, `ISelfRepresentative` exported.

Fixed

- 🟡 A second `reconfigure` builds on the first instead of on the settings the client was created with. Builders copy the header, interceptor and middleware lists they inherit, so changing one client no longer changes another.

---

## v10.1.0

Added

- `client.resource<T>(restBase, decoder: ...)`: typed CRUD and pagination for custom post types and plugin collections. [Custom Post Types](Custom-Post-Types)
- `client.batch`: WordPress batch endpoint with chunking and per-item results. [Batch Requests](Batch-Requests)
- `AppPasswordFlow`: browser authorize flow. [Browser Sign-In](Browser-Sign-In)
- `withEmbed()` / `withFields()` and the typed `Embedded` view (`post.embedded`). [Embed and Fields](Embed-and-Fields)
- `withRequestDeduplication()` and `withMaxConcurrentRequests(n)`. [Request De-duplication and Concurrency](Request-Deduplication-and-Concurrency)
- `LoggingMiddleware` and `OfflineWriteQueue`. [Logging](Logging), [Offline Write Queue](Offline-Write-Queue)
- `Ability.requiredCapabilities`.

Changed

- 🟡 `WordpressEvents.onError` and `onCancel` now fire. [Events and Statistics](Events-and-Statistics)
- 🟡 Response middlewares also see transport failures (negative `code`), and their `extra` carries the request metadata. Middlewares that assumed `onResponse` only runs for HTTP answers should check `response.code < 0`.
- 🟡 Your own middleware named `LoggingMiddleware` now clashes with the built-in class; rename it or hide the import.
- All interface types (`PostsInterface`, ...) are exported.
- `Tag.count` defaults to 0 when the server omits it.

---

## v10.0.0

Breaking

- 🔴 **Origin lock**: an absolute `RequestUrl` is used only when scheme, host and port match the base URL; otherwise `RequestErrorType.originMismatch`.
- 🔴 **Credentials follow the origin**: `reconfigure(baseUri:)` to another origin drops the default authorization and discovery cache. `clearDefaultAuthorization()` survives later `reconfigure` calls. New: `withoutDefaultAuthorization()`.
- 🔴 **Request metadata** moved from pseudo HTTP headers to `WordpressRequest.extra` (`metaMethod`, `metaUrl`, `metaQuery`), copied onto `WordpressRawResponse.extra`.
- 🔴 **No process-wide state**: `CodableMap` and endpoint statistics are per client. `CodableMap.getDecoder` / `getEncoder` are instance methods; `serialize<T>()` / `deserialize<T>()` are removed.
- 🔴 **Classified transport errors**: `RequestErrorType.timeout`, `connectionFailed`, `requestCancelled`, `invalidResponse`, `originMismatch` (appended; existing indices unchanged). The exception and stack trace are in `extra`.

Behaviour changes

- 🟡 Only `2xx` responses are cached (3xx used to be). A write now evicts only its own resource; use `CacheInvalidation.all` for the old behaviour.
- 🟡 GraphQL requests pass through middlewares, and transport errors are failures instead of exceptions.
- 🟡 `mutate` rejects non-mutation documents (`ArgumentError`), always uses `POST` and clears the cache; `POST` queries no longer clear the cache.

Added

- 🟢 Typed failures: `response.failure` returns a sealed `WordpressFailure` (`NetworkFailure`, `AuthFailure`, `ApiFailure`, `DecodeFailure`, `MiddlewareFailure`, `ClientFailure`). See [Error Handling and Responses](Error-Handling-and-Responses).
- 🟢 **Retries**: `withRetryPolicy`, `RetryPolicy`, `WordpressRequest.retryPolicy`. See [Retries](Retries).
- 🟢 **Auto-pagination**: `listPages`, `listAll` on every list interface. See [Pagination and Finders](Pagination-and-Finders).
- 🟢 **Cache**: resource-level invalidation (default), `ISelectiveCache`, `ttlFor`, `shouldCache`, ETag / Last-Modified revalidation, `MiddlewareRawResponse.requestHeaders`. See [Caching](Caching).
- 🟢 **GraphQL**: `execute` (data + errors), `useGet`, `paginate` / `queryAll`, `batch`, Automatic Persisted Queries. See [GraphQL](GraphQL).
- 🟢 **Abilities API** (WordPress 6.9+): `client.abilities`. See [Abilities](Abilities).
- 🟢 `package:wordpress_client/testing.dart`: `MockWordpressAdapter`, `MockResponse`, `RecordedRequest`. See [Testing](Testing).

Fixed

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
