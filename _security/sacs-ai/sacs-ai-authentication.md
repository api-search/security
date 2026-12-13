---
anonymous_access: true
api_key_in: []
auth_types: []
description: Authentication methods for SACS.ai MCP endpoints
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SACS.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: SACS.ai declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SACS.ai
provider_slug: sacs-ai
scheme_count: 3
schemes:
- evidence: 'Public authentication: None. No SACS account or API key required for public research.'
  name: Public (no authentication)
  type: none
- evidence: 'Premium includes the public tools. Reuse an organization key in x-api-key (key alone) or Authorization: Bearer <key> at the same endpoint.'
  header: x-api-key
  how_to_obtain: Generate an API key in SACS.ai under Organization → Agent API keys and paste the key value into the x‑api‑key request header.
  location: header
  name: Organization key (x-api-key header)
  type: apiKey
- evidence: 'Premium includes the public tools. Reuse an organization key in x-api-key (key alone) or Authorization: Bearer <key> at the same endpoint.'
  header: Authorization
  how_to_obtain: Generate an API key in SACS.ai under Organization → Agent API keys and use it as the Bearer token in the Authorization header.
  location: header
  name: Organization key (Bearer token)
  type: http-bearer
slug: sacs-ai-authentication
source_filename: sacs-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://sacs.ai/agents
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sacs.ai/agents\nsources:\n- https://sacs.ai/agents\n- https://sacs.ai/agents.md\n- https://sacs.ai/agents/claude-cowork\ndescription: Authentication methods for SACS.ai MCP endpoints\nschemes:\n- type: none\n  name: Public (no authentication)\n  evidence: 'Public authentication: None. No SACS account or API key required for public research.'\n- type: apiKey\n  name: Organization key (x-api-key header)\n  evidence: 'Premium includes the public tools. Reuse an organization key in x-api-key (key alone) or Authorization: Bearer <key> at the same\n    endpoint.'\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate an API key in SACS.ai under Organization → Agent API keys and paste the key value into the x‑api‑key request header.\n- type: http-bearer\n  name: Organization key (Bearer token)\n  evidence: 'Premium includes the public tools. Reuse an organization key\
  \ in x-api-key (key alone) or Authorization: Bearer <key> at the same\n    endpoint.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in SACS.ai under Organization → Agent API keys and use it as the Bearer token in the Authorization header.\ndocs: https://sacs.ai/agents\n"
source_yaml_url: https://artifacts.apis.io/sacs-ai/authentication/sacs-ai-authentication.yml
summary_line: 3 schemes
tags:
- Education
- Finance
- Artificial Intelligence
- Data
- California
---
