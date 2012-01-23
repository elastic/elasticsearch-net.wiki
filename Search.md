for response tests see: https://github.com/Mpdreamz/NEST/tree/master/src/ElasticSearch.Tests/Search    
for facet response tests: https://github.com/Mpdreamz/NEST/tree/master/src/ElasticSearch.Tests/Facet

# Searching

## QueryDSL
The query dsl is still a work in progress and currently looks like this:

	var results = client.Search<ElasticSearchProject>(s => s
		.From(0)
		.Size(10)
		.Fields(f => f.Id, f => f.Name)
		.SortAscending(f => f.LOC)
		.SortDescending(f => f.Name)
		.Query(q => q
			.Term(f=>f.Name, "elasticsearch.pm", Boost: 1.0)
		)
	);

`results .Documents`now holds a strongly typed collection of `ElasticSearchProject`

If you just want to match everything there's a shortcut to `match_all`:

	var results = client.Search<ElasticSearchProject>(s => s
		.From(0)
		.Size(10)
		.Fields(f => f.Id, f => f.Name)
		.SortAscending(f => f.LOC)
		.SortDescending(f => f.Name)
		.MatchAll()
	);

## String based queries
Not all the query types have yet been mapped so for now theres a query overload to `.Query()` that takes a raw json string. **It ain't pretty but gets the job done for now.**

	var results = client.Search<ElasticSearchProject>(s => s
		.From(0)
		.Size(10)
		.Fields(f => f.Id, f => f.Name)
		.SortAscending(f => f.LOC)
		.SortDescending(f => f.Name)
		.Query(@"{
		    ""bool"" : {
		        ""must"" : {
		            ""term"" : { ""user"" : ""kimchy"" }
		        },
		        ""must_not"" : {
		            ""range"" : {
		                ""age"" : { ""from"" : 10, ""to"" : 20 }
		            }
		        },
		        ""should"" : [
		            {
		                ""term"" : { ""tag"" : ""wow"" }
		            },
		            {
		                ""term"" : { ""tag"" : ""elasticsearch"" }
		            }
		        ],
		        ""minimum_number_should_match"" : 1,
		        ""boost"" : 1.0
		    }
		}")
	);	
