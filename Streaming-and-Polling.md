# Streaming and Polling

This library now supports a simple polling-based stream for single-resource retrievals. It emits updates as the remote data changes, ideal for piping into state providers like Riverpod's `StreamProvider`.

Notes:

- This approach targets single-resource "retrieve" endpoints. Avoid list endpoints due to pagination semantics.
- Polling interval is configurable; default is 1 minute.
- Emits only when data changes (by default) to reduce noise.
- Can emit failure responses too, with optional de-duplication.

## API

On any interface that supports `RetrieveOperation<T, R>`, you can call:

```
Stream<WordpressResponse<T>> retrieveStream(
  R request, {
  Duration interval = const Duration(minutes: 1),
  bool emitOnStart = true,
  bool distinctData = true,
  bool emitFailures = true,
  bool dedupeFailures = true,
  bool Function(T previous, T current)? equals,
  CancelToken? cancelToken,
  Stream<void>? refetchTrigger,
})
```

- `distinctData`: compares the last successful payload with the new one and only emits if different. You can pass a custom `equals` comparator; otherwise `==` is used.
- `emitFailures`: set to `false` to suppress failures from the stream (polling continues).
- `cancelToken`: provide your own `CancelToken` to control cancellation from outside; otherwise the stream
  creates and manages its own token.
- `refetchTrigger`: an optional stream of void signals. When an event arrives, the stream performs a one-off
  refetch immediately (debounced during in-flight requests to avoid overlap).

## Riverpod example

```dart
final postStreamProvider = StreamProvider.family<WordpressResponse<Post>, int>((ref, id) {
  final client = ref.watch(wordpressClientProvider);
  return client.posts.retrieveStream(
    RetrievePostRequest(id: id, context: RequestContext.view),
    interval: const Duration(seconds: 30),
    // Example: wire a refetch trigger from another provider if desired
    // refetchTrigger: ref.watch(refetchSignalProvider),
  );
});
```

In UI:

```dart
final streamed = ref.watch(postStreamProvider(1));
return streamed.when(
  data: (res) => res.map(
    onSuccess: (s) => Text(s.data.title.rendered),
    onFailure: (f) => Text('Error: ${f.message}'),
  ),
  loading: () => const CircularProgressIndicator(),
  error: (e, _) => Text('Stream error: $e'),
);
```

## Limitations

- Not suited for list endpoints (pagination).
- This is polling-based, not real-time server push.
- Respect your site's rate limits; configure `interval` accordingly.

## Custom operations streaming

If you build a custom interface using `CustomOperation<T, R>`, you can stream it the same way via `requestStream`:

```
class MyCustomInterface extends IRequestInterface with CustomOperation<MyType, MyRequest> {
  @override
  MyType decode(dynamic json) => MyType.fromJson(json as Map<String, dynamic>);
}

// usage
final stream = myCustomInterface.requestStream(
  MyRequest(...),
  interval: const Duration(seconds: 45),
  emitOnStart: true,
  cancelToken: externalToken,           // optional
  refetchTrigger: refetchSignals.stream // optional
);
```
