Many operations in Wordpress requires authorization. Such as Creation, Updation, Deletion, and in some cases, if you require more data in the API Response, you can set `context` of `List` requests as `edit`, which requires Authorization as well. ( by default its `view` context value)

**wordpress_client** very simply authorization system which is effective & efficient, and in the same time, you have the freedom to implement custom authorization systems by extending the base class.

### Supported Authorization Systems
**wordpress_client** has 3 authorization methods currently supported:

- `BasicAuth` - [Basic Auth](https://github.com/WP-API/Basic-Auth) by The Wordpress Team [Not Tested]
- `BasicJwtAuth` - [Basic JWT Authentication](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/) by Enrique Chavez (not in active development)
- `UsefulJwtAuth` - [Useful JWT Authentication](https://github.com/usefulteam/jwt-auth) by Useful Team [Recommended]

### Custom Authorization
Extending existing authorization base to support your own custom system is easy. for a sample, you can check [UsefulJwtAuth](https://github.com/ArunPrakashG/wordpress_client/blob/255841ad90eff082f2dd8f82cfd89bc7578e2f1c/lib/src/authorization/authorization_methods/useful_jwt.dart) implementation of JWT Authentication for more details.

Steps to implement Custom Authorization

- Extend your `CustomAuth` class from `IAuthorization` interface.

```dart
class CustomAuth extends IAuthorization { }
```

- Implement the interface by implementing its methods & properties accordingly. An example is given below.
```dart
class CustomAuth extends IAuthorization {
  CustomAuth(String? username, String? password, {Callback? callback}) : super(username, password, callback: callback);

  /// Helps to initialize authorization instance with internal requesting client passed as a parameter.
  ///
  /// This function is called only if there is no valid nounce available ie., when isAuthenticated() returns false.
  /// Internal client will be passed as a parameter to this function which you can store inside the instance for internal authorization requests.
  ///
  /// authorize() / validate() functions will not be called before calling init() function.
  ///
  /// If you require Http request calls inside isAuthenticated() / generateAuthUrl() calls, then you will need to implement your own requesting mechanism  
  ///
  FutureOr<bool> init(Dio? client) { ... }

  /// Called to validate token. (such as in JWT auth)
  ///
  /// As of right now, this function is not called outside of this instance. This can change in the future if there is a requirement to validate the nounce from the core client itself.
  /// Therefore, be sure to implement this with valid logic for the validation process.
  ///
  /// Example 1: JWT authentication token can be validated through an endpoint, you can implement that validation logic inside this.
  ///
  /// Example 2: Basic Auth does not require any validation, therefore you can simply return true or if still require some custom logic, you can implement that as well!
  FutureOr<bool> validate() { ... }

  /// Called to check if this instance has a valid authentication nounce and generateAuthUrl() won't return false.
  ///
  /// This function will be called before init() function, therefore if you are using client instance passed through init() then there will be NullReferenceException.
  ///
  /// If you require HTTP requests in this method, then you need to implement custom logic.
  FutureOr<bool> isAuthenticated() { ... }

  /// Called to authorize a request if the request requires authentication.
  ///
  /// Returning true means the request should be authorized, false means authorization failed.
  FutureOr<bool> authorize() { ... }

  /// After authorize() is called, to get the authorization header string, (ie, '{scheme} {token}') the client calls this method to generate the raw string.
  ///
  /// The returning string formate must always be like
  ///
  /// {scheme} {token}
  ///
  /// Example 1: In case of JWT
  /// Bearer {jwt_token}
  ///
  /// Example 2: In case of Basic Auth
  /// Basic {base64 encoded username and password}
  FutureOr<String?> generateAuthUrl() { ... }
}
```

- To use this authorization system with general requests, simply pass `CustomAuth` object as a parameter to `withAuthorization()` method of the request builders like so:

```dart
...
.withAuthorization(CustomAuth('username', 'password', callback: Callback(...)))
...
.build()
```

- To use this authorization with all requests from a single instance of `WordpressClient`, you have to set default authorization on the client itself, or you have to pass `CustomAuth` on all requests manually.
To set as default authorization:

If you have already instantiated `WordpressClient` you do not need to re-instantiate just to set authorization, you can reconfigure existing client using `reconfigureRequester(...)` method:

```dart
wpClient.reconfigureRequester((bootstrapper) => bootstrapper
      .withDefaultAuthorization(CustomAuth('username', 'password'))
      .build()
);
```

If you need to instantiate client, you can directly pass authorization instance to named parameter `bootstrapper`, which provides `BootstrapBuilder` which has `withDefaultAuthorization(...)` method. You can pass your `CustomAuth` object as parameter to this method:

```dart
final client = WordpressClient(
    'https://www.replaceme.com/wp-json',
    'wp/v2',
    bootstrapper: (builder) => builder
        ...
        .withDefaultAuthorization(CustomAuth('username', 'password', callback: Callback(...)))
        ...
        .build(),
  );
```