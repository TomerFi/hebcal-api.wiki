# Tips and Tricks

## Override the target REST API (useful for integration tests)

Instead of:

```java
var shabbatApi = ServiceLoader.load(ShabbatAPI.class).findFirst().get();
```

You can do:

```java
var apiType = ServiceLoader.load(ShabbatAPI.class).stream().findFirst().get().type();
var shabbatApi = type.getDeclaredConstructor(String.class).newInstance("fake.url.com:1234/blabla");
```