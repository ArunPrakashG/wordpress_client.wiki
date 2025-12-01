## 📊 Events & Statistics

Observe and react to request lifecycle and aggregated stats.

### Statistics

Provide a callback to count requests per base URL.

```dart
final client = WordpressClient(
  baseUrl: Uri.parse('https://example.com/wp-json/wp/v2'),
  bootstrapper: (b) => b
    .withStatisticDelegate((base, count) {
      print('$base -> $count');
    })
    .build(),
);
```

### Authorization events

All built‑in auths support event hooks via `AuthorizationEvents`.

```dart
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
  bootstrapper: (b) => b
    .withDefaultAuthorization(
      WordpressAuth.usefulJwt(
        user: 'user',
        password: 'pass',
        device: 'my-device',
      ).copyWith(
        events: AuthorizationEvents(
          onAuthorized: () => print('authorized'),
          onUnauthorized: () => print('unauthorized'),
          onError: (e, s) => print('auth error: $e'),
        ),
      ),
    )
    .build(),
);
```

> See also Middlewares for request/response hooks.
