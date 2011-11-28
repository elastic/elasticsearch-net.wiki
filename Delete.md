For tests see: https://github.com/Mpdreamz/NEST/blob/master/src/ElasticSearch.Tests/DeleteTests.cs

All methods have *Async variants.

# Delete

```C#
var foundDocument = this.ConnectedClient.Get<ElasticSearchProject>(newDocument.Id);
this.ConnectedClient.Delete(foundDocument , new DeleteParameters { Refresh = true });
```

Delete() infers the id from the object and deletes it in Elasticsearch. The DeleteParameters parameter is optional and allows you to wait for the delete to be indexed. 


# DeleteById

```C#
this.ConnectedClient.DeleteById<ElasticSearchProject>(newDocument.Id, new DeleteParameters { Refresh = true });
```



