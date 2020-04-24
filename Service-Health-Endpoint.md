# Service Health

Some infrastructure platforms support periodic querying of a URL to ensure specific servers are available for participation in load balancing.

You may submit an HTTP `HEAD` request to `/api/Message` to fulfill this purpose; assuming the server is healthy, it will always return an `HTTP 200`.