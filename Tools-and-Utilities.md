# Tools and Utilities

## Comparators

Comparator functions used for sorting, located in [Comparators](https://github.com/TomerFi/hebcal-api/blob/master/src/main/java/info/tomfi/hebcal/shabbat/tools/Comparators.java).

### byItemDate

Natural ordering by ResponseItem date field.

```java
public static Comparator<? super ResponseItem> byItemDate() {
    ...
  }
```

## Helpers

Helper methods to aid working with responses.

### matchAndSort

Sort using the given comparator (hint: `byItemDate`),
all the response items in the given response matching the given categories.

```java
public static List<ResponseItem> matchAndSort(
      final Response response,
      final Comparator<? super ResponseItem> comparator,
      final ItemCategory... categories) {
    ...
  }
```

### getFirstByDate

Get the first occurrence of an item matching the given category local date.

```java
public static Optional<ResponseItem> getFirstByDate(
      final Response response, final LocalDate localDate, final ItemCategory category {
    ...
  }

public static Optional<ResponseItem> getFirstByDate(
      final List<ResponseItem> items, final LocalDate localDate, final ItemCategory category) {
    ...
  }
```

### getFirstItemOf

Get the first occurrence of an item from a given response matching the given category.

```java
public static Optional<ResponseItem> getFirstItemOf(
    final Response response, final ItemCategory category) {
  ...
}
```

### getCandlesItem

Get the first occurrence of the Candles item from a given response.

```java
public static Optional<ResponseItem> getCandlesItem(final Response response) {
  ...
}
```

### getHavdalaItem

Get the first occurrence of the Havdalah item from a given response.

```java
public static Optional<ResponseItem> getHavdalaItem(final Response response) {
  ...
}
```

### getShabbatStart

Get the Shabbat start time from a given response.

```java
public static OffsetDateTime getShabbatStart(final Response response) {
  ...
}
```


### getShabbatEnd

Get the Shabbat end time from a given response.

```java
public static OffsetDateTime getShabbatEnd(final Response response) {
  ...
}
```