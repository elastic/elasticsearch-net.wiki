# Get
gets a single document from Elasticsearch
for tests see: https://github.com/Mpdreamz/NEST/blob/master/src/ElasticSearch.Tests/DeleteTests.cs

### By Id
```C#
var foundDocument = this.ConnectedClient.Get<ElasticSearchProject>(hit.Id);
```

index and type are infered but overloads exists for full control
```C#
var foundDocument = this.ConnectedClient.Get<ElasticSearchProject>("myalternateindex", "elasticprojs", hit.Id);
```



