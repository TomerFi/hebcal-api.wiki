# Response Objects

- [Response](#response)
- [ResponseItem](#responseitem)
- [ResponseLocation](#responselocation)

## Response

```java
public abstract String date();

public abstract Optional<List<ResponseItem>> items();

public abstract Optional<String> link();

public abstract ResponseLocation location();

public abstract String title();
```

## ResponseItem

```java
public abstract Optional<String> hebrew();

public abstract String date();

public abstract String title();

public abstract String category();

public abstract Optional<String> titleOrig();

public abstract Optional<String> link();

public abstract Optional<String> memo();

public abstract Optional<String> subcat();

public abstract Optional<Boolean> yomtov();
```

## ResponseLocation

```java
public abstract Optional<String> admin1();

public abstract Optional<String> asciiname();

public abstract String city();

public abstract String country();

public abstract String geo();

public abstract int geonameid();

public abstract Double latitude();

public abstract Double longitude();

public abstract Optional<String> cc();

public abstract String title();

public abstract Optional<String> tzid();
```
