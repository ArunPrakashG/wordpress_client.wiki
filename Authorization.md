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
```

| Method | Scheme | Notes |
| --- | --- | --- |
| `appPassword` | `Basic` | No login call. Create the password under Users > Profile, or with `client.applicationPasswords` |
| `usefulJwt` | `Bearer` | Logs in lazily |
| `basicJwt` | `Bearer` | Logs in lazily |

On a `401` for a request with `requireAuth: true`, the client calls `validate()`, then `authorize()` if that returns false, and retries once with the fresh header. This applies to every `IAuthorization`.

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

The Application Passwords "authorize" flow (WordPress 5.6+) lets the user approve your app on their own site. WordPress then redirects back with a freshly created password, so your app never asks for the account password.

```dart
await client.discover();
final flow = AppPasswordFlow.fromDiscovery(
  client.discovery,
  appName: 'My App',
  successUrl: Uri.parse('myapp://wp-callback'),    // https URL or a custom scheme your app handles
  rejectUrl: Uri.parse('myapp://wp-rejected'),
);

await launchUrl(flow.authorizeUrl);                // open the system browser (url_launcher)

// When the redirect arrives (app link / custom scheme handler):
switch (flow.parseCallback(callbackUri)) {
  case final AppPasswordGranted granted:
    client.reconfigure(
      bootstrapper: (b) => b.withDefaultAuthorization(granted.toAuthorization()).build(),
    );
    // store granted.userLogin / granted.password in secure storage
  case AppPasswordRejected():
    print('The user declined');
}
```

- `fromDiscovery` throws a `StateError` when the site does not advertise application passwords; `AppPasswordFlow(authorizationEndpoint: ...)` builds one by hand.
- A random `state` is added to both redirect URLs and verified by `parseCallback`, which throws a `FormatException` for a callback that did not come from this flow or points to another site.
- `appId` (a UUID) groups the passwords of your app on the user's profile page. Pass a fixed one to keep it stable across installs.
- Sites need HTTPS for application passwords, except on local development environments.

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
