# GraphQL

`client.graphql` talks to [WPGraphQL](https://www.wpgraphql.com/) with the same client, auth, middlewares, retries and cache as REST.

The endpoint is derived from the REST base: `https://example.com/wp-json/wp/v2` becomes `https://example.com/graphql` (a sub-folder install keeps its folder: `https://example.com/blog/graphql`). For another path:

```dart
client.graphql.setEndpointPath('/api/graphql');     // survives reconfigure(baseUri: ...)
```

## Query

`parseData` receives the `data` object and returns your type.

```dart
final res = await client.graphql.query<List<Map<String, dynamic>>>(
  document: r'''
    query Posts($n: Int!) {
      posts(first: $n) { nodes { id title } }
    }
  ''',
  variables: {'n': 5},
  parseData: (data) => (data['posts']['nodes'] as List).cast<Map<String, dynamic>>(),
);

switch (res) {
  case WordpressSuccessResponse(:final data): print(data);
  case WordpressFailureResponse(:final message): print(message);
}
```

`query` fails when the response has an `errors` array (error code `graphql_error`, messages joined). The structured errors are on `failure.extra[GraphQLInterface.errorsKey]` (`List<GraphQLError>`).

Common parameters (all operations): `variables`, `operationName`, `requireAuth`, `authorization`, `headers`, `sendTimeout`, `receiveTimeout`.

## Mutation

`mutate` insists on a `mutation` document (an `ArgumentError` otherwise), always uses `POST`, and clears the response cache on success.

```dart
final res = await client.graphql.mutate<String?>(
  document: r'''
    mutation Create($title: String!) {
      createPost(input: {title: $title, status: DRAFT}) { post { id } }
    }
  ''',
  variables: {'title': 'Hello'},
  parseData: (data) => data['createPost']?['post']?['id'] as String?,
  requireAuth: true,
);
```

## Partial results: `execute`

GraphQL can return data and errors together. `execute` keeps both in a `GraphQLResult`.

```dart
final res = await client.graphql.execute<Map<String, dynamic>>(
  document: '{ viewer { name } posts { nodes { title } } }',
  parseData: (data) => data,
  requireAuth: true,
);

if (res case WordpressSuccessResponse(:final data)) {
  data.data;          // parsed data, or null
  data.errors;        // List<GraphQLError>: message, path, locations, extensions, code
  data.isPartial;     // errors and data
  data.hasErrors;
}
```

Transport problems, non-JSON bodies and a response with neither `data` nor `errors` (`graphql_missing_data`) are failures.

## Reads over GET

`useGet: true` sends the query as `GET ?query=...`, so [caching](Caching), HTTP caches and [retries](Retries) work like for any read. Mutations ignore it.

```dart
await client.graphql.query(document: doc, parseData: parse, useGet: true);
```

## Pagination

For Relay connections. The document declares `$after: String` and selects `nodes` (or `edges { node }`) and `pageInfo { hasNextPage endCursor }`.

```dart
const doc = r'''
  query Posts($after: String) {
    posts(first: 100, after: $after) {
      nodes { id title }
      pageInfo { hasNextPage endCursor }
    }
  }
''';

// Lazily, one response per page
await for (final page in client.graphql.paginate<String>(
  document: doc,
  connectionPath: ['posts'],                  // where the connection sits inside data
  parseNode: (node) => node['title'] as String,
)) {
  // page: WordpressResponse<List<String>>
}

// Or everything at once
final all = await client.graphql.queryAll<String>(
  document: doc,
  connectionPath: ['posts'],
  parseNode: (node) => node['title'] as String,
  maxPages: 20,                               // optional cap
);
```

Options: `afterVariable` (default `after`), `maxPages`, `variables`, `useGet`. A failing page, or a page with GraphQL errors, ends the walk and is returned as a failure.

## Batching

Several operations in one HTTP request. The result list matches the operation order and each entry has its own data and errors.

```dart
final res = await client.graphql.batch([
  GraphQLOperation(document: '{ generalSettings { title } }'),
  GraphQLOperation(
    document: r'query($n: Int!) { posts(first: $n) { nodes { id } } }',
    variables: {'n': 3},
    parseData: (d) => (d['posts']['nodes'] as List).length,
  ),
]);

if (res case WordpressSuccessResponse(:final data)) {
  print(data[0].data);     // raw data map (no parseData given)
  print(data[1].data);     // 3
}
```

The server must support batched requests.

## Persisted queries (APQ)

For servers that support Automatic Persisted Queries (e.g. WPGraphQL Smart Cache). A read first sends only the SHA-256 of the document; if the server does not know it, the full document is sent once.

```dart
client.graphql.useAutomaticPersistedQueries = true;     // off by default; mutations are never persisted
```

## Registered queries

Define a query once, reuse it by name.

```dart
final postsQuery = RegisteredQuery<List<Map<String, dynamic>>>(
  name: 'posts',
  document: r'query($limit: Int!) { posts(first: $limit) { nodes { id title } } }',
  defaultVariables: {'limit': 10},
  requireAuth: false,
  parseData: (d) => (d['posts']['nodes'] as List).cast<Map<String, dynamic>>(),
);

client.graphql.register(postsQuery);                     // allowOverwrite: true to replace
client.graphql.registerAll([postsQuery, otherQuery]);

final res = await client.graphql.executeRegistered<List<Map<String, dynamic>>>(
  'posts',
  variables: {'limit': 20},                              // merged over defaultVariables
);

client.graphql.isRegistered('posts');
client.graphql.registeredQueryNames;
client.graphql.registeredQueryCount;
client.graphql.getRegistered<List<Map<String, dynamic>>>('posts');
client.graphql.unregister('posts');
client.graphql.clearRegistry();
```

## Raw

```dart
final raw = await client.graphql.raw(document: '{ generalSettings { title } }');
print(raw.data);    // the full {data, errors} envelope
```

## Pipeline and auth

GraphQL requests run through [middlewares](Middlewares) and the [retry policy](Retries), and transport errors come back as failures, never exceptions. `requireAuth: true` or `authorization:` use the same credentials as REST ([Authorization](Authorization)).
