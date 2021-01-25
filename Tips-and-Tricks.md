# Tips and Tricks

## Override the target REST API (useful for integration tests)

Instead of:

```java
// uses the default https://www.hebcal.com/shabbat/ endpoint
var shabbatApi = ServiceLoader.load(ShabbatAPI.class).findFirst().get();
```

You can do:

```java
// uses the custom http://fake.url.com:1234/blabla/ endpoint
var apiType = ServiceLoader.load(ShabbatAPI.class).stream().findFirst().get().type();
var shabbatApi = type.getDeclaredConstructor(String.class).newInstance("http://fake.url.com:1234/blabla/");
```