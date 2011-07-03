# Deleting
## Documents
Deleting documents in NEST can be done several ways.
### By Id

            this.ConnectedClient.DeleteById<ElasticSearchProject>(searchProject.Id);

### By object (T)

            this.ConnectedClient.Delete(searchProject);

### By IEnumerable<>

            this.ConnectedClient.Delete(searchProjects);

Similar to [[Indexing]] all of these have many overloads allowing you to specify `index`, `typename`, `id`, `DeleteParameters`, `BulkParameters`, `SimpleBulkParameters` to gain fine grained control of your delete operation.

## Index
Deleting complete indexes can be done using the `DeleteMapping` call.

            client.DeleteMapping<ElasticSearchProject>();

overloads allowing to directly specify the `index` and `typename` exist.
