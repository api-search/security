---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pocket Archive Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pocket Archive declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pocket Archive
provider_slug: pocketarchive-io
scheme_count: 1
schemes:
- applies_to: https://api.pocketarchive.io/mcp
  authorization_url: https://api.pocketarchive.io/mcp/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration_url: https://api.pocketarchive.io/mcp/oauth/register
  revocation_url: https://api.pocketarchive.io/mcp/oauth/revoke
  scopes:
  - archive:read
  - archive:write
  token_lifetime_text: Access renews every 15 minutes, and each connection ends after 30 days unless you approve it again.
  token_url: https://api.pocketarchive.io/mcp/oauth/token
  type: oauth2
slug: pocketarchive-io-authentication
source_filename: pocketarchive-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.pocketarchive.io/ai-agents\n- https://api.pocketarchive.io/.well-known/oauth-authorization-server\n- https://api.pocketarchive.io/.well-known/oauth-protected-resource\ndocs: https://www.pocketarchive.io/ai-agents\nsummary: 'The only programmatic surface is the remote MCP server, protected by OAuth 2.0 authorization code with PKCE S256 and dynamic client registration for public clients (token_endpoint_auth_methods_supported: none). Users approve read-only (archive:read) or read-and-change (archive:write) access.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://api.pocketarchive.io/mcp/oauth/authorize\n  token_url: https://api.pocketarchive.io/mcp/oauth/token\n  registration_url: https://api.pocketarchive.io/mcp/oauth/register\n  revocation_url: https://api.pocketarchive.io/mcp/oauth/revoke\n  pkce: S256\n  scopes:\n  - archive:read\n  - archive:write\n  bearer_methods:\n\
  \  - header\n  token_lifetime_text: Access renews every 15 minutes, and each connection ends after 30 days unless you approve it again.\n  applies_to: https://api.pocketarchive.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/pocketarchive-io/authentication/pocketarchive-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Document Management
- Receipts
- OCR
- Personal Finance
- MCP
- AI Agents
- Productivity
---
