---
anonymous_access: false
api_key_in: []
api_specs:
- filename: toolrouter-com-api-openapi.json
  format: json
  label: ToolRouter API API
  slug: toolrouter-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrouter-com/openapi/_original/toolrouter-com-api-openapi.json
auth_types: []
description: ToolRouter authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ToolRouter Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToolRouter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ToolRouter
provider_slug: toolrouter-com
scheme_count: 1
schemes:
- evidence: Browse the catalog with GET /v1/tools (no auth), provision a free API key with POST /v1/auth/provision , then execute tools with POST /v1/tools/call using a Bearer token.
  header: Authorization
  how_to_obtain: POST https://api.toolrouter.com/v1/auth/provision returns a JSON object containing an "api_key" field; use that value as the Bearer token in the Authorization header.
  location: header
  name: Bearer token
  type: http-bearer
slug: toolrouter-com-authentication
source_filename: toolrouter-com-authentication.yml
source_heading: Authentication Profile
source_url: https://toolrouter.com/blog/mcp-tool-schema-token-cost
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://toolrouter.com/blog/mcp-tool-schema-token-cost\nsources:\n- https://toolrouter.com/blog/mcp-tool-schema-token-cost\n- https://toolrouter.com/docs/markdown/quickstart\n- https://toolrouter.com/docs/connect-grok-bot\n- https://toolrouter.com/docs/quickstart\ndescription: ToolRouter authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Browse the catalog with GET /v1/tools (no auth), provision a free API key with POST /v1/auth/provision , then execute tools with POST\n    /v1/tools/call using a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.toolrouter.com/v1/auth/provision returns a JSON object containing an \"api_key\" field; use that value as the\n    Bearer token in the Authorization header.\ndocs: https://toolrouter.com/blog/mcp-tool-schema-token-cost\n"
source_yaml_url: https://artifacts.apis.io/toolrouter-com/authentication/toolrouter-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Marketplace
- Tools
- Integration
- Developers
---
