## Examples

### Open and close and index by name
```C#
var r = this.ConnectedClient.CloseIndex(Test.Default.DefaultIndex);
r = this.ConnectedClient.OpenIndex(Test.Default.DefaultIndex);
```

### Open and close and index by name
```C#
var r = this.ConnectedClient.CloseIndex<ElasticSearchProject>();
r = this.ConnectedClient.OpenIndex<ElasticSearchProject>();
```
