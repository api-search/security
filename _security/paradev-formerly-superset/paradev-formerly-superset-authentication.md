---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paradev-formerly-superset-discovery-api-openapi.yml
  format: yaml
  label: Paradev Discovery API
  slug: paradev-formerly-superset-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradev-formerly-superset/openapi/paradev-formerly-superset-discovery-api-openapi.yml
- filename: paradev-formerly-superset-mcp-api-openapi.yml
  format: yaml
  label: Paradev MCP API
  slug: paradev-formerly-superset-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradev-formerly-superset/openapi/paradev-formerly-superset-mcp-api-openapi.yml
- filename: paradev-formerly-superset-oauth-api-openapi.yml
  format: yaml
  label: Paradev OAuth API
  slug: paradev-formerly-superset-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradev-formerly-superset/openapi/paradev-formerly-superset-oauth-api-openapi.yml
auth_types: []
description: OAuth 2.1 authorization code + PKCE with RFC 7591 dynamic client registration (recommended for agents; the user approves in a browser), or a user-issued Paradev API key sent as a Bearer token for headless/CI use. Tokens are scoped to the active organization.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Paradev Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paradev declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Paradev
provider_slug: paradev-formerly-superset
scheme_count: 3
schemes:
- authorization_url: https://api.paradev.com/api/auth/oauth2/authorize
  dynamic_client_registration: RFC 7591 at https://api.paradev.com/api/auth/oauth2/register; public clients with token_endpoint_auth_method none
  flows:
  - authorization_code
  name: oauth2
  note: The spec declares the pre-rename host api.superset.sh for these URLs; the authorization server metadata at api.paradev.com names api.paradev.com. Identity assertions (id-jag) are not yet supported per auth.md.
  pkce: required (S256)
  revocation_url: https://api.paradev.com/api/auth/oauth2/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  scopes_ref: scopes/paradev-formerly-superset-scopes.yml
  token_url: https://api.paradev.com/api/auth/oauth2/token
  type: oauth2
  userinfo_url: https://api.paradev.com/api/auth/oauth2/userinfo
- description: Paradev API key (sk_live_…; the CLI env-vars page also names sk_test_…) or OAuth 2.1 access token in the Authorization header.
  env_vars:
  - PARADEV_API_KEY (SDK)
  - PARADEV_ORGANIZATION_ID (SDK)
  - SUPERSET_API_KEY (CLI)
  how_to_obtain: Paradev app -> Settings -> API Keys -> Create API Key; shown once.
  name: bearerAuth
  scheme: bearer
  type: http
  warning: API keys grant full access to your organization.
- description: Per-automation bearer token for POST /api/automations/webhook/<automationId>; starts with sset_wh_, shown once, regenerating revokes the old one.
  name: automation webhook token
  source: https://docs.paradev.com/recipes/webhook-runs
  type: webhook-token
slug: paradev-formerly-superset-authentication
source_filename: paradev-formerly-superset-authentication.yml
source_heading: Authentication Profile
source_url: https://paradev.com/auth.md
source_yaml: "name: Paradev authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://paradev.com/auth.md\nsources:\n- https://paradev.com/auth.md\n- https://docs.paradev.com/mcp-server\n- https://api.paradev.com/openapi.json\n- https://api.paradev.com/.well-known/oauth-protected-resource\n- https://api.paradev.com/.well-known/oauth-authorization-server\n- https://docs.paradev.com/cli/getting-started\n- https://docs.paradev.com/cli/env-vars\n- https://docs.paradev.com/cli/getting-started.md\n- https://docs.paradev.com/sdk/getting-started.md\n- https://docs.paradev.com/sdk/getting-started\ndocs: https://paradev.com/auth.md\ndescription: OAuth 2.1 authorization code + PKCE with RFC 7591 dynamic client registration (recommended for agents; the user approves in a browser), or a user-issued Paradev API key sent as a Bearer token\n  for headless/CI use. Tokens are scoped to the active organization.\ndiscovery:\n  www_authenticate: Bearer realm=\"superset\", resource_metadata=\"\
  https://api.paradev.com/.well-known/oauth-protected-resource/mcp\"\n  protected_resource_metadata: https://api.paradev.com/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://api.paradev.com/.well-known/oauth-authorization-server\n  observed: 401 on anonymous POST https://api.paradev.com/mcp (2026-12-23)\nschemes:\n- type: oauth2\n  name: oauth2\n  flows:\n  - authorization_code\n  pkce: required (S256)\n  dynamic_client_registration: RFC 7591 at https://api.paradev.com/api/auth/oauth2/register; public clients with token_endpoint_auth_method none\n  authorization_url: https://api.paradev.com/api/auth/oauth2/authorize\n  token_url: https://api.paradev.com/api/auth/oauth2/token\n  revocation_url: https://api.paradev.com/api/auth/oauth2/revoke\n  userinfo_url: https://api.paradev.com/api/auth/oauth2/userinfo\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  scopes_ref: scopes/paradev-formerly-superset-scopes.yml\n  note: The spec declares the\
  \ pre-rename host api.superset.sh for these URLs; the authorization server metadata at api.paradev.com names api.paradev.com. Identity assertions (id-jag) are not yet supported\n    per auth.md.\n- type: http\n  scheme: bearer\n  name: bearerAuth\n  description: Paradev API key (sk_live_…; the CLI env-vars page also names sk_test_…) or OAuth 2.1 access token in the Authorization header.\n  how_to_obtain: Paradev app -> Settings -> API Keys -> Create API Key; shown once.\n  warning: API keys grant full access to your organization.\n  env_vars:\n  - PARADEV_API_KEY (SDK)\n  - PARADEV_ORGANIZATION_ID (SDK)\n  - SUPERSET_API_KEY (CLI)\n- type: webhook-token\n  name: automation webhook token\n  description: Per-automation bearer token for POST /api/automations/webhook/<automationId>; starts with sset_wh_, shown once, regenerating revokes the old one.\n  source: https://docs.paradev.com/recipes/webhook-runs\ncli:\n  type: oauth2\n  name: Paradev OAuth\n  evidence: The CLI starts a loopback callback\
  \ server on 127.0.0.1:51789 (or 51790 through 51793 if earlier ports are busy), opens your browser to the consent page, and stores a session token at ~/.paradev/config.json.\n  flows:\n  - authorization_code\n  how_to_obtain: Run `paradev auth login` which opens a browser to the consent page.\n"
source_yaml_url: https://artifacts.apis.io/paradev-formerly-superset/authentication/paradev-formerly-superset-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Coding Agents
- Developer Tools
- MCP
- Version Control
- Automation
- Open Source
- Agent Orchestration
---
