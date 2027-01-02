---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Howzi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Howzi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Howzi
provider_slug: howzi-ai
scheme_count: 1
schemes:
- authorizationUrl: https://mcp.howzi.ai/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence: https://mcp.howzi.ai/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: HowziMCPOAuth
  pkce: S256
  revocationUrl: https://mcp.howzi.ai/revoke
  scopes:
  - mcp.read
  tokenUrl: https://mcp.howzi.ai/token
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  type: oauth2
slug: howzi-ai-authentication
source_filename: howzi-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://howzi.ai/developers/mcp\n- https://mcp.howzi.ai/.well-known/oauth-authorization-server\ndocs: https://howzi.ai/developers/mcp\nsummary: MCP endpoints on mcp.howzi.ai are OAuth 2.0 protected resources (RFC 9728 metadata per endpoint). Clients complete the authorization-code flow with PKCE (S256) against https://mcp.howzi.ai/ (GA4)\n  or https://mcp.howzi.ai/services (GSC, Google Ads, Meta Ads, All services), requesting scope mcp.read. Public clients (token_endpoint_auth_method none) and private_key_jwt are supported, as are Client\n  ID Metadata Documents. Users sign in to Howzi with Google; Google/Meta consent for read-only data access is separate from Howzi MCP authorization.\nschemes:\n- name: HowziMCPOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://mcp.howzi.ai/authorize\n  tokenUrl: https://mcp.howzi.ai/token\n  revocationUrl: https://mcp.howzi.ai/revoke\n  scopes:\n\
  \  - mcp.read\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - private_key_jwt\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  evidence: https://mcp.howzi.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/howzi-ai/authentication/howzi-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing Analytics
- Google Analytics
- MCP
- Advertising
- SEO
- AI Assistant
- Dashboards
---
