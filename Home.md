## In-Depth Documentation

This wiki is the home for all documentation.

Use the sidebar on the right :point_right: to navigate to various documentation topics for more specific information.

## Getting Started

It's as easy as "Get ready, Get set, Go".

1. <b>Adding Instabug to your dependencies</b> (Getting ready)

    Grab it via Gradle:
    ```groovy
    compile 'com.instabug.library:instabugsupport:1.7.1'
    ```
    or via Maven: (if you're that kind of person :bowtie:)
    ```xml
    <dependency>
      <groupId>com.instabug.library</groupId>
      <artifactId>instabugsupport</artifactId>
      <version>1.7.1</version>
    </dependency>
    ```

1. <b>Initialising Instabug</b> (Getting set)

    In your `Application` class add the following:
    ```
            @Override
            public void onCreate() {
                super.onCreate();
                // ...
                Instabug
                        .initialize(this, "<yourAppToken>")
                        .setInvocationEvent(Instabug.IBGInvocationEvent.IBGInvocationEventShake);
                // ...
            }
    ```

1. <b>Go!</b>

[sdk]: https://instabug.com/sdk-integration#android