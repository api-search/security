---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kelma-io-account-api-openapi.yml
  format: yaml
  label: Kelma Account API
  slug: kelma-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-account-api-openapi.yml
- filename: kelma-io-applications-api-openapi.yml
  format: yaml
  label: Kelma Applications API
  slug: kelma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-applications-api-openapi.yml
- filename: kelma-io-backups-api-openapi.yml
  format: yaml
  label: Kelma Backups API
  slug: kelma-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-backups-api-openapi.yml
- filename: kelma-io-cache-performance-api-openapi.yml
  format: yaml
  label: Kelma Cache & performance API
  slug: kelma-io-cache-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cache-performance-api-openapi.yml
- filename: kelma-io-collaborators-api-openapi.yml
  format: yaml
  label: Kelma Collaborators API
  slug: kelma-io-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-collaborators-api-openapi.yml
- filename: kelma-io-credentials-api-openapi.yml
  format: yaml
  label: Kelma Credentials API
  slug: kelma-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-credentials-api-openapi.yml
- filename: kelma-io-cron-jobs-api-openapi.yml
  format: yaml
  label: Kelma Cron jobs API
  slug: kelma-io-cron-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cron-jobs-api-openapi.yml
- filename: kelma-io-databases-api-openapi.yml
  format: yaml
  label: Kelma Databases API
  slug: kelma-io-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-databases-api-openapi.yml
- filename: kelma-io-dns-api-openapi.yml
  format: yaml
  label: Kelma DNS API
  slug: kelma-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-dns-api-openapi.yml
- filename: kelma-io-domains-api-openapi.yml
  format: yaml
  label: Kelma Domains API
  slug: kelma-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-domains-api-openapi.yml
- filename: kelma-io-git-api-openapi.yml
  format: yaml
  label: Kelma Git API
  slug: kelma-io-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-git-api-openapi.yml
- filename: kelma-io-monitoring-reports-api-openapi.yml
  format: yaml
  label: Kelma Monitoring & reports API
  slug: kelma-io-monitoring-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-monitoring-reports-api-openapi.yml
- filename: kelma-io-push-to-live-api-openapi.yml
  format: yaml
  label: Kelma Push to live API
  slug: kelma-io-push-to-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-push-to-live-api-openapi.yml
- filename: kelma-io-redirects-api-openapi.yml
  format: yaml
  label: Kelma Redirects API
  slug: kelma-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-redirects-api-openapi.yml
- filename: kelma-io-security-api-openapi.yml
  format: yaml
  label: Kelma Security API
  slug: kelma-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-security-api-openapi.yml
- filename: kelma-io-sites-api-openapi.yml
  format: yaml
  label: Kelma Sites API
  slug: kelma-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-sites-api-openapi.yml
- filename: kelma-io-terminal-api-openapi.yml
  format: yaml
  label: Kelma Terminal API
  slug: kelma-io-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-terminal-api-openapi.yml
- filename: kelma-io-wordpress-api-openapi.yml
  format: yaml
  label: Kelma Word Press API
  slug: kelma-io-wordpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-wordpress-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Kelma Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kelma secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Kelma
provider_slug: kelma-io
scheme_count: 2
schemes:
- bearerFormat: kelma_…
  description: Create a token in the Kelma Panel under **Profile → API tokens**.
  header: 'Authorization: Bearer kelma_…'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/kelma-io-openapi.yml
  - https://kelma.io/knowledge-base/kelma-api-and-api-tokens/
  storage_note: Kelma shows a token only once and stores only a fingerprint of it.
  token_options:
    abilities: per-area read and write abilities (see scopes/kelma-io-scopes.yml)
    expiry: 30 days, 90 days, 1 year or never
    max_tokens: 25
    sites: all your sites, or just one
  type: http
- applies_to: MCP server https://api.kelma.io/mcp (Claude, ChatGPT, Cursor, VS Code connectors)
  description: 'Kelma implements the MCP authorization spec: OAuth 2.1 authorization code with PKCE (S256), dynamic client registration (RFC 7591) and rotating refresh tokens. Access tokens last one hour; refresh tokens last 90 days and change on every use. Not declared as a securityScheme in the OpenAPI; documented in its info.description and the authorization server metadata.'
  discovery:
    authorization_server_metadata: https://api.kelma.io/.well-known/oauth-authorization-server
    protected_resource_metadata: https://api.kelma.io/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://dash.kelma.io/oauth/authorize
      pkce: S256
      registrationUrl: https://api.kelma.io/oauth/register
      revocationUrl: https://api.kelma.io/oauth/revoke
      tokenUrl: https://api.kelma.io/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  scopes: scopes/kelma-io-scopes.yml
  sources:
  - https://api.kelma.io/.well-known/oauth-authorization-server
  - https://kelma.io/knowledge-base/connect-ai-assistants-to-kelma-with-mcp/
  token_endpoint_auth_methods_supported:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: kelma-io-authentication
source_filename: kelma-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://kelma.io/knowledge-base/kelma-api-and-api-tokens/\ndocs: https://kelma.io/knowledge-base/kelma-api-and-api-tokens/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: kelma_…\n  description: Create a token in the Kelma Panel under **Profile → API tokens**.\n  header: 'Authorization: Bearer kelma_…'\n  token_options:\n    sites: all your sites, or just one\n    expiry: 30 days, 90 days, 1 year or never\n    abilities: per-area read and write abilities (see scopes/kelma-io-scopes.yml)\n    max_tokens: 25\n  storage_note: Kelma shows a token only once and stores only a fingerprint of it.\n  sources:\n  - openapi/kelma-io-openapi.yml\n  - https://kelma.io/knowledge-base/kelma-api-and-api-tokens/\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://api.kelma.io/mcp (Claude, ChatGPT, Cursor, VS Code connectors)\n  description: >-\n    Kelma\
  \ implements the MCP authorization spec: OAuth 2.1 authorization code with PKCE (S256),\n    dynamic client registration (RFC 7591) and rotating refresh tokens. Access tokens last one\n    hour; refresh tokens last 90 days and change on every use. Not declared as a securityScheme\n    in the OpenAPI; documented in its info.description and the authorization server metadata.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://dash.kelma.io/oauth/authorize\n      tokenUrl: https://api.kelma.io/oauth/token\n      revocationUrl: https://api.kelma.io/oauth/revoke\n      registrationUrl: https://api.kelma.io/oauth/register\n      pkce: S256\n  grant_types_supported: [authorization_code, refresh_token]\n  token_endpoint_auth_methods_supported: [none, client_secret_post, client_secret_basic]\n  discovery:\n    protected_resource_metadata: https://api.kelma.io/.well-known/oauth-protected-resource\n    authorization_server_metadata: https://api.kelma.io/.well-known/oauth-authorization-server\n\
  \  scopes: scopes/kelma-io-scopes.yml\n  sources:\n  - https://api.kelma.io/.well-known/oauth-authorization-server\n  - https://kelma.io/knowledge-base/connect-ai-assistants-to-kelma-with-mcp/\n"
source_yaml_url: https://artifacts.apis.io/kelma-io/authentication/kelma-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- WordPress
- WooCommerce
- Hosting
- Cloud
- MCP
- Middle East
- AI Agents
---
