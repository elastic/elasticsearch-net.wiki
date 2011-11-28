## Examples

### Remap Type from attributes
```C#
this.ConnectedClient.Map<ElasticSearchProject>()
```

or 

```C#
this.ConnectedClient.Map<ElasticSearchProject>("alternateindex","alternatetypename")
```

### Get mapping, add a field and update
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
