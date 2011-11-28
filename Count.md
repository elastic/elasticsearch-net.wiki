For tests see: https://github.com/Mpdreamz/NEST/blob/master/src/ElasticSearch.Tests/Search/CountTests.cs

## Examples

### Count on the default index 
```C#
var countResults = this.ConnectedClient.Count();
Assert.True(countResults.Count > 0);
```

### Typed Count
```C#
var countResults = this.ConnectedClient.Count<ElasticSearchProject>();
```

### Count on arbitrary index and type
```C#
var countResults = this.ConnectedClient.Count(
	@"{ ""fuzzy"" : {
		""followers.firstName"" : """ + this._LookFor.ToLower() + @"x""
		}
	}", "nest_test_data", "elasticsearchprojects");
```
