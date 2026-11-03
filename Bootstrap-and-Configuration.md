# Bootstrap and Configuration

Every client factory takes a `bootstrapper`: a function that receives a `BootstrapBuilder` and returns `build()`.

```dart
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
  bootstrapper: (b) => b
      .withDefaultAuthorization(
        WordpressAuth.appPassword(user: 'admin', appPassword: 'xxxx xxxx xxxx'),
      )
      .withRequestTimeout(const Duration(seconds: 20))
      .withRetryPolicy(const RetryPolicy.standard())
      .withCache(ttl: const Duration(minutes: 5))
      .build(),
);
```

## Options

| Method | Purpose |
| --- | --- |
| `withDefaultAuthorization(auth)` | Credentials used by every request that needs auth. See [Authorization](Authorization) |
| `withDefaultAuthorizationBuilder((a) => ...)` | Same, built with `AuthorizationBuilder` |
| `withoutDefaultAuthorization()` | Remove the default credentials |
| `withRequestTimeout(duration)` | Default send/receive timeout (a request can override it) |
| `withDefaultUserAgent(ua)` | `User-Agent` header |
| `withDefaultHeaders(map)` | Headers added to every request |
| `withFollowRedirects(bool)` / `withMaxRedirects(n)` | Redirect handling |
| `withRetryPolicy(policy)` | Automatic retries. See [Retries](Retries) |
| `withCache({...})` | Registers `CacheMiddleware`. See [Caching](Caching) |
| `withRequestDeduplication([enabled])` | Identical concurrent GETs (same URL, query and credentials) share one network call. Off by default. See [Request De-duplication and Concurrency](Request-Deduplication-and-Concurrency) |
| `withMaxConcurrentRequests(n)` | At most `n` requests in flight; the rest wait in order. Unlimited by default. Same page |
| `withMiddleware(m)` / `withMiddlewares(list)` | Add [middlewares](Middlewares) |
| `withoutMiddlewares()` | Remove every middleware added so far, including those copied from the current configuration |
| `withDioInterceptor(i)` | Add a Dio `Interceptor` (logging, certificate checks, ...) |
| `withStatisticDelegate((url, count) {...})` | Observe request counts. See [Events and Statistics](Events-and-Statistics) |
| `withResponsePreprocessor((raw) => bool)` | Return `false` to short-circuit a response |
| `withDebugMode(bool)` | Verbose logging |

## Change the configuration later

`reconfigure` starts from the current settings and applies only what you change.

```dart
client.reconfigure(
  bootstrapper: (b) => b.withRequestTimeout(const Duration(seconds: 60)).build(),
);

client.registerMiddleware(myMiddleware);
client.removeMiddleware('MyMiddleware');   // by name
client.clearMiddlewares();
client.clearDefaultAuthorization();        // sticks across later reconfigure calls
```

## Another site with the same settings

`client.forNetworkSite(site)` creates a client for another site of a multisite network with the same timeouts, headers, retry and Dio setup, but without credentials or middlewares. See [Multisite](Multisite). For WordPress.com and Jetpack sites use `WordpressClient.forWordpressCom`, see [WordPress.com and Jetpack](WordPress-com-and-Jetpack).

## The client is bound to one origin

A client only talks to its own origin (scheme, host and port).

- An absolute `RequestUrl` pointing elsewhere is not sent. You get a failure with `RequestErrorType.originMismatch`.
- Moving the client to another origin drops the default authorization and the discovery cache, so credentials never reach a site they were not meant for. Pass the new credentials in the same call.

```dart
client.reconfigure(
  baseUri: Uri.parse('https://other-site.com/wp-json/wp/v2'),
  bootstrapper: (b) => b
      .withDefaultAuthorization(
        WordpressAuth.appPassword(user: 'admin', appPassword: 'yyyy yyyy yyyy'),
      )
      .build(),
);
```

Changing only the path (same origin) keeps the credentials. A per-request `authorization:` is never touched.

## Introspection

```dart
client.isReady;              // interfaces registered and base URL set
client.discoveryCompleted;   // discovery data cached
```

## Custom Dio

`WordpressClient.fromDioInstance(baseUrl:, instance:)` uses your `Dio`. The bootstrapper timeouts, headers and interceptors are applied on top of it.
