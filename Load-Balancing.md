# Load Balancing

Load balancing can be desired to prevent a service disruption due to problems like service outages, application misconfiguration, among others. This is strongly recommended for large-scale or multi-region deployments.

## Service Health Endpoint

Some platforms support periodic querying of a URL to ensure specific servers are available for participation in a load balancing cluster.

You may submit an HTTP `HEAD` request to `/api/Message` to fulfill this purpose; assuming the server is healthy, it will always return an `HTTP 200`.