---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Arcangel AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arcangel AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Arcangel AI
provider_slug: arcangel-ai
scheme_count: 3
schemes:
- applies_to:
  - https://www.arcangel.ai/api/mcp
  - https://mcp.arcangel.ai/trademark (full_report and account URL)
  authorization_url: https://www.arcangel.ai/oauth/bot/authorize
  discovery: https://www.arcangel.ai/.well-known/oauth-authorization-server
  flow: authorization_code
  name: Sign in with Arcangel
  pkce: S256
  registration_endpoint: https://www.arcangel.ai/api/oauth/bot/register
  scopes:
  - bot:read
  - bot:write
  token_endpoint_auth_methods:
  - none
  token_url: https://www.arcangel.ai/api/oauth/bot/token
  type: oauth2
- applies_to:
  - https://www.arcangel.ai/api/mcp
  - https://www.arcangel.ai/api/bot/v0 (REST bot API)
  - '@arcangel.ai/mcp via ARCANGEL_BOT_TOKEN'
  header: 'Authorization: Bearer <ARCANGEL_BOT_TOKEN>'
  name: Bot token
  obtain: Create token in Settings, or Sign in with Arcangel on the connect-bot page
  scheme: bearer
  type: http
- applies_to:
  - https://mcp.arcangel.ai/trademark quick check (10 checks a day per IP)
  name: Anonymous
  type: none
slug: arcangel-ai-authentication
source_filename: arcangel-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.arcangel.ai/connect-bot\n- https://www.arcangel.ai/.well-known/oauth-authorization-server\n- https://www.arcangel.ai/.well-known/oauth-protected-resource\ndocs: https://www.arcangel.ai/connect-bot\nschemes:\n- name: Sign in with Arcangel\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  authorization_url: https://www.arcangel.ai/oauth/bot/authorize\n  token_url: https://www.arcangel.ai/api/oauth/bot/token\n  registration_endpoint: https://www.arcangel.ai/api/oauth/bot/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - bot:read\n  - bot:write\n  discovery: https://www.arcangel.ai/.well-known/oauth-authorization-server\n  applies_to:\n  - https://www.arcangel.ai/api/mcp\n  - https://mcp.arcangel.ai/trademark (full_report and account URL)\n- name: Bot token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <ARCANGEL_BOT_TOKEN>'\n  obtain: Create token in Settings, or Sign\
  \ in with Arcangel on the connect-bot page\n  applies_to:\n  - https://www.arcangel.ai/api/mcp\n  - https://www.arcangel.ai/api/bot/v0 (REST bot API)\n  - '@arcangel.ai/mcp via ARCANGEL_BOT_TOKEN'\n- name: Anonymous\n  type: none\n  applies_to:\n  - https://mcp.arcangel.ai/trademark quick check (10 checks a day per IP)\nsummary: OAuth 2.0 authorization code with PKCE and dynamic client registration (public clients) for MCP clients, or a long-lived\n  bot bearer token; the free trademark check needs no credential.\n"
source_yaml_url: https://artifacts.apis.io/arcangel-ai/authentication/arcangel-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Patents
- Trademarks
- Intellectual Property
- Legal Tech
- Artificial Intelligence
- MCP
---
