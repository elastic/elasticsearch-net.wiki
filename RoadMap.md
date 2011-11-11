#RoadMap

This is the road map for the .NET 3.5 version of NEST.

* ***Facetting responses***, implemented but missing FilterFacet and QueryFacet
* ***Mapping***, 
	* <del>***Attribute based Mapping***</del> implemented
	* ***Fluent mapping*** work in progess i.e:

```C#
client.Map(Map<ElasticSearchProject>.Field(t=>t.Property, new FieldType { Name = "propertyx", Type = FieldType.attachment}).Field(t=>....
```

* ***index creation*** with all the options available (sharding etc), right now it will create indexes as soon as you start indexing using ES's defaults.
* <del>***delete indices***</del>
* ***perculate responses***
* <del>***explanation responses***</del>
* <del>***version responses***</del>
* <del>***count***</del>
* ***templates***
* <del>***refresh***</del>
* <del>***optimize***</del>
* <del>***flush***</del>
* ***get / put setting***
* ***status***
* ***analyze***
* <del>***clear cache***</del>
* <del>***snapshot***</del>
* <del>***open / close index*** (catch any exceptions this might throw at ES in the client later on because of this)</del>
* ***segments***
* ***indeces exists***
* ***cluster responses***
* ***nodes get and posts***

This sounds like a long list but some of them should be quite easy to map.

## .NET 4.0
Once all of the above is done the QueryDSL should be tackled..NET 4.0 dynamic and named parameters would open up a wealth of options. So much so I'd like to bump NEST to 4.0 after the roadmap. This will also give us the opportunity to clean up all the overloads.

## Contribute
Even if you are not able to contribute code any thoughts on the general direction of NEST, the roadmap, queryDSL, your plans and usecases with NEST are greatly appreciated.