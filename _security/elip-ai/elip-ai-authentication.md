---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Elip Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elip declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Elip
provider_slug: elip-ai
scheme_count: 1
schemes:
- authorization_url: https://mcp.tryelip.ai/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence:
  - status: 200
    url: https://mcp.tryelip.ai/.well-known/oauth-authorization-server
  - status: 200
    url: https://mcp.tryelip.ai/.well-known/oauth-protected-resource/mcp
  - status: 200
    url: https://tryelip.ai/.well-known/mcp/server-card.json
  flows:
  - authorizationCode
  - refreshToken
  issuer: https://mcp.tryelip.ai/mcp
  name: elipOAuth
  note: Metadata read by GET from the advertised well-known documents only; no authorize, token, register or revoke endpoint was called.
  pkce: S256
  registration_url: https://mcp.tryelip.ai/mcp/register
  revocation_url: https://mcp.tryelip.ai/mcp/revoke
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://mcp.tryelip.ai/mcp/token
  type: oauth2
slug: elip-ai-authentication
source_filename: elip-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://tryelip.ai/agents\ndocs: https://tryelip.ai/agents#connect\nsummary: The only programmatic surface, the remote MCP server at https://mcp.tryelip.ai/mcp (Streamable HTTP), uses OAuth 2.0 authorization code with PKCE (S256). The person signs in on Elip's own page and approves the app; \"The app never sees your password.\" Dynamic client registration and client ID metadata documents are advertised. No API keys are documented.\nschemes:\n- name: elipOAuth\n  type: oauth2\n  flows:\n  - authorizationCode\n  - refreshToken\n  authorization_url: https://mcp.tryelip.ai/mcp/authorize\n  token_url: https://mcp.tryelip.ai/mcp/token\n  revocation_url: https://mcp.tryelip.ai/mcp/revoke\n  registration_url: https://mcp.tryelip.ai/mcp/register\n  issuer: https://mcp.tryelip.ai/mcp\n  pkce: S256\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  client_id_metadata_document_supported: true\n  bearer_methods:\
  \ [header]\n  scopes: [mcp]\n  evidence:\n  - url: https://mcp.tryelip.ai/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://mcp.tryelip.ai/.well-known/oauth-protected-resource/mcp\n    status: 200\n  - url: https://tryelip.ai/.well-known/mcp/server-card.json\n    status: 200\n  note: Metadata read by GET from the advertised well-known documents only; no authorize, token, register or revoke endpoint was called.\naccess_revocation: \"Disconnect: remove Elip in your app's connector settings. Access ends within an hour.\"\n"
source_yaml_url: https://artifacts.apis.io/elip-ai/authentication/elip-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Recruiting
- Job Search
- Careers
- Hiring
- MCP
---
