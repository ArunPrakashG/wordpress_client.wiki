# wordpress_client

**The guides are now at [docs.arunprakashg.com/wordpress_client](https://docs.arunprakashg.com/wordpress_client/).** New pages and changes go there; this wiki stays for older links.

A strongly typed WordPress client for Dart and Flutter. It talks to the REST API, WPGraphQL and the Abilities API through one client, one auth setup and one middleware pipeline.

```dart
final client = WordpressClient.forSite(siteUrl: Uri.parse('https://example.com'));
final posts = (await client.posts.list(ListPostRequest(perPage: 5))).dataOrThrow();
```

## Start here

| Page | What it covers |
| --- | --- |
| [Usage](Usage) | Install, create a client, discovery, lifecycle |
| [Bootstrap and Configuration](Bootstrap-and-Configuration) | Every `BootstrapBuilder` option, `reconfigure`, origin rules |
| [Authorization](Authorization) | App Passwords, JWT, custom auth, credential handling |
| [Browser Sign-In](Browser-Sign-In) | Let users approve your app on their site (authorize-application flow) |
| [WordPress.com and Jetpack](WordPress-com-and-Jetpack) | `forWordpressCom`, OAuth2 tokens |
| [Multisite](Multisite) | `forNetworkSite`, `siteUrl` |
| [Sending Requests](Sending-Requests) | CRUD, request options, media upload, response metadata |
| [Supported REST Methods](Supported-REST-Methods) | Endpoint and operation coverage |

## Working with data

| Page | What it covers |
| --- | --- |
| [Error Handling and Responses](Error-Handling-and-Responses) | Success/failure, typed failures, `RequestErrorType` |
| [Fluent Queries](Fluent-Queries) | `client.posts.query.withSearch(...).execute()` |
| [Interfaces and Extensions](Interfaces-and-Extensions) | `getById`, `findBySlug`, `listAll`, model helpers |
| [Custom Post Types](Custom-Post-Types) | `client.resource<T>` for custom post types and plugin routes |
| [Model Generator](Model-Generator) | `dart run wordpress_client:generate`: models from the REST schema |
| [Meta and ACF](Meta-and-ACF) | `metaValue<T>`, `acfValue<T>`, `acf:` on writes |
| [Concurrent Edits](Concurrent-Edits) | `updateIfUnmodified` |
| [Batch Requests](Batch-Requests) | Many writes in one HTTP call |
| [Embed and Fields](Embed-and-Fields) | `_embed` / `_fields`, typed `post.embedded` |
| [Pagination and Finders](Pagination-and-Finders) | `listPages`, `listAll`, finders |
| [Parallel Requests](Parallel-Requests) | Fetch many pages concurrently |
| [Streaming and Polling](Streaming-and-Polling) | Poll a resource as a `Stream` |
| [Pattern Directory Items](Pattern-Directory-Items) | The block pattern directory endpoint |

## Behaviour

| Page | What it covers |
| --- | --- |
| [Retries](Retries) | `RetryPolicy`, backoff, `Retry-After` |
| [Caching](Caching) | GET cache, invalidation, ETag revalidation, persistent and custom stores |
| [Request De-duplication and Concurrency](Request-Deduplication-and-Concurrency) | Share identical in-flight GETs, cap parallel requests |
| [Middlewares](Middlewares) | `onRequest` / `onExecute` / `onResponse` hooks |
| [Logging](Logging) | `LoggingMiddleware` with redaction |
| [Offline Write Queue](Offline-Write-Queue) | Keep writes made offline and replay them |
| [Events and Statistics](Events-and-Statistics) | Per-request events (`onSend`, `onReceive`, `onError`, `onCancel`), request counters |

## Other APIs

| Page | What it covers |
| --- | --- |
| [GraphQL](GraphQL) | Queries, mutations, partial results, pagination, batching, APQ |
| [Abilities](Abilities) | WordPress 6.9 Abilities API |

## Extending and testing

| Page | What it covers |
| --- | --- |
| [Using Custom Requests](Using-Custom-Requests) | Typed interfaces for your own endpoints |
| [Raw Requests](Raw-Requests) | Untyped requests and responses |
| [Integration with Storage Packages](Integration-with-Storage-Packages) | Persisting responses and cache entries |
| [Testing](Testing) | `MockWordpressAdapter` |
| [API Changelog](API-Changelog) | Breaking changes and migration notes |
