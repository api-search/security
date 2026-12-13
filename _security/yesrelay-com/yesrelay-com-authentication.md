---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: yesrelay-com-flow-schema-api-openapi.yml
  format: yaml
  label: Relay Flow Schema API
  slug: yesrelay-com-flow-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-flow-schema-api-openapi.yml
- filename: yesrelay-com-flows-api-openapi.yml
  format: yaml
  label: Relay Flows API
  slug: yesrelay-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-flows-api-openapi.yml
- filename: yesrelay-com-mcp-api-openapi.yml
  format: yaml
  label: Relay MCP API
  slug: yesrelay-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-mcp-api-openapi.yml
- filename: yesrelay-com-me-api-openapi.yml
  format: yaml
  label: Relay Me API
  slug: yesrelay-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-me-api-openapi.yml
- filename: yesrelay-com-members-api-openapi.yml
  format: yaml
  label: Relay Members API
  slug: yesrelay-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-members-api-openapi.yml
- filename: yesrelay-com-voices-api-openapi.yml
  format: yaml
  label: Relay Voices API
  slug: yesrelay-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-voices-api-openapi.yml
- filename: yesrelay-com-workspaces-api-openapi.yml
  format: yaml
  label: Relay Workspaces API
  slug: yesrelay-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-workspaces-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Relay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relay secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Relay
provider_slug: yesrelay-com
scheme_count: 2
schemes:
- bearerFormat: rk_live_...
  description: 'Clé API Relay dans Authorization: Bearer.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/yesrelay-com-openapi.json
  type: http
- description: Même clé API, pour les intermédiaires qui réservent Authorization.
  in: header
  name: relayKey
  parameter: X-Relay-Key
  sources:
  - openapi/yesrelay-com-openapi.json
  type: apiKey
slug: yesrelay-com-authentication
source_filename: yesrelay-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/yesrelay-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: rk_live_...\n  description: 'Clé API Relay dans Authorization: Bearer.'\n  sources:\n  - openapi/yesrelay-com-openapi.json\n- name: relayKey\n  type: apiKey\n  in: header\n  parameter: X-Relay-Key\n  description: Même clé API, pour les intermédiaires qui réservent Authorization.\n  sources:\n  - openapi/yesrelay-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/yesrelay-com/authentication/yesrelay-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Business Phone
- Communications
- SMS
- Voice
- Team Collaboration
---
