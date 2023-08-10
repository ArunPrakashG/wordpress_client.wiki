# 🚀 Extending **wordpress_client** for Custom CRUD Operations

Dive into the world of **wordpress_client** where crafting bespoke support for a plethora of CRUD operations is an art! Mixins are your magic wand here. Let's break down the customization into five illuminating steps. 🎨

## 📁 1. Sculpting the Request Class

Request classes encapsulate data dispatched to the server: the headers, body, and query parameters. Extend from `IRequest` to employ the might of the `build()` method. This equips you to stipulate the request URL and the designated HTTP method.

🔍 **Sample Implementation**:
```dart
import 'dart:async';
import 'package:wordpress_client/wordpress_client.dart';

final class MyRequest extends IRequest {
  MyRequest({
    this.context,
    this.page = 1,
    this.perPage = 10,
    super.cancelToken,
  });

  RequestContext? context;
  int page = 1;
  int perPage = 10;
  String? search;

  @override
  FutureOr<WordpressRequest> build(Uri baseUrl) {
    final queryParameters = <String, String>{}
      ..addIfNotNull('context', context?.name)
      ..addIfNotNull('page', page)
      ..addIfNotNull('per_page', perPage);

    return WordpressRequest(
      url: RequestUrl.absoluteMerge(
        Uri(path: 'wp-json/custom_path/my_path/my_endpoint'),
        baseUrl,
      ),
      queryParameters: queryParameters,
      method: HttpMethod.get,
      cancelToken: cancelToken,
      events: events,
      requireAuth: requireAuth,
      authorization: authorization,
      validator: validator,
      sendTimeout: sendTimeout,
      receiveTimeout: receiveTimeout,
    );
  }
}
```

## 🌉 2. Designing the Interface

Consider interfaces in `WordpressClient` as eloquent bridges that link the caller to the internal orchestrator. They spotlight operations executable on endpoints (yes, the CRUD gems!). Every interface should inherit from `IRequestInterface`. With the sprinkling of mixins, your interface instantly knows how to send a request. Pure magic!

🔍 **Sample Implementation**:
```dart
import 'package:wordpress_client/wordpress_client.dart';
import 'my_request.dart';
import 'my_response.dart';

final class MyInterface extends IRequestInterface
    with ListOperation<MyResponse, MyRequest> {}
```

📚 Did you know? There are **6 captivating operations** at your disposal:

1. `CreateOperation` - ✨ Crafting items.
2. `DeleteOperation` - 🗑️ Bidding goodbye to items. Returns a boolean status.
3. `ListOperation` - 📋 Fetching a cascade of items with diverse parameters.
4. `RetrieveOperation` - 🔍 Pinpointing a single item via its ID.
5. `UpdateOperation` - 🔄 Infusing fresh life into items.
6. `CustomOperation` - 🎨 For those rare moments demanding a personalized touch.

Explore these in-depth in the [Wordpress Rest API Handbook](https://developer.wordpress.org/rest-api/reference/).

## 📌 3. Registering the Masterpiece Interface

With the meticulous crafting complete, unveil the interface to **wordpress_client**.

🔍 **Code to Spotlight**:
```dart
client.register<MyInterface, MyResponse>(
    interface: MyInterface(),
    decoder: MyResponse.fromJson,
    encoder: (instance) => (instance as MyResponse).toJson(),
    key: 'my_interface', 
    overriteIfTypeExists: true,
);
```

🚨 **A Gentle Reminder**: Certain keys (`me`, `posts`, `categories`, `comments`, `media`, `tags`, `users`) already belong to the exclusive club of **wordpress_client**. Attempting to use these? Expect some fiery exceptions!

## 🚀 4. Unleashing the Requests

With the interface primed, it's showtime! Relay those requests effortlessly.

🔍 **Sample Ride**:
```dart
final myInterface = client.get<MyInterface>('my_interface');

final response = await myInterface.list(
    MyRequest(
      context: RequestContext.view,
    ),
);

switch (response) {
    case WordpressSuccessResponse():
      final data = response.data;
      break;
    case WordpressFailureResponse():
      final error = response.error;
      break;
}
```

For a grand tour of quintessential examples, visit the following:

- 📜 [Post Interface](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/interface/posts.dart)
- 📜 [List Post](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/requests/list/list_post.dart)
- 📜 [Post Response](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/responses/post_response.dart)