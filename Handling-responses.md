All responses have the following properties

`IsValid` and `ConnectionStatus`

These properties pertain to NEST and whether NEST thinks the response is valid or not. In some cases though elasticsearch responds back with with an `ok` or `acknowledged` properties. NEST will **always** map these fields but they will not influence the `IsValid` property. If NEST was successful in connecting and getting back a 200 status `IsValid` will always be **true** by design. If you need to check for elasticsearch validity check to `OK` or `Acknowledged` properties.

`ConnectionStatus` holds the HttpStatusCode and various other interesting information in case a transport error occurred.