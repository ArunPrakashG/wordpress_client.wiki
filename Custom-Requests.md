**wordpress_client** provides a structured interface to define your custom request type and various `CRUD` operation interfaces to define the operations you require in the interface.

To define a custom request, you have to be familiar with `operations` provided by the library and `interface` term used in this documentation.

An `Interface` referenced in this library means the intermediate object which handles connections from Endpoint to end user. It provides an API for end user to call to run the required operation on Wordpress.

Library provides 5 operations:
- Create - `ICreateOperation<{ResponseType}, {CreateRequestBuilderType}>`
- Retrieve - `IRetriveOperation<{ResponseType}, {RetriveRequestBuilderType}>`
- Update - `IUpdateOperation<{ResponseType}, {UpdateRequestBuilderType}>`
- Delete - `IDeleteOperation<{ResponseType}, {DeleteRequestBuilderType}>`
- List - `IListOperation<{ResponseType}, {ListRequestBuilderType}>`

Each `operation` defined above has its own uses. You can read about different operations on Wordpress endpoints on [Wordpress Rest API Handbook](https://developer.wordpress.org/rest-api/reference/).

## Defining the Request
- To define a request, you first need to define the response structure which will be returned by executing the request. All responses must implement `ISerializable<TResponseType>`

To define a response, Create a class and implement the interface.

**NOTE: To convert JSON to Dart classes, you can use [QuickType](https://app.quicktype.io/).**

```dart
class MyResponse implements ISerializable<MyResponse> {
  @override
  MyResponse fromJson(Map<String, dynamic>? json) {
    
  }

  @override
  Map<String, dynamic> toJson() {
    
  }
}
```

- Create an interface file `my_custom_interface.dart`

```dart
class MyCustomInterface extends IInterface { ... }  
```

- Now you need to specify what all `Operations` you require for this `interface`. As mentioned above, there are 5 operations and each of them has its own abstract class which need to be implemented. These Abstract classes take in 2 Types:

  - ResponseType [`T`] - it the type of response which will be returned by the request.
  - BuilderType [`Y`] - it the type of RequestBuilder to use with this request for the specified operation.

**NOTE: For `IListOperation` you dont need warp `ResponseType` inside `List<...>`. it will be taken care of automatically.**

Here, I will be implementing all the operations on a custom interface called `MyCustomInterface`. It will look like:
```dart
class MyCustomInterface extends IInterface implements
        ICreateOperation<MyResponse, MyResponseCreateBuilder>,
        IDeleteOperation<MyResponse, MyResponseDeleteBuilder>,
        IRetrieveOperation<MyResponse, MyResponseRetriveBuilder>,
        IUpdateOperation<MyResponse, MyResponseUpdateBuilder>,
        IListOperation<MyResponse, MyResponseListBuilder> { ... }
```

- Now you need to define RequestBuilders and import them to your interface file, which is `my_custom_interface.dart`. (Creating request builders are shown below)

- After you defined your request builders, you can come back to your interface class, then implement the rest of the interface methods:

**NOTE: `IInterface` provides you with a Future, `getInternalRequesterWhenFree()` and `internalRequester` variable. Both of these provides you with same value. Only difference is, in the future, you will receive the value only if the client is not handling another request at that time.**

```dart
class MyCustomInterface extends IInterface
    implements
        ICreateOperation<MyResponse, MyResponseCreateBuilder>,
        IDeleteOperation<MyResponse, MyResponseDeleteBuilder>,
        IRetrieveOperation<MyResponse, MyResponseRetriveBuilder>,
        IUpdateOperation<MyResponse, MyResponseUpdateBuilder>,
        IListOperation<MyResponse, MyResponseListBuilder> {
  @override
  Future<ResponseContainer<MyResponse?>> create(Request<MyResponse>? Function(MyResponseCreateBuilder p1) builder,
      {bool shouldWaitWhileClientBusy = false}) async {
    return (shouldWaitWhileClientBusy ? await getInternalRequesterWhenFree() : internalRequester).createRequest<MyResponse>(
      MyResponse(),
      builder(
        // By this way, you can specify an endpoint and default values before caller gets to build the request
        MyResponseCreateBuilder().withEndpoint('my_endpoint').initializeWithDefaultValues(),
      ),
    );
  }

  @override
  Future<ResponseContainer<MyResponse?>> delete(Request<MyResponse>? Function(MyResponseDeleteBuilder p1) builder,
      {bool shouldWaitWhileClientBusy = false}) async {
    return (shouldWaitWhileClientBusy ? await getInternalRequesterWhenFree() : internalRequester).deleteRequest<MyResponse>(
      MyResponse(),
      builder(
        MyResponseDeleteBuilder().withEndpoint('my_endpoint').initializeWithDefaultValues(),
      ),
    );
  }

  @override
  Future<ResponseContainer<List<MyResponse?>?>> list(Request<List<MyResponse>>? Function(MyResponseListBuilder p1) builder,
      {bool shouldWaitWhileClientBusy = false}) async {
    return (shouldWaitWhileClientBusy ? await getInternalRequesterWhenFree() : internalRequester).listRequest<MyResponse>(
      MyResponse(),
      builder(
        MyResponseListBuilder().withEndpoint('my_endpoint').initializeWithDefaultValues(),
      ),
    );
  }

  @override
  Future<ResponseContainer<MyResponse?>> retrive(Request<MyResponse>? Function(MyResponseRetriveBuilder p1) builder,
      {bool shouldWaitWhileClientBusy = false}) async {
    return (shouldWaitWhileClientBusy ? await getInternalRequesterWhenFree() : internalRequester).retriveRequest<MyResponse>(
      MyResponse(),
      builder(
        MyResponseRetriveBuilder().withEndpoint('my_endpoint').initializeWithDefaultValues(),
      ),
    );
  }

  @override
  Future<ResponseContainer<MyResponse?>> update(Request<MyResponse>? Function(MyResponseUpdateBuilder p1) builder,
      {bool shouldWaitWhileClientBusy = false}) async {
    return (shouldWaitWhileClientBusy ? await getInternalRequesterWhenFree() : internalRequester).updateRequest<MyResponse>(
      MyResponse(),
      builder(
        MyResponseUpdateBuilder().withEndpoint('my_endpoint').initializeWithDefaultValues(),
      ),
    );
  }

  @override
  void init(InternalRequester requester, String? interfaceKey) {
    super.init(requester, interfaceKey);
  }
}
```

**NOTE: You don't need to override `init(...)` method in normal cases. the base implementation already assigns requester and interfaceKey accordingly.
However, if you are overriding it, do make sure to call `super.init(requester, interfaceKey);` or handle assigning yourself.**

- Now you need to register your interface with `WordpressClient` instance.

```dart
await wpClient.initInterface<MyCustomInterface>(MyCustomInterface(), 'my_custom_interface');
```

Here `my_custom_interface` is a unique identifier for this specific custom interface. Some key names are already occupied:

- `me`
- `posts`
- `categories`
- `comments`
- `media`
- `tags`
- `users`

Using existing key or any of above key can throw `InterfaceExistException()` Exception.

- Now you can access your custom request interface:

```dart
final myCustomInterface = await wpClient.getCustomInterface<MyCustomInterface>();
```

To execute operations,
```dart
final createResponseContainer = myCustomInterface.create((builder) => builder.build());
```

## Defining RequestBuilder
RequestBuilders are the secret sauce of creating a request. They are the ones responsible for the fluent behavior of request building. Every RequestBuilder implements `IQueryBuilder<TRequestType, YResponseType>` abstract class. This class provides a common structure for all RequestBuilders for interfacing with the library.

To create a Custom Request Builder:

- Create a class which implements `IQueryBuilder<TRequestType, YResponseType>`. Here `YResponseType` is the type of response returned by executing this request. With above context, it is `MyResponse` here and for Create Request.

```dart
class MyResponseCreateBuilder implements IQueryBuilder<MyResponseCreateBuilder, MyResponse> {
@override
  IAuthorization? authorization;

  @override
  Callback? callback;

  @override
  CancelToken? cancelToken;

  @override
  String? endpoint;

  @override
  List<Pair<String, String>>? headers;

  @override
  List<Pair<String, String>>? queryParameters;

  @override
  bool Function(MyResponse p1)? responseValidationDelegate;

  @override
  Request<MyResponse> build() {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder initializeWithDefaultValues() {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withAuthorization(IAuthorization auth) {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withCallback(Callback requestCallback) {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withCancellationToken(CancelToken token) {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withEndpoint(String newEndpoint) {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withHeaders(Iterable<Pair<String, String>> customHeaders) {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withQueryParameters(Iterable<Pair<String, String>> extraQueryParameters) {
    throw UnimplementedError();
  }

  @override
  MyResponseCreateBuilder withResponseValidationOverride(bool Function(MyResponse p1) responseDelegate) {
    throw UnimplementedError();
  }
}
```

For more general examples, Checkout library source files of how `posts` endpoint is implemented.

- [PostCreateBuilder](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/builders/create/post_create.dart)
- [PostDeleteBuilder](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/builders/delete/post_delete.dart)
- [PostListBuilder](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/builders/list/post_list.dart)
- [PostRetrieveBuilder](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/builders/retrive/post_retrive.dart)
- [PostUpdateBuilder](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/builders/update/post_update.dart)