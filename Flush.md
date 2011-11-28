##Examples

### Flush all
```C#
var r = this.ConnectedClient.Flush();
```

### Flush index
```C#
var r = this.ConnectedClient.Flush("index");
```

### Flush several indices
```C#
var r = this.ConnectedClient.Flush(new[] { "index", "index2" });
```

### Flush by type and wait for the refresh
``` C#
var r = this.ConnectedClient.Flush<ElasticSearchProject>(true);
```