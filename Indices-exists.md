## Examples

### Unknown index 
```C#
var r = this.ConnectedClient.IndexExists("yadadadadadaadada");
Assert.False(r.Exists);
//404 is a valid response in this case
Assert.True(r.IsValid);
```
### Known index 
```C#
var r = this.ConnectedClient.IndexExists("nest_test_data");
Assert.True(r.Exists);
```