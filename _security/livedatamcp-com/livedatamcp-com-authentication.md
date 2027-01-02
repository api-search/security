---
anonymous_access: false
api_key_in: []
api_specs:
- filename: livedatamcp-com-api-openapi.json
  format: json
  label: Live Data MCP Api API
  slug: live-data-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livedatamcp-com/openapi/_original/livedatamcp-com-api-openapi.json
auth_types: []
description: Live Data MCP authenticates using an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Live Data MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Live Data MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Live Data MCP
provider_slug: livedatamcp-com
scheme_count: 1
schemes:
- evidence: Get an API key (keys start with `ldm_`).
  header: Authorization
  how_to_obtain: Obtain an API key (starting with `ldm_`) via the endpoint POST https://livedatamcp.com/agent/start as described in the documentation.
  location: header
  name: Bearer
  type: http-bearer
slug: livedatamcp-com-authentication
source_filename: livedatamcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://livedatamcp.com/connect.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://livedatamcp.com/connect.md\nsources:\n- https://livedatamcp.com/connect.md\n- https://livedatamcp.com/agent-setup.md\ndescription: Live Data MCP authenticates using an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Get an API key (keys start with `ldm_`).\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key (starting with `ldm_`) via the endpoint POST https://livedatamcp.com/agent/start as described in the documentation.\ndocs: https://livedatamcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/livedatamcp-com/authentication/livedatamcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Live Data
- Real-Time
- Artificial Intelligence
---
