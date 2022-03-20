You can use this library just like any other Dart package.

- Add `wordpress_client` as a dependency on `pubspec.yaml` file on your project root. At the time of this writing, the latest package version is 5.1.0. Do check [Package Page](https://pub.dev/packages/wordpress_client) to get latest version.

```dart
dependencies:
  wordpress_client: {latest}
```

- Import the library to your project class in which you want to use the library.
  Also, it is to note that imports are split between multiple files, this helps to keep Dart auto-completion less cluttered. i.e., All request classes are seperated into another file, same goes for responses. You can utilize Intellisense to import them easily.

```dart
import 'package:wordpress_client/wordpress_client.dart';
```

- Initializing the client can be done in two ways. It is recommended to initialize `WordpressClient` once and assign the instance to a variable for later use. State of the properties are stored only in that particular instance of the client.

  - Simple method, Initialize with default values.
  - Advanced method (with Bootstrapper to configure various settings like User Agent, Authorization etc)

### Simple method

```dart
WordpressClient client = new WordpressClient('https://www.replaceme.com/', 'wp-json/wp/v2');
```

### Advanced method
```dart
WordpressClient client = WordpressClient.initialize(
    'https://www.example.com/',
    'wp-json/wp/v2',
    bootstrapper: (bootstrapper) => bootstrapper
        .withStatisticDelegate((baseUrl, endpoint, requestCount) {
          print('$baseUrl $endpoint $requestCount');
        })
        .withDebugMode(true)
        .withDefaultAuthorization(
          CustomAuth(
            'username',
            'password',
          ),
        )
        .withCookies(true)
        .build(),
  );
```

- Now you are ready to send requests to Wordpress REST API. For example, to send request to get the latest 20 posts from your Wordpress site in Ascending order, you can use the following code.:

```dart
WordpressResponse<List<Post>?> postsResponse = await client.posts.list(
    WordpressRequest(
      requestData: ListPostRequest()
        ..page = 1
        ..perPage = 20
        ..order = Order.asc,
    ),
  );
```

`WordpressResponse` is a class which wraps around the actual result object. It also provides access to statistical data related to the response such as the time taken for the request to complete, status codes, Total number of pages etc.

You can access the response object by calling `postsResponse.data`. It will be null if the request failed or if the library failed to parse the response.

### Structure of `WordpressResponse`

```dart
  T data; // the actual response object
  int responseCode; // the response code
  Map<String, dynamic> responseHeaders; // the headers returned from the server
  Duration? duration; // time taken for the request to complete as [Duration]. Will be null if request never reached the server.
  String? message; // any messages regarding the request (errors/info, etc)
```

More than this, there are 3 getters on `WordpressResponse`. 
```dart
int totalPagesCount;
int totalPostsCount;
bool isSuccess;
```