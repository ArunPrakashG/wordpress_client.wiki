**wordpress_client** provides a structured way of adding support for different CRUD operations with the help of mixins.

Creating a custom request has 4 steps:
1. Create the Request class.
2. Create the Response class.
3. Create the Interface.
4. Register the interface.

### Creating the Request class

Request classes contain all data which will be send with the request to the server, such as Query parameters, Body, headers etc. These classes must be extended from `IRequest` to get access to the `build()` method. It also helps you define the endpoint and path of the request, as well as the HTTP Method we have to use for the request.

Sample Implementation:

```dart
import 'package:wordpress_client/wordpress_client.dart';

class MyRequest extends IRequest {
  MyRequest({
    this.context,
    this.page = 1,
    this.perPage = 10,
  });

  RequestContext? context;
  int page = 1;
  int perPage = 10;
  String? search;

  @override
  void build(RequestContent requestContent) {
    // addIfNotNull is an extension on Map class.
    // It helps to easily add a value to a map if it is not null.
    requestContent.queryParameters
      ..addIfNotNull('context', context?.name)
      ..addIfNotNull('page', page)
      ..addIfNotNull('per_page', perPage);

    requestContent.endpoint = 'my_endpoint';

    // Path can be left at default. It will use the path passed in the constructor of [WordpressClient]
    requestContent.path = 'wp-json/custom_path/my_path/';
    requestContent.method = HttpMethod.get;
  }
}
```

### Creating the Response class

Response classes are basically the structure of the JSON response we will be receiving from the server when the request is send. Normally, these classes contain a factory `fromJson` constructor and a `toJson()` method which handles deserializing and serializing.

**NOTE: To convert JSON to Dart classes, you can use [QuickType](https://app.quicktype.io/).**

Sample implementation:

```dart
class MyResponse {
  MyResponse({
    this.id,
    this.post,
    this.parent,
    this.author,
  });

  factory MyResponse.fromJson(dynamic json) {
    return MyResponse(
      id: json['id'] as int?,
      post: json['post'] as int?,
      parent: json['parent'] as int?,
      author: json['author'] as int?,
    );
  }

  final int? id;
  final int? post;
  final int? parent;
  final int? author;

  Map<String, dynamic> toJson() {
    return <String, dynamic>{
      'id': id,
      'post': post,
      'parent': parent,
      'author': author,
    };
  }
}
```

### Creating the Interface

Interfaces in `WordpressClient` are basically the bridge between the caller and the Internal Requester. It defines various Operations we are allowed to execute on the endpoints. Every interface must extend `IInterface`. Creating an Interface is easy, you just have to add the mixin's which implement them to the class, requesting process is handled inside the mixin itself!

Sample Implementation:

```dart
import 'package:wordpress_client/operations.dart';
import 'package:wordpress_client/wordpress_client.dart';

import 'my_request.dart';
import 'my_response.dart';

class MyInterface extends IInterface with ListMixin<MyResponse, MyRequest> {}
```

There are 6 Operations which are available to be used.
1. Create - Operation used for creating an item.
2. Delete - Operation used for deleting an item. This operation only has a boolean value as return type which indicates the status.
3. List - Operation used for fetch a List of items based on various parameters.
4. Retrieve - Operation used for retrieving a single item based on their ID.
5. Update - Operation used for updating an item.
6. Custom - A special operation which can be used for implementing custom Interfaces. Although such a requirement is an Edge case.

Each `Operation` defined above has its own uses. You can read about different operations on Wordpress endpoints on [Wordpress Rest API Handbook](https://developer.wordpress.org/rest-api/reference/).

Each mixin of about operation takes 2 type parameters.
1. `T` - The type of the response we will be receiving from the API if the request is a success.
2. `E` - The type of the Request we defined which will be used with this operation.

### Registering the new interface

Once above steps are completed, we will need to register the interface to invoke operations using it.

```dart
client.initInterface<MyInterface, MyResponse>(
    interface: MyInterface(),
    key: 'my_interface',
    responseDecoder: MyResponse.fromJson,
    responseEncoder: (dynamic response) => (response as MyResponse).toJson(),
  );
```

`initInterface` method takes 2 type parameters,
1. Interface Type - The type of the interface which is to be registered.
2. Response Type - The type of the response instance which is received from API.

It takes 5 named parameters:
1. interface - The instance of the interface.
2. key - The Unique key which will be used to identify this interface.
3. responseDecoder - The method which will be used to decode the response received from the API call.
4. responseEncoder - The method which will be used to encode the object if a need arise.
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
await client.getInterface<MyInterface>('my_interface').list(
        WordpressRequest(
          requestData: MyRequest()
            ..page = 1
            ..perPage = 10,
        ),
      );
```

For more general examples, Checkout library source files of how `posts` endpoint is implemented.

- [Post Interface](https://github.com/ArunPrakashG/wordpress_client/blob/feature/request-classes/lib/src/interface/posts.dart)
- [List Post](https://github.com/ArunPrakashG/wordpress_client/blob/feature/request-classes/lib/src/requests/list/list_post.dart)
- [Post Response](https://github.com/ArunPrakashG/wordpress_client/blob/feature/request-classes/lib/src/responses/post_response.dart)