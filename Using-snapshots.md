To use Instabug SNAPSHOT:

1. Add this to your `build.gradle` inside your `app` module
    ```groovy
    repositories {
        maven {
            url "https://oss.sonatype.org/content/repositories/snapshots"
        }
    }
    ```

1. Use the SNAPSHOT version
    ```groovy
    dependencies {
        implementation 'com.instabug.library:instabugsupport:1.7.2-SNAPSHOT'
    }
    ```


Development SNAPSHOTs are available in [Sonatype's `snapshots` repository][snap].

[snap]: https://oss.sonatype.org/content/repositories/snapshots/
