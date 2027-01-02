---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GPT Business Authentication
name_suffix: Authentication
oauth_flows: []
overview: GPT Business declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GPT Business
provider_slug: gptbusiness-io
scheme_count: 1
schemes:
- authorization_url: https://skdutkiikpexmdoweyrx.supabase.co/auth/v1/oauth/authorize
  client_auth: none (public client)
  client_id_metadata_document_supported: true
  flow: authorizationCode
  metadata_url: https://mcp.gptbusiness.io/.well-known/oauth-authorization-server
  name: oauth
  pkce: S256
  protected_resource_metadata: https://mcp.gptbusiness.io/.well-known/oauth-protected-resource
  published_public_client_ids:
    chatgpt: 7345dbe4-1492-4cf5-9b6f-15f93ee0814f
    claude: 301aee12-2f9f-4058-a08f-f9d81ae48bc6
  quote: 'Authentication: OAuth 2.1 with PKCE (S256). No shared API key or client secret.'
  scopes:
  - mcp:read
  - mcp:write
  - mcp:call
  token_url: https://skdutkiikpexmdoweyrx.supabase.co/auth/v1/oauth/token
  type: oauth2
slug: gptbusiness-io-authentication
source_filename: gptbusiness-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gptbusiness.io/mcp/\ndocs: https://gptbusiness.io/mcp/\nsummary: The MCP connector uses OAuth 2.1 authorization code with PKCE (S256) and public clients; there is no shared API key or client secret. Tokens are bound to the MCP resource (RFC 8707 / RFC 9728).\nschemes:\n- type: oauth2\n  name: oauth\n  flow: authorizationCode\n  pkce: S256\n  client_auth: none (public client)\n  authorization_url: https://skdutkiikpexmdoweyrx.supabase.co/auth/v1/oauth/authorize\n  token_url: https://skdutkiikpexmdoweyrx.supabase.co/auth/v1/oauth/token\n  metadata_url: https://mcp.gptbusiness.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.gptbusiness.io/.well-known/oauth-protected-resource\n  client_id_metadata_document_supported: true\n  scopes: [mcp:read, mcp:write, mcp:call]\n  published_public_client_ids:\n    claude: 301aee12-2f9f-4058-a08f-f9d81ae48bc6\n    chatgpt: 7345dbe4-1492-4cf5-9b6f-15f93ee0814f\n\
  \  quote: \"Authentication: OAuth 2.1 with PKCE (S256). No shared API key or client secret.\"\n"
source_yaml_url: https://artifacts.apis.io/gptbusiness-io/authentication/gptbusiness-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Receptionist
- CRM
- Small Business
- MCP
- Home Services
- Scheduling
---
