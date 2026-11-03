# Sending Requests

Every endpoint is an interface with typed request classes, named `<Operation><Resource>Request`.

| Operation | Method | Returns |
| --- | --- | --- |
| `list(ListPostRequest)` | `GET` collection | `WordpressResponse<List<Post>>` |
| `retrieve(RetrievePostRequest)` | `GET` item | `WordpressResponse<Post>` |
| `create(CreatePostRequest)` | `POST` | `WordpressResponse<Post>` |
| `update(UpdatePostRequest)` | `POST` | `WordpressResponse<Post>` |
| `delete(DeletePostRequest)` | `DELETE` | `WordpressResponse<bool>` |

Which operations exist per endpoint: [Supported REST Methods](Supported-REST-Methods).

## CRUD

```dart
// List
final list = await client.posts.list(ListPostRequest(
  page: 1,
  perPage: 20,
  order: Order.asc,
  search: 'flutter',
  context: RequestContext.view,
));

// Retrieve
final post = await client.posts.retrieve(RetrievePostRequest(id: 42));

// Create (needs credentials)
final created = await client.posts.create(CreatePostRequest(
  title: 'Hello',
  content: '<p>Body</p>',
  status: 'draft',
  categories: [3],
));

// Update
await client.posts.update(UpdatePostRequest(id: 42, title: 'Renamed'));

// Delete. force: true skips the trash.
final deleted = await client.posts.delete(DeletePostRequest(id: 42, force: true));
```

The current user is `client.me` and uses `RetrieveMeRequest`, `UpdateMeRequest` and `DeleteMeRequest`.

## Upload media

```dart
await client.media.create(CreateMediaRequest.fromFile(
  file: File('photo.jpg'),
  title: 'Photo',
  altText: 'A photo',
));

await client.media.create(CreateMediaRequest.fromBytes(
  bytes: bytes,
  fileName: 'photo.png',
));
```

`fromFile` needs `dart:io`; on the web use `fromBytes` (for example with the bytes from `file_picker`).

## Options on every request

All request classes accept these (`IRequest`):

| Option | Purpose |
| --- | --- |
| `authorization` | Credentials for this request only |
| `requireAuth` | Fail early (no network call) when no credentials are available |
| `cancelToken` | Dio `CancelToken` |
| `sendTimeout` / `receiveTimeout` | Per-request timeouts |
| `headers` / `queryParameters` | Extra headers and query parameters |
| `extra` | Extra fields merged into the body (write requests) or query (reads) |
| `events` | `WordpressEvents` callbacks. See [Events and Statistics](Events-and-Statistics) |
| `validator` | `bool Function(dynamic response)`; return `false` to reject a response |

```dart
final token = CancelToken();
final future = client.posts.list(ListPostRequest(
  cancelToken: token,
  receiveTimeout: const Duration(seconds: 5),
  headers: {'X-Trace': 'abc'},
));
token.cancel();   // the response is a NetworkFailure(kind: cancelled)
```

## Reading a response

```dart
final r = await client.posts.list(ListPostRequest(perPage: 10));

r.code;                // HTTP status, or a negative client error code
r.headers;             // response headers
r.requestHeaders;      // headers that were sent
r.duration;            // full round trip, including retries
r.extra;               // metadata, e.g. extra[WordpressRequest.metaAttempts]

if (r case WordpressSuccessResponse(:final data, :final totalCount, :final totalPagesCount)) {
  // totalCount / totalPagesCount come from X-WP-Total / X-WP-TotalPages
}
```

Handling failures: [Error Handling and Responses](Error-Handling-and-Responses).

## Same request, other styles

- Chain filters instead of building a request: [Fluent Queries](Fluent-Queries).
- Get every page: [Pagination and Finders](Pagination-and-Finders).
- Send many at once: [Parallel Requests](Parallel-Requests).
- Skip model parsing: [Raw Requests](Raw-Requests) (`listRaw`, `retrieveRaw`, `createRaw`, ...).
