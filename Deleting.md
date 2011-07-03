# Deleting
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

Similar to [[Indexing]] all of these have many overloads allowing you to specify `index`, `typename`, `id`, `DeleteParameters`, `BulkParameters`, `SimpleBulkParameters` to gain fine grained control of your delete operation.

## Indices
Deleting complete indeces can be done using the `DeleteMapping` call.

            client.DeleteMapping<ElasticSearchProject>();

overloads allowing to directly specify the `index` and `typename` exist.
