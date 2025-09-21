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

Initialize the `WordpressClient` using either the simple or advanced method. Create it once and reuse the instance across your app.

#### 🟢 Simple Method (REST base)

```dart
final baseUrl = Uri.parse('https://example.com/wp-json/wp/v2');
final client = WordpressClient(baseUrl: baseUrl);
```

#### 🟣 From Site Root (auto‑discovers /wp-json/wp/v2)

```dart
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
);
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
          WordpressAuth.appPassword(
            user: 'username',
            appPassword: 'xxxx-xxxx',
          ),
          // or: WordpressAuth.usefulJwt(user: 'username', password: 'password', device: 'device-id')
          // or: WordpressAuth.basicJwt(user: 'username', password: 'password')
        )
        .build(),
);
```

### With custom `Dio` instance

`wordpress_client` also offers the flexibility of using a custom `Dio` instance with the client. This can be achieved by calling `WordpressClient.fromDioInstance(...)` constructor and by passing the `Dio` instance via the `instance` parameter.

That's it! You're now equipped to seamlessly integrate WordPress functionalities into your Dart project using `wordpress_client`. Happy coding!
