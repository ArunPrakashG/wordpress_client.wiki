## 🎖 **WordPress Authorization Guide**

Working with WordPress often requires proper authorization, especially for tasks like creating, updating, and deleting content. Sometimes, to get more detailed information from the API, you need to set the context of list requests to 'edit', which also needs authorization, with the default being the 'view' context.

The **wordpress_client** makes authorization simple yet powerful. It also lets developers create their custom authorization methods by extending the base class.

### 🎨 **Built-in Authorization Methods**

Use the one‑liner helpers for a clean setup:

```dart
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
  bootstrapper: (b) => b
    .withDefaultAuthorization(
      // Recommended: App Passwords (WordPress 5.6+)
      WordpressAuth.appPassword(user: 'user', appPassword: 'xxxx-xxxx'),
      // Or Useful JWT (plugin required)
      // WordpressAuth.usefulJwt(user: 'user', password: 'pass', device: 'my-device')
      // Or Basic JWT (legacy plugin)
      // WordpressAuth.basicJwt(user: 'user', password: 'pass')
    )
    .build(),
);
```

References:

- App Passwords: 📖 https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/
- Useful JWT: 🌟 https://github.com/usefulteam/jwt-auth
- Basic JWT: 🛠 https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/

### 🎨 **Craft Your Custom Authorization**

Want to create your own authorization style? It's simple!

1. Create your `CustomAuth` class by extending the `IAuthorization` interface and adding the necessary functions and properties.

```dart
import 'package:wordpress_client/wordpress_client.dart';

class CustomAuth extends IAuthorization {
  CustomAuth({
    required this.userName,
    required this.password,
    super.events,
  });

  final String userName;
  final String password;

  @override
  bool get isValidAuth => throw UnimplementedError();

  @override
  String get scheme => throw UnimplementedError();

  @override
  Future<bool> authorize() {
    throw UnimplementedError();
  }

  @override
  Future<String?> generateAuthUrl() {
    throw UnimplementedError();
  }

  @override
  Future<bool> isAuthenticated() {
    throw UnimplementedError();
  }

  @override
  Future<bool> validate() {
    throw UnimplementedError();
  }

  @override
  void clientFactoryProvider(Dio client) {
    throw UnimplementedError();
  }
}
```

2. Use this custom authorization for regular requests by passing the `CustomAuth` object with the request.

```dart
final auth = CustomAuth(
  userName: 'username',
  password: 'password',
);

final response = await client.media.list(
  ListMediaRequest(
    authorization: auth,
  ),
);
```

3. For all requests from a single `WordpressClient` instance, set it as the default during client setup (as shown above).

```dart
final client = WordpressClient(
  baseUrl: baseUrl,
  bootstrapper: (bootstrapper) => bootstrapper
      .withDefaultAuthorization(auth)
      .build(),
);
```

📌 **Notes:**

- Useful JWT requires plugin setup (JWT_SECRET, headers). The client will capture refresh cookies and auto‑retry once on 401 by attempting re‑auth.
- `IAuthorization.clientFactoryProvider(Dio)` exposes the configured HTTP client; store it if your auth needs custom calls.
- You can still pass an `authorization` per‑request to override the default.

### 🔐 GraphQL and Authorization

GraphQL operations (`client.graphql.query/mutate/raw`) flow through the exact same auth pipeline as REST requests.

```dart
await client.graphql.query(
  document: '{ viewer { id name } }',
  requireAuth: true, // enforce auth similar to REST requests
);
```
