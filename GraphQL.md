# GraphQL (WPGraphQL) Support

This library now includes a minimal, type-safe GraphQL interface built on top of the existing requester, auth, middlewares, and responses.

Supported plugin: [WPGraphQL](https://github.com/wp-graphql/wp-graphql) (canonical). Default endpoint: `/graphql`.

## Endpoint resolution

The GraphQL endpoint is derived from the REST base:

- REST: `https://example.com/wp-json/wp/v2` → GraphQL: `https://example.com/graphql`
- REST: `https://example.com/blog/wp-json/wp/v2` → GraphQL: `https://example.com/blog/graphql`

For custom setups, you can override the path:

```dart
client.graphql.setEndpointPath('/custom-graphql');
```

## Usage

```dart
final client = WordpressClient.forSite(
  siteUrl: Uri.parse('https://example.com'),
  bootstrapper: (b) => b
    .withDefaultAuthorization(
      // Works with any existing auth (App Passwords / JWT, etc.)
      WordpressAuth.appPassword(user: 'user', appPassword: 'xxxx-xxxx'),
    )
    .build(),
);

final res = await client.graphql.query<List<Map<String, dynamic>>>(
  document: '''
    query Posts($limit: Int!) {
      posts(first: $limit) { nodes { id title } }
    }
  ''',
  variables: {'limit': 5},
  parseData: (data) {
    final nodes = (data['posts']?['nodes'] as List<dynamic>? ?? const [])
        .cast<Map<String, dynamic>>();
    return nodes;
  },
);

switch (res) {
  case WordpressSuccessResponse():
    print(res.data);
  case WordpressFailureResponse():
    print('Error: ${res.error}');
}
```

## Mutations

Mutations use the same API as queries:

```dart
final result = await client.graphql.mutate<bool>(
  document: '''
    mutation UpdateSettings($title: String!) {
      updateSettings(input: { generalSettingsTitle: $title }) {
        clientMutationId
      }
    }
  ''',
  variables: { 'title': 'New Title' },
  requireAuth: true,
  parseData: (data) => true,
);
```

## Raw GraphQL

If you want the raw response envelope (`{ data, errors }`) as-is:

```dart
final raw = await client.graphql.raw(
  document: '{ __typename }',
);

// raw is WordpressRawResponse; access raw.data
print(raw.data);
```

## Authentication

GraphQL requests flow through the same authorization pipeline as REST requests.

- Set a default authorization at bootstrap (App Passwords, JWT, etc.).
- Or pass a specific `authorization` per call.

```dart
await client.graphql.query(
  document: '{ viewer { id name } }',
  requireAuth: true,
);
```

## Registered Queries (Reusable)

You can register GraphQL queries once and reuse them throughout your application. This is useful for:
- Keeping query definitions in one place
- Avoiding repetition of document strings and parsers
- Managing default variables

### Defining a Registered Query

```dart
final postsQuery = RegisteredQuery<List<Map<String, dynamic>>>(
  name: 'getPosts',
  document: '''
    query Posts(\$limit: Int!, \$after: String) {
      posts(first: \$limit, after: \$after) {
        nodes { id title content }
        pageInfo { hasNextPage endCursor }
      }
    }
  ''',
  parseData: (data) {
    final nodes = (data['posts']?['nodes'] as List<dynamic>? ?? const [])
        .cast<Map<String, dynamic>>();
    return nodes;
  },
  defaultVariables: {'limit': 10},
);

final viewerQuery = RegisteredQuery<Map<String, dynamic>?>(
  name: 'getViewer',
  document: '{ viewer { id name email } }',
  parseData: (data) => data['viewer'] as Map<String, dynamic>?,
  requireAuth: true,
);
```

### Registering Queries

```dart
// Register a single query
client.graphql.register(postsQuery);

// Register multiple queries at once
client.graphql.registerAll([
  postsQuery,
  viewerQuery,
]);

// Overwrite an existing registration
client.graphql.register(updatedPostsQuery, allowOverwrite: true);
```

### Executing Registered Queries

```dart
// Execute with default variables
final result = await client.graphql.executeRegistered<List<Map<String, dynamic>>>('getPosts');

// Override default variables
final result = await client.graphql.executeRegistered<List<Map<String, dynamic>>>(
  'getPosts',
  variables: {'limit': 20, 'after': 'cursor123'},
);

// Handle the response
switch (result) {
  case WordpressSuccessResponse():
    for (final post in result.data) {
      print(post['title']);
    }
  case WordpressFailureResponse():
    print('Error: ${result.error}');
}
```

### Managing the Registry

```dart
// Check if a query is registered
if (client.graphql.isRegistered('getPosts')) {
  // ...
}

// Get all registered query names
for (final name in client.graphql.registeredQueryNames) {
  print('Registered: $name');
}

// Get the count of registered queries
print('Total registered: ${client.graphql.registeredQueryCount}');

// Retrieve a registered query
final query = client.graphql.getRegistered<List<Map<String, dynamic>>>('getPosts');

// Unregister a specific query
client.graphql.unregister('getPosts');

// Clear all registered queries
client.graphql.clearRegistry();
```

## Errors

- HTTP/network failures return `WordpressFailureResponse` with `WordpressError`.
- GraphQL `errors` array is mapped to a single `WordpressFailureResponse` with code `graphql_error` and concatenated messages.

## Tips

- For maximum type-safety, define small model parsers and pass them via `parseData`.
- You can still use middlewares, caching, and statistics with GraphQL requests.
- Use registered queries to centralize your GraphQL documents and avoid duplication.
