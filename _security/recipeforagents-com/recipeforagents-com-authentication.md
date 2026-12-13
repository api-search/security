---
anonymous_access: false
api_key_in: []
api_specs:
- filename: recipeforagents-com-openapi-generated.yml
  format: yaml
  label: Recipe for Agents API
  slug: recipeforagents-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipeforagents-com/openapi/_ae-authored/recipeforagents-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Apify MCP as described on the pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Recipe for Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recipe for Agents declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Recipe for Agents
provider_slug: recipeforagents-com
scheme_count: 3
schemes:
- evidence: 'Send Authorization: Bearer with your Apify API token.'
  header: Authorization
  location: header
  name: Apify API token (header)
  type: http-bearer
- evidence: A token query parameter also works and is stripped before the request reaches the Actor.
  location: query
  name: Apify API token (query)
  token_url: token
  type: http-bearer
- evidence: If the Actor uses Authorization for its own authentication, put your Apify token in X-Apify-Authorization.
  header: X-Apify-Authorization
  location: header
  name: Apify token in X-Apify-Authorization
  type: http-bearer
slug: recipeforagents-com-authentication
source_filename: recipeforagents-com-authentication.yml
source_heading: Authentication Profile
source_url: https://recipeforagents.com/troubleshooting/apify-server-mode-authentication/
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://recipeforagents.com/troubleshooting/apify-server-mode-authentication/\nsources:\n- https://recipeforagents.com/troubleshooting/apify-server-mode-authentication/\n- https://recipeforagents.com/troubleshooting/claude-code-mcp-needs-authentication/\n- https://recipeforagents.com/troubleshooting/vscode-mcp-oauth-app-not-registered/\n- https://recipeforagents.com/troubleshooting/apify-mcp-unauthorized-invalid-token/\ndescription: Authentication methods for Apify MCP as described on the pages.\nschemes:\n- type: http-bearer\n  name: Apify API token (header)\n  evidence: 'Send Authorization: Bearer with your Apify API token.'\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: Apify API token (query)\n  evidence: A token query parameter also works and is stripped before the request reaches the Actor.\n  location: query\n  token_url: token\n- type: http-bearer\n\
  \  name: Apify token in X-Apify-Authorization\n  evidence: If the Actor uses Authorization for its own authentication, put your Apify token in X-Apify-Authorization.\n  location: header\n  header: X-Apify-Authorization\nnote: OAuth sign‑in is mentioned but no token or authorize URLs, scopes, or flow details are provided on the pages, so OAuth information is omitted.\ndocs: https://recipeforagents.com/troubleshooting/apify-server-mode-authentication/\n"
source_yaml_url: https://artifacts.apis.io/recipeforagents-com/authentication/recipeforagents-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- Apify
- n8n
- Automation
- Data
---
