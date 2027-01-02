---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Synder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Synder declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Synder
provider_slug: synder
scheme_count: 3
schemes:
- client_id_metadata_document_supported: true
  evidence: https://mcp.synder.com/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.synder.com/authorize
      pkce: S256
      tokenUrl: https://mcp.synder.com/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: 'Used by chat clients (Claude, ChatGPT): sign in to Synder once and choose an access level.'
  registration_endpoint: https://mcp.synder.com/register
  revocation_endpoint: https://mcp.synder.com/revoke
  surface: Synder MCP Server (https://mcp.synder.com/mcp)
  type: oauth2
- evidence: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/
  name: personal-access-token
  note: Generated in Synder AI Hub → Connect your AI agent → Developer tools; shown once, does not expire, revocable. Prefix taken from the server 401 body.
  scheme: bearer
  surface: Synder MCP Server
  token_prefix: sat_
  type: http
- evidence: https://synder.com/help/how-to-use-zapier-to-automatically-import-transactions-from-platforms-that-are-not-supported-by-synder/
  name: transactions-api-key
  note: Synder help describes copying an API key from the Transactions API connection in Synder (Pro, Pro Max or Premium plans) to use with Zapier; the header name is not stated on Synder-owned pages.
  surface: Synder Transactions API integration
  type: apiKey
slug: synder-authentication
source_filename: synder-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/\ndocs: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: Synder MCP Server (https://mcp.synder.com/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.synder.com/authorize\n      tokenUrl: https://mcp.synder.com/token\n      pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  revocation_endpoint: https://mcp.synder.com/revoke\n  registration_endpoint: https://mcp.synder.com/register\n  client_id_metadata_document_supported: true\n  evidence: https://mcp.synder.com/.well-known/oauth-authorization-server\n  note: 'Used by chat clients (Claude, ChatGPT): sign in to Synder once and choose an access level.'\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  surface: Synder MCP Server\n  token_prefix: sat_\n  note: Generated in Synder AI Hub\
  \ → Connect your AI agent → Developer tools; shown once, does not expire, revocable. Prefix taken from the server 401 body.\n  evidence: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/\n- name: transactions-api-key\n  type: apiKey\n  surface: Synder Transactions API integration\n  note: Synder help describes copying an API key from the Transactions API connection in Synder (Pro, Pro Max or Premium plans) to use with Zapier; the header name is not stated on Synder-owned pages.\n  evidence: https://synder.com/help/how-to-use-zapier-to-automatically-import-transactions-from-platforms-that-are-not-supported-by-synder/\n"
source_yaml_url: https://artifacts.apis.io/synder/authentication/synder-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Accounting
- Bookkeeping
- E-Commerce
- Reconciliation
- Revenue Recognition
- MCP
- Fintech
---
