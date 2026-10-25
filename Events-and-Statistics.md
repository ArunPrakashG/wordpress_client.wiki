# Events and Statistics

## Request events

Attach `WordpressEvents` to any request to follow its progress. Handy for upload/download progress bars.

```dart
await client.media.create(CreateMediaRequest.fromFile(
  file: File('video.mp4'),
  events: WordpressEvents(
    onSend: (sent, total) => print('uploaded ${(sent / total * 100).round()}%'),
  ),
));

await client.posts.list(ListPostRequest(
  events: WordpressEvents(
    onReceive: (received, total) => print('$received / $total bytes'),
    onResponse: (body) => print('got a response'),     // raw decoded body
  ),
));
```

| Callback | Fired |
| --- | --- |
| `onSend(sent, total)` | While the request body is uploaded |
| `onReceive(received, total)` | While the response body is downloaded |
| `onResponse(body)` | When the response arrives, before it is converted to a model |
| `onError(error)` | When the request failed. A `WordpressError` from the server, or a synthetic one for failures without a body: `code` is `timeout`, `connectionFailed`, `invalidResponse`, ... or `http_<status>`; `status` is the HTTP status when there is one |
| `onCancel()` | When the request was cancelled through its `CancelToken` |

```dart
await client.posts.list(ListPostRequest(
  events: WordpressEvents(
    onError: (e) => report('${e.code}: ${e.message}'),
    onCancel: () => print('cancelled'),
  ),
));
```

A callback that throws is ignored, so it can never break the request. The returned `WordpressFailureResponse` carries the same information ([Error Handling and Responses](Error-Handling-and-Responses)).

Events work with the fluent API too: `client.posts.query.onEvents(events)`.

## Statistics

The client counts requests per URL (without the query string). Get a callback on every request:

```dart
final client = WordpressClient(
  baseUrl: Uri.parse('https://example.com/wp-json/wp/v2'),
  bootstrapper: (b) => b
      .withStatisticDelegate((url, count) => print('$url requested $count times'))
      .build(),
);
```

Counters are per client instance; disposing one client does not affect another.

## More hooks

| Need | Use |
| --- | --- |
| Inspect or change every request and response | [Middlewares](Middlewares) |
| Raw network logging | `b.withDioInterceptor(LogInterceptor())` |
| Verbose library logging | `b.withDebugMode(true)` |
| Timing of one call | `response.duration` |
