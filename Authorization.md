Many operations in Wordpress requires authorization. Such as Creation, Updation, Deletion, and in some cases, if you require more data in the API Response, you can set `context` of `List` requests as `edit`, which requires Authorization as well. ( by default its `view` context value)

**wordpress_client** implements very simply authorization system which is effective & efficient, and in the same time, you have the freedom to implement custom authorization systems by extending the base class.

### Supported Authorization Systems
**wordpress_client** has 3 authorization methods currently built-in:

- `BasicAuth` - [Basic Auth](https://github.com/WP-API/Basic-Auth) by The Wordpress Team [Not Tested]
- `BasicJwtAuth` - [Basic JWT Authentication](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/) by Enrique Chavez (not in active development)
- `UsefulJwtAuth` - [Useful JWT Authentication](https://github.com/usefulteam/jwt-auth) by Useful Team [Recommended]

Each of these authorization methods have its own Class with the same name.
i.e., You can simply pass the class with every request or add as default authorization very easily.

Example:
```dart
WordpressRequest(
      requestData: ListPostRequest()
        ..page = 1
        ..perPage = 10
        ..order = Order.asc,
      authorization: UsefulJwtAuth(
        'username',
        'password',
      ),
    ),
```

### Custom Authorization
Extending existing authorization base to support your own custom system is easy. for a sample, you can check [UsefulJwtAuth](https://github.com/ArunPrakashG/wordpress_client/blob/255841ad90eff082f2dd8f82cfd89bc7578e2f1c/lib/src/authorization/authorization_methods/useful_jwt.dart) implementation of JWT Authentication for more details.

Steps to implement Custom Authorization

- Extend your `CustomAuth` class from `IAuthorization` interface and implement its required functions and properties.

```dart
import 'package:wordpress_client/wordpress_client.dart';

class CustomAuth extends IAuthorization {
  CustomAuth(
    String? userName,
    String? password, {
    WordpressCallback? callback,
  }) : super(userName, password, callback: callback);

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
  bool get isValidAuth => throw UnimplementedError();

  @override
  Future<bool> validate() {
    throw UnimplementedError();
  }
}
```

- To use this authorization system with general requests, simply pass `CustomAuth` object as a parameter to `WordpressRequest` instance.

```dart
WordpressRequest(
   requestData: ListPostRequest()
     ..page = 1
     ..perPage = 10
     ..order = Order.asc,
   authorization: CustomAuth(
     'username',
     'password',
   ),
);
```

- To use this authorization with all requests from a single instance of `WordpressClient`, you have to set default authorization on the client itself, or you have to pass `CustomAuth` on all requests manually.
To set as default authorization:

If you have already instantiated `WordpressClient` you do not need to re-instantiate just to set authorization, you can reconfigure existing client using `reconfigureClient(...)` method:

```dart
client.reconfigureClient(
    (bootstrapper) => bootstrapper
        .withDefaultAuthorization(
          CustomAuth(
            'username',
            'password',
          ),
        )
        .build(),
  );
```

You can also pass default authorization while instantiating WordpressClient instance. The constructor provides a named, optional parameter for passing configuration using a builder.

**NOTE**

You can access an instance of Dio Client from the class by calling `client` property. This can be used for internal requests.