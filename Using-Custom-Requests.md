# Using Custom Requests

Add your own endpoint (a plugin's REST route, a custom post type) and get the same typed API, auth, middlewares, retries and cache as the built-in interfaces.

## 1. Request

Extend `IRequest` and describe the call in `build`.

```dart
final class ListEventsRequest extends IRequest {
  const ListEventsRequest({
    this.page = 1,
    this.perPage = 10,
    super.requireAuth = false,         // IRequest defaults to true
    super.cancelToken,
    super.authorization,
    super.events,
    super.sendTimeout,
    super.receiveTimeout,
    super.validator,
    super.extra,
    super.headers,
    super.queryParameters,
  });

  final int page;
  final int perPage;

  @override
  FutureOr<WordpressRequest> build(Uri baseUrl) {
    return WordpressRequest(
      // Joined to the client's base URL: https://example.com/wp-json/wp/v2/events
      url: RequestUrl.relative('events'),
      method: HttpMethod.get,
      queryParameters: {'page': page, 'per_page': perPage, ...?queryParameters},
      headers: headers,
      requireAuth: requireAuth,
      authorization: authorization,
      cancelToken: cancelToken,
      events: events,
      validator: validator,
      sendTimeout: sendTimeout,
      receiveTimeout: receiveTimeout,
    );
  }
}
```

A route in another namespace (`/wp-json/my-plugin/v1/events`) needs an absolute URL on the same origin:

```dart
url: RequestUrl.absolute(baseUrl.replace(pathSegments: [
  ...baseUrl.pathSegments.takeWhile((s) => s != 'wp-json'),
  'wp-json', 'my-plugin', 'v1', 'events',
])),
```

URLs on another origin are refused (`originMismatch`).

Helpers: `RequestUrl.relative('a/b')`, `RequestUrl.relativeParts(['a', 1])`, `RequestUrl.absolute(uri)`.

## 2. Model

Anything with a decoder. Using `ISelfRepresentative` is optional.

```dart
class Event {
  Event({required this.id, required this.title});
  factory Event.fromJson(Map<String, dynamic> json) =>
      Event(id: json['id'] as int, title: json['title'] as String);

  final int id;
  final String title;

  Map<String, dynamic> toJson() => {'id': id, 'title': title};
}
```

## 3. Interface

Mix in the operations you need. List/retrieve/create/update/delete use the decoder you register in step 4.

```dart
final class EventsInterface extends IRequestInterface
    with ListOperation<Event, ListEventsRequest> {}
```

For a one-off call that returns any shape, use `CustomOperation` and decode yourself:

```dart
final class StatsInterface extends IRequestInterface
    with CustomOperation<Map<String, dynamic>, StatsRequest> {
  @override
  Map<String, dynamic> decode(dynamic json) => json as Map<String, dynamic>;
}
// stats.request(StatsRequest()), stats.raw(...), stats.requestStream(...)
```

## 4. Register

```dart
client.register<EventsInterface, Event>(
  interface: EventsInterface(),
  key: 'events',
  decoder: (json) => Event.fromJson(json as Map<String, dynamic>),
  encoder: (instance) => (instance as Event).toJson(),
);
```

Registering the same key twice throws `InterfaceExistException`. Pass `overwriteIfTypeExists: true` to replace a previously registered decoder for the same model type. Do not reuse the built-in names (`posts`, `me`, ...).

## 5. Use

```dart
final events = client.get<EventsInterface>('events');

final r = await events.list(const ListEventsRequest(perPage: 20));
final all = await events.listAll(const ListEventsRequest());           // auto-pagination works too

switch (r) {
  case WordpressSuccessResponse(:final data): print(data.first.title);
  case WordpressFailureResponse(:final failure): print(failure);
}
```

## Nothing typed needed?

Send a single request without an interface: [Raw Requests](Raw-Requests).

## Reading the real thing

Built-in examples: [`PostsInterface`](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/interface/posts.dart), [`ListPostRequest`](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/requests/list/list_post.dart), [`Post`](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/responses/post_response.dart).
