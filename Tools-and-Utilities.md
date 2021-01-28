# Tools and Utilities

## Comparators

Comparator function used for sorting.

### byItemDate

Natural ordering by ResponseItem date field.

```java
public static Comparator<? super ResponseItem> byItemDate() {
    ...
  }
```

## Item Extractors

Helper methods used for extracting ResponeItem object from a Response object.

### extractAndSort

Extract items by a given category from a given list and sort by a given comparator (hint: `byItemDate`).

```java
public static List<ResponseItem> extractAndSort(
      final List<ResponseItem> items,
      final Comparator<? super ResponseItem> sorter,
      final ItemCategory... categories) {
    ...
  }
```

### extractByDate

Extract an item from a given list matching a given date and category.

```java
public static Optional<ResponseItem> extractByDate(
      final List<ResponseItem> items, final LocalDate shabbatDate, final ItemCategory category) {
    ...
  }
```