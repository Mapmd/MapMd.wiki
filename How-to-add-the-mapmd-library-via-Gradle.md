# MapMd androd SDK (the map engine)

If you use [Gradle](http://www.gradle.org) you have to add the following dependency to your `build.gradle` file:

```groovy
dependencies {
    implementation 'com.github.Mapmd:MapMd:(INSERT_VERSION_HERE)'
}
```
>**Gradle dependency**
```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}