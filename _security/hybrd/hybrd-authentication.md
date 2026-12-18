---
anonymous_access: true
api_key_in: []
api_specs:
- filename: hybrd-content-api-openapi.yml
  format: yaml
  label: HYBRD Content API
  slug: hybrd-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybrd/openapi/hybrd-content-api-openapi.yml
- filename: hybrd-discovery-api-openapi.yml
  format: yaml
  label: HYBRD Discovery API
  slug: hybrd-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybrd/openapi/hybrd-discovery-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HYBRD Authentication
name_suffix: Authentication
oauth_flows: []
overview: HYBRD declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: HYBRD
provider_slug: hybrd
scheme_count: 2
schemes:
- applies_to: HYBRD Public Content API (https://www.hybrd.com/api/public)
  description: Unauthenticated JSON at `/api/public` — no login.
  evidence: https://www.hybrd.com/docs/agents.md
  name: none
  type: none
- applies_to: HYBRD MCP Server (https://mcp.hybrd.com/mcp)
  authorization_server_metadata: https://mcp.hybrd.com/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  description: OAuth 2.1 with dynamic client registration and PKCE S256. Every request, including `tools/list`, requires a signed-in HYBRD account. No API keys or env vars ("None. Remote server; OAuth only.").
  endpoints:
    authorization: https://mcp.hybrd.com/authorize
    device_authorization: https://mcp.hybrd.com/device_authorization
    device_verification_page: https://app.hybrd.com/mcp/device
    registration: https://mcp.hybrd.com/register
    revocation: https://mcp.hybrd.com/revoke
    token: https://mcp.hybrd.com/token
  flows:
  - authorization_code (browser, PKCE S256; default and recommended)
  - urn:ietf:params:oauth:grant-type:device_code (RFC 8628 fallback for headless hosts)
  - refresh_token
  issuer: https://mcp.hybrd.com/
  name: hybrd-mcp-oauth
  probed:
  - status: 200
    url: https://mcp.hybrd.com/.well-known/oauth-authorization-server
  - status: 200
    url: https://mcp.hybrd.com/.well-known/oauth-protected-resource
  protected_resource_metadata: https://mcp.hybrd.com/.well-known/oauth-protected-resource
  resource: https://mcp.hybrd.com/mcp
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  token_lifecycle:
    access_token: about 1 hour (read `expires_in`)
    refresh_absolute_lifetime: 90 days
    refresh_idle_lifetime: 30 days
    resource_parameter: Send `resource=https://mcp.hybrd.com/mcp` on every token request, including the refresh-token grant.
    revocation: POST /revoke with `token` and `client_id`; revoking either token in a pair revokes both.
    rotation: Refresh tokens rotate and are single-use; reusing a consumed refresh token revokes the whole token family.
  type: oauth2
slug: hybrd-authentication
source_filename: hybrd-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: HYBRD authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://www.hybrd.com/resources/mcp-setup/skill.md\ndocs: https://www.hybrd.com/resources/mcp-token-refresh/skill.md\nschemes:\n- name: none\n  type: none\n  applies_to: HYBRD Public Content API (https://www.hybrd.com/api/public)\n  description: Unauthenticated JSON at `/api/public` — no login.\n  evidence: https://www.hybrd.com/docs/agents.md\n- name: hybrd-mcp-oauth\n  type: oauth2\n  applies_to: HYBRD MCP Server (https://mcp.hybrd.com/mcp)\n  description: OAuth 2.1 with dynamic client registration and PKCE S256. Every request, including `tools/list`, requires a signed-in HYBRD account. No API keys or env vars (\"None. Remote server; OAuth only.\").\n  bearer_methods: [header]\n  issuer: https://mcp.hybrd.com/\n  authorization_server_metadata: https://mcp.hybrd.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.hybrd.com/.well-known/oauth-protected-resource\n\
  \  resource: https://mcp.hybrd.com/mcp\n  endpoints:\n    registration: https://mcp.hybrd.com/register\n    authorization: https://mcp.hybrd.com/authorize\n    device_authorization: https://mcp.hybrd.com/device_authorization\n    token: https://mcp.hybrd.com/token\n    revocation: https://mcp.hybrd.com/revoke\n    device_verification_page: https://app.hybrd.com/mcp/device\n  flows:\n  - authorization_code (browser, PKCE S256; default and recommended)\n  - urn:ietf:params:oauth:grant-type:device_code (RFC 8628 fallback for headless hosts)\n  - refresh_token\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [none, private_key_jwt]\n  token_lifecycle:\n    access_token: about 1 hour (read `expires_in`)\n    refresh_idle_lifetime: 30 days\n    refresh_absolute_lifetime: 90 days\n    rotation: Refresh tokens rotate and are single-use; reusing a consumed refresh token revokes the whole token family.\n    resource_parameter: Send `resource=https://mcp.hybrd.com/mcp` on every token\
  \ request, including the refresh-token grant.\n    revocation: POST /revoke with `token` and `client_id`; revoking either token in a pair revokes both.\n  probed:\n  - url: https://mcp.hybrd.com/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://mcp.hybrd.com/.well-known/oauth-protected-resource\n    status: 200\nscopes_ref: scopes/hybrd-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/hybrd/authentication/hybrd-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fitness
- AI Coaching
- Training Plans
- Wearables
- Model Context Protocol
- Health
- Consumer
---
