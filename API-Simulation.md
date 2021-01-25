# API Simulation

Our subject under test is Jerusalem, Israel (281184) on 01/01/2021.

Retrieving the same information using HebCal's REST API and this library's Java API.

- [REST API](#rest-api)
  - [Http Request](#http-request)
  - [Http Response](#http-response)
- [Java API Equivalent](#java-api-equivalent)
  - [Fluent DSL request](#fluent-dsl-request)
  - [Deserialized response POJOs](#deserialized-response-pojos)

## REST API

### Http Request

```text
https://www.hebcal.com/shabbat/?geo=geoname&a=off&b=18&gy=2021&leyning=off&cfg=json&geonameid=281184&gm=01&m=50&gd=01
```

### Http Response

```json
{
    "title": "Hebcal Jerusalem January 2021",
    "date": "2021-01-24T23:40:26.947Z",
    "location": {
        "title": "Jerusalem, Israel",
        "city": "Jerusalem",
        "tzid": "Asia/Jerusalem",
        "latitude": 31.76904,
        "longitude": 35.21633,
        "cc": "IL",
        "country": "Israel",
        "admin1": "Jerusalem",
        "geo": "geoname",
        "geonameid": 281184
    },
    "items": [
        {
            "title": "Candle lighting: 16:05",
            "date": "2021-01-01T16:05:00+02:00",
            "category": "candles",
            "title_orig": "Candle lighting",
            "hebrew": "הדלקת נרות"
        },
        {
            "title": "Parashat Vayechi",
            "date": "2021-01-02",
            "category": "parashat",
            "hebrew": "פרשת ויחי",
            "link": "https://www.hebcal.com/sedrot/vayechi-20210102?i=on&utm_source=js&utm_medium=api"
        },
        {
            "title": "Havdalah (50 min): 17:36",
            "date": "2021-01-02T17:36:00+02:00",
            "category": "havdalah",
            "title_orig": "Havdalah",
            "hebrew": "הבדלה (50 דקות)"
        }
    ]
}
```

## Java API Equivalent

### Fluent DSL request

```java
Request.builder().forGeoId(281184).withDate(LocalDate.of(2021, 1, 1)).build();
```

### Deserialized response POJOs

```java
assertThat(response) // Response.class
    .titleIs("Hebcal Jerusalem January 2021")
    .dateIs("2021-01-24T23:40:26.947Z");

assertThat(response.location()) // ResponseLocation.class
    .admin1Is("Jerusalem")
    .titleIs("Jerusalem, Israel")
    .tzidIs("Asia/Jerusalem")
    .cityIs("Jerusalem")
    .countryIs("Israel")
    .geoIs("geoname")
    .ccIs("IL")
    .latitudeIs(31.76904)
    .longitudeIs(35.21633)
    .geonameidIs(281184);

var items = response.items().get();

assertThat(items.get(0)) // ResponseItem.class
    .titleIs("Candle lighting: 16:05")
    .categoryIs("candles")
    .dateIs("2021-01-01T16:05:00+02:00")
    .titleOrigIs("Candle lighting");

assertThat(items.get(1)) // ResponseItem.class
    .titleIs("Parashat Vayechi")
    .categoryIs("parashat")
    .dateIs("2021-01-02")
    .linkIs("https://www.hebcal.com/sedrot/vayechi-20210102?i=on&utm_source=js&utm_medium=api");

assertThat(items.get(2)) // ResponseItem.class
    .titleIs("Havdalah (50 min): 17:36")
    .categoryIs("havdalah")
    .dateIs("2021-01-02T17:36:00+02:00")
    .titleOrigIs("Havdalah");
```
