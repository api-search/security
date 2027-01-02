---
anonymous_access: false
api_key_in: []
api_specs:
- filename: picchat-io-openapi-generated.yml
  format: yaml
  label: PicChat Public API
  slug: picchat-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picchat-io/openapi/_ae-authored/picchat-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PicChat Authentication
name_suffix: Authentication
oauth_flows: []
overview: PicChat declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PicChat
provider_slug: picchat-io
scheme_count: 2
schemes:
- applies_to:
  - PicChat Public API
  - PicChat Infra API
  description: 'One token per integration sent as Authorization: Bearer <token>. No login, session or refresh; the token is valid until deleted in the dashboard. It acts as the user who created it and inherits that user''s permission group and linked channels.'
  errors:
    forbidden: 403 API_V1_PERMISSION_DENIED
    invalid: 498 API_TOKEN_INVALID
    revoked: 498 API_TOKEN_REVOKED
  header: Authorization
  in: header
  name: bearerToken
  scheme: bearer
  token_types:
  - name: Token de integração
    where: Configurações → Integrações
  - name: Token pessoal
    where: Minha conta → Conectar ao Claude
  type: http
- applies_to:
  - PicChat MCP Server
  description: OAuth 2.1 with PKCE; the authorization screen is the PicChat dashboard and the grant creates a personal token listed under Minha conta → Conectar ao Claude.
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.picchat.io/authorize
      pkce: S256
      tokenUrl: https://mcp.picchat.io/token
  name: mcpOAuth
  registration_endpoint: https://mcp.picchat.io/register
  type: oauth2
slug: picchat-io-authentication
source_filename: picchat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.picchat.com.br/guias/autenticacao\n- https://docs.picchat.com.br/mcp/seguranca\n- https://mcp.picchat.io/.well-known/oauth-authorization-server\ndocs: https://docs.picchat.com.br/guias/autenticacao\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - PicChat Public API\n  - PicChat Infra API\n  description: 'One token per integration sent as Authorization: Bearer <token>. No login, session or refresh; the token is valid until deleted in the dashboard. It acts as the user who created it and inherits\n    that user''s permission group and linked channels.'\n  token_types:\n  - name: Token de integração\n    where: Configurações → Integrações\n  - name: Token pessoal\n    where: Minha conta → Conectar ao Claude\n  errors:\n    invalid: 498 API_TOKEN_INVALID\n    revoked: 498 API_TOKEN_REVOKED\n    forbidden: 403 API_V1_PERMISSION_DENIED\n- name:\
  \ mcpOAuth\n  type: oauth2\n  applies_to:\n  - PicChat MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.picchat.io/authorize\n      tokenUrl: https://mcp.picchat.io/token\n      pkce: S256\n  registration_endpoint: https://mcp.picchat.io/register\n  description: OAuth 2.1 with PKCE; the authorization screen is the PicChat dashboard and the grant creates a personal token listed under Minha conta → Conectar ao Claude.\nnote: The API answers 498 (not 401) for a missing, invalid or revoked token.\n"
source_yaml_url: https://artifacts.apis.io/picchat-io/authentication/picchat-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- WhatsApp
- Messaging
- Customer Service
- MCP
- Conversational AI
- CRM
- Brazil
---
