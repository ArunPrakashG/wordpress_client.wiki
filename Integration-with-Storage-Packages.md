# Integration with Storage Packages

The library does not depend on any storage package. It exposes three seams to plug one in: credentials, the cache store and raw responses.

## Keep credentials in secure storage

Read them before building the client. Do not hard-code them.

```dart
// flutter_secure_storage
const storage = FlutterSecureStorage();
final user = await storage.read(key: 'wp_user');
final password = await storage.read(key: 'wp_app_password');

final client = WordpressClient.forSite(
  siteUrl: siteUrl,
  bootstrapper: (b) {
    if (user != null && password != null) {
      b.withDefaultAuthorization(WordpressAuth.appPassword(user: user, appPassword: password));
    }
    return b.build();
  },
);
```

Switching account later: `client.clearDefaultAuthorization()`, then `client.reconfigure(bootstrapper: (b) => b.withDefaultAuthorization(newAuth).build())`.

## A persistent cache store

For most apps `DirectoryCacheStore` (a folder) or `JsonCacheStore` (any text storage) is enough, and `JsonWriteQueueStore` / `FileWriteQueueStore` do the same for the [offline write queue](Offline-Write-Queue):

```dart
final prefs = await SharedPreferences.getInstance();

final cache = JsonCacheStore(
  read: () async => prefs.getString('wp_cache'),
  write: (json) => prefs.setString('wp_cache', json),
);
final queue = OfflineWriteQueue(
  store: JsonWriteQueueStore(
    read: () async => prefs.getString('wp_queue'),
    write: (json) => prefs.setString('wp_queue', json),
  ),
);
```

See [Caching](Caching) for what is stored. `WordpressRawResponse` has `toJson` / `fromJson` if you build your own.

To store entries one by one instead, implement the interface. `withCache(cache: ...)` accepts any `ICacheManager<WordpressRawResponse>`. This one keeps entries in `shared_preferences` and supports resource-level invalidation through `ISelectiveCache`. Any key-value package (Hive, sqflite, Isar) works the same way.

```dart
class PrefsCache implements ISelectiveCache<WordpressRawResponse> {
  PrefsCache(this._prefs);

  final SharedPreferences _prefs;
  static const _prefix = 'wp_cache:';

  Iterable<String> get _keys => _prefs.getKeys().where((k) => k.startsWith(_prefix));

  @override
  Future<void> set(String key, WordpressRawResponse value, {Duration? expiry}) {
    return _prefs.setString(
      '$_prefix$key',
      jsonEncode({
        'exp': expiry == null ? null : DateTime.now().add(expiry).millisecondsSinceEpoch,
        'code': value.code,
        'data': value.data,
        'headers': value.headers,
        'requestHeaders': value.requestHeaders,
        // keep only JSON-friendly values (the cache middleware stores ints here)
        'extra': {
          for (final e in value.extra.entries)
            if (e.value is num || e.value is String || e.value is bool) e.key: e.value,
        },
        'ms': value.duration.inMilliseconds,
        'message': value.message,
      }),
    );
  }

  @override
  Future<WordpressRawResponse?> get(String key) async {
    final text = _prefs.getString('$_prefix$key');
    if (text == null) return null;

    final m = jsonDecode(text) as Map<String, dynamic>;
    final exp = m['exp'] as int?;
    if (exp != null && DateTime.now().millisecondsSinceEpoch > exp) {
      await remove(key);
      return null;
    }

    return WordpressRawResponse(
      data: m['data'],
      code: m['code'] as int,
      headers: Map<String, dynamic>.from(m['headers'] as Map),
      requestHeaders: Map<String, dynamic>.from(m['requestHeaders'] as Map),
      extra: Map<String, dynamic>.from(m['extra'] as Map),
      duration: Duration(milliseconds: m['ms'] as int),
      message: m['message'] as String?,
    );
  }

  @override
  Future<void> remove(String key) => _prefs.remove('$_prefix$key');

  @override
  Future<void> clear() async {
    for (final k in _keys.toList()) {
      await _prefs.remove(k);
    }
  }

  @override
  Future<void> removeWhere(bool Function(String key) test) async {
    for (final k in _keys.toList()) {
      if (test(k.substring(_prefix.length))) await _prefs.remove(k);
    }
  }
}

// use it
final prefs = await SharedPreferences.getInstance();
final client = WordpressClient.forSite(
  siteUrl: siteUrl,
  bootstrapper: (b) => b.withCache(cache: PrefsCache(prefs), ttl: const Duration(hours: 1)).build(),
);
```

Cache keys contain a digest of the `Authorization` header, never the credential, so persisted entries hold no secrets. Details: [Caching](Caching).

## Store raw responses yourself

Use the `Raw` twins and persist whatever you like; decode later with `asResponse`.

```dart
final raw = await client.posts.listRaw(ListPostRequest(perPage: 20));
if (raw.isSuccessful) {
  await db.put('posts', jsonEncode(raw.data));          // any store
}

final stored = jsonDecode(await db.get('posts')) as List;
final posts = stored.map((e) => Post.fromJson(e as Map<String, dynamic>)).toList();
```

More on raw responses: [Raw Requests](Raw-Requests).

## Offline fallback with a middleware

A middleware can answer from your database when the network is down. `onLoad` and `onUnload` are the place to open and close it.

```dart
class OfflineFallback extends IWordpressMiddleware {
  OfflineFallback(this.db);
  final MyDb db;

  @override
  String get name => 'OfflineFallback';

  @override
  Future<void> onLoad() => db.open();

  @override
  Future<void> onUnload() => db.close();

  @override
  Future<WordpressRequest> onRequest(WordpressRequest request) async => request;

  @override
  Future<WordpressRawResponse> onResponse(WordpressRawResponse response) async {
    final url = response.extra[WordpressRequest.metaUrl] as String?;
    if (url == null || response.extra[WordpressRequest.metaMethod] != 'get') return response;

    if (response.isSuccessful) {
      await db.save(url, response.data);                 // remember good answers
      return response;
    }

    final saved = await db.load(url);                    // network failed: serve the last good one
    return saved == null ? response : response.copyWith(code: 200, data: saved);
  }
}
```

See [Middlewares](Middlewares).
