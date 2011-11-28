## Examples

### DeleteMapping Typed
```C#
this.ConnectedClient.DeleteMapping<ElasticSearchProject>()
```

or 

```C#
this.ConnectedClient.DeleteMapping<ElasticSearchProject>("alternateindex","alternatetypename")
```