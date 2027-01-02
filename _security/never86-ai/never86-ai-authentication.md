---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Action Shift by Never86’d Authentication
name_suffix: Authentication
oauth_flows: []
overview: Action Shift by Never86’d declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Action Shift by Never86’d
provider_slug: never86-ai
scheme_count: 2
schemes:
- applies_to:
  - https://www.never86.ai/api/mcp
  - https://www.never86.ai/kitchen/mcp
  - https://www.never86.ai/a2a
  description: 'Public checks need no login or API key (llms.txt: "No login or API key for these public checks."). The guide instructs: "Paste this server address and select no authentication."'
  name: none
  type: none
- applies_to:
  - https://app.never86.app/mcp
  authorization_url: https://app.never86.app/oauth/mcp/authorize
  bearer_methods:
  - header
  description: Restaurant-records MCP server, OAuth 2.1-style public client with PKCE and dynamic client registration, read from the RFC 8414 and RFC 9728 documents.
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration_url: https://app.never86.app/oauth/mcp/register
  revocation_url: https://app.never86.app/oauth/mcp/revoke
  scopes:
  - restaurant:read
  token_endpoint_auth_methods:
  - none
  token_url: https://app.never86.app/oauth/mcp/token
  type: oauth2
slug: never86-ai-authentication
source_filename: never86-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://never86.ai/llms.txt; https://app.never86.app/.well-known/oauth-authorization-server; https://app.never86.app/.well-known/oauth-protected-resource/mcp\ndocs: https://www.never86.ai/ai/guide/\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://www.never86.ai/api/mcp\n  - https://www.never86.ai/kitchen/mcp\n  - https://www.never86.ai/a2a\n  description: 'Public checks need no login or API key (llms.txt: \"No login or API key for these public checks.\"). The guide instructs: \"Paste this server address and select no authentication.\"'\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  applies_to:\n  - https://app.never86.app/mcp\n  authorization_url: https://app.never86.app/oauth/mcp/authorize\n  token_url: https://app.never86.app/oauth/mcp/token\n  registration_url: https://app.never86.app/oauth/mcp/register\n  revocation_url: https://app.never86.app/oauth/mcp/revoke\n  token_endpoint_auth_methods:\n\
  \  - none\n  scopes:\n  - restaurant:read\n  bearer_methods:\n  - header\n  description: Restaurant-records MCP server, OAuth 2.1-style public client with PKCE and dynamic client registration, read from the RFC 8414 and RFC 9728 documents.\nsummary: Public MCP and A2A surfaces are unauthenticated; the private restaurant-records MCP uses OAuth authorization code + PKCE with a single restaurant:read scope.\n"
source_yaml_url: https://artifacts.apis.io/never86-ai/authentication/never86-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Restaurant
- Hospitality
- Food Service
- Restaurant Operations
- Labor Cost
- Invoices
- Recipe Costing
- MCP
- A2A
- AI Agents
---
