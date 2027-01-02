---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runrally-io-openapi-generated.yml
  format: yaml
  label: Rally API
  slug: runrally-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runrally-io/openapi/_ae-authored/runrally-io-openapi-generated.yml
auth_types: []
description: Authentication for Rally MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rally Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rally declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rally
provider_slug: runrally-io
scheme_count: 1
schemes:
- evidence: 'Header Authorization: Bearer co_your_key'
  header: Authorization
  how_to_obtain: Create an agent key in Rally Settings → Agents & MCP; the key starts with co_ and is used as a bearer token.
  location: header
  name: Bearer token
  type: http-bearer
slug: runrally-io-authentication
source_filename: runrally-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.runrally.io/mcp/quickstart
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.runrally.io/mcp/quickstart\nsources:\n- https://docs.runrally.io/mcp/quickstart\n- https://app.runrally.io/mcp/skill.md\ndescription: Authentication for Rally MCP\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Header Authorization: Bearer co_your_key'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an agent key in Rally Settings → Agents & MCP; the key starts with co_ and is used as a bearer token.\nnote: Clients that support OAuth can skip the key, but no OAuth endpoint URLs or flows are documented on the pages.\ndocs: https://docs.runrally.io/mcp/quickstart\n"
source_yaml_url: https://artifacts.apis.io/runrally-io/authentication/runrally-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI
- CreatorEconomy
- Marketing
- Platform
---
