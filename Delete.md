# Deleting
for tests see: https://github.com/Mpdreamz/NEST/blob/master/src/ElasticSearch.Tests/DeleteTests.cs

## Documents
Deleting documents in NEST can be done several ways.
### By Id

            this.ConnectedClient.DeleteById<ElasticSearchProject>(searchProject.Id);
            this.ConnectedClient.DeleteByIdAsync<ElasticSearchProject>(searchProject.Id, c => /* called later */);

### By object (T)

            this.ConnectedClient.Delete(searchProject);
            this.ConnectedClient.DeleteAsync(searchProject, c => /* called later */);

### By IEnumerable<>

            this.ConnectedClient.Delete(searchProjects);
            this.ConnectedClient.DeleteAsync(searchProjects, c => /* called later */);

### By Query

            var query = @" { ""query"" : {
	                            ""match_all"" : { }
			} }";
            this.ConnectedClient.DeleteByQuery<ElasticSearchProject>(query);
            this.ConnectedClient.DeleteByQueryAsync<ElasticSearchProject>(query, c => /* called later */);

Elasticsearch allows you to delete over multiple types and indexes, so does NEST.

            this.ConnectedClient.DeleteByQueryOverIndices<ElasticSearchProject>(query, new[] { "index1", "index2" });
            this.ConnectedClient.DeleteByQueryOverIndices<ElasticSearchProject>(query, new[] { "index1", "index2" }
                        new[] { "type1", "type" });

As always `*Async` variants are available too.

You can also delete by query over all the indexes and types:

            this.ConnectedClient.DeleteByQueryOverAll<ElasticSearchProject>(query);

**NOTE**

Similar to [[Indexing]] all of these have many overloads allowing you to specify `index`, `typename`, `id`, `DeleteParameters`, `BulkParameters`, `SimpleBulkParameters` to gain fine grained control of your delete operation.

The DeleteByQuery variants can be passed a `DeleteByQueryParameters`

## Indices
Deleting complete indeces can be done using the `DeleteMapping` call.

            client.DeleteMapping<ElasticSearchProject>();

overloads allowing to directly specify the `index` and `typename` exist.
