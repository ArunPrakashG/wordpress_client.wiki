# Parallel Requests

`client.parallel` runs many requests of one kind concurrently and returns results ordered by `page`.

## List pages in parallel

```dart
final results = await client.parallel.list<Post, ListPostRequest>(
  interface: client.posts,
  requestBuilder: () => [
    for (var p = 1; p <= 10; p++)
      ParallelRequest(page: p, request: ListPostRequest(page: p, perPage: 50)),
  ],
);
// Iterable<ParallelIterableResult<Post>>, each has .page and .results

final posts = results.merge();     // Iterable<Post>, in page order
```

Merge straight from the future:

```dart
final posts = await client.parallel
    .list<Post, ListPostRequest>(interface: client.posts, requestBuilder: build)
    .merge();
```

To get the page count first, request page 1 and read `totalPagesCount`, then fan out:

```dart
final first = (await client.posts.list(ListPostRequest(perPage: 100))).asSuccess();
final pages = first.totalPagesCount;
```

For sequential, lazy or capped paging use [`listPages` / `listAll`](Pagination-and-Finders).

## Other operations

| Call | Result |
| --- | --- |
| `client.parallel.list<T, R>(...)` | `Iterable<ParallelIterableResult<T>>` |
| `client.parallel.retrieve<T, R>(...)` | `Iterable<ParallelResult<T>>` |
| `client.parallel.create<T, R>(...)` | `Iterable<ParallelResult<T>>` |
| `client.parallel.update<T, R>(...)` | `Iterable<ParallelResult<T>>` |
| `client.parallel.delete<R>(...)` | `Iterable<ParallelResult<bool>>` |

```dart
final posts = await client.parallel.retrieve<Post, RetrievePostRequest>(
  interface: client.posts,
  requestBuilder: () => [
    for (final id in [1, 2, 3])
      ParallelRequest(page: id, request: RetrievePostRequest(id: id)),
  ],
);

for (final r in posts) {
  print('${r.page}: ${r.result.title?.rendered}');
}
```

`page` is just the key that orders results; use any unique int.

## Failures

- `list`: a page that fails is returned as an empty result, so one bad page does not lose the rest. Pass `failOnError: true` to throw a `ParallelProcessingException` on the first failed page instead.
- `retrieve`, `create`, `update`, `delete`: a failed response throws `ParallelProcessingException`.

Customize both with the optional parameters:

| Parameter | Purpose |
| --- | --- |
| `transformer` | Turn each `WordpressResponse` into a result yourself, for example to keep failures |
| `onException` | Called with the error when a request or the transformer throws; return a fallback result |
| `initial` | Items placed first in the result, at `page: 0` |
| `failOnError` | `list` only, see above |

```dart
final results = await client.parallel.list<Post, ListPostRequest>(
  interface: client.posts,
  requestBuilder: build,
  onException: (e) => const ParallelIterableResult(page: -1, results: <Post>[]),
);
```

## As a stream

```dart
await for (final r in results.streamed()) {   // from parallel_result_exts.dart
  print(r.page);
}
```

## Mind the server

Parallel requests multiply load. Keep batches modest, combine with [Retries](Retries) for `429` answers, and with [Caching](Caching) for repeated reads.
