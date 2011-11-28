## Examples 

### Create index with type and name

```C#
var typeMapping = new TypeMapping("mytype");
var type = new TypeMappingProperty
{
	Type = "string",
	Index = "not_analyzed",
	Boost = 2.0
	// Many more options available
};
typeMapping.Properties = new Dictionary<string, TypeMappingProperty>();
typeMapping.Properties.Add("name", type);

var settings = new IndexSettings();
settings.Mappings.Add(typeMapping);
settings.NumberOfReplicas = 1;
settings.NumberOfShards = 5;
settings.Analysis.Analyzer.Add("snowball", new SnowballAnalyzerSettings { Language = "English" });

var indexName = Guid.NewGuid().ToString();
var response = client.CreateIndex(indexName, settings);
```

### Create Index with type and field settings

Creates a multimap field "name" 
```C#
var client = this.ConnectedClient;
var typeMapping = new TypeMapping(Guid.NewGuid().ToString("n"));
var property = new TypeMappingProperty
{
	Type = "multi_field"
};

var primaryField = new TypeMappingProperty
{
	Type = "string", 
	Index = "not_analyzed"
};
var analyzedField = new TypeMappingProperty
{
	Type = "string", 
	Index = "analyzed"
};

property.Fields = new Dictionary<string, TypeMappingProperty>();
property.Fields.Add("name", primaryField);
property.Fields.Add("name_analyzed", analyzedField);

typeMapping.Properties.Add("name", property);
var settings = new IndexSettings();
settings.Mappings.Add(typeMapping);
settings.NumberOfReplicas = 1;
settings.NumberOfShards = 5;
settings.Analysis.Analyzer.Add("snowball", new SnowballAnalyzerSettings { Language = "English" });

var indexName = Guid.NewGuid().ToString();
var response = client.CreateIndex(indexName, settings);
```