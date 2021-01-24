# Hebcal-API Usage

- [Declare in pom](#declare-in-pom)
- [Require named module](#require-named-module)
- [Load service provider](#load-service-provider)
- [Build request](#build-request)
- [Retrieve response asynchronously](#retrieve-response-asynchronously)

## Declare in pom

```xml
<dependency>
  <groupId>info.tomfi.hebcal</groupId>
  <artifactId>hebcal-api</artifactId>
  <version>VERSION</version>
</dependency>
```

## Require named module

```java
require info.tomfi.hebcal.shabbat;
```

## Load service provider

```java
var shabbatApi = ServiceLoader.load(ShabbatAPI.class).findFirst().get();
```

## Build request

```java
var request = Request.builder().forGeoId(281184).build();
```

## Retrieve response asynchronously

```java
var completableFuture = shabbatApi.sendAsync(request);
```
