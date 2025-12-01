## 📚 Pagination & Finders

### Pagination

Most list requests accept `page` and `perPage`.

```dart
final res = await client.posts.list(ListPostRequest(page: 1, perPage: 20));
final pageOne = res.asSuccess().data;
```

Auto-paginate helpers:

```dart
final allPosts = await client.posts.extensions.listAll(perPage: 100);
```

### Finders

Convenience finders return a single match or `null`.

```dart
final helloWorld = await client.posts.extensions.findBySlug('hello-world');
final user = await client.users.extensions.findBySlug('admin');
final category = await client.categories.extensions.findBySlug('news');
```

> Combine with Parallel Requests for fast multi-page retrieval.
