---
anonymous_access: false
api_key_in: []
api_specs:
- filename: steadywrk-app-agentic-commerce-api-openapi.yml
  format: yaml
  label: STEADYWRK Agentic Commerce API
  slug: steadywrk-app-agentic-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-agentic-commerce-api-openapi.yml
- filename: steadywrk-app-dispatch-public-api-openapi.yml
  format: yaml
  label: STEADYWRK Dispatch Public API
  slug: steadywrk-app-dispatch-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-dispatch-public-api-openapi.yml
- filename: steadywrk-app-dispatch-write-api-openapi.yml
  format: yaml
  label: STEADYWRK Dispatch Write API
  slug: steadywrk-app-dispatch-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-dispatch-write-api-openapi.yml
auth_types: []
description: Authentication for STEADYWRK MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: STEADYWRK Authentication
name_suffix: Authentication
oauth_flows: []
overview: STEADYWRK declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: STEADYWRK
provider_slug: steadywrk-app
scheme_count: 2
schemes:
- evidence: 'Send the credential as x-api-key or Authorization: Bearer .'
  header: x-api-key
  how_to_obtain: Request an integration key via POST JSON to https://steadywrk.app/api/integration-key-request or via https://steadywrk.app/developers/keys (person reviews each request).
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Send the credential as x-api-key or Authorization: Bearer .'
  header: Authorization
  how_to_obtain: Register a client at https://steadywrk.app/api/mcp/oauth/register then request a token at https://steadywrk.app/api/mcp/oauth/token using client_credentials grant.
  location: header
  name: Bearer
  type: http-bearer
slug: steadywrk-app-authentication
source_filename: steadywrk-app-authentication.yml
source_heading: Authentication Profile
source_url: https://steadywrk.app/developers/mcp
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://steadywrk.app/developers/mcp\nsources:\n- https://steadywrk.app/developers/mcp\ndescription: Authentication for STEADYWRK MCP\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Send the credential as x-api-key or Authorization: Bearer .'\n  location: header\n  header: x-api-key\n  how_to_obtain: Request an integration key via POST JSON to https://steadywrk.app/api/integration-key-request or via https://steadywrk.app/developers/keys\n    (person reviews each request).\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send the credential as x-api-key or Authorization: Bearer .'\n  location: header\n  header: Authorization\n  how_to_obtain: Register a client at https://steadywrk.app/api/mcp/oauth/register then request a token at https://steadywrk.app/api/mcp/oauth/token\n    using client_credentials grant.\nnote: OAuth flow is client_credentials; no authorization URL\
  \ is provided.\ndocs: https://steadywrk.app/developers/mcp\n"
source_yaml_url: https://artifacts.apis.io/steadywrk-app/authentication/steadywrk-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Superintelligence
- Field Work
- Learning
---
