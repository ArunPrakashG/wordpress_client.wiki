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
final about = await client.pages.extensions.findBySlug('about');        // WordpressPage?
final tags = await client.tags.extensions.listAll(perPage: 100);        // List<Tag>
final settings = await client.settings.extensions.get();
```

| Helper | Available on |
| --- | --- |
| `getById(id, {context})` | posts, pages, media, comments, categories, tags, users, blocks, templates and template parts (+ revisions), navigations (+ revisions, autosaves), menus, menu items, menu locations, widgets, sidebars, widget types, post types, taxonomies, post statuses, themes, global styles, post/page revisions, settings |
| `findBySlug(slug, {context})` | posts, pages, categories, tags, users. Returns the first match or `null` |
| `listAll({perPage, context})` | posts, pages, media, categories, tags, users. Returns `List<T>` |

`findBySlug` and `extensions.listAll` throw on a failed request. For error-aware, capped or lazy pagination use `client.<interface>.listAll(...)` / `listPages(...)` instead: [Pagination and Finders](Pagination-and-Finders).

## Custom post types, plugin routes and batches

- `client.resource<T>('events', decoder: ...)` gives any collection typed CRUD and pagination: [Custom Post Types and Plugin Routes](Custom-Post-Types).
- `client.batch.run([...])` sends many writes in one HTTP call: [Batch Requests](Batch-Requests).

## Model helpers

```dart
final post = (await client.posts.retrieve(RetrievePostRequest(id: 42))).dataOrThrow();

final cover = await post.getMedia(client);     // Media? (featured image)
final author = await post.getAuthor(client);   // User?
```

When the post was fetched with `withEmbed()` ([Embed and Fields](Embed-and-Fields)) both helpers read the embedded data and make no request.

## Fluent builders

`client.posts.query...execute()`: [Fluent Queries](Fluent-Queries).
