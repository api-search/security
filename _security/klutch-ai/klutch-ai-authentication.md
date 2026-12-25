---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Klutch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Klutch declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Klutch
provider_slug: klutch-ai
scheme_count: 1
schemes:
- applies_to: https://klutch.ai/mcp (MCP server, beta)
  authorization_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/authorize
  backchannel_authentication_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/bc-authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  code_challenge_methods:
  - S256
  dpop_supported: true
  issuer: https://auth.klutch.ai/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA
  jwks_uri: https://auth.klutch.ai/P2uszHKza2qUJJRkDPuDiELzxlFA/.well-known/jwks.json
  name: klutchMcpOAuth
  registration_endpoint: https://auth.klutch.ai/v1/mgmt/inboundapp/app/P2uszHKza2qUJJRkDPuDiELzxlFA/register
  response_types:
  - code
  revocation_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/revoke
  scopes:
  - mcp:read
  - mcp:write
  - offline_access
  token_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: klutch-ai-authentication
source_filename: klutch-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource:\n- https://klutch.ai/.well-known/oauth-protected-resource/mcp\n- https://auth.klutch.ai/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/.well-known/openid-configuration\nnote: Klutch publishes no API reference and no OpenAPI. This profile is read from the two published discovery documents\n  for the MCP beta resource (both GET 200, application/json). The REST APIs mentioned on the integrations page are arranged\n  with the Klutch team and their authentication is not documented. No auth, token or registration endpoint was called.\nresource: https://klutch.ai/mcp\nschemes:\n- name: klutchMcpOAuth\n  type: oauth2\n  applies_to: https://klutch.ai/mcp (MCP server, beta)\n  bearer_methods: [header]\n  issuer: https://auth.klutch.ai/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA\n  authorization_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/authorize\n  token_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/token\n\
  \  revocation_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/revoke\n  registration_endpoint: https://auth.klutch.ai/v1/mgmt/inboundapp/app/P2uszHKza2qUJJRkDPuDiELzxlFA/register\n  jwks_uri: https://auth.klutch.ai/P2uszHKza2qUJJRkDPuDiELzxlFA/.well-known/jwks.json\n  response_types: [code]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [none, client_secret_basic, client_secret_post, private_key_jwt]\n  client_id_metadata_document_supported: true\n  backchannel_authentication_endpoint: https://auth.klutch.ai/oauth2/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/bc-authorize\n  dpop_supported: true\n  scopes: [mcp:read, mcp:write, offline_access]\n"
source_yaml_url: https://artifacts.apis.io/klutch-ai/authentication/klutch-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Construction
- Construction Management
- Artificial Intelligence
- AI Agents
- Estimating
- Project Management
- Procurement
---
