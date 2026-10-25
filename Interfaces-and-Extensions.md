# Interfaces and Extensions

## Interfaces

Each resource is an interface (`PostsInterface`, `MediaInterface`, ...) that mixes in the operations it supports.

| Mixin | Adds |
| --- | --- |
| `ListOperation<T, R>` | `list`, `listPages`, `listAll`, `listRaw` |
| `RetrieveOperation<T, R>` | `retrieve`, `retrieveRaw`, `retrieveStream` |
| `CreateOperation<T, R>` | `create`, `createRaw` |
| `UpdateOperation<T, R>` | `update`, `updateRaw` |
| `DeleteOperation<R>` | `delete`, `deleteRaw` |
| `CustomOperation<T, R>` | `request`, `raw`, `requestStream` (for [your own endpoints](Using-Custom-Requests)) |

```dart
final r = await client.posts.list(ListPostRequest(perPage: 20));
```

The built-in interfaces are getters (`client.posts`, `client.media`, ...). Custom ones are fetched by type and key (see [Using Custom Requests](Using-Custom-Requests)):

```dart
final events = client.get<EventsInterface>('events');
```

## Extensions

`client.<interface>.extensions` holds shortcuts for common lookups.

```dart
final post = await client.posts.extensions.getById(42);                 // WordpressResponse<Post>
final about = await client.pages.extensions.findBySlug('about');        // Page?
final tags = await client.tags.extensions.listAll(perPage: 100);        // List<Tag>
final settings = await client.settings.extensions.get();
```

| Helper | Available on |
| --- | --- |
| `getById(id, {context})` | posts, pages, media, comments, categories, tags, users, blocks, templates and template parts (+ revisions), navigations (+ revisions, autosaves), menus, menu items, menu locations, widgets, sidebars, widget types, post types, taxonomies, post statuses, themes, global styles, post/page revisions, settings |
| `findBySlug(slug, {context})` | posts, pages, categories, tags, users. Returns the first match or `null` |
| `listAll({perPage, context})` | posts, pages, media, categories, tags, users. Returns `List<T>` |

`findBySlug` and `extensions.listAll` throw on a failed request. For error-aware, capped or lazy pagination use `client.<interface>.listAll(...)` / `listPages(...)` instead: [Pagination and Finders](Pagination-and-Finders).

## Custom post types and plugin routes

`client.resource<T>` gives any collection the same typed operations without writing an interface.

```dart
class Event {
  Event(this.id, this.title);
  factory Event.fromJson(Map<String, dynamic> j) => Event(j['id'] as int, j['title'] as String);
  final int id;
  final String title;
  Map<String, dynamic> toJson() => {'title': title};
}

final events = client.resource<Event>(
  'events',                      // rest_base of the post type
  decoder: Event.fromJson,
  encoder: (e) => e.toJson(),    // only needed to create/update from a model
);

final page = await events.list(perPage: 20, query: {'status': 'publish'});
final all = await events.listAll();                    // every page
await for (final p in events.listPages()) {}           // lazy
final one = await events.retrieve(7);
await events.create(Event(0, 'Launch'));               // or a Map
await events.update(7, {'title': 'Renamed'});
await events.delete(7, force: true);
```

| Parameter | Meaning |
| --- | --- |
| `namespace` | Default `wp/v2`. Anything else (`my-shop/v1`) is resolved against the site root, on the client's own origin |
| `requireAuthForReads` | Send credentials on GET too (default false) |

Asking for the same type and route twice returns the same interface. Every call goes through [middlewares](Middlewares), [retries](Retries) and the [cache](Caching). For fully custom request classes see [Using Custom Requests](Using-Custom-Requests).

## Batch writes

`client.batch` sends several writes in one HTTP call using the WordPress batch endpoint (`/wp-json/batch/v1`, WordPress 5.6+). It accepts writes only (create, update, delete), at most 25 per call; longer lists are split for you.

```dart
final response = await client.batch.run(
  [
    const BatchOperation.create('posts', body: {'title': 'A', 'status': 'draft'}),
    BatchOperation.update('posts', 12, body: {'title': 'B'}),
    BatchOperation.delete('posts', 13, force: true),
    const BatchOperation(HttpMethod.post, '/my-plugin/v1/events', body: {'title': 'C'}),  // explicit route
  ],
  validation: BatchValidation.requireAllValidate,   // all-or-nothing validation
);

final result = response.dataOrThrow();
for (final item in result.responses) {
  print('${item.status}: ${item.body}');              // item.error is set on failure
}
print(result.succeeded.length);
print(result.failures.map((f) => f.error?.code));
final created = result.responses.first.decode((json) => Post.fromJson(json));
```

An individual operation failing does not fail the call: check `succeeded` / `failures`. The call itself fails only on transport or authorization errors.

## Model helpers

```dart
final post = (await client.posts.retrieve(RetrievePostRequest(id: 42))).dataOrThrow();

final cover = await post.getMedia(client);     // Media? (featured image)
final author = await post.getAuthor(client);   // User?
```

When the post was fetched with `withEmbed()` ([Fluent Queries](Fluent-Queries#embed-related-data)) both helpers read the embedded data and make no request.

## Fluent builders

`client.posts.query...execute()`: [Fluent Queries](Fluent-Queries).
