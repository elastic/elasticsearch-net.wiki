### Analyze using default index's default analyzer
```C#
var text = "this is a string with some spaces and stuff";
var r = this.ConnectedClient.Analyze(text);
```

### Analyze using a fields analyzer
```C#
var text = "this is a string with some spaces and stuff";
var r = this.ConnectedClient.Analyze<ElasticSearchProject>(p => p.Content, text);
```

### Analyze using parameters
```C#
var analyzer = new AnalyzeParams { Analyzer = "whitespace", Index = Test.Default.DefaultIndex + "_clone" };
var r = this.ConnectedClient.Analyze(analyzer, text);
```

For more overloads see the tests