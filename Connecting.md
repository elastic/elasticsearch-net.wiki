# Connecting
This section describes how to instantiate a client and have it connect to the server.

## Basic plumbing:

	var elasticSettings = new ConnectionSettings("127.0.0.1.", 9200)
							  .SetDefaultIndex("mpdreamz");
	var client = new ElasticClient(elasticSettings);


Connecting can be done several ways:

	ConnectionStatus connectionStatus;
	if (client.TryConnect(out connectionStatus))

Or if you don't care about error reasons

	if (client.IsValid)