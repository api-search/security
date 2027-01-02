---
anonymous_access: false
api_key_in: []
api_specs:
- filename: relay-delivery-openapi-generated.yml
  format: yaml
  label: Relay Delivery API
  slug: relay-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relay-delivery/openapi/_ae-authored/relay-delivery-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Relay Delivery Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relay Delivery declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Relay Delivery
provider_slug: relay-delivery
scheme_count: 1
schemes:
- evidence: const signature = body.headers['x-relay-signature'];
  header: x-relay-signature
  how_to_obtain: your-secret-key-here
  location: header
  name: HMAC
  type: hmac
slug: relay-delivery-authentication
source_filename: relay-delivery-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.relay.delivery/webhook-authentication.html
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.relay.delivery/webhook-authentication.html\nsources:\n- https://docs.relay.delivery/webhook-authentication.html\nschemes:\n- type: hmac\n  name: HMAC\n  evidence: const signature = body.headers['x-relay-signature'];\n  location: header\n  header: x-relay-signature\n  how_to_obtain: your-secret-key-here\ndocs: https://docs.relay.delivery/webhook-authentication.html\n"
source_yaml_url: https://artifacts.apis.io/relay-delivery/authentication/relay-delivery-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Logistics
- Shipping
- E-Commerce
---
