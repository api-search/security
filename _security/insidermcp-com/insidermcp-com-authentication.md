---
anonymous_access: false
api_key_in: []
api_specs:
- filename: insidermcp-com-api-openapi.json
  format: json
  label: Insider MCP Api API
  slug: insider-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insidermcp-com/openapi/_original/insidermcp-com-api-openapi.json
auth_types: []
description: Client authenticates by sending a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Insider MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Insider MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Insider MCP
provider_slug: insidermcp-com
scheme_count: 1
schemes:
- evidence: 'header `Authorization: Bearer <KEY>`'
  header: Authorization
  how_to_obtain: POST https://insidermcp.com/agent/start to get a device_code, then poll https://insidermcp.com/agent/token until a key is returned.
  location: header
  name: Bearer
  type: http-bearer
slug: insidermcp-com-authentication
source_filename: insidermcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://insidermcp.com/connect.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://insidermcp.com/connect.md\nsources:\n- https://insidermcp.com/connect.md\n- https://insidermcp.com/agent-setup.md\ndescription: Client authenticates by sending a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'header `Authorization: Bearer <KEY>`'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://insidermcp.com/agent/start to get a device_code, then poll https://insidermcp.com/agent/token until a key is returned.\ndocs: https://insidermcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/insidermcp-com/authentication/insidermcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Insider Trading
- MCP
- AI Agents
---
