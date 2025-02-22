## `timestamp` field filtering

See [#276](https://github.com/netcreateorg/netcreate-itest/issues/276)

Since we do not have a specialized UI for setting time and date (e.g. you can't select a particular day or year or time), we rely on the Historical Date functionality to provide a UI for specifying a filter string.  e.g. you can search by using:
```
> 2024 ad
> 2024 ad 4pm
> jan 1
> 12pm
> jan 1 2025
```