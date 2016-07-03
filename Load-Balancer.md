# Load Balancers

If you do not use our provided load balancer (HAProxy), you may wish
to configure your own load balancer. Here is some information for
you. 

## Ports used

| Port | Purpose    |
|------|------------|
| 9000 | API        |
| 80   | UI (HTTP)  |
| 4343 | UI (HTTPS) |

## Headers

*Host*: The `Host` header is used for constructing URIs in the REST
API to ensure the URIs match the incoming host name or IP address.

*X-Forwarded-Proto*: The `X-Forwarded-Proto` header is used for
constructing URIs in the REST API to ensure the URIs match the
incoming protocol. 
