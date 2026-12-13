---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leadsets-ai-openapi-generated.yml
  format: yaml
  label: Leadsets API
  slug: leadsets-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadsets-ai/openapi/_ae-authored/leadsets-ai-openapi-generated.yml
auth_types: []
description: Every call to the REST API and the MCP server sends an API key as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Leadsets Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leadsets declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Leadsets
provider_slug: leadsets-ai
scheme_count: 1
schemes:
- evidence: Put the key in the `Authorization` header. The same key works for REST at `https://api.leadsets.ai/v1` and for MCP at `https://mcp.leadsets.ai`.
  header: Authorization
  how_to_obtain: Create a key in the dashboard under API keys.
  location: header
  name: Bearer
  type: http-bearer
slug: leadsets-ai-authentication
source_filename: leadsets-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.leadsets.ai/docs/authentication.md
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.leadsets.ai/docs/authentication.md\nsources:\n- https://www.leadsets.ai/docs/authentication.md\n- https://www.leadsets.ai/docs/authentication\n- https://www.leadsets.ai/docs/quickstart.md\n- https://www.leadsets.ai/docs/quickstart\ndescription: Every call to the REST API and the MCP server sends an API key as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Put the key in the `Authorization` header. The same key works for REST at `https://api.leadsets.ai/v1` and for MCP at `https://mcp.leadsets.ai`.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the dashboard under API keys.\nnote: No OAuth2, apiKey, or other authentication methods are documented.\ndocs: https://www.leadsets.ai/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/leadsets-ai/authentication/leadsets-ai-authentication.yml
summary_line: 1 scheme
tags:
- B2B
- Contact Data
- Lead Generation
- Email Verification
- Artificial Intelligence
---
