---
anonymous_access: true
api_key_in: []
api_specs:
- filename: cygnify-io-ploy-ai-api-openapi.yml
  format: yaml
  label: Cygnify Ploy Ai API
  slug: cygnify-io-ploy-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cygnify-io/openapi/cygnify-io-ploy-ai-api-openapi.yml
- filename: cygnify-io-well-known-api-openapi.yml
  format: yaml
  label: Cygnify .well Known API
  slug: cygnify-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cygnify-io/openapi/cygnify-io-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Cygnify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cygnify declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cygnify
provider_slug: cygnify-io
scheme_count: 1
schemes:
- applies_to:
  - https://www.cygnify.io/mcp
  - https://www.cygnify.io/ploy-ai/*
  - https://www.cygnify.io/.well-known/search
  evidence: 'Authentication: None. No account, API key or sign-in is needed.'
  type: none
slug: cygnify-io-authentication
source_filename: cygnify-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.cygnify.io/docs\n- https://www.cygnify.io/agents.md\n- https://www.cygnify.io/.well-known/mcp/server-card.json\ndocs: https://www.cygnify.io/docs\nschemes:\n- type: none\n  applies_to:\n  - https://www.cygnify.io/mcp\n  - https://www.cygnify.io/ploy-ai/*\n  - https://www.cygnify.io/.well-known/search\n  evidence: 'Authentication: None. No account, API key or sign-in is needed.'\nsummary:\n  anonymous: true\n  note: 'The OpenAPI declares no securitySchemes; the docs and server card (authentication.required: false) state\n    no sign-in. The client product at app.cygnify.io (TIP) is a signed-in app and exposes no documented public API.'\n"
source_yaml_url: https://artifacts.apis.io/cygnify-io/authentication/cygnify-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Recruiting
- Recruitment Process Outsourcing
- Talent Acquisition
- Hiring
- Human Resources
- MCP
- AI Agents
---
