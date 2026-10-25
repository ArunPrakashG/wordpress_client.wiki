# Raw Requests

Get the untyped response when you want to store it, parse it yourself, or call an endpoint the library does not model.

## From an interface

Every operation has a `Raw` twin that skips model decoding.

```dart
final a = await client.posts.listRaw(ListPostRequest(perPage: 5));
final b = await client.posts.retrieveRaw(RetrievePostRequest(id: 42));
final c = await client.media.createRaw(CreateMediaRequest.fromBytes(bytes: bytes, fileName: 'a.png'));
// also updateRaw, deleteRaw
```

## Any request

```dart
final raw = await client.raw(
  WordpressRequest(
    method: HttpMethod.get,
    url: RequestUrl.relative('posts'),          // joined to the base URL
    queryParameters: {'per_page': 1},
  ),
);

print(raw.code);       // HTTP status, or a negative client error code
print(raw.data);       // decoded JSON (Map/List), String or bytes
```

`raw` goes through the whole pipeline (middlewares, retries, auth, cache) and never throws: failures come back with a negative `code`. For example, `requireAuth: true` without credentials, or an absolute URL on another origin.

## WordpressRawResponse

| Member | Meaning |
| --- | --- |
| `data` | Decoded body |
| `code` | Status code; `< 0` is a client-side failure (`errorType` maps it) |
| `isSuccessful` / `isFailure` | `200..399` / otherwise |
| `headers`, `requestHeaders` | Response and sent headers |
| `duration` | Full round trip including retries |
| `extra` | Request metadata (`metaMethod`, `metaUrl`, `metaQuery`, `metaAttempts`) |
| `message` | Status message or error text |
| `raw['key']` | Shortcut for `data['key']` when the body is a map |

## Convert to a typed response later

```dart
final response = raw.asResponse<List<Post>>(
  decoder: (json) => (json as List).map((e) => Post.fromJson(e as Map<String, dynamic>)).toList(),
);
```

Failures convert to a `WordpressFailureResponse` without calling the decoder.

## Store it

A raw response can be persisted and decoded later: [Integration with Storage Packages](Integration-with-Storage-Packages).
