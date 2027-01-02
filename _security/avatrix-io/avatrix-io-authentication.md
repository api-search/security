---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: avatrix-io-arquivos-api-openapi.yml
  format: yaml
  label: Avatrix Arquivos API
  slug: avatrix-io-arquivos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-arquivos-api-openapi.yml
- filename: avatrix-io-audio-api-openapi.yml
  format: yaml
  label: Avatrix Áudio API
  slug: avatrix-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-audio-api-openapi.yml
- filename: avatrix-io-catalogo-api-openapi.yml
  format: yaml
  label: Avatrix Catálogo API
  slug: avatrix-io-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-catalogo-api-openapi.yml
- filename: avatrix-io-chat-api-openapi.yml
  format: yaml
  label: Avatrix Chat API
  slug: avatrix-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-chat-api-openapi.yml
- filename: avatrix-io-imagem-api-openapi.yml
  format: yaml
  label: Avatrix Imagem API
  slug: avatrix-io-imagem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-imagem-api-openapi.yml
- filename: avatrix-io-influencers-api-openapi.yml
  format: yaml
  label: Avatrix Influencers API
  slug: avatrix-io-influencers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-influencers-api-openapi.yml
- filename: avatrix-io-leitura-api-openapi.yml
  format: yaml
  label: Avatrix Leitura API
  slug: avatrix-io-leitura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-leitura-api-openapi.yml
- filename: avatrix-io-pagamentos-api-openapi.yml
  format: yaml
  label: Avatrix Pagamentos API
  slug: avatrix-io-pagamentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-pagamentos-api-openapi.yml
- filename: avatrix-io-paginas-api-openapi.yml
  format: yaml
  label: Avatrix Páginas API
  slug: avatrix-io-paginas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-paginas-api-openapi.yml
- filename: avatrix-io-piloto-api-openapi.yml
  format: yaml
  label: Avatrix Piloto API
  slug: avatrix-io-piloto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-piloto-api-openapi.yml
- filename: avatrix-io-social-api-openapi.yml
  format: yaml
  label: Avatrix Social API
  slug: avatrix-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-social-api-openapi.yml
- filename: avatrix-io-studio-api-openapi.yml
  format: yaml
  label: Avatrix Studio API
  slug: avatrix-io-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-studio-api-openapi.yml
- filename: avatrix-io-tokens-api-openapi.yml
  format: yaml
  label: Avatrix Tokens API
  slug: avatrix-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-tokens-api-openapi.yml
- filename: avatrix-io-util-api-openapi.yml
  format: yaml
  label: Avatrix Util API
  slug: avatrix-io-util-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-util-api-openapi.yml
- filename: avatrix-io-video-api-openapi.yml
  format: yaml
  label: Avatrix Vídeo API
  slug: avatrix-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-video-api-openapi.yml
- filename: avatrix-io-vozes-api-openapi.yml
  format: yaml
  label: Avatrix Vozes API
  slug: avatrix-io-vozes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-vozes-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Avatrix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Avatrix secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Avatrix
provider_slug: avatrix-io
scheme_count: 3
schemes:
- bearerFormat: Avatrix personal access token
  description: Token pessoal com prefixo av_.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/avatrix-io-openapi.yml
  type: http
- description: Sessão do painel; não é um token Bearer da API.
  in: cookie
  name: sessionCookie
  parameter: next-auth.session-token
  sources:
  - openapi/avatrix-io-openapi.yml
  type: apiKey
- description: OAuth 2.1 authorization code + PKCE for the remote MCP server (from the served authorization-server metadata).
  flows:
    authorizationCode:
      authorizationUrl: https://avatrix.io/oauth/authorize
      scopes:
        mcp: MCP access
        offline_access: refresh tokens
      tokenUrl: https://avatrix.io/oauth/token
  name: mcpOAuth
  sources:
  - https://avatrix.io/.well-known/oauth-authorization-server
  type: oauth2
slug: avatrix-io-authentication
source_filename: avatrix-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://avatrix.io/api/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Avatrix personal access token\n  description: Token pessoal com prefixo av_.\n  sources:\n  - openapi/avatrix-io-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: next-auth.session-token\n  description: Sessão do painel; não é um token Bearer da API.\n  sources:\n  - openapi/avatrix-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  description: OAuth 2.1 authorization code + PKCE for the remote MCP server (from the served authorization-server metadata).\n  flows:\n    authorizationCode:\n      authorizationUrl: https://avatrix.io/oauth/authorize\n      tokenUrl: https://avatrix.io/oauth/token\n      scopes:\n        mcp: MCP access\n        offline_access: refresh tokens\n  sources:\n  - https://avatrix.io/.well-known/oauth-authorization-server\n\
  docs: https://avatrix.io/api/docs/authentication\ntoken_format: av_<64 hex> (67 caracteres no total), shown once at creation\ntoken_management: Created, listed and revoked by the logged-in user in the dashboard at /account/tokens (name, scopes, optional expiry); not via the public API.\npublic_endpoints:\n- GET /api/v1/plans\n- GET /api/v1/health\nerrors:\n  missing_or_invalid: 401 UNAUTHORIZED\n  missing_scope: 403 FORBIDDEN\ncors: false\nmcp_oauth:\n  resource: https://avatrix.io/mcp\n  issuer: https://avatrix.io\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: true\n  scopes:\n  - mcp\n  - offline_access\n  source: https://avatrix.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/avatrix-io/authentication/avatrix-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Artificial Intelligence
- Generative AI
- AI Influencers
- Image Generation
- Video Generation
- Voice
- Text-to-Speech
- UGC
- Social Media
- MCP
- Brazil
---
