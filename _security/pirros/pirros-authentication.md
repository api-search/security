---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pirros-authentication-api-openapi.yml
  format: yaml
  label: Pirros Authentication API
  slug: pirros-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-authentication-api-openapi.yml
- filename: pirros-details-api-openapi.yml
  format: yaml
  label: Pirros Details API
  slug: pirros-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-details-api-openapi.yml
- filename: pirros-downloads-api-openapi.yml
  format: yaml
  label: Pirros Downloads API
  slug: pirros-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-downloads-api-openapi.yml
- filename: pirros-families-api-openapi.yml
  format: yaml
  label: Pirros Families API
  slug: pirros-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-families-api-openapi.yml
- filename: pirros-stashes-api-openapi.yml
  format: yaml
  label: Pirros Stashes API
  slug: pirros-stashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-stashes-api-openapi.yml
- filename: pirros-tags-api-openapi.yml
  format: yaml
  label: Pirros Tags API
  slug: pirros-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-tags-api-openapi.yml
- filename: pirros-workspaces-api-openapi.yml
  format: yaml
  label: Pirros Workspaces API
  slug: pirros-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-workspaces-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pirros Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
- authorizationCode
overview: Pirros secures its APIs with oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials and authorizationCode flow(s).
provider_name: Pirros
provider_slug: pirros
scheme_count: 2
schemes:
- description: OAuth 2.0 client-credentials flow for the External API. "There are no user logins, no browser redirects, and no refresh tokens — just a server-to-server exchange of client ID + secret for a short-lived JWT." Token lifetime 1 hour; send an Authorization Bearer access token on every /v1/* request. Credentials are issued and revoked by a firm admin under Settings → API Keys; revocation is immediate (next call fails 401 invalid_token).
  flows:
  - flow: clientCredentials
    refresh_tokens: false
    scopes: 0
    tokenUrl: https://auth.pirros.com/oauth/token
    token_endpoint_auth_methods:
    - client_secret_post
    token_lifetime_seconds: 3600
  name: oauth2
  revocation: https://auth.pirros.com/oauth/revoke
  sources:
  - openapi/pirros-openapi.yml
  - https://help.pirros.com/en/articles/15426803-pirros-external-api-developer-guide
  type: oauth2
- description: The hosted Pirros MCP server (https://external-api.pirros.com/mcp) is an OAuth-protected resource; unauthenticated requests return 401 with WWW-Authenticate Bearer resource_metadata pointing at the protected-resource document. Clients sign in through auth.pirros.com with a client ID (and, except Codex, a client secret) issued by the firm admin; PKCE S256 supported.
  flows:
  - authorizationUrl: https://auth.pirros.com/oauth/authorize
    flow: authorizationCode
    pkce: S256
    refreshUrl: https://auth.pirros.com/oauth/token
    scopes: 2
    tokenUrl: https://auth.pirros.com/oauth/token
  name: pirros-mcp-oauth
  sources:
  - https://external-api.pirros.com/.well-known/oauth-protected-resource
  - https://external-api.pirros.com/.well-known/oauth-authorization-server
  - https://help.pirros.com/en/articles/17456710-connect-your-ai-assistant-to-pirros-claude-chatgpt-copilot-cursor-codex
  type: oauth2
slug: pirros-authentication
source_filename: pirros-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://help.pirros.com/en/articles/15426803-pirros-external-api-developer-guide\ndocs: https://help.pirros.com/en/articles/15426802-set-up-api-access-for-your-firm\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.0 client-credentials flow for the External API. \"There are no user logins, no browser redirects, and no refresh\n    tokens — just a server-to-server exchange of client ID + secret for a short-lived JWT.\" Token lifetime 1 hour; send\n    an Authorization Bearer access token on every /v1/* request. Credentials are issued and revoked by a firm admin under\n    Settings → API Keys; revocation is immediate (next call fails 401 invalid_token).\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.pirros.com/oauth/token\n    scopes: 0\n    token_lifetime_seconds: 3600\n    refresh_tokens: false\n\
  \    token_endpoint_auth_methods: [client_secret_post]\n  revocation: https://auth.pirros.com/oauth/revoke\n  sources:\n  - openapi/pirros-openapi.yml\n  - https://help.pirros.com/en/articles/15426803-pirros-external-api-developer-guide\n- name: pirros-mcp-oauth\n  type: oauth2\n  description: The hosted Pirros MCP server (https://external-api.pirros.com/mcp) is an OAuth-protected resource; unauthenticated\n    requests return 401 with WWW-Authenticate Bearer resource_metadata pointing at the protected-resource document. Clients sign in\n    through auth.pirros.com with a client ID (and, except Codex, a client secret) issued by the firm admin; PKCE S256 supported.\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.pirros.com/oauth/authorize\n    tokenUrl: https://auth.pirros.com/oauth/token\n    refreshUrl: https://auth.pirros.com/oauth/token\n    scopes: 2\n    pkce: S256\n  sources:\n  - https://external-api.pirros.com/.well-known/oauth-protected-resource\n  -\
  \ https://external-api.pirros.com/.well-known/oauth-authorization-server\n  - https://help.pirros.com/en/articles/17456710-connect-your-ai-assistant-to-pirros-claude-chatgpt-copilot-cursor-codex\n"
source_yaml_url: https://artifacts.apis.io/pirros/authentication/pirros-authentication.yml
summary_line: oauth2 · 2 schemes
tags:
- Company
- Architecture
- Engineering
- Revit
- BIM
- Construction
- AI Agents
- MCP
---
