# Middlewares

A middleware sees every request and response of a client: REST, GraphQL and Abilities. Use it for logging, headers, token refresh, mocking, caching, metrics.

## The pipeline

1. `onRequest` of each middleware, in registration order. Return the (modified) request.
2. `onExecute` of each middleware, in order. The first one that returns data (`hasData`) answers the request and the network is skipped. A middleware may also return `requestHeaders` to add headers to the real call.
3. The network call (with [retries](Retries)).
4. `onResponse` of each middleware, in registration order. Return the (modified) response.

## Write one

```dart
class TraceMiddleware extends IWordpressMiddleware {
  const TraceMiddleware();

  @override
  String get name => 'TraceMiddleware';       // must be unique per client

  @override
  Future<void> onLoad() async {}                // when registered

  @override
  Future<WordpressRequest> onRequest(WordpressRequest request) async {
    print('-> ${request.extra[WordpressRequest.metaMethod]} '
        '${request.extra[WordpressRequest.metaUrl]}');
    return request;
  }

  // Optional. Default: no answer, continue to the network.
  @override
  Future<MiddlewareRawResponse> onExecute(WordpressRequest request) async =>
      MiddlewareRawResponse.defaultInstance();

  @override
  Future<WordpressRawResponse> onResponse(WordpressRawResponse response) async {
    print('<- ${response.code} in ${response.duration.inMilliseconds} ms');
    return response;
  }

  @override
  Future<void> onUnload() async {}              // when removed or the client is disposed
}
```

## Register and remove

```dart
final client = WordpressClient.forSite(
  siteUrl: siteUrl,
  bootstrapper: (b) => b.withMiddleware(const TraceMiddleware()).build(),   // at creation
);

client.registerMiddleware(const TraceMiddleware());                            // later
client.removeMiddleware('TraceMiddleware');                                    // by name
client.clearMiddlewares();
```

## Without a class

```dart
client.registerMiddleware(DelegatedMiddleware(
  onRequestDelegate: (req) async => req.copyWith(headers: {...?req.headers, 'X-App': 'demo'}),
  onResponseDelegate: (res) async => res,
  onExecuteDelegate: (req) async => MiddlewareRawResponse.defaultInstance(),    // optional
  initializeDelegate: () async {},                                              // optional
  onRemovedDelegate: () async {},                                               // optional
));
```

## What a request carries

`request.extra` holds local metadata that is never sent to the server and is copied onto `response.extra`.

| Key | Value |
| --- | --- |
| `WordpressRequest.metaMethod` | `get`, `post`, ... |
| `WordpressRequest.metaUrl` | Full URL without the query string |
| `WordpressRequest.metaQuery` | Sorted, `&`-joined query string |
| `WordpressRequest.metaAttempts` (response) | Number of tries, see [Retries](Retries) |
| `WordpressRequest.metaKeepCache` | Set to `true` on a `POST` that must not clear the cache |

## Answer from `onExecute`

```dart
@override
Future<MiddlewareRawResponse> onExecute(WordpressRequest request) async {
  final hit = store[request.extra[WordpressRequest.metaUrl]];
  if (hit == null) return MiddlewareRawResponse.defaultInstance();

  return MiddlewareRawResponse(
    statusCode: 200,
    body: hit,
    headers: {'X-Source': 'memory'},
  );
}
```

Responses produced this way have `response.isMiddlewareResponse == true`, so `onResponse` can tell them apart from network answers.

## Add headers to the real call

```dart
return const MiddlewareRawResponse(
  statusCode: -99,                              // not an answer: continue
  body: null,
  requestHeaders: {'If-None-Match': '"abc"'},
);
```

## Abort a request

```dart
@override
Future<WordpressRequest> onRequest(WordpressRequest request) async {
  if (offline) throw const MiddlewareAbortedException(message: 'Offline');
  return request;
}
```

The caller gets a failure with `RequestErrorType.middlewareAborted` (`MiddlewareFailure(aborted: true)`). An exception thrown from `onExecute` becomes `middlewareExecutionFailed`; if it is thrown from `onRequest` or `onResponse` the request ends as a generic `ClientFailure` (`internalGenericError`). Throw `MiddlewareAbortedException` when you mean to stop.

## Built in

`CacheMiddleware` (via `withCache`): [Caching](Caching).

### LoggingMiddleware

One line per response, with credentials redacted.

```dart
b.withMiddleware(LoggingMiddleware(sink: myLogger.info))
// GET https://example.com/wp-json/wp/v2/posts?per_page=5 -> 200 in 143 ms
// POST https://example.com/wp-json/wp/v2/posts -> ERR connectionFailed in 12 ms
```

| Option | Default | |
| --- | --- | --- |
| `sink` | `print` | Receives each formatted line |
| `logRequests` | `false` | Also log when a request starts |
| `logHeaders` | `false` | Request and response headers |
| `logBodies` | `false` | Bodies, cut at `maxBodyLength` (500) |
| `redactedHeaders` | `authorization`, `cookie`, `set-cookie`, `x-api-key`, `proxy-authorization` | Values shown as `***` |
| `redactedQueryKeys` | `password`, `token`, `key`, `secret` | Values shown as `***` |

Transport failures (timeouts, connection errors, cancellations) reach `onResponse` too, with a negative `code`, so they are logged as well.

### OfflineWriteQueue

Keeps writes that failed because the device is offline and replays them in order when you call `flush`.

```dart
final queue = OfflineWriteQueue(store: MemoryWriteQueueStore());
final client = WordpressClient.forSite(
  siteUrl: siteUrl,
  bootstrapper: (b) => b.withMiddleware(queue).withDefaultAuthorization(auth).build(),
);

final r = await client.posts.create(CreatePostRequest(title: 'Hi'));
if (r.wasQueued) {
  showSnack('Saved, will sync when online');         // r is still the failure response
}

// when connectivity returns, for example from a connectivity_plus listener
final result = await queue.flush(client);
print('${result.sent.length} sent, ${result.rejected.length} refused, ${result.remaining} left');
```

| Behaviour | |
| --- | --- |
| Queued | POST, PUT, PATCH, DELETE (`methods`) that fail with `connectionFailed`. Timeouts only with `queueOnTimeout: true`, because the server may already have processed the write and a replay could duplicate it |
| Not queued | Reads, server errors (4xx/5xx), cancellations, uploads and other non JSON bodies |
| `flush` | Oldest first. Accepted writes are removed. A 4xx refusal (`rest_forbidden`, ...) is removed and listed in `rejected`. Stops at the first write that still cannot be delivered (offline, 5xx, 408, 429) and keeps it and the rest |
| `maxLength` | Queue size cap (default 100); writes beyond it are not queued |
| Stored | Method, URL, query, body and the `requireAuth` flag. Headers and credentials are not stored; the replay is authorized by the client you flush with |

Persist across restarts by implementing `WriteQueueStore` (`all`, `add`, `remove`) on top of `shared_preferences`, a file or a database; `QueuedWrite` has `toJson` / `fromJson`.


## Dio interceptors

For transport-level concerns (certificate checks, raw logging) use `b.withDioInterceptor(interceptor)`. Middlewares work on typed requests and the unified response; interceptors on Dio's.
