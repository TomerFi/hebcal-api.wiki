# Enum Classes

Enum classes used to categorize the request parameters and response objects.

- [FlagStates](#flagstates)
- [GeoTypes](#geotypes)
- [OutputTypes](#outputtypes)
- [ParamKeys](#paramkeys)
- [ItemCategories](#itemcategories)

## FlagStates

```java
public enum FlagStates {
  OFF("off"),
  ON("on");
  ...
}
```

## GeoTypes

```java
public enum GeoTypes {
  CITY("city"),
  GEO_NAME("geoname"),
  POSITIONAL("pos"),
  ZIP("zip");
  ...
}
```

## OutputTypes

```java
public enum OutputTypes {
  JSON("json"),
  RSS("r");
  ...
}
```

## ParamKeys

```java
public enum ParamKeys {
  ASHKENAZIS_TRANSLITERATIONS("a"),
  CANDLE_LIGHTING("b"),
  CITY("city"), // used with GeoTypes.CITY
  GEO_ID("geonameid"), // used with GeoTypes.GEO_NAME
  GEO_TYPE("geo"),
  GREGORIAN_DAY("gd"),
  GREGORIAN_MONTH("gm"),
  GREGORIAN_YEAR("gy"),
  HAVDALAH("m"),
  INCLUDE_TURAH_HAFTARAH("leyning"),
  LATITUDE("latitude"), // used with GeoTypes.POSITIONAL
  LONGITUDE("longitude"), // used with GeoTypes.POSITIONAL
  OUTPUT_FORMAT("cfg"),
  TZID("tzid"), // used with GeoTypes.POSITIONAL
  ZIP("zip"); // used with GeoTypes.ZIP
  ...
}
```

## ItemCategories

```java
public enum ItemCategories {
  CANDLES("candles"),
  HAVDALAH("havdalah"),
  HOLIDAY("holiday"),
  PARASHAT("parashat");
  ...
}
```
