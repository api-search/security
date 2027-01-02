---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Clutch Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clutch Security declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Clutch Security
provider_slug: clutch-security
scheme_count: 1
schemes:
- applies_to: Clutch Security MCP Server (https://app.clutch.security)
  authorization_endpoint: https://auth.app.clutch.security/oauth2/v1/apps/authorize
  code_challenge_methods:
  - S256
  dpop: true
  grant_types:
  - authorization_code
  - refresh_token
  - client_credentials
  - urn:openid:params:grant-type:ciba
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  - urn:ietf:params:oauth:grant-type:jwt-dpop
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://auth.app.clutch.security/v1/apps/P2hV13Bo9KQT6fTxu5m4KDiIpMBj
  registration_endpoint: https://auth.app.clutch.security/v1/mgmt/inboundapp/app/P2hV13Bo9KQT6fTxu5m4KDiIpMBj/register
  revocation_endpoint: https://auth.app.clutch.security/oauth2/v1/apps/revoke
  scopes:
  - mcp:viewer
  - mcp:admin
  - offline_access
  token_endpoint: https://auth.app.clutch.security/oauth2/v1/apps/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
slug: clutch-security-authentication
source_filename: clutch-security-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource:\n- https://app.clutch.security/.well-known/oauth-protected-resource\n- https://auth.app.clutch.security/v1/apps/P2hV13Bo9KQT6fTxu5m4KDiIpMBj/.well-known/oauth-authorization-server\nsummary: The Clutch Security MCP Server is an OAuth 2.0 protected resource (RFC 9728) whose authorization server publishes\n  RFC 8414 metadata with authorization code + PKCE (S256), refresh tokens, client credentials, CIBA, token exchange, DPoP\n  and dynamic client registration. No public REST API authentication is documented.\nschemes:\n- type: oauth2\n  applies_to: Clutch Security MCP Server (https://app.clutch.security)\n  issuer: https://auth.app.clutch.security/v1/apps/P2hV13Bo9KQT6fTxu5m4KDiIpMBj\n  authorization_endpoint: https://auth.app.clutch.security/oauth2/v1/apps/authorize\n  token_endpoint: https://auth.app.clutch.security/oauth2/v1/apps/token\n  revocation_endpoint: https://auth.app.clutch.security/oauth2/v1/apps/revoke\n  registration_endpoint:\
  \ https://auth.app.clutch.security/v1/mgmt/inboundapp/app/P2hV13Bo9KQT6fTxu5m4KDiIpMBj/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - client_credentials\n  - urn:openid:params:grant-type:ciba\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  - urn:ietf:params:oauth:grant-type:jwt-dpop\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  code_challenge_methods:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  dpop: true\n  scopes:\n  - mcp:viewer\n  - mcp:admin\n  - offline_access\n"
source_yaml_url: https://artifacts.apis.io/clutch-security/authentication/clutch-security-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Identity
- Non-Human Identity
- AI Agents
- Secrets Management
- MCP
---
