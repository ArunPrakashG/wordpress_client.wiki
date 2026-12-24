# Authorization

Reads of public content need no credentials. Writes, `context: edit`, `me`, Application Passwords and the Abilities API do.

## Built-in methods

```dart
b.withDefaultAuthorization(
  // WordPress 5.6+, no plugin. Recommended.
  WordpressAuth.appPassword(user: 'admin', appPassword: 'xxxx xxxx xxxx'),
)

// JWT, needs a plugin on the site
WordpressAuth.usefulJwt(user: 'admin', password: 'pass', device: 'my-device')  // usefulteam/jwt-auth
WordpressAuth.basicJwt(user: 'admin', password: 'pass')                        // jwt-authentication-for-wp-rest-api

// A token you already have: WordPress.com OAuth2, a proxy, a plugin
WordpressAuth.bearer(token)                                                    // same as BearerTokenAuth(token)
```

| Method | Scheme | Notes |
| --- | --- | --- |
| `appPassword` | `Basic` | No login call. Create the password under Users > Profile, or with `client.applicationPasswords` |
| `usefulJwt` | `Bearer` | Logs in lazily |
| `basicJwt` | `Bearer` | Logs in lazily |
| `bearer` | `Bearer` | Sends the token as is; no login or refresh. An empty token counts as no authorization. `toString` hides it. For WordPress.com see [WordPress.com and Jetpack](WordPress-com-and-Jetpack) |

On a `401` for a request with `requireAuth: true`, the client calls `renewAuthorization()` and, if that returns true, retries once with the fresh header. JWT signs in again; requests waiting for it share one sign-in. Application passwords and bearer tokens cannot be renewed, so the `401` is returned. A custom `IAuthorization` calls `validate()`, then `authorize()`, unless it overrides `renewAuthorization()`.

Plugins: [Application Passwords guide](https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/), [usefulteam/jwt-auth](https://github.com/usefulteam/jwt-auth), [JWT Authentication for WP REST API](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/).

Also available: `withDefaultAuthorizationBuilder`.

```dart
b.withDefaultAuthorizationBuilder((a) => a
    .withUserName('admin')
    .withPassword('pass')
    .withType(AuthorizationType.useful_jwt)   // or basic_jwt, basic
    .build())
```

## Sign in through the browser

Let the user approve your app on their own site instead of typing a password: [Browser Sign-In](Browser-Sign-In).

## Per request

A request-level `authorization` wins over the default. Useful for one-off credentials or multiple users.

```dart
await client.media.list(ListMediaRequest(authorization: otherUserAuth));
```

Require auth explicitly with `requireAuth: true` on any request. Without credentials it fails with `AuthFailure(reason: noAuthorization)` instead of hitting the server.

## Credentials stay on the origin

- The client only sends requests to its own origin.
- `reconfigure(baseUri: <other origin>)` drops the default authorization. Provide new credentials in the same call.
- `client.clearDefaultAuthorization()` or `b.withoutDefaultAuthorization()` removes them explicitly.
- Cache keys contain only a SHA-256 digest of the `Authorization` header.

See [Bootstrap and Configuration](Bootstrap-and-Configuration#the-client-is-bound-to-one-origin).

## Custom authorization

Extend `IAuthorization`. `userName` and `password` go to `super`. This is the built-in App Password implementation:

```dart
final class ApiKeyAuth extends IAuthorization {
  ApiKeyAuth({required String key})
      : super(userName: 'api', password: key, headerKey: 'X-Api-Key');

  @override
  String get scheme => 'ApiKey';

  @override
  bool get isValidAuth => password.isNotEmpty;

  /// The full value placed in [headerKey] (Basic auth returns 'Basic <base64>').
  @override
  Future<String?> generateAuthUrl() async => password;

  @override
  Future<bool> authorize() async => true;       // log in here if your scheme needs it

  @override
  Future<bool> validate() async => true;

  @override
  Future<bool> isAuthenticated() async => true;

  @override
  void clientFactoryProvider(Dio client) {}     // keep the Dio if you need to call the site
}
```

Use it like any built-in:

```dart
b.withDefaultAuthorization(ApiKeyAuth(key: '...'))
```

Look at [`lib/src/authorization/methods`](https://github.com/ArunPrakashG/wordpress_client/tree/master/lib/src/authorization/methods) for complete JWT examples (login, refresh, re-auth).

## GraphQL and the Abilities API

Both use the same authorization. `graphql.query(requireAuth: true)` and every `abilities` call send the default credentials. See [GraphQL](GraphQL) and [Abilities](Abilities).
