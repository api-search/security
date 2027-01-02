---
anonymous_access: false
api_key_in: []
api_specs:
- filename: method-openapi-generated.yml
  format: yaml
  label: Method API
  slug: method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method/openapi/_ae-authored/method-openapi-generated.yml
auth_types: []
description: Authentication methods as described in the Method documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Method Authentication
name_suffix: Authentication
oauth_flows: []
overview: Method declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Method
provider_slug: method
scheme_count: 2
schemes:
- evidence: 'The CLI sends its computer credential in the `Authorization: Bearer` header.'
  header: Authorization
  location: header
  name: CLI computer credential / Service key
  type: http-bearer
- evidence: Connect to `https://mcp.withmethod.ai/mcp`. Use OAuth discovery, PKCE, and token refresh.
  name: MCP OAuth client
  type: oauth2
slug: method-authentication
source_filename: method-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.withmethod.ai/api-reference/authentication.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.withmethod.ai/api-reference/authentication.md\nsources:\n- https://docs.withmethod.ai/api-reference/authentication.md\n- https://docs.withmethod.ai/guides/quickstart.md\ndescription: Authentication methods as described in the Method documentation.\nschemes:\n- type: http-bearer\n  name: CLI computer credential / Service key\n  evidence: 'The CLI sends its computer credential in the `Authorization: Bearer` header.'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: MCP OAuth client\n  evidence: Connect to `https://mcp.withmethod.ai/mcp`. Use OAuth discovery, PKCE, and token refresh.\ndocs: https://docs.withmethod.ai/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/method/authentication/method-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Benchmarking
- Data
- Platform
---
