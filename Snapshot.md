## Examples

### All
```C#
var r = this.ConnectedClient.Snapshot();
```

### Snapshot Index 
```C#
var r = this.ConnectedClient.Snapshot("index");
```

### Typed
```C#
var r = this.ConnectedClient.Snapshot<ElasticSearchProject>();
```