## Examples

### Refresh all
```C#
var r = this.ConnectedClient.Refresh();
```

### Index / Indeces
```C#
var r = this.ConnectedClient.Refresh("index");
r = this.ConnectedClient.Refresh(new [] {"index4", "index2" });
```


### Typed
```C#
var r = this.ConnectedClient.Refresh<ElasticSearchProject>();
```