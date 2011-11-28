## Examples

### Get mapping and update and add a field 
```C#
var fieldName = Guid.NewGuid().ToString();
var mapping = this.ConnectedClient.GetMapping<ElasticSearchProject>();
var property = new TypeMappingProperty
{
	Type = "string",
	Index = "not_analyzed"
};
mapping.Properties.Add(fieldName, property);

var response = this.ConnectedClient.Map(mapping);

Assert.IsTrue(response.Success);
mapping = this.ConnectedClient.GetMapping<ElasticSearchProject>();
Assert.IsNotNull(mapping.Properties.ContainsKey(fieldName));
```

