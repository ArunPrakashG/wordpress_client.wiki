This page is dedicated to API Changes which might happen during the development process. If there is a breaking change in an update, you can check this page to get to know what changed where.

- ## v8.0.0 (~v7.0.0)
  - [BREAKING] Upgraded minimum dart version to >= 3.0.0
  - [BREAKING] Upgraded outdated dependencies.
  - [BREAKING] Removed all deprecated methods and classes.
  - [BREAKING] The library API has been reworked and improved. Please check the wiki for setting up and usage to know about the changed API.
  - [BREAKING] Usual amount of code refactors and fixes.

- ## v5.1.0 (~v5.0.4)
  - Authorization API has been slightly changed on 5.1.0 from previous 5.0.4 build.
The new system allows to define custom authorization mechanisms with much ease.
Checkout [Supported Authorization Methods](https://github.com/ArunPrakashG/wordpress_client/wiki/Authorization#supported-authorization-systems) section for the changed API usage.

- ## v5.1.0 (~v5.2.1)
  - Interface API (the way you get posts/users etc) has been changed a lot internally in 5.2.1 (latest) build from previous 5.1.0 build.
The new system provides a standard structure for defining custom endpoint requests at the same time keeping request building fluidity.
Checkout [Custom Requests](https://github.com/ArunPrakashG/wordpress_client/wiki/Custom-Requests) section for changed API usage.