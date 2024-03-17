Engaging with WordPress often necessitates the need for proper authorization, especially for tasks such as content creation, updates, and deletions. In specific scenarios, to extract enhanced details from the API, you might need to set the context of list requests to 'edit'. This, too, demands authorization, with the default being the `view` context.

The **wordpress_client** offers a blend of simplicity and power in its authorization framework, simultaneously providing developers the leeway to craft their distinct custom authorization methods by extending the foundational class.

## 🎖 Built-in Authorization Methods

Within its architecture, **wordpress_client** is pre-configured with three pivotal authorization techniques:

- `AppPasswordAuth`: 📖 [App Password Auth](https://developer.wordpress.org/rest-api/reference/application-passwords/#retrieve-a-application-password) by The WordPress Team
  
- `BasicJwtAuth`: 🛠 [Basic JWT Authentication](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/) by Enrique Chavez (Note: No longer under active development)
  
- `UsefulJwtAuth`: 🌟 [Useful JWT Authentication](https://github.com/usefulteam/jwt-auth) by Useful Team (Highly Recommended!)

For each of these methods, a dedicated class with the same nomenclature exists. Incorporating them is straightforward — you can either pass the respective class with every API request or designate it as the default during the client's instantiation.

## 🎨 Craft Your Custom Authorization

Aspiring to concoct a unique authorization style? Extending the foundational base is a cinch. For a tangible illustration, explore [UsefulJwtAuth](https://github.com/ArunPrakashG/wordpress_client/blob/master/lib/src/authorization/methods/useful_jwt.dart) and its nuanced implementation of JWT Authentication.

🔍 **Steps for Custom Authorization Implementation:**

1. Craft your `CustomAuth` class by inheriting from the `IAuthorization` interface and weave in the necessary functions and properties:

```dart
import 'package:wordpress_client/wordpress_client.dart';

final class CustomAuth extends IAuthorization {
  CustomAuth({
    required super.userName,
    required super.password,
    super.events,
  });

  @override
  bool get isValidAuth => throw UnimplementedError();

  @override
  String get scheme => throw UnimplementedError();

  @override
  Future<bool> authorize() {
    throw UnimplementedError();
  }

  @override
  Future<String?> generateAuthUrl() {
    throw UnimplementedError();
  }

  @override
  Future<bool> isAuthenticated() {
    throw UnimplementedError();
  }

  @override
  Future<bool> validate() {
    throw UnimplementedError();
  }

  @override
  void clientFactoryProvider(Dio client) {
    throw UnimplementedError();
  }
}
```

2. For deploying this tailor-made authorization for regular requests, just forward the `CustomAuth` object as an argument to the pertinent request instance:

```dart
// It's prudent to keep this instance within a Provider or a similar pattern. This ensures we aren't fabricating a new instance for every solitary request.
// The authorization state is ensconced within these instances, and repeatedly generating them would obliterate the state.
final auth = UsefulJwtAuth(
    userName: 'username',
    password: 'password',
);

final response = await client.media.list(
    ListMediaRequest(
      authorization: auth,
    ),
);
```

3. To consistently apply this authorization for all commands from a singular `WordpressClient` instance, anoint it as the default during the client's creation:

```dart
// Existing WordpressClient instances don't demand reincarnation solely for the sake of authorization setting. Just employ the `reconfigureClient(...)` method.
client.reconfigureClient((builder) => builder
      .withDefaultAuthorization(auth)
      .build());

// Alternatively, while breathing life into a new WordpressClient instance, you can readily provide default authorization via the constructor's builder parameter.
final client = WordpressClient(
    baseUrl: baseUrl,
    bootstrapper: (bootstrapper) => bootstrapper
        .withDebugMode(false)
        .withDefaultAuthorization(auth)
        .build(),
  );
```

📌 **Points to Reflect:**
  
- When a class originates from `IAuthorization`, a ready-to-use Dio network client, equipped with the Base URL, is proffered through the ```clientFactoryProvider(...)``` function. It's imperative to seize this client within a localized variable for subsequent internal requests.
  
- 🌐 We're fervently working towards refining this mechanism in upcoming releases.