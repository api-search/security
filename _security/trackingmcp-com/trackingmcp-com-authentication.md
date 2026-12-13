---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trackingmcp-com-containers-api-openapi.yml
  format: yaml
  label: TrackingMCP Containers API
  slug: trackingmcp-com-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmcp-com/openapi/trackingmcp-com-containers-api-openapi.yml
- filename: trackingmcp-com-events-api-openapi.yml
  format: yaml
  label: TrackingMCP Events API
  slug: trackingmcp-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmcp-com/openapi/trackingmcp-com-events-api-openapi.yml
- filename: trackingmcp-com-track-api-openapi.yml
  format: yaml
  label: TrackingMCP Track API
  slug: trackingmcp-com-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmcp-com/openapi/trackingmcp-com-track-api-openapi.yml
- filename: trackingmcp-com-usage-api-openapi.yml
  format: yaml
  label: TrackingMCP Usage API
  slug: trackingmcp-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmcp-com/openapi/trackingmcp-com-usage-api-openapi.yml
- filename: trackingmcp-com-webhooks-api-openapi.yml
  format: yaml
  label: TrackingMCP Webhooks API
  slug: trackingmcp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingmcp-com/openapi/trackingmcp-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TrackingMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrackingMCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TrackingMCP
provider_slug: trackingmcp-com
scheme_count: 1
schemes:
- description: TrackingMCP API key (or a session JWT). Create keys in the dashboard — https://trackingmcp.com/developers.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/trackingmcp-com-openapi.json
  type: http
slug: trackingmcp-com-authentication
source_filename: trackingmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/trackingmcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: TrackingMCP API key (or a session JWT). Create keys in the dashboard — https://trackingmcp.com/developers.\n  sources:\n  - openapi/trackingmcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/trackingmcp-com/authentication/trackingmcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Logistics
- Artificial Intelligence
- Shipment Tracking
- Ocean Freight
---
