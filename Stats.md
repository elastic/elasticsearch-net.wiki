## Example

### Global Stats
```C#
var r = this.ConnectedClient.Stats();
var deletedOnPrimaries = r.Stats.Primaries.Documents.Deleted;
var deletedOnIndexPrimaries = r.Stats.Indices["nest_test_data"].Primaries.Documents.Count;
```

### Index Stats
```C#
var r = this.ConnectedClient.Stats("nest_test_data");
var deletedOnIndexPrimaries = r.Stats.Primaries.Documents.Deleted;
```

### Stats params
```C#
var r = this.ConnectedClient.Stats(new StatsParams()
{
	InfoOn = StatsInfo.All,
	Refresh = true,
	Types = new List<string>{ "elasticsearchprojects" }

});
var x = r.Stats.Primaries.Indexing.Types["elasticsearchprojects"].Current;
```