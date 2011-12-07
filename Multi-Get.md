# Multi Get

Get multiple documents in a single request.

### By Id
```C#
var ids = new [] { hit1.Id, hit2.Id };

var foundDocuments = this.ConnectedClient.Get<ElasticSearchProject>(ids);
```

index and type are infered but overloads exists for full control
```C#
var foundDocuments = this.ConnectedClient.Get<ElasticSearchProject>("myalternateindex", "elasticprojs", ids);
```
