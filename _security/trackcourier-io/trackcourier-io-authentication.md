---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: trackcourier-io-couriers-api-openapi.yml
  format: yaml
  label: TrackCourier.io Couriers API
  slug: trackcourier-io-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-couriers-api-openapi.yml
- filename: trackcourier-io-tracking-api-openapi.yml
  format: yaml
  label: TrackCourier.io Tracking API
  slug: trackcourier-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-tracking-api-openapi.yml
- filename: trackcourier-io-webhooks-api-openapi.yml
  format: yaml
  label: TrackCourier.io Webhooks API
  slug: trackcourier-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TrackCourier.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrackCourier.io secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TrackCourier.io
provider_slug: trackcourier-io
scheme_count: 2
schemes:
- applies_to: REST API
  description: Every request needs your API key in the `X-API-Key` header, except `GET /v1/couriers` and `GET /v1/couriers/{slug}`.
  in: header
  key_management: https://api.trackcourier.io/dashboard/keys
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/_original/trackcourier-io-openapi.json
  type: apiKey
- applies_to: MCP server only
  flows:
  - authorizationUrl: https://api.trackcourier.io/authorize
    flow: authorizationCode
    pkce: S256
    scopes:
    - mcp
    tokenUrl: https://api.trackcourier.io/token
  name: OAuth2
  sources:
  - well-known/trackcourier-io-oauth-authorization-server.json
  type: oauth2
slug: trackcourier-io-authentication
source_filename: trackcourier-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.trackcourier.io/openapi.json\n- https://api.trackcourier.io/docs\n- https://api.trackcourier.io/.well-known/oauth-authorization-server\ndocs: https://api.trackcourier.io/docs#authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to: REST API\n  description: Every request needs your API key in the `X-API-Key` header, except `GET /v1/couriers` and `GET /v1/couriers/{slug}`.\n  key_management: https://api.trackcourier.io/dashboard/keys\n  sources:\n  - openapi/_original/trackcourier-io-openapi.json\n- name: OAuth2\n  type: oauth2\n  applies_to: MCP server only\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.trackcourier.io/authorize\n    tokenUrl: https://api.trackcourier.io/token\n    scopes:\n    - mcp\n    pkce: S256\n  sources:\n  - well-known/trackcourier-io-oauth-authorization-server.json\n"
source_yaml_url: https://artifacts.apis.io/trackcourier-io/authentication/trackcourier-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Shipment Tracking
- Tracking API
- Logistics
- Tracking History
- Couriers
- Proof of Delivery
- Webhook
- India
---
