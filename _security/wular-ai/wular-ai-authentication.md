---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wular-ai-events-api-openapi.yml
  format: yaml
  label: Wular Events API
  slug: wular-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-events-api-openapi.yml
- filename: wular-ai-me-api-openapi.yml
  format: yaml
  label: Wular Me API
  slug: wular-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-me-api-openapi.yml
- filename: wular-ai-organizations-api-openapi.yml
  format: yaml
  label: Wular Organizations API
  slug: wular-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-organizations-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Wular Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Wular secures its APIs with http and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Wular
provider_slug: wular-ai
scheme_count: 4
schemes:
- client_registration: 'The client ID is the https URL of a JSON metadata document the app serves (client_id must equal the file''s own URL); `token_endpoint_auth_method` none. Dynamic client registration is not supported. "There is nothing to sign up for: no account, no keys, no registration."'
  errors:
  - body: '{ "error": "invalid_token" }'
    status: 401
  - body: '{ "error": "insufficient_scope" }'
    status: 403
  flows:
  - authorizationUrl: https://auth.wular.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://auth.wular.ai/api/auth/oauth2/token
  name: OAuth2
  pkce: S256 required in test mode and for MCP clients.
  sources:
  - openapi/wular-ai-auth-openapi.yml
  - https://auth.wular.ai/docs/workspaces-api
  type: oauth2
  usage: 'Workspaces API. The user''s access token as `Authorization: Bearer $ACCESS_TOKEN`; the token must carry the endpoint''s scope and be issued for `resource=https://auth.wular.ai/api` (or `https://auth.wular.ai/test/api` in test mode).'
- description: 'A workspace Admin API key: wular_sk_ followed by 43 characters.'
  name: AdminApiKey
  scheme: bearer
  sources:
  - openapi/wular-ai-auth-openapi.yml
  - https://auth.wular.ai/docs/admin-api
  type: http
  usage: 'Admin API, server-to-server, `Authorization: Bearer $WULAR_API_KEY`. Off until a workspace owner turns it on under Settings; the key is shown once, answers for one workspace, "New key" replaces it at once, "Turn off" deletes it. Test key is `wular_sk_test`.'
- description: 'Agents sign in with `wular id sign-in <url>`; for an API the command prints a token for that API lasting 5 minutes (`sub` is the agent ID, with `agent: true`, `owner`, `org`). Agents get no refresh token. Agent tokens are refused by the MCP server.'
  documented_only: true
  name: AgentToken
  sources:
  - https://auth.wular.ai/docs/agents
  type: oauth2
- description: 'Remote MCP at <issuer>/mcp. Unauthenticated workspace-tool calls answer 401 with `WWW-Authenticate: Bearer resource_metadata="<issuer>/.well-known/oauth-protected-resource/mcp"`; authorization server metadata at `<issuer>/.well-known/oauth-authorization-server`; client sends resource=<issuer>/mcp and PKCE S256.'
  documented_only: true
  name: MCP
  sources:
  - https://auth.wular.ai/docs/mcp
  type: oauth2
slug: wular-ai-authentication
source_filename: wular-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://auth.wular.ai/docs/workspaces-api\ndocs: https://auth.wular.ai/docs/workspaces-api\ndocs_pages:\n- https://auth.wular.ai/docs/quickstart\n- https://auth.wular.ai/docs/workspaces-api\n- https://auth.wular.ai/docs/admin-api\n- https://auth.wular.ai/docs/agents\n- https://auth.wular.ai/docs/mcp\n- https://auth.wular.ai/docs/test-mode\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  issuer: https://auth.wular.ai\n  test_issuer: https://auth.wular.ai/test\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.wular.ai/api/auth/oauth2/authorize\n    tokenUrl: https://auth.wular.ai/api/auth/oauth2/token\n    scopes: 1\n  usage: 'Workspaces API. The user''s access token as `Authorization: Bearer $ACCESS_TOKEN`; the token must carry the endpoint''s scope and be issued for `resource=https://auth.wular.ai/api` (or `https://auth.wular.ai/test/api`\
  \ in test mode).'\n  client_registration: 'The client ID is the https URL of a JSON metadata document the app serves (client_id must equal the file''s own URL); `token_endpoint_auth_method` none. Dynamic client registration is not supported. \"There is nothing to sign up for: no account, no keys, no registration.\"'\n  pkce: 'S256 required in test mode and for MCP clients.'\n  errors:\n  - {status: 401, body: '{ \"error\": \"invalid_token\" }'}\n  - {status: 403, body: '{ \"error\": \"insufficient_scope\" }'}\n  sources:\n  - openapi/wular-ai-auth-openapi.yml\n  - https://auth.wular.ai/docs/workspaces-api\n- name: AdminApiKey\n  type: http\n  scheme: bearer\n  description: 'A workspace Admin API key: wular_sk_ followed by 43 characters.'\n  usage: 'Admin API, server-to-server, `Authorization: Bearer $WULAR_API_KEY`. Off until a workspace owner turns it on under Settings; the key is shown once, answers for one workspace, \"New key\" replaces it at once, \"Turn off\" deletes it. Test key\
  \ is `wular_sk_test`.'\n  sources:\n  - openapi/wular-ai-auth-openapi.yml\n  - https://auth.wular.ai/docs/admin-api\n- name: AgentToken\n  type: oauth2\n  documented_only: true\n  description: 'Agents sign in with `wular id sign-in <url>`; for an API the command prints a token for that API lasting 5 minutes (`sub` is the agent ID, with `agent: true`, `owner`, `org`). Agents get no refresh token. Agent tokens are refused by the MCP server.'\n  sources:\n  - https://auth.wular.ai/docs/agents\n- name: MCP\n  type: oauth2\n  documented_only: true\n  description: 'Remote MCP at <issuer>/mcp. Unauthenticated workspace-tool calls answer 401 with `WWW-Authenticate: Bearer resource_metadata=\"<issuer>/.well-known/oauth-protected-resource/mcp\"`; authorization server metadata at `<issuer>/.well-known/oauth-authorization-server`; client sends resource=<issuer>/mcp and PKCE S256.'\n  sources:\n  - https://auth.wular.ai/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/wular-ai/authentication/wular-ai-authentication.yml
summary_line: http/oauth2 · 4 schemes
tags:
- Company
- Authentication
- OpenID Connect
- Identity
- AI Agents
- MCP
- Data Platform
- Self-Hosted
---
