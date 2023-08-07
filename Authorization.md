Many operations in Wordpress require authorization, such as creation, updating, and deletion. In some cases, if you require more data in the API response, you can set the context of List requests to edit, which also requires authorization (the default value is `view` context).

**wordpress_client** implements a simple yet effective and efficient authorization system. At the same time, you have the freedom to implement custom authorization systems by extending the base class.

### Supported Authorization Systems
**wordpress_client** has 3 authorization methods currently built-in:

- `BasicAuth` - [Basic Auth](https://github.com/WP-API/Basic-Auth) by The Wordpress Team [Not Tested]
- `BasicJwtAuth` - [Basic JWT Authentication](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/) by Enrique Chavez (not in active development)
- `UsefulJwtAuth` - [Useful JWT Authentication](https://github.com/usefulteam/jwt-auth) by Useful Team [Recommended]

Each of these authorization methods have its own Class with the same name.
i.e., You can simply pass the class with every request or add as default authorization while creating the client.

### Custom Authorization
Extending existing authorization base to support your own custom system is easy. for a sample, you can check [UsefulJwtAuth](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/authorization/methods/useful_jwt.dart) implementation of JWT Authentication for more details.

Steps to implement Custom Authorization

- Extend your `CustomAuth` class from `IAuthorization` interface and implement its required functions and properties.

```dart
import 'package:wordpress_client/wordpress_client.dart';

final class CustomAuth extends IAuthorization {
  CustomAuth({
    required super.userName,
    required super.password,
    super.events,
  });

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

- To use this authorization system with general requests, simply pass `CustomAuth` object as a parameter to associated request instance.

```dart
// Make sure to persist this instance on a Provider etc so that we are not recreating new instance for every request.
// The state of authorization is stored in these instances, and therefore, recreating them would destroy the state.
final auth = UsefulJwtAuth(
    userName: 'username',
    password: 'password',
);

final response = await client.media.list(
    ListMediaRequest(
      authorization: auth,
    ),
);
```

- To use this authorization with all requests from a single instance of `WordpressClient`, you have to set default authorization on the client itself.
To set as default authorization:

If you have already instantiated `WordpressClient` you do not need to re-instantiate just to set authorization, you can reconfigure existing client using `reconfigureClient(...)` method:

```dart
client.reconfigureClient((builder) => builder
      .withDefaultAuthorization(auth)
      .build());
```

You can also pass default authorization while instantiating WordpressClient instance. The constructor provides a named, optional parameter for passing configuration using a builder.

```dart
final client = WordpressClient(
    baseUrl: baseUrl,
    bootstrapper: (bootstrapper) => bootstrapper
        .withDebugMode(false)
        .withDefaultAuthorization(auth)
        .build(),
  );
```

**NOTE**
- An instance of Dio network client with the Base URL set is passed to the class which extends from `IAuthorization` on ```clientFactoryProvider(...)``` method. Make sure assign the receiving client on a local variable in order to further use it on internal requests.
- We will work on streamlining this process on our future releases.