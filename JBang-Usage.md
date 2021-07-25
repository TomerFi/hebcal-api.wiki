# Hebcal-API JBang Usage

> Download and install [JBang](jbang.dev).

## Shabbat times CLI script

```shell
jbang shabbat_times@tomerfi -h
```

Prints:

```text
Usage: shabbat_times [-hVx] [-d=<date>] -g=<geoid>
Retrieve the shabbat times for a geoid.
  -d, --date=<date>     Date (e.g. '2018-01-01')
  -g, --geoid=<geoid>   Geoid (e.g. '281184')
  -h, --help            Show this help message and exit.
  -V, --version         Print version information and exit.
  -x, --raw             Raw output

```

### Example usage

```shell
jbang shabbat_times@tomerfi -g 281184 -d 2021-01-01
```