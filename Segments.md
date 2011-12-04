## Examples

### All indices segments information
```C#
var r = this.ConnectedClient.Segments();
r.Indices[this.Settings.DefaultIndex].Shards["0"].Segments["_l"].SizeInBytes;
##