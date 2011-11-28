for response tests see: https://github.com/Mpdreamz/NEST/tree/master/src/ElasticSearch.Tests/Search    
for facet response tests: https://github.com/Mpdreamz/NEST/tree/master/src/ElasticSearch.Tests/Facet

# Searching

## String based queries
As of yet NEST only supports sending queries as strings, it will present the results back strongly typed.

	var queryResults = this.ConnectedClient.Search<ElasticSearchProject>(
				@" { ""query"" : {
						""bool"" : {
							""must"" : {
								""term"" : { ""followers.firstName"" : """ + this._LookFor.ToLower() + @""" }
							},
							""must_not"" : {
								""range"" : {
									""id"" : { ""from"" : 1, ""to"" : 20 }
								}
							},
							""should"" : [
								{
									""term"" : { ""followers.firstName"" : """ + this._LookFor.ToLower() + @""" }
								},
								{
									""term"" : { ""followers.firstName"" : """ + this._LookFor.ToLower() + @""" }
								}
							],
							""minimum_number_should_match"" : 1,
							""boost"" : 1.0
						}	
					} }"
			);
	//queryResults.Documents now holds a strongly typed collection of ElasticSearchProject
