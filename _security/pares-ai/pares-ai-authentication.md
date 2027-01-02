---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: PARES AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PARES AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PARES AI
provider_slug: pares-ai
scheme_count: 1
schemes:
- applies_to: https://www.pares.ai/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://clerk.pares.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://clerk.pares.ai/oauth/authorize
      pkce:
      - S256
      tokenUrl: https://clerk.pares.ai/oauth/token
    deviceCode:
      deviceAuthorizationUrl: https://clerk.pares.ai/oauth/device_authorization
      tokenUrl: https://clerk.pares.ai/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  identity_provider: Clerk (clerk.pares.ai)
  issuer: https://clerk.pares.ai
  name: mcpOAuth
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: pares-ai-authentication
source_filename: pares-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://www.pares.ai/.well-known/oauth-protected-resource/mcp\n- https://clerk.pares.ai/.well-known/oauth-authorization-server\n- https://clerk.pares.ai/.well-known/openid-configuration\n- https://www.pares.ai/mcp\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://www.pares.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://clerk.pares.ai/oauth/authorize\n      tokenUrl: https://clerk.pares.ai/oauth/token\n      pkce:\n      - S256\n    deviceCode:\n      deviceAuthorizationUrl: https://clerk.pares.ai/oauth/device_authorization\n      tokenUrl: https://clerk.pares.ai/oauth/token\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - none\n  - client_secret_post\n  dynamic_client_registration: https://clerk.pares.ai/oauth/register\n  bearer_methods:\n  - header\n  issuer:\
  \ https://clerk.pares.ai\n  identity_provider: Clerk (clerk.pares.ai)\nsummary: The only machine-readable auth surface is OAuth 2.0 (Clerk-issued) protecting the MCP endpoint, discovered from the provider-served RFC 9728 and RFC 8414 metadata. No API documentation describes authentication.\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/pares-ai/authentication/pares-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Commercial Real Estate
- Property Management
- Underwriting
- Real Estate
- PropTech
- Artificial Intelligence
- MCP
---
