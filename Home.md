## In-Depth Documentation

This wiki is the home for all documentation.

Use the sidebar on the right :point_right: to navigate to various documentation topics for more specific information.

## Getting Started

It's as easy as "Get ready, Get set, Go".

1. <b>Adding Instabug to your dependencies</b> (Getting ready)

    Grab it via Gradle:
    ```groovy
    implementation 'com.instabug.library:instabug:9.0.5'
    ```
1. <b>Initialising Instabug</b> (Getting set)

    In your `Application` class add the following:
    ```java
                @Override
                public void onCreate() {
                    super.onCreate();
                    // ...
                    new Instabug.Builder(this, "<YOUR_APP_TOKEN>")
                            .setInvocationEvents(InstabugInvocationEvent.FLOATING_BUTTON, InstabugInvocationEvent.SHAKE,
                                 InstabugInvocationEvent.SCREENSHOT, InstabugInvocationEvent.TWO_FINGER_SWIPE_LEFT)
                            .build();
                    // ...
                }
1. <b>Go!</b> 🚀 

[sdk]: https://docs.instabug.com/docs/android-integration
test bb00x