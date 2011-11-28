Aliasing 
## Adding
```C#
var response = this.ConnectedClient.Alias("nest_test_data", "nest_test_data2");
```

## Renaming
```C#
var response = this.ConnectedClient.Rename("nest_test_data", "nest_test_data2", "nest_test_data3");
```

## Removing
```C#
var response = this.ConnectedClient.RemoveAlias("nest_test_data", "nest_test_data3");
```