---
anonymous_access: false
api_key_in: []
api_specs:
- filename: earningsdatamcp-com-api-openapi.json
  format: json
  label: Earnings Data MCP Api API
  slug: earnings-data-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningsdatamcp-com/openapi/_original/earningsdatamcp-com-api-openapi.json
auth_types: []
description: Authentication for Earnings Data MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Earnings Data MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Earnings Data MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Earnings Data MCP
provider_slug: earningsdatamcp-com
scheme_count: 1
schemes:
- evidence: Get an API key (keys start with `edm_`).
  header: Authorization
  how_to_obtain: 'Obtain an API key (keys start with `edm_`) via the device flow: POST https://earningsdatamcp.com/agent/start to receive a `verify_url` and `user_code`, then poll https://earningsdatamcp.com/agent/token until a `key` is returned.'
  location: header
  name: Bearer
  type: http-bearer
slug: earningsdatamcp-com-authentication
source_filename: earningsdatamcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://earningsdatamcp.com/connect.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://earningsdatamcp.com/connect.md\nsources:\n- https://earningsdatamcp.com/connect.md\n- https://earningsdatamcp.com/agent-setup.md\ndescription: Authentication for Earnings Data MCP\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Get an API key (keys start with `edm_`).\n  location: header\n  header: Authorization\n  how_to_obtain: 'Obtain an API key (keys start with `edm_`) via the device flow: POST https://earningsdatamcp.com/agent/start to receive a `verify_url`\n    and `user_code`, then poll https://earningsdatamcp.com/agent/token until a `key` is returned.'\ndocs: https://earningsdatamcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/earningsdatamcp-com/authentication/earningsdatamcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Earnings
- Artificial Intelligence
---
