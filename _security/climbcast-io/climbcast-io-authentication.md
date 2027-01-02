---
anonymous_access: true
api_key_in: []
api_specs:
- filename: climbcast-io-admin-api-openapi.yml
  format: yaml
  label: ClimbCast Admin API
  slug: climbcast-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-admin-api-openapi.yml
- filename: climbcast-io-agent-api-openapi.yml
  format: yaml
  label: ClimbCast Agent API
  slug: climbcast-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-agent-api-openapi.yml
- filename: climbcast-io-areas-api-openapi.yml
  format: yaml
  label: ClimbCast Areas API
  slug: climbcast-io-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-areas-api-openapi.yml
- filename: climbcast-io-conditions-api-openapi.yml
  format: yaml
  label: ClimbCast Conditions API
  slug: climbcast-io-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-conditions-api-openapi.yml
- filename: climbcast-io-flags-api-openapi.yml
  format: yaml
  label: ClimbCast Flags API
  slug: climbcast-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-flags-api-openapi.yml
- filename: climbcast-io-health-api-openapi.yml
  format: yaml
  label: ClimbCast Health API
  slug: climbcast-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-health-api-openapi.yml
- filename: climbcast-io-me-api-openapi.yml
  format: yaml
  label: ClimbCast Me API
  slug: climbcast-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-me-api-openapi.yml
- filename: climbcast-io-mountains-api-openapi.yml
  format: yaml
  label: ClimbCast Mountains API
  slug: climbcast-io-mountains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-mountains-api-openapi.yml
- filename: climbcast-io-parties-api-openapi.yml
  format: yaml
  label: ClimbCast Parties API
  slug: climbcast-io-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-parties-api-openapi.yml
- filename: climbcast-io-snotel-api-openapi.yml
  format: yaml
  label: ClimbCast Snotel API
  slug: climbcast-io-snotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-snotel-api-openapi.yml
- filename: climbcast-io-sync-api-openapi.yml
  format: yaml
  label: ClimbCast Sync API
  slug: climbcast-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-sync-api-openapi.yml
- filename: climbcast-io-weather-api-openapi.yml
  format: yaml
  label: ClimbCast Weather API
  slug: climbcast-io-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-weather-api-openapi.yml
auth_types:
- none
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ClimbCast Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClimbCast secures its APIs with none and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ClimbCast
provider_slug: climbcast-io
scheme_count: 2
schemes:
- description: The agent GET endpoints "return machine-readable conditions without authentication" (llms.txt) and the public MCP server needs "No ClimbCast account or API key" (docs/mcp).
  name: anonymous
  sources:
  - https://climbcast.io/llms.txt
  - https://climbcast.io/docs/mcp
  type: none
- bearerFormat: climbcast_pat
  description: Declared in the OpenAPI but, per the spec's own comment, "Historical, inert PAT metadata ... no operation references this scheme through security ... describes an unbuilt, withdrawn PAT design". Sign-in for the web app is handled by Clerk (privacy policy).
  name: ClimbcastPAT
  scheme: bearer
  sources:
  - openapi/climbcast-io-openapi.yml
  status: withdrawn
  type: http
slug: climbcast-io-authentication
source_filename: climbcast-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://climbcast.io/llms.txt; https://climbcast.io/docs/mcp; openapi/climbcast-io-openapi.yml components.securitySchemes\n  comment\ndocs: https://climbcast.io/docs/mcp\nsummary:\n  types:\n  - none\n  - http\n  public_surface: anonymous\nschemes:\n- name: anonymous\n  type: none\n  description: The agent GET endpoints \"return machine-readable conditions without authentication\" (llms.txt) and the public\n    MCP server needs \"No ClimbCast account or API key\" (docs/mcp).\n  sources:\n  - https://climbcast.io/llms.txt\n  - https://climbcast.io/docs/mcp\n- name: ClimbcastPAT\n  type: http\n  scheme: bearer\n  bearerFormat: climbcast_pat\n  status: withdrawn\n  description: Declared in the OpenAPI but, per the spec's own comment, \"Historical, inert PAT metadata ... no operation references\n    this scheme through security ... describes an unbuilt, withdrawn PAT design\". Sign-in for the web app is handled by Clerk\n    (privacy\
  \ policy).\n  sources:\n  - openapi/climbcast-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/climbcast-io/authentication/climbcast-io-authentication.yml
summary_line: none/http · 2 schemes
tags:
- Company
- Weather
- Outdoor Recreation
- Mountaineering
- Avalanche
- Forecasting
- MCP
- Trip Planning
---
