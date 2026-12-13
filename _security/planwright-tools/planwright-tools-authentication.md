---
anonymous_access: false
api_key_in: []
api_specs:
- filename: planwright-tools-openapi-generated.yml
  format: yaml
  label: PlanWright API
  slug: planwright-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwright-tools/openapi/_ae-authored/planwright-tools-openapi-generated.yml
auth_types: []
description: Authentication methods for PlanWright MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PlanWright Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlanWright declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PlanWright
provider_slug: planwright-tools
scheme_count: 1
schemes:
- evidence: OAuth opens in your browser for GitHub login — no token to copy.
  flows:
  - authorization_code
  how_to_obtain: Browser login via GitHub OAuth; the server issues an access token which is cached by the agent.
  name: GitHub OAuth
  type: oauth2
slug: planwright-tools-authentication
source_filename: planwright-tools-authentication.yml
source_heading: Authentication Profile
source_url: https://planwright.tools/docs/mcp-setup
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://planwright.tools/docs/mcp-setup\nsources:\n- https://planwright.tools/docs/mcp-setup\n- https://planwright.tools/docs/quick-start\n- https://planwright.tools/docs/how-to/setup-context-file\n- https://planwright.tools/docs/how-to/connect-coding-agent\ndescription: Authentication methods for PlanWright MCP\nschemes:\n- type: oauth2\n  name: GitHub OAuth\n  evidence: OAuth opens in your browser for GitHub login — no token to copy.\n  flows:\n  - authorization_code\n  how_to_obtain: Browser login via GitHub OAuth; the server issues an access token which is cached by the agent.\ndocs: https://planwright.tools/docs/mcp-setup\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/planwright-tools/authentication/planwright-tools-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Automation
- Agents
- Software
- Platform
---
