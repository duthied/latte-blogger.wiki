## Primary Goal

- Have an API resource `latte` that takes a file for POSTs and returns some identifier.

## Secondary Goals

- Use the least amount of code as possible, to see where the limit is.
- Easy access to metrics and logs
- Easy auth

## Constraints


## Options

### GCP API Gateway

https://cloud.google.com/api-gateway

How-to: [this](https://cloud.google.com/api-gateway/docs/secure-traffic-gcloud) page shows you how to deploy an API on API Gateway to secure traffic to a backend service

Pricing:

0-2M calls per month -> $0

2m - 1B -> $3 / million calls

- Ingress is always free, there would be no Egress to consider
