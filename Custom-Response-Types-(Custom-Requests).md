It is easy to use a custom json model as return type and query an interface through the library. just make sure while writting the json model, you have to extent from `ISerializable<T>` where `T` being the type of the json model. First you have to initialize the interface with a unique interface id and its type. then you can call the interface directly for the requests.

Sample to query `posts` endpoint if it wasn't implemented:

- Initialize the interface with its type and `interfaceId`

```dart
client.initializeCustomInterface<Post>('posts');
```

- Then you can call available methods such as
  - Create
  - Delete
  - Retrive
  - Update
  - List

with parameters:

- `typeResolver` - which is an instance of the specified return object
- `request` - which is request object build using a builder, all builders must inherit from `IQueryBuilder<TBuilderType, YReturnType>` interface
- `requesterClient` - it is the internal client which handles all the request in and out of this `WordpressClient` instance.
  you can fetch the instance of by using the provided function in wordpress_client
  ```dart
  InternalRequester req = await client.getInternalRequesterClient(shouldWaitIfBusy: false);
  ```
  Here, `shouldWaitIfBusy` bool value indicates if it should wait until all requests in the current `WordpressClient` instance finishes processing.

Below are sample requests for some of the request methods

- **Create request**

```dart
client.getCustomInterface<Post>('posts').create(
        typeResolver: Post(),
        request: PostCreateBuilder()
          .initializeWithDefaultValues()
          .withEndpoint('posts')
          .build(),
        requesterClient: await client.getInternalRequesterClient(shouldWaitIfBusy: false),
      );
```

- **Update request**

```dart
  client.getCustomInterface<Post>('posts').update(
        typeResolver: Post(),
        request: PostUpdateBuilder()
          .initializeWithDefaultValues()
          .withEndpoint('posts')
          .build(),
        requesterClient: await client.getInternalRequesterClient(shouldWaitIfBusy: false),
      );
```

- **Retrive request**

```dart
  client.getCustomInterface<Post>('posts').retrive(
        typeResolver: Post(),
        request: PostRetriveBuilder()
          .initializeWithDefaultValues()
          .withEndpoint('posts')
          .build(),
        requesterClient: await client.getInternalRequesterClient(shouldWaitIfBusy: false),
      );
```