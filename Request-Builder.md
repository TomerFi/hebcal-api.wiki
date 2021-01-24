# Request Builder

- [Request builder](#request-builder)
  - [Default query params](#default-query-params)
  - [Adjustable optional query params](#adjustable-optional-query-params)
  - [Adjustable mandatory query params](#adjustable-mandatory-query-params)

## Default query params

```java
queryParams = new HashMap<>();
queryParams.put(ParamKeys.OUTPUT_FORMAT.key(), OutputTypes.JSON.type());
queryParams.put(ParamKeys.INCLUDE_TURAH_HAFTARAH.key(), FlagStates.OFF.state());
queryParams.put(ParamKeys.ASHKENAZIS_TRANSLITERATIONS.key(), FlagStates.OFF.state());
queryParams.put(ParamKeys.GEO_TYPE.key(), GeoTypes.GEO_NAME.type());
queryParams.put(ParamKeys.HAVDALAH.key(), DEFAULT_HAVDALAH); // default is 50
queryParams.put(ParamKeys.CANDLE_LIGHTING.key(), DEFAULT_CANDLE_LIGHTING); // default is 18
```

## Adjustable optional query params

### Havdalah

```java
public Builder withMinutesAfterSundown(final int minutes) {
  ...
  }
```

### Candle lighting

```java
public Builder withMinutesBeforeSunset(final int minutes) {
  ...
  }
```

### Requested date

```java
public Builder withDate(final LocalDate dateTime) {
  ...
  }
```

## Adjustable mandatory query params

### Geoid

```java
public Builder forGeoId(final int geoId) {
  ...
  }
```
