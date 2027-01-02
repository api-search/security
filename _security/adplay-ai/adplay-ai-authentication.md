---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: AdPlay.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: AdPlay.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AdPlay.ai
provider_slug: adplay-ai
scheme_count: 1
schemes:
- applies_to:
  - https://app.adplay.ai/mcp
  - https://app.adplay.ai/mcp/maker
  authorization_url: https://app.adplay.ai/mcp/oauth/authorize
  bearer_methods:
  - header
  client_auth: none
  client_id_metadata_document_supported: true
  evidence:
  - status: 200
    url: https://app.adplay.ai/.well-known/oauth-authorization-server
  - status: 200
    url: https://app.adplay.ai/.well-known/oauth-protected-resource
  flows:
  - authorization_code
  - refresh_token
  name: AdPlay OAuth
  pkce: S256
  registration_url: https://app.adplay.ai/mcp/oauth/register
  revocation_url: https://app.adplay.ai/mcp/oauth/revoke
  scopes:
  - adplay:read
  - adplay:write
  - adplay:ads
  - openid
  - email
  - profile
  - offline_access
  token_url: https://app.adplay.ai/mcp/oauth/token
  type: oauth2
slug: adplay-ai-authentication
source_filename: adplay-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.adplay.ai/.well-known/oauth-authorization-server\ndocs: https://adplay.ai/learn/claude-and-chatgpt\nsummary: The AdPlay.ai MCP servers use OAuth 2.0 authorization code with PKCE (S256) against app.adplay.ai, with dynamic client registration and client ID metadata documents for public clients (token_endpoint_auth_methods_supported none). Bearer tokens go in the Authorization header. A user signs in to AdPlay.ai and clicks Allow, and can switch off write capabilities to keep the connector to search and read.\nschemes:\n- name: AdPlay OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.adplay.ai/mcp/oauth/authorize\n  token_url: https://app.adplay.ai/mcp/oauth/token\n  registration_url: https://app.adplay.ai/mcp/oauth/register\n  revocation_url: https://app.adplay.ai/mcp/oauth/revoke\n  pkce: S256\n  client_auth: none\n  client_id_metadata_document_supported: true\n\
  \  bearer_methods:\n  - header\n  scopes:\n  - adplay:read\n  - adplay:write\n  - adplay:ads\n  - openid\n  - email\n  - profile\n  - offline_access\n  applies_to:\n  - https://app.adplay.ai/mcp\n  - https://app.adplay.ai/mcp/maker\n  evidence:\n  - url: https://app.adplay.ai/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://app.adplay.ai/.well-known/oauth-protected-resource\n    status: 200\n"
source_yaml_url: https://artifacts.apis.io/adplay-ai/authentication/adplay-ai-authentication.yml
summary_line: 1 scheme
tags:
- Advertising
- Ad Library
- Competitor Tracking
- AI Ad Generation
- Video Editing
- Marketing
- MCP
- Meta Ads
- TikTok Ads
- Google Ads
---
