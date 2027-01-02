---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gysm-io-blueprint-api-openapi.yml
  format: yaml
  label: GYSM Blueprint API
  slug: gysm-io-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gysm-io/openapi/gysm-io-blueprint-api-openapi.yml
- filename: gysm-io-generate-api-openapi.yml
  format: yaml
  label: GYSM Generate API
  slug: gysm-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gysm-io/openapi/gysm-io-generate-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GYSM Authentication
name_suffix: Authentication
oauth_flows: []
overview: GYSM secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GYSM
provider_slug: gysm-io
scheme_count: 1
schemes:
- description: A GYSM API key (gysm_live_...) created at /settings/api-keys.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/gysm-io-openapi.yml
  type: http
slug: gysm-io-authentication
source_filename: gysm-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/gysm-io-openapi.yml; https://www.gysm.io/llms.txt (API access section)\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A GYSM API key (gysm_live_...) created at /settings/api-keys.\n  sources:\n  - openapi/gysm-io-openapi.yml\ndocs: https://www.gysm.io/llms.txt\nnotes: Bearer API keys prefixed gysm_live_, created by signed-in users at https://www.gysm.io/settings/api-keys. planApp (POST /api/blueprint) and the anonymous MCP tools need no key; buildApp and the keyed MCP tools use the user's own key and plan usage.\n"
source_yaml_url: https://artifacts.apis.io/gysm-io/authentication/gysm-io-authentication.yml
summary_line: http · 1 scheme
tags:
- AI App Builder
- No-Code
- Website Builder
- E-Commerce
- Online Store
- MCP
- Generative AI
- Agent-Native
---
