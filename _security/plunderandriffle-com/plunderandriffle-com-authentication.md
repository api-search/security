---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: plunderandriffle-com-agent-api-openapi.yml
  format: yaml
  label: Plunder & Riffle Meme Engine Agent API
  slug: plunderandriffle-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunderandriffle-com/openapi/plunderandriffle-com-agent-api-openapi.yml
- filename: plunderandriffle-com-agent-case-api-openapi.yml
  format: yaml
  label: Plunder & Riffle Meme Engine Agent Case API
  slug: plunderandriffle-com-agent-case-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunderandriffle-com/openapi/plunderandriffle-com-agent-case-api-openapi.yml
- filename: plunderandriffle-com-agent-start-api-openapi.yml
  format: yaml
  label: Plunder & Riffle Meme Engine Agent Start API
  slug: plunderandriffle-com-agent-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunderandriffle-com/openapi/plunderandriffle-com-agent-start-api-openapi.yml
- filename: plunderandriffle-com-agent-stats-api-openapi.yml
  format: yaml
  label: Plunder & Riffle Meme Engine Agent Stats API
  slug: plunderandriffle-com-agent-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunderandriffle-com/openapi/plunderandriffle-com-agent-stats-api-openapi.yml
- filename: plunderandriffle-com-diagnose-api-openapi.yml
  format: yaml
  label: Plunder & Riffle Meme Engine Diagnose API
  slug: plunderandriffle-com-diagnose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunderandriffle-com/openapi/plunderandriffle-com-diagnose-api-openapi.yml
- filename: plunderandriffle-com-mcp-api-openapi.yml
  format: yaml
  label: Plunder & Riffle Meme Engine MCP API
  slug: plunderandriffle-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunderandriffle-com/openapi/plunderandriffle-com-mcp-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Plunder & Riffle Meme Engine Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plunder & Riffle Meme Engine secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Plunder & Riffle Meme Engine
provider_slug: plunderandriffle-com
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/plunderandriffle-com-openapi.json
  type: apiKey
slug: plunderandriffle-com-authentication
source_filename: plunderandriffle-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/plunderandriffle-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/plunderandriffle-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/plunderandriffle-com/authentication/plunderandriffle-com-authentication.yml
summary_line: apiKey · header apiKey · 1 scheme
tags:
- Marketing Automation
- AI Assistant
---
