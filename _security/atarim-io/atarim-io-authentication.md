---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Atarim Authentication
name_suffix: Authentication
oauth_flows: []
overview: Atarim declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Atarim
provider_slug: atarim-io
scheme_count: 2
schemes:
- applies_to: https://api.atarim.io/v1/mcp
  dynamic_client_registration: https://api.atarim.io/oauth/register
  evidence: https://api.atarim.io/.well-known/oauth-authorization-server (HTTP 200)
  flows:
    authorizationCode:
      authorizationUrl: https://api.atarim.io/oauth/mcp/authorize
      scopes:
        mcp:use: Use the Atarim MCP server as the signed-in user
      tokenUrl: https://api.atarim.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: Atarim MCP OAuth
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: Atarim outgoing and incoming webhook URLs
  evidence: https://atarim.io/help/integrations/webhooks/
  header: webhook-token
  in: header
  name: Webhook token
  note: '"Set the header name to webhook-token and its value to your token." Token is found and refreshed in Settings > Connected Apps > Integrations > Webhooks.'
  type: apiKey
slug: atarim-io-authentication
source_filename: atarim-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://atarim.io/help/integrations/atarim-mcp-connecting-claude-codex-and-other-coding-agents/\n- https://api.atarim.io/.well-known/oauth-authorization-server\n- https://atarim.io/help/integrations/webhooks/\ndocs: https://atarim.io/help/integrations/atarim-mcp-connecting-claude-codex-and-other-coding-agents/\nschemes:\n- name: Atarim MCP OAuth\n  type: oauth2\n  applies_to: https://api.atarim.io/v1/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.atarim.io/oauth/mcp/authorize\n      tokenUrl: https://api.atarim.io/oauth/token\n      scopes:\n        mcp:use: Use the Atarim MCP server as the signed-in user\n  pkce: S256\n  dynamic_client_registration: https://api.atarim.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  evidence: https://api.atarim.io/.well-known/oauth-authorization-server (HTTP 200)\n- name: Webhook token\n\
  \  type: apiKey\n  in: header\n  header: webhook-token\n  applies_to: Atarim outgoing and incoming webhook URLs\n  evidence: https://atarim.io/help/integrations/webhooks/\n  note: '\"Set the header name to webhook-token and its value to your token.\" Token is found and refreshed in Settings\n    > Connected Apps > Integrations > Webhooks.'\nsummary: OAuth 2.0 authorization code with PKCE and dynamic client registration for the remote MCP server; a per-workspace\n  webhook-token header for webhooks. No public REST API reference is published.\n"
source_yaml_url: https://artifacts.apis.io/atarim-io/authentication/atarim-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- MCP
- WordPress
- Web Agencies
- Client Feedback
- Webhook
- Website Management
---
