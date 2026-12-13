---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Taskwind MCP as documented on https://taskwind.ai/hermes-mcp
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Taskwind Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taskwind declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Taskwind
provider_slug: taskwind-ai
scheme_count: 2
schemes:
- evidence: hermes mcp add taskwind --url https://taskwind.ai/mcp --auth oauth
  how_to_obtain: A browser opens. Sign in to Taskwind and choose Read only or Read, publish and message.
  name: oauth
  type: oauth2
- evidence: 'Use an API key instead of OAuth. Create one in the Taskwind dashboard under Settings , then API , put it in ~/.hermes/.env , and point the config at it:'
  header: Authorization
  how_to_obtain: Create an API key in the Taskwind dashboard under Settings → API.
  location: header
  name: apiKey
  type: apiKey
slug: taskwind-ai-authentication
source_filename: taskwind-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://taskwind.ai/hermes-mcp
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://taskwind.ai/hermes-mcp\nsources:\n- https://taskwind.ai/hermes-mcp\ndescription: Authentication methods for Taskwind MCP as documented on https://taskwind.ai/hermes-mcp\nschemes:\n- type: oauth2\n  name: oauth\n  evidence: hermes mcp add taskwind --url https://taskwind.ai/mcp --auth oauth\n  how_to_obtain: A browser opens. Sign in to Taskwind and choose Read only or Read, publish and message.\n- type: apiKey\n  name: apiKey\n  evidence: 'Use an API key instead of OAuth. Create one in the Taskwind dashboard under Settings , then API , put it in ~/.hermes/.env , and\n    point the config at it:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Taskwind dashboard under Settings → API.\ndocs: https://taskwind.ai/hermes-mcp\n"
source_yaml_url: https://artifacts.apis.io/taskwind-ai/authentication/taskwind-ai-authentication.yml
summary_line: 2 schemes
tags:
- Social Media
- MCP Server
- REST API
---
