---
anonymous_access: true
api_key_in: []
api_specs:
- filename: tilo-api-openapi-generated.yml
  format: yaml
  label: Tilo API
  slug: tilo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilo/openapi/_ae-authored/tilo-api-openapi-generated.yml
- filename: tilo-app-registry-openapi-generated.yml
  format: yaml
  label: Tilo App Registry
  slug: tilo-app-registry
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilo/openapi/_ae-authored/tilo-app-registry-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tilo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tilo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Tilo
provider_slug: tilo
scheme_count: 3
schemes:
- applies_to: https://api.tilo.sh (Tilo API)
  env_var: TILO_API_KEY
  format: Bearer tilo_sk_…
  header: Authorization
  name: api-key
  note: A key is a grant to the account or one workspace; it expires and can be revoked, and account/keys#mint makes a narrower grant with an expiry no later than the caller's. Revoking a key ends every key minted from it.
  scheme: bearer
  type: http
- applies_to: https://mcp.tilo.sh/mcp (Tilo MCP Server)
  authorization_url: https://mcp.tilo.sh/authorize
  evidence: https://mcp.tilo.sh/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce: S256
  registration_url: https://mcp.tilo.sh/register
  revocation_url: https://mcp.tilo.sh/revoke
  scopes:
  - mcp
  token_url: https://mcp.tilo.sh/token
  type: oauth2
- name: local-daemon
  note: On a Tilo desktop the routes are served on $XDG_RUNTIME_DIR/tilo-session/api.sock by the computer's daemon, so a call needs no Authorization.
  type: none
slug: tilo-authentication
source_filename: tilo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Tilo authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://code.tilo.so/tilo/tilo/src/branch/main/docs/developers/api.md\ndocs: https://code.tilo.so/tilo/tilo/src/branch/main/docs/developers/api.md\nschemes:\n- name: api-key\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Bearer tilo_sk_…'\n  env_var: TILO_API_KEY\n  applies_to: https://api.tilo.sh (Tilo API)\n  note: A key is a grant to the account or one workspace; it expires and can be revoked, and account/keys#mint makes a narrower grant with an expiry no later than the caller's. Revoking a key ends every key minted from it.\n- name: mcp-oauth\n  type: oauth2\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  authorization_url: https://mcp.tilo.sh/authorize\n  token_url: https://mcp.tilo.sh/token\n  registration_url: https://mcp.tilo.sh/register\n  revocation_url: https://mcp.tilo.sh/revoke\n  scopes: [mcp]\n  applies_to: https://mcp.tilo.sh/mcp (Tilo MCP Server)\n\
  \  evidence: https://mcp.tilo.sh/.well-known/oauth-authorization-server\n- name: local-daemon\n  type: none\n  note: On a Tilo desktop the routes are served on $XDG_RUNTIME_DIR/tilo-session/api.sock by the computer's daemon, so a call needs no Authorization.\n"
source_yaml_url: https://artifacts.apis.io/tilo/authentication/tilo-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Operating System
- AI Agents
- MCP
- Collaboration
- Open Source
- Developer Tools
- Workspace
- Linux
---
