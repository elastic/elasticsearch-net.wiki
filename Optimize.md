## Examples

### Optimize all
```C#
var r = this.ConnectedClient.Optimize();
```

### Optimize several indices with parameters
var r = this.ConnectedClient.Optimize(new[] { "index", "index2" }, new OptimizeParams {MaximumSegments=2});

More overloads exists and all OptimizeParams are mapped.