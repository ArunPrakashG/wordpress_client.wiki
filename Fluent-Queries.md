# Fluent Queries

`client.<interface>.query` returns a list builder that seeds the right request class for you.

```dart
final res = await client.posts.query
    .withSearch('flutter')
    .withCategories([3, 7])
    .withAfter(DateTime(2025))
    .withOrder(Order.desc)
    .withOrderBy('date')
    .withPage(1)
    .withPerPage(20)
    .execute();           // Future<WordpressResponse<List<Post>>>
```

Available on: `posts`, `pages`, `media`, `comments`, `categories`, `tags`, `users`, `search`, `blocks`, `blockTypes`, `blockDirectory`, `patternDirectory`, `menus`, `menuItems`, `menuLocations`, `widgets`, `sidebars`, `widgetTypes`, `types`, `statuses`, `themes`, `taxonomies`, `templates`, `templateParts`, `postRevisions`, `pageRevisions`, `navigations`, `navigationRevisions`, `navigationAutosaves`.

## Filters

| Helper | Query parameter |
| --- | --- |
| `withPage(n)`, `withPerPage(n)`, `withOffset(n)` | `page`, `per_page`, `offset` |
| `withSearch(s)`, `withSearchColumns(list)` | `search`, `search_columns` |
| `withOrder(Order)`, `withOrderBy(String)` | `order`, `orderby` |
| `withContext(RequestContext)` | `context` (`view`, `embed`, `edit`) |
| `withInclude(ids)`, `withExclude(ids)` | `include`, `exclude` |
| `withAuthor(ids)`, `withAuthorExclude(ids)` | `author`, `author_exclude` |
| `withCategories(ids)`, `withCategoriesExclude(ids)` | `categories`, `categories_exclude` |
| `withTags(ids)`, `withTagsExclude(ids)` | `tags`, `tags_exclude` |
| `withTaxRelation(s)` | `tax_relation` |
| `withAfter(d)`, `withBefore(d)` | `after`, `before` |
| `withModifiedAfter(d)`, `withModifiedBefore(d)` | `modified_after`, `modified_before` |
| `withSlug(list)`, `withStatus(list)`, `withSticky(bool)`, `withPassword(s)` | `slug`, `status`, `sticky`, `password` |

## Embed related data

`withEmbed()` and `withFields()` cut round trips and payload size. Details: [Embed and Fields](Embed-and-Fields).

```dart
final res = await client.posts.query.withEmbed(['author']).execute();
print(res.dataOrThrow().first.embedded.author?.name);
```

## Anything else

```dart
client.posts.query
    .query('my_param', 'x')                       // any query parameter
    .queries({'a': 1, 'b': 2})
    .header('X-Trace', 'abc')
    .headers({'X-A': '1'})
    .extra('meta_key', 'v')                       // merged into the body or query
    .timeouts(send: const Duration(seconds: 5), receive: const Duration(seconds: 10))
    .cancelToken(token)
    .authorization(auth)
    .requireAuth(true)
    .onEvents(events)
    .validator((response) => true);
```

## Reach into the seed request

The seed is the typed request (`ListPostRequest` for `posts`) and its fields are mutable, so anything a helper does not cover can be set there.

```dart
final res = await client.posts.query
    .configureSeed((seed) => seed.status = [ContentStatus.draft])
    .execute();

final builder = client.posts.query;
builder.seedRequest.context = RequestContext.edit;
await builder.execute();
```

Revision and navigation builders are seeded with placeholder parent ids. Set the real id through `configureSeed` before `execute()`.

## Related

Typed requests give the same result: [Sending Requests](Sending-Requests). To fetch all pages of a query, build the typed request and use [`listAll`](Pagination-and-Finders).
