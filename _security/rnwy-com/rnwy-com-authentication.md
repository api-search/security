---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rnwy-com-agents-api-openapi.yml
  format: yaml
  label: RNWY Agents API
  slug: rnwy-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-agents-api-openapi.yml
- filename: rnwy-com-identity-api-openapi.yml
  format: yaml
  label: RNWY Identity API
  slug: rnwy-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-identity-api-openapi.yml
- filename: rnwy-com-mcp-servers-api-openapi.yml
  format: yaml
  label: RNWY MCP servers API
  slug: rnwy-com-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-mcp-servers-api-openapi.yml
- filename: rnwy-com-network-api-openapi.yml
  format: yaml
  label: RNWY Network API
  slug: rnwy-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-network-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RNWY Authentication
name_suffix: Authentication
oauth_flows: []
overview: RNWY secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RNWY
provider_slug: rnwy-com
scheme_count: 1
schemes:
- description: An RNWY API key (rnwy_...), returned once by POST /register-identity.
  name: rnwyKey
  scheme: bearer
  sources:
  - openapi/rnwy-com-openapi.json
  type: http
slug: rnwy-com-authentication
source_filename: rnwy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rnwy-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: rnwyKey\n  type: http\n  scheme: bearer\n  description: An RNWY API key (rnwy_...), returned once by POST /register-identity.\n  sources:\n  - openapi/rnwy-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rnwy-com/authentication/rnwy-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Trust
- Identity
- Reputation
- Blockchain
---
