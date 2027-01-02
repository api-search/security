---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paradigma-admin-api-openapi.yml
  format: yaml
  label: Paradigma Admin API
  slug: paradigma-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-admin-api-openapi.yml
- filename: paradigma-auth-api-openapi.yml
  format: yaml
  label: Paradigma Auth API
  slug: paradigma-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-auth-api-openapi.yml
- filename: paradigma-author-links-api-openapi.yml
  format: yaml
  label: Paradigma Author Links API
  slug: paradigma-author-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-author-links-api-openapi.yml
- filename: paradigma-blobs-api-openapi.yml
  format: yaml
  label: Paradigma Blobs API
  slug: paradigma-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-blobs-api-openapi.yml
- filename: paradigma-credits-api-openapi.yml
  format: yaml
  label: Paradigma Credits API
  slug: paradigma-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-credits-api-openapi.yml
- filename: paradigma-feedback-api-openapi.yml
  format: yaml
  label: Paradigma Feedback API
  slug: paradigma-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-feedback-api-openapi.yml
- filename: paradigma-graphs-api-openapi.yml
  format: yaml
  label: Paradigma Graphs API
  slug: paradigma-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-graphs-api-openapi.yml
- filename: paradigma-mcp-api-keys-api-openapi.yml
  format: yaml
  label: Paradigma MCP API Keys API
  slug: paradigma-mcp-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-keys-api-openapi.yml
- filename: paradigma-mcp-api-openapi.yml
  format: yaml
  label: Paradigma MCP API
  slug: paradigma-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-openapi.yml
- filename: paradigma-nodes-api-openapi.yml
  format: yaml
  label: Paradigma Nodes API
  slug: paradigma-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-nodes-api-openapi.yml
- filename: paradigma-repositories-api-openapi.yml
  format: yaml
  label: Paradigma Repositories API
  slug: paradigma-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-repositories-api-openapi.yml
- filename: paradigma-resources-api-openapi.yml
  format: yaml
  label: Paradigma Resources API
  slug: paradigma-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-resources-api-openapi.yml
- filename: paradigma-updates-api-openapi.yml
  format: yaml
  label: Paradigma Updates API
  slug: paradigma-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-updates-api-openapi.yml
auth_types: []
description: Authentication methods published for Flywheel (Paradigma).
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Paradigma Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paradigma declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Paradigma
provider_slug: paradigma
scheme_count: 3
schemes:
- evidence: 'curl -fsS -H "Authorization: Bearer $FLYWHEEL_API_KEY " " $FLYWHEEL_API /v1/auth/status"'
  expiry: Key end time returned in X-Flywheel-Api-Key-Expires-At and api_key_expires_at from GET /v1/auth/status; lifetime capped by FLYWHEEL_API_KEY_LIFETIME_LIMIT_DAYS (1-365 days, default 365).
  header: Authorization
  how_to_obtain: Run `npx @paradigma-inc/flywheel auth:login` to sign in again, which saves a new CLI key, or rotate the key in Settings › API.
  location: header
  name: Authorization
  spec_scheme: HTTPBearer (type http, scheme bearer) in openapi/paradigma-openapi.yml
  type: apiKey
- applies_to: MCP server https://flywheel.paradigma.inc/mcp-server
  authorization_url: https://flywheel.paradigma.inc/mcp-server/authorize
  evidence: https://flywheel.paradigma.inc/.well-known/oauth-authorization-server (HTTP 200)
  flow: authorizationCode with PKCE (S256), public clients (token_endpoint_auth_methods_supported none), client ID metadata documents supported
  grant_types:
  - authorization_code
  - refresh_token
  revocation_url: https://flywheel.paradigma.inc/mcp-server/revoke
  scopes:
  - read
  - write
  - compute
  session_lifetime: An OAuth sign-in lasts 90 days
  token_url: https://flywheel.paradigma.inc/mcp-server/token
  type: oauth2
- docs: https://docs.flywheel.paradigma.inc/cli/auth-login
  evidence: 'auth:login: Bootstrap API key auth through RFC 8628 device authorization flow.'
  name: RFC 8628 device authorization (CLI / setup)
  type: oauth2-device
slug: paradigma-authentication
source_filename: paradigma-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.flywheel.paradigma.inc/api-keys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local) + manual review\nsource: https://docs.flywheel.paradigma.inc/api-keys\nsources:\n- https://docs.flywheel.paradigma.inc/api-keys\n- https://docs.flywheel.paradigma.inc/api/mcp-api-keys/poll_mcp_api_key_setup_device_v1_auth_mcp_api_keys_setup_device_poll_post\n- https://docs.flywheel.paradigma.inc/api/mcp-api-keys/start_mcp_api_key_setup_device_v1_auth_mcp_api_keys_setup_device_start_post\n- https://docs.flywheel.paradigma.inc/cli/api-keys-create\n- https://docs.flywheel.paradigma.inc/mcp/setup\n- https://flywheel.paradigma.inc/.well-known/oauth-authorization-server\n- https://flywheel.paradigma.inc/.well-known/oauth-protected-resource/mcp-server\n- openapi/paradigma-openapi.yml\ndescription: Authentication methods published for Flywheel (Paradigma).\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'curl -fsS -H \"Authorization: Bearer $FLYWHEEL_API_KEY \" \" $FLYWHEEL_API /v1/auth/status\"\
  '\n  location: header\n  header: Authorization\n  how_to_obtain: \"Run `npx @paradigma-inc/flywheel auth:login` to sign in again, which saves a new CLI key, or rotate the key in Settings\\u202F\\u203A\\u202FAPI.\"\n  spec_scheme: HTTPBearer (type http, scheme bearer) in openapi/paradigma-openapi.yml\n  expiry: Key end time returned in X-Flywheel-Api-Key-Expires-At and api_key_expires_at from GET /v1/auth/status; lifetime capped by FLYWHEEL_API_KEY_LIFETIME_LIMIT_DAYS (1-365 days, default 365).\n- type: oauth2\n  applies_to: MCP server https://flywheel.paradigma.inc/mcp-server\n  flow: authorizationCode with PKCE (S256), public clients (token_endpoint_auth_methods_supported none), client ID metadata documents supported\n  authorization_url: https://flywheel.paradigma.inc/mcp-server/authorize\n  token_url: https://flywheel.paradigma.inc/mcp-server/token\n  revocation_url: https://flywheel.paradigma.inc/mcp-server/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n\
  \  - read\n  - write\n  - compute\n  session_lifetime: An OAuth sign-in lasts 90 days\n  evidence: https://flywheel.paradigma.inc/.well-known/oauth-authorization-server (HTTP 200)\n- type: oauth2-device\n  name: RFC 8628 device authorization (CLI / setup)\n  evidence: 'auth:login: Bootstrap API key auth through RFC 8628 device authorization flow.'\n  docs: https://docs.flywheel.paradigma.inc/cli/auth-login\nnote: API keys (Bearer) authenticate REST and MCP; MCP hosts can instead sign in with OAuth 2.0 authorization code + PKCE, advertised by RFC 9728 protected-resource and RFC 8414 authorization-server metadata on flywheel.paradigma.inc.\ndocs: https://docs.flywheel.paradigma.inc/api-keys\n"
source_yaml_url: https://artifacts.apis.io/paradigma/authentication/paradigma-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Research
- Scientific Discovery
- Knowledge Graph
- MCP
- Agents
- Compute
---
