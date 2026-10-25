# Streaming and Polling

`retrieveStream` turns a single-resource endpoint into a `Stream` by polling. It is a fit for state management (for example a Riverpod `StreamProvider`). It is polling, not server push.

```dart
final stream = client.posts.retrieveStream(
  RetrievePostRequest(id: 42),
  interval: const Duration(seconds: 30),
);

await for (final response in stream) {
  switch (response) {
    case WordpressSuccessResponse(:final data): render(data);
    case WordpressFailureResponse(:final message): showError(message);
  }
}
```

## Options

| Parameter | Default | Meaning |
| --- | --- | --- |
| `interval` | 1 minute | Time between polls |
| `emitOnStart` | `true` | Fetch immediately on listen |
| `distinctData` | `true` | Emit only when the data differs from the last success |
| `equals` | `==` | Custom comparison `(previous, current) => bool` |
| `emitFailures` | `true` | Emit failure responses (polling continues either way) |
| `dedupeFailures` | `true` | Do not repeat an identical failure |
| `cancelToken` | own token | Cancel from outside; cancelling the subscription cancels too |
| `refetchTrigger` | none | A `Stream<void>`; each event fetches now (queued until the fetch in flight finishes) |

```dart
final refresh = StreamController<void>();

client.posts.retrieveStream(
  RetrievePostRequest(id: 42),
  refetchTrigger: refresh.stream,       // pull-to-refresh
);

refresh.add(null);
```

## Riverpod

```dart
final postProvider = StreamProvider.family<WordpressResponse<Post>, int>((ref, id) {
  final client = ref.watch(wordpressClientProvider);
  return client.posts.retrieveStream(
    RetrievePostRequest(id: id),
    interval: const Duration(seconds: 30),
  );
});
```

## Custom interfaces

Interfaces built with `CustomOperation` get the same API as `requestStream`:

```dart
final stream = myInterface.requestStream(
  MyRequest(),
  interval: const Duration(seconds: 45),
);
```

See [Using Custom Requests](Using-Custom-Requests).

## Notes

- Use it for single resources. For lists, paginate: [Pagination and Finders](Pagination-and-Finders).
- Combine with [Caching](Caching) and `ttl` shorter than `interval` to avoid stale reads; ETag revalidation keeps polls cheap.
- Respect the site's rate limits when choosing `interval`.
