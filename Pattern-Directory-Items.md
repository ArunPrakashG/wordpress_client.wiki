# Pattern Directory Items

Lists reusable block patterns from the WordPress.org pattern directory (`GET /wp/v2/pattern-directory/patterns`). Read-only; usually no authentication needed.

## Fluent

```dart
final res = await client.patternDirectory.query
    .withSearch('hero')
    .withOrder(Order.desc)
    .withOrderBy('favorite_count')      // supported by this endpoint
    .withPerPage(10)
    .execute();

for (final p in res.dataOrThrow()) {
  print('${p.id}: ${p.title}');
}
```

## Typed request

```dart
final res = await client.patternDirectory.list(
  ListPatternDirectoryItemsRequest(
    search: 'hero',
    perPage: 5,
    order: Order.desc,
    orderBy: OrderBy.favorite_count,
  ),
);
```

Other parameters: `page`, `category` (id), `keyword` (id), `slug`, `offset`.

## Model

`PatternDirectoryItem`:

| Field | Type |
| --- | --- |
| `id` | `int` |
| `title` | `String` |
| `content` | `String` (block markup) |
| `description` | `String?` |
| `categories` | `List<String>?` |
| `keywords` | `List<String>?` |
| `viewportWidth` | `int?` |
| `blockTypes` | `List<String>?` |

Behaviour may vary with site configuration. See also [Fluent Queries](Fluent-Queries) and [Pagination and Finders](Pagination-and-Finders).
