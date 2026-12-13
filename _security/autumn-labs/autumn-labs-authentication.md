---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autumn-labs-metrics-api-openapi.yml
  format: yaml
  label: Autumn Labs Metrics API
  slug: autumn-labs-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-metrics-api-openapi.yml
- filename: autumn-labs-sites-api-openapi.yml
  format: yaml
  label: Autumn Labs Sites API
  slug: autumn-labs-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-sites-api-openapi.yml
- filename: autumn-labs-station-api-openapi.yml
  format: yaml
  label: Autumn Labs Station API
  slug: autumn-labs-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-station-api-openapi.yml
- filename: autumn-labs-units-api-openapi.yml
  format: yaml
  label: Autumn Labs Units API
  slug: autumn-labs-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-units-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Autumn Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autumn Labs secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Autumn Labs
provider_slug: autumn-labs
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'Bearer JWT generated from the Autumn Labs dashboard (OpenAPI info.description), sent as Authorization: Bearer <token>.'
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/autumn-labs-openapi.yml
  - https://autumnlabs.io/docs/reference/api/getMetrics
  type: http
- description: Station-side client registration uses a per-station secret copied from the dashboard "Overview" page and entered at the prompt of `al register`; it authenticates the edge client, not the REST Data API.
  name: station secret
  sources:
  - https://autumnlabs.io/docs/introduction/quickstart
  - https://autumnlabs.io/docs/reference/cli
  type: other
slug: autumn-labs-authentication
source_filename: autumn-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://autumnlabs.io/docs/reference/api/getMetrics\ndocs: https://autumnlabs.io/docs/reference/api/getMetrics\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  in: header\n  header: Authorization\n  description: \"Bearer JWT generated from the Autumn Labs dashboard (OpenAPI info.description), sent as Authorization: Bearer <token>.\"\n  sources:\n  - openapi/autumn-labs-openapi.yml\n  - https://autumnlabs.io/docs/reference/api/getMetrics\n- name: station secret\n  type: other\n  description: Station-side client registration uses a per-station secret copied from the dashboard \"Overview\" page and entered at the prompt of `al register`; it authenticates the edge client, not the REST Data API.\n  sources:\n  - https://autumnlabs.io/docs/introduction/quickstart\n  - https://autumnlabs.io/docs/reference/cli\nnote: Access is enterprise-only (\"Currently, Autumn Labs\
  \ is exclusively available to registered enterprises\"); there is no self-serve token or OAuth flow.\n"
source_yaml_url: https://artifacts.apis.io/autumn-labs/authentication/autumn-labs-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Manufacturing
- Industrial IoT
- Factory Analytics
- Statistical Process Control
- Manufacturing Execution
- Robotics
- Artificial Intelligence
---
