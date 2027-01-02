---
anonymous_access: false
api_key_in: []
api_specs:
- filename: filingsmcp-com-api-openapi.json
  format: json
  label: Filings MCP Api API
  slug: filings-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filingsmcp-com/openapi/_original/filingsmcp-com-api-openapi.json
auth_types: []
description: Authentication for Filings MCP uses a Bearer token passed in the Authorization header. The token (API key) is obtained via a device‑code flow.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Filings MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Filings MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Filings MCP
provider_slug: filingsmcp-com
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer YOUR_KEY'
  header: Authorization
  how_to_obtain: POST https://filingsmcp.com/agent/start with JSON {"client":"<your name>"} to receive a device_code, then poll POST https://filingsmcp.com/agent/token with the device_code until status is approved and a key (starting with `fil_`) is returned.
  location: header
  name: Bearer
  type: http-bearer
slug: filingsmcp-com-authentication
source_filename: filingsmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://filingsmcp.com/connect.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://filingsmcp.com/connect.md\nsources:\n- https://filingsmcp.com/connect.md\n- https://filingsmcp.com/agent-setup.md\ndescription: Authentication for Filings MCP uses a Bearer token passed in the Authorization header. The token (API key) is obtained via a device‑code\n  flow.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer YOUR_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://filingsmcp.com/agent/start with JSON {\"client\":\"<your name>\"} to receive a device_code, then poll POST https://filingsmcp.com/agent/token\n    with the device_code until status is approved and a key (starting with `fil_`) is returned.\ndocs: https://filingsmcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/filingsmcp-com/authentication/filingsmcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SEC
- Filings
- Artificial Intelligence
---
