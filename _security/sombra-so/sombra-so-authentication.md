---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sombra-so-openapi-generated.yml
  format: yaml
  label: Sombra API
  slug: sombra-so-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sombra-so/openapi/_ae-authored/sombra-so-openapi-generated.yml
auth_types: []
description: Authentication methods for Sombra MCP as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sombra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sombra declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sombra
provider_slug: sombra-so
scheme_count: 2
schemes:
- evidence: For AI tools where you're present (Claude Desktop, Claude.ai, Claude Code, ChatGPT), use OAuth. You authenticate through your browser once, and the connection stays active.
  how_to_obtain: Click Connect, log in or create an account via the browser OAuth flow.
  name: OAuth 2.1
  type: oauth2
- evidence: 'A PAT is a Bearer token you pass in the Authorization header: Authorization: Bearer sombra_pat_YOUR_TOKEN'
  header: Authorization
  how_to_obtain: Log in at sombra.so, go to Settings → Access Tokens, click Create Token, copy the token immediately.
  location: header
  name: Personal Access Token (PAT)
  type: http-bearer
slug: sombra-so-authentication
source_filename: sombra-so-authentication.yml
source_heading: Authentication Profile
source_url: https://sombra.so/docs/mcp
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sombra.so/docs/mcp\nsources:\n- https://sombra.so/docs/mcp\ndescription: Authentication methods for Sombra MCP as documented.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: For AI tools where you're present (Claude Desktop, Claude.ai, Claude Code, ChatGPT), use OAuth. You authenticate through your browser\n    once, and the connection stays active.\n  how_to_obtain: Click Connect, log in or create an account via the browser OAuth flow.\n- type: http-bearer\n  name: Personal Access Token (PAT)\n  evidence: 'A PAT is a Bearer token you pass in the Authorization header: Authorization: Bearer sombra_pat_YOUR_TOKEN'\n  location: header\n  header: Authorization\n  how_to_obtain: Log in at sombra.so, go to Settings → Access Tokens, click Create Token, copy the token immediately.\ndocs: https://sombra.so/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/sombra-so/authentication/sombra-so-authentication.yml
summary_line: 2 schemes
tags:
- AI Integration
- Developer Tools
- Documentation
---
