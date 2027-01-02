---
anonymous_access: false
api_key_in: []
api_specs:
- filename: propertydatamcp-com-api-openapi.json
  format: json
  label: Property Data MCP Api API
  slug: property-data-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertydatamcp-com/openapi/_original/propertydatamcp-com-api-openapi.json
auth_types: []
description: Authentication uses an HTTP Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Property Data MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Property Data MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Property Data MCP
provider_slug: propertydatamcp-com
scheme_count: 1
schemes:
- evidence: '"Authorization: Bearer YOUR_KEY"'
  header: Authorization
  how_to_obtain: Sign in with email to receive a 6‑digit code, then receive a free API key used as the bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: propertydatamcp-com-authentication
source_filename: propertydatamcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://propertydatamcp.com/login?from=hero
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://propertydatamcp.com/login?from=hero\nsources:\n- https://propertydatamcp.com/login?from=hero\n- https://propertydatamcp.com/login?from=playground\n- https://propertydatamcp.com/login?from=closing\n- https://propertydatamcp.com/connect.md\ndescription: Authentication uses an HTTP Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '\"Authorization: Bearer YOUR_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in with email to receive a 6‑digit code, then receive a free API key used as the bearer token.\ndocs: https://propertydatamcp.com/login?from=hero\n"
source_yaml_url: https://artifacts.apis.io/propertydatamcp-com/authentication/propertydatamcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Real Estate
- Data API
- MCP
- Artificial Intelligence
---
