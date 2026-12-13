---
anonymous_access: false
api_key_in: []
api_specs:
- filename: texttoquant-com-openapi.json
  format: json
  label: TextToQuant API
  slug: texttoquant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texttoquant-com/openapi/texttoquant-com-openapi.json
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: TextToQuant Authentication
name_suffix: Authentication
oauth_flows: []
overview: TextToQuant declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: TextToQuant
provider_slug: texttoquant-com
scheme_count: 3
schemes:
- evidence: 'Send the key on every request, as either header: http Copy Authorization: Bearer ttq_your_key'
  header: Authorization
  how_to_obtain: Create a key under Account → API keys.
  location: header
  name: Authorization
  type: apiKey
- evidence: 'or x-api-key: ttq_your_key'
  header: x-api-key
  how_to_obtain: Create a key under Account → API keys.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'The hosted MCP endpoint is different: it uses OAuth (scopes mcp:read / mcp:run / mcp:write ), not an API key.'
  how_to_obtain: See the MCP page for that flow.
  name: MCP OAuth
  scopes:
  - mcp:read
  - mcp:run
  - mcp:write
  type: oauth2
slug: texttoquant-com-authentication
source_filename: texttoquant-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.texttoquant.com/api/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.texttoquant.com/api/authentication\nsources:\n- https://docs.texttoquant.com/api/authentication\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Send the key on every request, as either header: http Copy Authorization: Bearer ttq_your_key'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key under Account → API keys.\n- type: apiKey\n  name: x-api-key\n  evidence: 'or x-api-key: ttq_your_key'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key under Account → API keys.\n- type: oauth2\n  name: MCP OAuth\n  evidence: 'The hosted MCP endpoint is different: it uses OAuth (scopes mcp:read / mcp:run / mcp:write ), not an API key.'\n  scopes:\n  - mcp:read\n  - mcp:run\n  - mcp:write\n  how_to_obtain: See the MCP page for that flow.\ndocs: https://docs.texttoquant.com/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/texttoquant-com/authentication/texttoquant-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Trading
- Backtesting
---
