## 🚀 Getting Started

Easily integrate WordPress functionalities into your Dart project with the `wordpress_client` package.

### 1. **Dependency Installation**

Add `wordpress_client` to your project's `pubspec.yaml` file:

```yaml
dependencies:
  wordpress_client: ^{latest}
```

Make sure to check the [Package Page](https://pub.dev/packages/wordpress_client) for the most recent version.

### 2. **Library Import**

Integrate the library into the desired Dart class:

```dart
import 'package:wordpress_client/wordpress_client.dart';
```

### 3. **Client Initialization**

Initialize the `WordpressClient` using either the simple or advanced method. Ensure to initialize the client once and store its instance for subsequent usage.

#### 🟢 Simple Method

```dart
final baseUrl = Uri.parse('https://example.com/wp-json/wp/v2');
final client = WordpressClient(baseUrl: baseUrl);

// Typically invoked during app initialization (e.g., on a splash screen)
client.initialize();
```

#### 🔵 Advanced Method

```dart
final baseUrl = Uri.parse('https://example.com/wp-json/wp/v2');
final client = WordpressClient(
    baseUrl: baseUrl,
    bootstrapper: (bootstrapper) => bootstrapper
        .withStatisticDelegate((baseUrl, requestCount) {
          print('$baseUrl -> $requestCount');
        })
        .withDebugMode(true)
        .withDefaultAuthorization(
          UsefulJwtAuth(
            userName: 'username',
            password: 'password',
          ),
        )
        .build(),
);

client.initialize();
```

### 📩 Sending API Requests

Interact with the WordPress REST API by sending requests. For example, to fetch the latest 20 posts in ascending order:

```dart
final request = ListPostRequest(
  page: 1,
  perPage: 20,
  order: Order.asc,
);

final wpResponse = await client.posts.list(request);

// Handle response
final result = wpResponse.map(
    onSuccess: (response) {
      print(response.message);
      return response.data;
    },
    onFailure: (response) {
      print(response.error.toString());
      return <Post>[];
    },
);
```

### 🔍 `WordpressResponse` Insights

Utilize the `WordpressResponse` class to access metadata related to the response, such as request duration and status codes. Differentiate between success and failure responses to handle data appropriately.

### 🚀 Raw Requests

Send raw requests to handle responses outside of traditional model classes. This enables integration with database solutions for caching or storing responses.

```dart
final WordpressRawResponse response = await client.posts.listRaw(
    ListPostRequest(
      perPage: 5,
      order: Order.asc,
    ),
);
```

That's it! You're now equipped to seamlessly integrate WordPress functionalities into your Dart project using `wordpress_client`. Happy coding!