# Usage

## Install

```yaml
dependencies:
  wordpress_client: ^10.4.0
```

```dart
import 'package:wordpress_client/flutter.dart';          // in a Flutter app
import 'package:wordpress_client/wordpress_client.dart'; // anywhere else
```

`flutter.dart` leaves out four names that Flutter uses too: use `WordpressPage`, `WordpressTheme`, `WordpressWidget` and `WordpressCategory`.

Requires Dart `>=3.0.0`. Works on the Dart VM and Flutter (Android, iOS, macOS, Windows, Linux) and on the web, compiled to JavaScript or WebAssembly.

On the web:

- Upload media with `CreateMediaRequest.fromBytes`; there are no file paths.
- The site must allow your origin (CORS), and browsers decide some headers themselves (`User-Agent`, cookies).
- `package:wordpress_client/io.dart` (`DirectoryCacheStore`, `FileCacheStore`, `FileWriteQueueStore`) is not available; use `JsonCacheStore` / `JsonWriteQueueStore`.

For WordPress.com sites see [WordPress.com and Jetpack](WordPress-com-and-Jetpack); for multisite networks see [Multisite](Multisite).

## Create a client

```dart
// 1. From the site root. Resolves <site>/wp-json/wp/v2 (sub-folder installs work too).
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
);

// 2. From the REST base URL
final client2 = WordpressClient(
  baseUrl: Uri.parse('https://example.com/wp-json/wp/v2'),
);

// 3. Using your own Dio instance (proxy, certificate pinning, test adapter, ...)
final client3 = WordpressClient.fromDioInstance(
  baseUrl: Uri.parse('https://example.com/wp-json/wp/v2'),
  instance: Dio(),
);

// 4. Base URL not known yet. Set it later with reconfigure(baseUri: ...)
final client4 = WordpressClient.generic();

// 5. From whatever address a person types. Finds the REST API first.
final client5 = await WordpressClient.connect('example.com');
```

All constructors take an optional `bootstrapper` to configure the client, see [Bootstrap and Configuration](Bootstrap-and-Configuration). URLs must be absolute or an `ArgumentError` is thrown.

`connect` also finds the API in a sub-directory, with plain permalinks (`?rest_route=`) and with a renamed `wp-json`. It trusts the site to say where its API is. Before you send credentials to a site you do not know, call `WordpressClient.findRestApi(address)` and check the host.

Create the client once and reuse it: it keeps its connection open between requests. Call `client.dispose()` when you are done with it (closes idle connections and clears credentials, middlewares and codecs of that client only).

## First request

```dart
final response = await client.posts.list(ListPostRequest(perPage: 10));

switch (response) {
  case WordpressSuccessResponse():
    print(response.data.length);          // List<Post>
  case WordpressFailureResponse():
    print(response.message);
}
```

Requests never throw for HTTP or network problems. They return a `WordpressFailureResponse`, see [Error Handling and Responses](Error-Handling-and-Responses).

## Interfaces

Each endpoint is a getter on the client.

| Group | Getters |
| --- | --- |
| Content | `posts`, `pages`, `media`, `comments`, `categories`, `tags`, `users`, `me`, `search` |
| Revisions | `postRevisions`, `pageRevisions`, `templateRevisions`, `templatePartRevisions`, `navigationRevisions`, `navigationAutosaves` |
| Site | `settings`, `themes`, `types`, `statuses`, `taxonomies`, `applicationPasswords`, `globalStyles` |
| Blocks and templates | `blocks`, `blockTypes`, `blockRenderer`, `blockDirectory`, `patternDirectory`, `templates`, `templateParts`, `navigations` |
| Menus and widgets | `menus`, `menuItems`, `menuLocations`, `widgets`, `sidebars`, `widgetTypes` |
| Other APIs | `graphql`, `abilities`, `parallel` |

Full operation matrix: [Supported REST Methods](Supported-REST-Methods).

## Site discovery

Optional. Reads `<site>/wp-json` and exposes the site name, namespaces and routes.

```dart
if (await client.discover()) {
  final d = client.discovery;
  print('${d.name}: ${d.namespaces}');     // e.g. [oembed/1.0, wp/v2, wp-abilities/v1]
}

// Static helpers, no client needed
final isWp = await WordpressClient.isWordpressSite(Uri.parse('https://example.com'));
final info = await WordpressClient.discoverAndClose(Uri.parse('https://example.com'));
```

The result is cached until `client.clearDiscoveryCache()` or until the client moves to another origin.

## Check credentials

```dart
final ok = await client.isAuthenticated();               // uses the default authorization
final okFor = await client.isAuthenticated(someAuth);    // or a specific one
```

## Next

[Sending Requests](Sending-Requests), [Authorization](Authorization), [Fluent Queries](Fluent-Queries), [Pagination and Finders](Pagination-and-Finders).
