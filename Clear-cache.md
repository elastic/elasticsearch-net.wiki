## Examples

### ClearAll
```C#
var r = this.ConnectedClient.ClearCache();
```

### Typed with advanced options
```C#
var r = this.ConnectedClient.ClearCache<ElasticSearchProject>(ClearCacheOptions.Filter | ClearCacheOptions.Bloom);
```