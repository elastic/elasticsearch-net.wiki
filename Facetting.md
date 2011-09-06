# Facetting
## Specify facets during search.
For now one can only search by string. 

	var queryResults = this.ConnectedClient.Search<ElasticSearchProject>(
		@" { 
			""query"" : { ""match_all"" : { } },
			""facets"" : {
				""followers.lastName"" : { ""terms"" : {""field"" : ""followers.lastName""} }
			}
		}"
	);

## Getting to your facets 

As always `queryResults.Documents` holds all the `ElasticSearchProjects` found. To get the facets for `followers.lastName`
the prettiest way to get them is.

	var facets = queryResults.Facets<TermFacet>(p=>p.Followers.Select(f=>f.LastName));

NEST will infer the right key from the specified lambda. You can also opt for specifying the name directly.

	var facets = queryResults.Facets<TermFacet>("followers.lastName");

***NOTE*** more types then just term facets are supported see the 'Corresponding Types' section

###  FacetMetaData 

If you are interested in the facet meta data (such as missing) you can use the following methods:

	var facetMetaData = queryResults.FacetMetaData(p=>p.Followers.Select(f=>f.LastName));

this will return a `FacetMetaData` object which as a `Facets` property you will have to manually cast i.e `facetMetaData .Facets.Cast<TermFacet>()` 

Since the facet key in elasticsearch does not have to be unique for completeness sake there's also a `FacetMetaDataAll` method which returns an `IEnumerable<FacetMetaData>` its probably best to never have duplicate facet key names though.

## Corresponding Types
The following lists the elasticsearch facet type and their corresponding NEST strongly typed class 

***terms_stats*** => `TermStatsFacet`

***statistical*** => `StatisticalFacet`

This is a special facet kind that will always return 1 facet. you can use the Facet overload instead  i.e: `queryResults.Facet<StatisticalFacet>(p=>p.LOC)`. This can only be done for facets types expected to always return 1, which for now only is the `StatisticalFacet`.

***terms*** => `TermFacet`

***histogram***  => `HistogramFacet`

***date_histogram*** => `DateHistogramFacet`

***range*** => `DateRangeFacet`, `RangeFacet` 

Depending on whether you facet on a date or not it might be handy to cast to `DateRangeFacet` which will take care of casting from ElasticSearch's long UTC date format since the epoch for you.

***geo_distance*** => `GeoDistanceFacet`
					