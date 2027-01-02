---
anonymous_access: false
api_key_in: []
api_specs:
- filename: probecast-io-catalog-api-openapi.yml
  format: yaml
  label: Probecast Catalog API
  slug: probecast-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-catalog-api-openapi.yml
- filename: probecast-io-clients-api-openapi.yml
  format: yaml
  label: Probecast Clients API
  slug: probecast-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-clients-api-openapi.yml
- filename: probecast-io-heartbeats-api-openapi.yml
  format: yaml
  label: Probecast Heartbeats API
  slug: probecast-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-heartbeats-api-openapi.yml
- filename: probecast-io-incidents-api-openapi.yml
  format: yaml
  label: Probecast Incidents API
  slug: probecast-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-incidents-api-openapi.yml
- filename: probecast-io-me-api-openapi.yml
  format: yaml
  label: Probecast Me API
  slug: probecast-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-me-api-openapi.yml
- filename: probecast-io-monitors-api-openapi.yml
  format: yaml
  label: Probecast Monitors API
  slug: probecast-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-monitors-api-openapi.yml
- filename: probecast-io-signup-api-openapi.yml
  format: yaml
  label: Probecast Signup API
  slug: probecast-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-signup-api-openapi.yml
- filename: probecast-io-status-api-openapi.yml
  format: yaml
  label: Probecast Status API
  slug: probecast-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-status-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Probecast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Probecast secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Probecast
provider_slug: probecast-io
scheme_count: 1
schemes:
- description: API key from Settings → API Keys (pb_live_…)
  name: apiKey
  scheme: bearer
  sources:
  - openapi/probecast-io-openapi.yml
  type: http
slug: probecast-io-authentication
source_filename: probecast-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://probecast.io/docs\n- openapi/probecast-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: API key from Settings → API Keys (pb_live_…)\n  sources:\n  - openapi/probecast-io-openapi.yml\ndocs: https://probecast.io/docs\nkey_prefix: pb_live_\nkey_types:\n- name: read\n  grants: list monitors and incidents\n- name: write\n  grants: also create and delete monitors and ping heartbeats\nunauthenticated_operations:\n- POST /signup\n- POST /signup/status\nagent_onboarding:\n  flow: POST /signup with the owner email -> owner approves by email -> POST /signup/status returns the write key\n    once\n  docs: https://probecast.io/docs\nevidence: Create an API key in Settings → API Keys (one key on the free Basic plan, more on paid plans) and send\n  it as a Bearer token.\n"
source_yaml_url: https://artifacts.apis.io/probecast-io/authentication/probecast-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Monitoring
- Uptime Monitoring
- Status Pages
- Heartbeats
- MCP
- Incident Management
- Agencies
---
