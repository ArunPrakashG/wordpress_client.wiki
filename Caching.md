# Caching

A GET cache implemented as a [middleware](Middlewares). Off by default.

```dart
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
  bootstrapper: (b) => b.withCache(ttl: const Duration(minutes: 5)).build(),
);
```

## What is cached

- Only `GET` responses with a `2xx` status.
- The key is method + URL + query + a SHA-256 digest of the `Authorization` header. Different users never share entries, and the credential itself is never stored.
- A hit is answered without a network call and carries the header `X-Cache: HIT`.
- GraphQL reads sent with `useGet: true` are cached too. See [GraphQL](GraphQL).

## Options

```dart
b.withCache(
  ttl: const Duration(minutes: 5),                              // default 1 minute
  ttlFor: (url) =>                                              // per-URL time to live; null = use ttl
      url.path.endsWith('/categories') ? const Duration(hours: 1) : null,
  shouldCache: (response) => response.code == 200,              // veto individual responses
  clearOnWrite: true,                                           // evict after a successful write (default)
  invalidation: CacheInvalidation.resource,                     // or .all
  revalidateWindow: const Duration(hours: 1),                   // see below; Duration.zero turns it off
  cache: MemoryCacheStore<WordpressRawResponse>(),              // the store; default is in memory
)
```

## Invalidation

After a successful `POST`, `PUT`, `PATCH` or `DELETE`:

| `invalidation` | Evicts |
| --- | --- |
| `CacheInvalidation.resource` (default) | Cached GETs of the resource that was written. Writing `/wp/v2/posts/5` evicts `/wp/v2/posts`, `/wp/v2/posts/5`, `/wp/v2/posts/5/revisions`, ... and leaves `/wp/v2/pages` alone |
| `CacheInvalidation.all` | Everything |

`resource` needs a store that implements `ISelectiveCache`; with any other store, or for URLs that are not REST routes, it falls back to `all`. `clearOnWrite: false` turns invalidation off.

GraphQL queries sent over `POST` do not clear the cache; mutations do.

## ETag revalidation

When a cached response has an `ETag` or `Last-Modified` header and its time to live runs out, the entry is kept for `revalidateWindow` (default 1 hour). The next request goes out with `If-None-Match` / `If-Modified-Since`. A `304 Not Modified` refreshes the cached body without downloading it and is returned as a normal `200` with `X-Cache: REVALIDATED`. Entries without a validator are dropped at their time to live.

## Clear it yourself

Keep a reference to the store.

```dart
final store = MemoryCacheStore<WordpressRawResponse>();
final client = WordpressClient(
  baseUrl: baseUrl,
  bootstrapper: (b) => b.withCache(cache: store).build(),
);

store.clear();                                      // everything
store.removeWhere((key) => key.contains('/posts')); // some keys
```

## Keep the cache across restarts

`JsonCacheStore` keeps entries in any text storage you give it, and supports resource-level invalidation.

```dart
// shared_preferences, works on every platform including the web
final cache = JsonCacheStore(
  read: () async => prefs.getString('wp_cache'),
  write: (json) => prefs.setString('wp_cache', json),
  maxEntries: 200,                                  // default; the oldest go first
);
b.withCache(cache: cache, ttl: const Duration(minutes: 10));
```

On the Dart VM and Flutter outside the web, use `DirectoryCacheStore`. It keeps one file per response, so saving stays quick however many are stored, and large responses are decoded on another isolate:

```dart
import 'package:wordpress_client/io.dart';

final dir = (await getApplicationSupportDirectory()).path;   // path_provider
b.withCache(cache: DirectoryCacheStore('$dir/wp_cache'));
```

`FileCacheStore('$dir/wp_cache.json')` keeps everything in one JSON file instead.

`JsonCacheStore` and `FileCacheStore` save in the background: a response does not wait for the disk, and a failed save does not fail the request. `await store.flush()` waits for the save and throws its error.

What is stored: status, body, response headers, the expiry and JSON-friendly `extra` values. Request headers (and so credentials) are never written. Responses whose body is not JSON stay in memory only. Keys contain a digest of the `Authorization` header, never the header itself.

Anyone who can read the app's files can read the cached responses, including content only a signed-in user may see. Do not persist the cache for sensitive data, or keep it in encrypted storage.

## Custom store

Implement `ICacheManager<WordpressRawResponse>` (methods may be sync or async), and `ISelectiveCache` to support resource-level invalidation.

```dart
class MyStore implements ISelectiveCache<WordpressRawResponse> {
  @override
  Future<void> set(String key, WordpressRawResponse value, {Duration? expiry}) async { /* ... */ }

  @override
  Future<WordpressRawResponse?> get(String key) async { /* null when missing or expired */ }

  @override
  Future<void> remove(String key) async { /* ... */ }

  @override
  Future<void> clear() async { /* ... */ }

  @override
  Future<void> removeWhere(bool Function(String key) test) async { /* ... */ }
}
```

`expiry` in `set` already includes the revalidation window. Ready-made persistent stores are above; a hand-written one (Hive, SQLite): [Integration with Storage Packages](Integration-with-Storage-Packages).

## Add it by hand

`withCache` registers a `CacheMiddleware` named `CacheMiddleware`. To control the order relative to other middlewares, create it yourself:

```dart
b.withMiddlewares([
  AuthRefreshMiddleware(),
  CacheMiddleware(cache: store, ttl: const Duration(minutes: 2)),
]);
```
