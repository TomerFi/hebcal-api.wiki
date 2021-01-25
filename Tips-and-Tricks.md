# Tips and Tricks

## Override the target REST API (useful for integration testing)

As documented, this library adheres to the Java service technique,<br>
The service loader API uses the default empty constructor to instantiate the service provider.<br>
You can use the reflection API to access a non-default constructor taking a String as the custom endpoint.

Instead of:

```java
// uses the default https://www.hebcal.com/shabbat/ endpoint
var shabbatApi = ServiceLoader.load(ShabbatAPI.class).findFirst().get();
```

You can do:

```java
// uses the custom http://fake.url.com:1234/blabla/ endpoint
var apiType = ServiceLoader.load(ShabbatAPI.class).stream().findFirst().get().type();
var shabbatApi = apiType.getDeclaredConstructor(String.class).newInstance("http://fake.url.com:1234/blabla/");
```