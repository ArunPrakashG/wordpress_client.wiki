# Pagination and Finders

WordPress paginates lists (`page`, `per_page`, max 100) and reports totals in `X-WP-Total` and `X-WP-TotalPages`.

## One page

```dart
final r = await client.posts.list(ListPostRequest(page: 2, perPage: 20));

if (r case WordpressSuccessResponse(:final data, :final totalCount, :final totalPagesCount)) {
  print('${data.length} of $totalCount, $totalPagesCount pages');
}
```

## Every page, collected: `listAll`

Available on every list interface. Returns one response; headers are those of the first page, so `totalCount` is the full size.

```dart
final all = await client.posts.listAll(ListPostRequest(status: [ContentStatus.publish]));

final capped = await client.posts.listAll(
  ListPostRequest(),
  perPage: 100,     // default 100
  maxPages: 10,     // stop after 10 pages
  maxItems: 500,    // trim to 500 items
);
```

After the first page, up to four pages are fetched at the same time. `withMaxConcurrentRequests(1)` makes it one by one.

If a page fails, `listAll` returns that failure response. `page` and `per_page` in your request are overridden by the pagination arguments.

## Every page, lazily: `listPages`

A `Stream` with one response per page. Pages are fetched as you consume the stream; cancel the subscription to stop.

```dart
await for (final page in client.posts.listPages(ListPostRequest(), perPage: 50)) {
  switch (page) {
    case WordpressSuccessResponse(:final data):
      render(data);
    case WordpressFailureResponse():
      showError(page);       // the stream ends after a failure
  }
}
```

Options: `startPage` (default 1), `perPage`, `maxPages`. The end is detected from `X-WP-TotalPages`, or from a short page when the header is missing.

## Pages in parallel

When you know the page range, fetch concurrently: [Parallel Requests](Parallel-Requests).

## Finders

Return the first match or `null`. They throw on a failed request.

```dart
final post = await client.posts.extensions.findBySlug('hello-world');   // Post?
final page = await client.pages.extensions.findBySlug('about');         // WordpressPage?
final user = await client.users.extensions.findBySlug('admin');         // User?
final cat = await client.categories.extensions.findBySlug('news');      // Category?
```

For a non-throwing lookup, filter by slug yourself:

```dart
final r = await client.posts.list(ListPostRequest(slug: ['hello-world'], perPage: 1));
final post = r.dataOrNull()?.firstOrNull;
```

## GraphQL

Relay connections have their own helpers: `graphql.paginate` and `graphql.queryAll`. See [GraphQL](GraphQL#pagination).
