**wordpress_client** provides a structured way of adding support for different CRUD operations with the help of mixins.

Creating a custom request has 4 steps:
1. Create the Request class.
2. Create the Response class.
3. Create the Interface.
4. Register the interface.
5. Use the interface.

### Creating the Request class

Request classes contain all the data that will be sent with the request to the server, including query parameters, body, and headers. These classes must extend `IRequest` to gain access to the `build()` method. This also allows you to define the request URL and the HTTP method to be used for the request.
Sample Implementation:

```dart
import 'dart:async';

import 'package:wordpress_client/wordpress_client.dart';

final class MyRequest extends IRequest {
  MyRequest({
    this.context,
    this.page = 1,
    this.perPage = 10,
    super.cancelToken,
  });

  RequestContext? context;
  int page = 1;
  int perPage = 10;
  String? search;

  @override
  FutureOr<WordpressRequest> build(Uri baseUrl) {
    // addIfNotNull is an extension on Map class.
    // It helps to easily add a value to a map if it is not null.
    final queryParameters = <String, String>{}
      ..addIfNotNull('context', context?.name)
      ..addIfNotNull('page', page)
      ..addIfNotNull('per_page', perPage);

    return WordpressRequest(
      // Note that we can provide a full url to the request by using RequestUrl.absolute factory constructor.
      // Note that you cannot change the host of the URL. In case if there is a change in host,
      // the new host is replaced by using the Base Url provided on the WordpressClient instance.
      url: RequestUrl.absoluteMerge(
        Uri(path: 'wp-json/custom_path/my_path/my_endpoint'),
        baseUrl,
      ),
      queryParameters: queryParameters,
      method: HttpMethod.get,
      cancelToken: cancelToken,
      events: events,
      requireAuth: requireAuth,
      authorization: authorization,
      validator: validator,
      sendTimeout: sendTimeout,
      receiveTimeout: receiveTimeout,
    );
  }
}

```

### Creating the Interface

Interfaces in `WordpressClient` serve as the bridge between the caller and the internal requester. They define the various operations that can be executed on the endpoints (CRUD operations). Every interface must extend from `IRequestInterface`. Creating an interface is easy; simply add the mixins that implement them to the class. The requesting process is handled within the mixin itself!

Sample Implementation:

```dart
import 'package:wordpress_client/wordpress_client.dart';

import 'my_request.dart';
import 'my_response.dart';

final class MyInterface extends IRequestInterface
    with ListOperation<MyResponse, MyRequest> {}
```

There are 6 Operations which are available to be used.
1. `CreateOperation` - Operation used for creating an item.
2. `DeleteOperation` - Operation used for deleting an item. This operation only has a boolean value as return type which indicates the status.
3. `ListOperation` - Operation used for fetch a List of items based on various parameters.
4. `RetrieveOperation` - Operation used for retrieving a single item based on their ID.
5. `UpdateOperation` - Operation used for updating an item.
6. `CustomOperation` - A special operation which can be used for implementing custom Interfaces. Although such a requirement is an Edge case.

Each operation defined above has its own uses. You can read about different operations on Wordpress endpoints on [Wordpress Rest API Handbook](https://developer.wordpress.org/rest-api/reference/).

Each mixin of about operation takes 2 type parameters.
1. `T` - The type of the response we will be receiving from the API if the request is a success.
2. `R` - The type of the request class which we created for this operation.

### Registering the new interface

Once above steps are completed, we will need to register the interface to invoke the defined operations.

```dart
client.register<MyInterface, MyResponse>(
    interface: MyInterface(),
    decoder: MyResponse.fromJson,
    encoder: (instance) => (instance as MyResponse).toJson(),
    key: 'my_interface', // Optional, helps to identify this instance when there are multiple interfaces of same type.
    overriteIfTypeExists: true, // Optional
  );
```

`register` method takes 2 type parameters,
1. Interface Type - The type of the interface which is to be registered.
2. Response Type - The type of the response which is to be processed on this interface.

It takes 5 named parameters:
1. interface - The instance of the interface.
2. key - The Unique key which will be used to identify this interface. (Optional)
3. decoder - The method which will be used to decode the response received from the API call.
4. encoder - The method which will be used to encode the object if a need arise.
5. overriteIfTypeExists - Normally, if an already registered interface is registered again, it will throw an exception. If we wish to replace the previous instance of the interface with the new one, we can set this value to true. By default, it is false.

**NOTE**

Some keys used for interfaces are registered already and being used internally. Registering with same key will throw an exception.
Some keys which are already occupied:

- `me`
- `posts`
- `categories`
- `comments`
- `media`
- `tags`
- `users`

### Sending Requests

Now the interface is ready to relay the requests.

simply get the interface, and invoke the required operation on it.

Sample implmentation:

```dart
final myInterface = client.get<MyInterface>('my_interface');

final response = await myInterface.list(
    MyRequest(
      context: RequestContext.view,
    ),
);

switch (response) {
    case WordpressSuccessResponse():
      final data = response.data;
      break;
    case WordpressFailureResponse():
      final error = response.error;
      break;
}
```

For more general examples, Checkout library source files of how `posts` endpoint is implemented.

- [Post Interface](https://github.com/ArunPrakashG/wordpress_client/blob/feature/request-classes/lib/src/interface/posts.dart)
- [List Post](https://github.com/ArunPrakashG/wordpress_client/blob/feature/request-classes/lib/src/requests/list/list_post.dart)
- [Post Response](https://github.com/ArunPrakashG/wordpress_client/blob/feature/request-classes/lib/src/responses/post_response.dart)