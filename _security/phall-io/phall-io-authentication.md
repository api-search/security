---
anonymous_access: true
api_key_in: []
api_specs:
- filename: phall-io-atlas-api-openapi.yml
  format: yaml
  label: Leonida Atlas Atlas API
  slug: phall-io-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phall-io/openapi/phall-io-atlas-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Leonida Atlas Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leonida Atlas declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Leonida Atlas
provider_slug: phall-io
scheme_count: 1
schemes:
- applies_to:
  - https://gta.phall.io/api
  - https://gta.phall.io/mcp
  - https://gta.phall.io/a2a
  description: 'No authentication. llms.txt: "The API is public and read-only (CORS open, no cookies, no key)." The MCP server card declares authentication.required: false, and the A2A agent card declares no securitySchemes.'
  name: anonymous
  type: none
slug: phall-io-authentication
source_filename: phall-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gta.phall.io/llms.txt\ndocs: https://gta.phall.io/about\nschemes:\n- type: none\n  name: anonymous\n  description: 'No authentication. llms.txt: \"The API is public and read-only (CORS open, no cookies, no key).\" The MCP server card declares authentication.required: false, and the A2A agent card declares no securitySchemes.'\n  applies_to:\n  - https://gta.phall.io/api\n  - https://gta.phall.io/mcp\n  - https://gta.phall.io/a2a\n"
source_yaml_url: https://artifacts.apis.io/phall-io/authentication/phall-io-authentication.yml
summary_line: 1 scheme
tags:
- Gaming
- Video Games
- Maps
- Open Data
- MCP
- Agent-Native
- Geospatial
- Read Only
---
