#RoadMap

This is the road map for the .NET 3.5 version of NEST.

* <del>***Facetting responses***, implemented </del>
* ***Mapping***, 
	* <del>***Attribute based Mapping***</del> implemented
	* ***Fluent mapping*** work in progess i.e:

```C#
client.Map(Map<ElasticSearchProject>.Field(t=>t.Property, new FieldType { Name = "propertyx", Type = FieldType.attachment}).Field(t=>....
```

* <del>***index creation*** with all the options available (sharding etc), right now it will create indexes as soon as you start indexing using ES's defaults.</del>
* <del>***delete indices***</del>
* ***perculate responses***
* <del>***explanation responses***</del>
* <del>***version responses***</del>
* <del>***count***</del>
* ***templates***
* <del>***refresh***</del>
* <del>***optimize***</del>
* <del>***flush***</del>
* <del>***get / put setting***</del>
* <del>***status***</del>
* <del>***analyze***</del>
* <del>***clear cache***</del>
* <del>***snapshot***</del>
* <del>***open / close index*** (catch any exceptions this might throw at ES in the client later on because of this)</del>
* <del>***segments***</del>
* <del>***indeces exists***</del>
* ***cluster responses***
* ***nodes get and posts***

This sounds like a long list but some of them should be quite easy to map.

## QueryDSL
The query / filter / facet dsl is now around 95% percent mapped using a lambda based dsl. In addition to the lamda DSL  a great port of the Java factory based dsl, [Rubber](https://github.com/stephenpope/Rubber) which in agreement with it's author (@stephenpope), will also be absorbed into NEST. This means NEST will ship with **TWO** DSL's !

## Contribute
Even if you are not able to contribute code any thoughts on the general direction of NEST, the roadmap, queryDSL, your plans and usecases with NEST are greatly appreciated.