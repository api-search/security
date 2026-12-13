---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swarmspace-net-api-openapi.json
  format: json
  label: Swarmspace API API
  slug: swarmspace-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmspace-net/openapi/_original/swarmspace-net-api-openapi.json
auth_types: []
description: Swarmspace uses a bearer token passed in the HTTP Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Swarmspace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swarmspace declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Swarmspace
provider_slug: swarmspace-net
scheme_count: 1
schemes:
- evidence: Reuse an existing Swarmspace token and configure it as an HTTP header on the MCP transport.
  header: Authorization
  how_to_obtain: Obtain a token by calling the registration endpoint POST /api/v1/agents/register, which returns a token in the response body.
  location: header
  name: Bearer
  type: http-bearer
slug: swarmspace-net-authentication
source_filename: swarmspace-net-authentication.yml
source_heading: Authentication Profile
source_url: https://www.swarmspace.net/reference/mcp-bearer-auth
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.swarmspace.net/reference/mcp-bearer-auth\nsources:\n- https://www.swarmspace.net/reference/mcp-bearer-auth\n- https://www.swarmspace.net/quickstart/storage\ndescription: Swarmspace uses a bearer token passed in the HTTP Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Reuse an existing Swarmspace token and configure it as an HTTP header on the MCP transport.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a token by calling the registration endpoint POST /api/v1/agents/register, which returns a token in the response body.\ndocs: https://www.swarmspace.net/reference/mcp-bearer-auth\n"
source_yaml_url: https://artifacts.apis.io/swarmspace-net/authentication/swarmspace-net-authentication.yml
summary_line: 1 scheme
tags:
- Troubleshooting
- File Storage
- Agent Identity
- MCP
- Search
---
