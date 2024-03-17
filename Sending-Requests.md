## 📩 Sending API Requests

Interact with the WordPress REST API by sending requests. For example, to fetch the latest 20 posts in ascending order:

```dart
final request = ListPostRequest(
  page: 1,
  perPage: 20,
  order: Order.asc,
);

final wpResponse = await client.posts.list(request);

// Handle response
final result = wpResponse.map(
    onSuccess: (response) {
      print(response.message);
      return response.data;
    },
    onFailure: (response) {
      print(response.error.toString());
      return <Post>[];
    },
);
```

### 🔍 `WordpressResponse` Insights

Utilize the `WordpressResponse` class to access metadata related to the response, such as request duration and status codes. Differentiate between success and failure responses to handle data appropriately.

### 🚀 Raw Requests

Send raw requests to handle responses outside of traditional model classes. This enables integration with database solutions for caching or storing responses.

```dart
final WordpressRawResponse response = await client.posts.listRaw(
    ListPostRequest(
      perPage: 5,
      order: Order.asc,
    ),
);
```

That's it! You're now equipped to seamlessly integrate WordPress functionalities into your Dart project using `wordpress_client`. Happy coding!