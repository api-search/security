---
anonymous_access: false
api_key_in: []
auth_types: []
description: StateDock authenticates clients using a personal access token (starts with `sdm_`) sent as a Bearer token in the `Authorization` HTTP header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: StateDock Authentication
name_suffix: Authentication
oauth_flows: []
overview: StateDock declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: StateDock
provider_slug: statedock-dev
scheme_count: 1
schemes:
- evidence: Configure the `statedock` MCP server with the user's token (`<YOUR_TOKEN>`).
  header: Authorization
  how_to_obtain: Generate a personal access token at https://app.statedock.dev under Settings / MCP Tokens.
  location: header
  name: Bearer
  type: http-bearer
slug: statedock-dev-authentication
source_filename: statedock-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://statedock.dev/agent.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://statedock.dev/agent.md\nsources:\n- https://statedock.dev/agent.md\ndescription: StateDock authenticates clients using a personal access token (starts with `sdm_`) sent as a Bearer token in the `Authorization`\n  HTTP header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Configure the `statedock` MCP server with the user's token (`<YOUR_TOKEN>`).\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal access token at https://app.statedock.dev under Settings / MCP Tokens.\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://statedock.dev/agent.md\n"
source_yaml_url: https://artifacts.apis.io/statedock-dev/authentication/statedock-dev-authentication.yml
summary_line: 1 scheme
tags:
- Project Memory
- Self‑hosted SaaS
- Open Source
- MCP
- OAuth
---
