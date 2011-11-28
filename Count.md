For tests see: https://github.com/Mpdreamz/NEST/blob/master/src/ElasticSearch.Tests/Search/CountTests.cs

### Count on the default index 
```C#
var countResults = this.ConnectedClient.Count();
Assert.True(countResults.Count > 0);
```

## Count by query on the default index
```C#
var countResults = this.ConnectedClient.Count(
	@"{ ""fuzzy"" : {
		""followers.firstName"" : """ + this._LookFor.ToLower() + @"x""
		}
	}");
```
## Count on arbitrary index and type
```C#
var countResults = this.ConnectedClient.Count(
	@"{ ""fuzzy"" : {
		""followers.firstName"" : """ + this._LookFor.ToLower() + @"x""
		}
	}", "nest_test_data", "elasticsearchprojects");
```C#
