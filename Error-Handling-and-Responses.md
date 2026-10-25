# Error Handling and Responses

Request methods return `WordpressResponse<T>`. They do not throw for HTTP, network, auth or decoding problems; they return a failure. (Programmer errors such as a relative base URL throw `ArgumentError`.)

| Type | Fields |
| --- | --- |
| `WordpressSuccessResponse<T>` | `data`, `code`, `message`, `headers`, `requestHeaders`, `duration`, `extra`, `totalCount`, `totalPagesCount` |
| `WordpressFailureResponse<T>` | `error` (`WordpressError?`), `code`, `message`, `headers`, `duration`, `extra`, `failure`, `errorType`, `exception`, `stackTrace` |

## Handle a response

```dart
final r = await client.posts.list(ListPostRequest());

// Pattern matching
switch (r) {
  case WordpressSuccessResponse(:final data): print(data.length);
  case WordpressFailureResponse(:final message): print(message);
}

// Helpers
r.isSuccessful;                                           // bool
r.dataOrNull();                                           // List<Post>? 
r.dataOrThrow();                                          // StateError "Request failed (404) [code]: message"
r.map(onSuccess: (s) => s.data, onFailure: (f) => <Post>[]);
r.mapOrNull(onSuccess: (s) => s.data);                    // null on failure
r.asSuccess();  r.asFailure();                            // cast, throws if it is the other kind
```

## Typed failures

`failure` classifies any failure into a sealed class, so a `switch` is exhaustive.

```dart
if (r case WordpressFailureResponse(:final failure)) {
  switch (failure) {
    case NetworkFailure(:final kind):                  // NetworkFailureKind.timeout | connection | cancelled
      showOffline(kind);
    case AuthFailure(:final reason, :final statusCode): // noAuthorization | credentialsRejected | unauthorized (401) | forbidden (403)
      promptLogin(reason);
    case ApiFailure(:final statusCode, :final error, :final body):  // any other HTTP status
      log('$statusCode ${error?.code}: ${error?.message}');
    case DecodeFailure(:final statusCode, :final rawData): // 2xx but the body is not what the endpoint promises
      report(rawData);
    case MiddlewareFailure(:final aborted):            // a middleware threw or aborted the request
      log('aborted: $aborted');
    case ClientFailure(:final type):                   // origin mismatch, unknown, internal
      log('$type');
  }
}
```

Every failure carries `message`, plus `cause` and `stackTrace` when an exception was behind it.

`WordpressError` is the WordPress error body: `code` (e.g. `rest_post_invalid_id`), `message`, `status`.

## RequestErrorType

Client-side failures use a negative `code`. `failure.errorType` / `response.errorType` maps it back.

| `RequestErrorType` | Meaning |
| --- | --- |
| `timeout` | Connect, send or receive timeout |
| `connectionFailed` | DNS, TLS, socket |
| `requestCancelled` | `CancelToken` fired |
| `authorizationModuleNotFound` | `requireAuth` but no credentials |
| `authorizationFailedWithProvidedCredentials` | Login with the credentials failed |
| `invalidResponse` | Body could not be decoded (bad JSON, wrong shape) |
| `middlewareAborted` / `middlewareExecutionFailed` | A middleware stopped the request |
| `originMismatch` | Absolute URL on another origin than the client |
| `invalidStatusCode`, `internalGenericError`, `unknown` | Anything else |

## Inspecting the exception

```dart
if (r case WordpressFailureResponse(:final exception, :final stackTrace)) {
  // The original DioException / error, when there was one
}
```

## Statuses to expect from WordPress

| Status | Typical cause |
| --- | --- |
| `400` | Invalid parameter (`rest_invalid_param`) |
| `401` | Missing or bad credentials (`rest_not_logged_in`) |
| `403` | Logged in but not allowed (`rest_forbidden`, `rest_cannot_create`) |
| `404` | Unknown id or route (`rest_post_invalid_id`, `rest_no_route`) |
| `429` / `5xx` | Rate limit or server trouble. See [Retries](Retries) |

## Raw access

When you need the untyped body, see [Raw Requests](Raw-Requests). To react to failures globally, use a [middleware](Middlewares).
