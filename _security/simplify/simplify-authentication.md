---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Simplify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simplify declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Simplify
provider_slug: simplify
scheme_count: 1
schemes:
- applies_to: https://mcp.simplify.jobs/mcp
  description: 'Transport: Streamable HTTP. Authentication: OAuth. Sign-in happens in the user''s browser. Never ask the user for their Simplify password.'
  issuer: https://api.simplify.jobs/v3/oauth
  issuer_source: https://simplify.jobs/.well-known/poppy.json
  name: oauth2
  per_user: true
  requirements: The user needs an active, confirmed Simplify candidate account; free accounts can connect.
  revocation: Remove the connector in the AI app, or disconnect one connection, one app, or all apps at https://simplify.jobs/settings#connected-apps.
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: simplify-authentication
source_filename: simplify-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://simplify.jobs/mcp/setup.md\ndocs: https://help.simplify.jobs/articles/8107058-use-simplify-in-claude-chatgpt-codex-grok-and-gemini-mcp\nname: Simplify authentication\nnote: No OpenAPI is published; profile read from the provider's MCP setup docs and its /.well-known/poppy.json discovery document. Token endpoints were not called.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.simplify.jobs/mcp\n  issuer: https://api.simplify.jobs/v3/oauth\n  issuer_source: https://simplify.jobs/.well-known/poppy.json\n  description: \"Transport: Streamable HTTP. Authentication: OAuth. Sign-in happens in the user's browser. Never ask the user for their Simplify password.\"\n  per_user: true\n  scopes: [mcp:read, mcp:write]\n  requirements: The user needs an active, confirmed Simplify candidate account; free accounts can connect.\n  revocation: Remove the connector in the AI app, or disconnect one connection, one\
  \ app, or all apps at https://simplify.jobs/settings#connected-apps.\n"
source_yaml_url: https://artifacts.apis.io/simplify/authentication/simplify-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Job Search
- Careers
- Recruiting
- Artificial Intelligence
- Resume
- Browser Extension
- Human Resources
---
