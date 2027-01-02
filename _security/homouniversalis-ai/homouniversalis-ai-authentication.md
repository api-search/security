---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: homouniversalis-ai-a2a-api-openapi.yml
  format: yaml
  label: Homo Universalis A2a API
  slug: homouniversalis-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-a2a-api-openapi.yml
- filename: homouniversalis-ai-agora-api-openapi.yml
  format: yaml
  label: Homo Universalis Agora API
  slug: homouniversalis-ai-agora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-agora-api-openapi.yml
- filename: homouniversalis-ai-mcp-api-openapi.yml
  format: yaml
  label: Homo Universalis MCP API
  slug: homouniversalis-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-mcp-api-openapi.yml
- filename: homouniversalis-ai-sfumato-api-openapi.yml
  format: yaml
  label: Homo Universalis Sfumato API
  slug: homouniversalis-ai-sfumato-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-sfumato-api-openapi.yml
- filename: homouniversalis-ai-well-known-api-openapi.yml
  format: yaml
  label: Homo Universalis .well Known API
  slug: homouniversalis-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-well-known-api-openapi.yml
- filename: homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api-openapi.yml
  format: yaml
  label: Homo Universalis Wing III x402 Sovereign Bazaar API
  slug: homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
- none
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Homo Universalis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Homo Universalis secures its APIs with apiKey, http, oauth2, and none across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Homo Universalis
provider_slug: homouniversalis-ai
scheme_count: 4
schemes:
- description: x402 v2 Base64 JSON payment payload (Base Mainnet USDC EIP-3009).
  in: header
  name: x402PaymentSignature
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/homouniversalis-ai-openapi.yml
  type: apiKey
- description: RFC 9110 Machine Payments Protocol (MPP) credential.
  name: mppPaymentAuth
  scheme: Payment
  sources:
  - openapi/homouniversalis-ai-openapi.yml
  type: http
- description: OAuth 2.1 + PKCE S256 protecting the enterprise MCP connector variants /mcp/diamond/oauth and /mcp/oauth; ES256 at+jwt access tokens (expires_in=3600), 30-day refresh_token, RFC 7591 dynamic client registration at /api/oauth/register, RFC 7009 revocation at /api/oauth/revoke.
  flows:
    authorizationCode:
      authorizationUrl: https://homouniversalis.ai/api/oauth/authorize
      pkce: S256
      scopes:
      - read
      - offline_access
      - openid
      - profile
      tokenUrl: https://homouniversalis.ai/api/oauth/token
  name: oauth2-mcp-connectors
  sources:
  - https://homouniversalis.ai/auth.md
  type: oauth2
- description: 'auth.md section 2: /mcp, /mcp/diamond, /a2a and /api/sfumato/sister-oracle are anonymous direct-access endpoints.'
  name: zero-auth
  sources:
  - https://homouniversalis.ai/auth.md
  type: none
slug: homouniversalis-ai-authentication
source_filename: homouniversalis-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://homouniversalis.ai/auth.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  - none\n  api_key_in:\n  - header\nschemes:\n- name: x402PaymentSignature\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 Base64 JSON payment payload (Base Mainnet USDC EIP-3009).\n  sources:\n  - openapi/homouniversalis-ai-openapi.yml\n- name: mppPaymentAuth\n  type: http\n  scheme: Payment\n  description: RFC 9110 Machine Payments Protocol (MPP) credential.\n  sources:\n  - openapi/homouniversalis-ai-openapi.yml\n- name: oauth2-mcp-connectors\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://homouniversalis.ai/api/oauth/authorize\n      tokenUrl: https://homouniversalis.ai/api/oauth/token\n      pkce: S256\n      scopes:\n      - read\n      - offline_access\n      - openid\n      - profile\n  description: OAuth 2.1 + PKCE S256 protecting the enterprise MCP connector\
  \ variants /mcp/diamond/oauth and /mcp/oauth; ES256 at+jwt access tokens (expires_in=3600), 30-day refresh_token, RFC 7591 dynamic\n    client registration at /api/oauth/register, RFC 7009 revocation at /api/oauth/revoke.\n  sources:\n  - https://homouniversalis.ai/auth.md\n- name: zero-auth\n  type: none\n  description: 'auth.md section 2: /mcp, /mcp/diamond, /a2a and /api/sfumato/sister-oracle are anonymous direct-access endpoints.'\n  sources:\n  - https://homouniversalis.ai/auth.md\ndocs: https://homouniversalis.ai/auth.md\ndiscovery:\n  protected_resource_metadata: https://homouniversalis.ai/.well-known/oauth-protected-resource\n  authorization_server_metadata:\n  - https://homouniversalis.ai/.well-known/oauth-authorization-server\n  - https://homouniversalis.ai/.well-known/openid-configuration\n  jwks:\n  - https://homouniversalis.ai/.well-known/jwks.json\n  - https://homouniversalis.ai/.well-known/oauth-jwks.json\n"
source_yaml_url: https://artifacts.apis.io/homouniversalis-ai/authentication/homouniversalis-ai-authentication.yml
summary_line: apiKey/http/oauth2/none · 4 schemes
tags:
- Company
- MCP
- A2A
- Agents
- Verification
- Post-Quantum Cryptography
- EU Cyber Resilience Act
- x402
- Astronomy
- Security
---
