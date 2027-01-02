---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: compi Authentication
name_suffix: Authentication
oauth_flows: []
overview: compi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: compi
provider_slug: compi-ai
scheme_count: 2
schemes:
- applies_to: https://mcp.compi.ai/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.compi.ai/authorize
      refreshUrl: https://mcp.compi.ai/token
      scopes:
        compi: Access to the user's compi connection (no description published).
      tokenUrl: https://mcp.compi.ai/token
  name: compi-mcp-oauth
  pkce: S256
  registration_endpoint: https://mcp.compi.ai/register
  token_endpoint_auth_methods:
  - none
  type: oauth2
- name: compi-copied-setup-key
  note: 'Documented only in prose: "Hermes, OpenClaw and your own bot on any API (like the Grok API) through a copied setup with its own key." Header/format not published.'
  source: https://compi.ai/llms.txt
  type: apiKey
slug: compi-ai-authentication
source_filename: compi-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.compi.ai/.well-known/oauth-protected-resource\n- https://mcp.compi.ai/.well-known/oauth-authorization-server\ndocs: https://compi.ai/hyperliquid-mcp-claude\nsummary: >-\n  The compi remote MCP server is an OAuth 2.0 protected resource. Its served metadata names\n  https://mcp.compi.ai as the authorization server, with the authorization-code grant and refresh\n  tokens, PKCE S256, public clients (token_endpoint_auth_methods none) and dynamic client\n  registration, and a single scope \"compi\". The docs add that the user approves the connection\n  inside compi; bots outside MCP use \"a copied setup with its own key\".\nschemes:\n- name: compi-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.compi.ai/mcp\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.compi.ai/authorize\n      tokenUrl: https://mcp.compi.ai/token\n      refreshUrl: https://mcp.compi.ai/token\n\
  \      scopes:\n        compi: Access to the user's compi connection (no description published).\n  pkce: S256\n  registration_endpoint: https://mcp.compi.ai/register\n  token_endpoint_auth_methods: [none]\n- name: compi-copied-setup-key\n  type: apiKey\n  note: 'Documented only in prose: \"Hermes, OpenClaw and your own bot on any API (like the Grok API) through a copied setup with its own key.\" Header/format not published.'\n  source: https://compi.ai/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/compi-ai/authentication/compi-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- DeFi
- Crypto Trading
- MCP
- AI Agents
- Hyperliquid
- Non-custodial
- Trading
---
