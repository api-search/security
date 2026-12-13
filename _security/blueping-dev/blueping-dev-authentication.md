---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blueping-dev-openapi.json
  format: json
  label: Blueping API
  slug: blueping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueping-dev/openapi/blueping-dev-openapi.json
auth_types: []
description: Authentication methods for Blueping MCP server and API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Blueping Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blueping declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Blueping
provider_slug: blueping-dev
scheme_count: 1
schemes:
- evidence: 'A client signs in with OAuth in the person''s browser, with nothing to copy, or sends an API key as Authorization: Bearer .'
  header: Authorization
  how_to_obtain: Obtain an API key from the Blueping dashboard or via the sign‑up endpoint (POST /v1/signup) which returns an "api_key".
  location: header
  name: Authorization
  type: apiKey
slug: blueping-dev-authentication
source_filename: blueping-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://blueping.dev/docs/mcp-server
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://blueping.dev/docs/mcp-server\nsources:\n- https://blueping.dev/docs/mcp-server\n- https://blueping.dev/auth.md\n- https://blueping.dev/agent-onboarding.md\n- https://blueping.dev/docs.md\ndescription: Authentication methods for Blueping MCP server and API\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'A client signs in with OAuth in the person''s browser, with nothing to copy, or sends an API key as Authorization: Bearer .'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key from the Blueping dashboard or via the sign‑up endpoint (POST /v1/signup) which returns an \"api_key\".\ndocs: https://blueping.dev/docs/mcp-server\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/blueping-dev/authentication/blueping-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Artificial Intelligence
- Inbox
- Software-as-a-Service
---
