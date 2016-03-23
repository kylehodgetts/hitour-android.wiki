# Third-party libraries

### Zxing & Zxing Android Embedded

We have used Zxing and Zxing Android Embedded libraries to implement the QR code scanner embedded in a custom activity.

### Retrofit & OkHttp

A type-safe HTTP client for Android and Java that allowed us to simplify the process of data fetching from the web API and the creation of an interface to access fetched data.

### Gson & Converter Gson

A Java serialization library that can convert Java Objects into JSON and back. It was used to convert a JSON string to an equivalent Java object.

### CircleImageView

The library that creates circular ImageViews. In the hiTour app a circular image is displayed in the header of a side bar.

### Android Support Library

*The Android Support Library package is a set of code libraries that provide backward-compatible versions of Android framework APIs as well as features that are only available through the library APIs. Each Support Library is backward-compatible to a specific Android API level. This design means that your applications can use the libraries' features and still be compatible with devices running Android 1.6 (API level 4) and up.*

Used to provide the Material Design UI components.

### ExoMedia

A Utility class that wraps the ExoPlayer in to a standardized View and API much like the built in Android VideoView and MediaPlayer that was used to improve the video playback.

### JUnit

JUnit is a simple framework to write repeatable tests. It is an instance of the xUnit architecture for unit testing frameworks.

### CircleCi
[CircleCi](https://circleci.com/) is a continuous integration platform which was put in place to prevent code being merged into production when tests are currently failing on the branch. Configured through a `circle.yml` file, which specifies the course of action CircleCi should take upon tests passing, we were able to seamlessly perform all migrations and updates automatically along with pushing the new feature into master.