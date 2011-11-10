# Mapping
## Attribute based mapping
You can decorate your classes with `ElasticProperty` and `ElasticType` attributes to describe how they should be mapped in ES.

	[ElasticType(
		Name = "elasticsearchprojects2",
		DateDetection = true,
		NumericDetection = true,
		SearchAnalyzer = "standard",
		IndexAnalyzer = "standard",
		DynamicDateFormats = new[] { "dateOptionalTime", "yyyy/MM/dd HH:mm:ss Z||yyyy/MM/dd Z" }
	)]
	public class ElasticSearchProject
	{
		public int Id { get; set;  }
		public string Name { get; set; }
		[ElasticProperty(OmitNorms = true, Index = FieldIndexOption.not_analyzed)]
		public string Country { get; set; }
		public string Content { get; set; }
		[ElasticProperty(Name="loc")]
		public int LOC { get; set; }
		public List<Person> Followers { get; set; }

		[ElasticProperty(Type=FieldType.geo_point)]
		public GeoLocation Origin { get; set; }
		public DateTime StartedOn { get; set; }


		//excuse the lame properties i needed some numerics !
		public long LongValue { get; set; }
		public float FloatValue { get; set; }
		public double DoubleValue { get; set; }

		[ElasticProperty(NumericType=NumericType.Long)]
		public int StupidIntIWantAsLong { get; set; }
	}


You can persist this mapping by simpling calling 

	var response = this.ConnectedClient.Map<ElasticSearchProject>();

**NOTE**: Whenever the client needs to infer the typename for `ElasticSearchProject` it will resolve nicely to `"elasticsearchprojects2"` now too. This gives you great control over naming without having to specify the typename on each call.