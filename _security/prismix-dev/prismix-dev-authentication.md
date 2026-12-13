---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prismix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prismix declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Prismix
provider_slug: prismix-dev
scheme_count: 2
schemes:
- evidence: Personal-access-token auth.
  header: Authorization
  location: header
  name: Personal-access-token
  type: apiKey
- evidence: OAuth over HTTP. The HTTP endpoints now accept a per-request bearer token.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: prismix-dev-authentication
source_filename: prismix-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://prismix.dev/mcp/figma
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prismix.dev/mcp/figma\nsources:\n- https://prismix.dev/mcp/figma\n- https://prismix.dev/mcp/oomol-lab-open-connector\n- https://prismix.dev/mcp/supabase\n- https://prismix.dev/mcp/bytebase-dbhub\nschemes:\n- type: apiKey\n  name: Personal-access-token\n  evidence: Personal-access-token auth.\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: Bearer token\n  evidence: OAuth over HTTP. The HTTP endpoints now accept a per-request bearer token.\n  location: header\n  header: Authorization\ndocs: https://prismix.dev/mcp/figma\n"
source_yaml_url: https://artifacts.apis.io/prismix-dev/authentication/prismix-dev-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Hub
- Status
- News
- MCP
---
