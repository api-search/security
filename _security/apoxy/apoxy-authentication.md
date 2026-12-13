---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apoxy-reference-openapi-generated.yml
  format: yaml
  label: Apoxy Platform API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apoxy/openapi/_ae-authored/apoxy-reference-openapi-generated.yml
- filename: apoxy-clrk-openapi-generated.yml
  format: yaml
  label: Apoxy CLRK API
  slug: clrk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apoxy/openapi/_ae-authored/apoxy-clrk-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Apoxy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apoxy declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Apoxy
provider_slug: apoxy
scheme_count: 4
schemes:
- applies_to:
  - https://<project-id>.api.apoxy.dev
  - https://api.apoxy.dev/mcp
  description: Project-scoped API key created in the Apoxy console (Account Settings > API Keys). Multiple active keys are allowed and keys can carry expiration dates. Applies to the project API server and the MCP server.
  header: X-Apoxy-API-Key
  in: header
  name: ApoxyApiKey
  type: apiKey
- description: '`Authorization: Bearer <api-key>` is also accepted for backwards compatibility; X-Apoxy-API-Key is preferred because some MCP clients treat Authorization as an OAuth trigger.'
  name: BearerApiKey
  scheme: bearer
  type: http
- description: '`apoxy auth` opens a browser window to log in via the Apoxy Dashboard (https://dashboard.apoxy.dev).'
  name: CLI browser login
  type: interactive
- applies_to:
  - https://api.apoxy.dev/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://api.apoxy.dev/oauth/authorize
      scopes:
        mcp:query: Query the MCP server
      tokenUrl: https://api.apoxy.dev/oauth/token
  method: probed
  name: MCP OAuth
  pkce: S256
  registration_endpoint: https://api.apoxy.dev/oauth/register
  source: https://api.apoxy.dev/.well-known/oauth-authorization-server
  type: oauth2
slug: apoxy-authentication
source_filename: apoxy-authentication.yml
source_heading: Authentication Profile
source_url: https://apoxy.dev/docs/reference/mcp
source_yaml: "name: Apoxy authentication\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://apoxy.dev/docs/reference/mcp\ndocs: https://apoxy.dev/docs/reference/mcp#authentication\nsources:\n- https://apoxy.dev/docs/reference/mcp\n- https://apoxy.dev/docs/reference/metrics\n- https://apoxy.dev/docs/reference/cli\n- https://api.apoxy.dev/.well-known/oauth-authorization-server\nschemes:\n- name: ApoxyApiKey\n  type: apiKey\n  in: header\n  header: X-Apoxy-API-Key\n  description: Project-scoped API key created in the Apoxy console (Account Settings > API Keys). Multiple active keys are allowed and keys can\n    carry expiration dates. Applies to the project API server and the MCP server.\n  applies_to:\n  - https://<project-id>.api.apoxy.dev\n  - https://api.apoxy.dev/mcp\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer <api-key>` is also accepted for backwards compatibility; X-Apoxy-API-Key is preferred because some MCP\n    clients treat\
  \ Authorization as an OAuth trigger.'\n- name: CLI browser login\n  type: interactive\n  description: '`apoxy auth` opens a browser window to log in via the Apoxy Dashboard (https://dashboard.apoxy.dev).'\n- name: MCP OAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.apoxy.dev/oauth/authorize\n      tokenUrl: https://api.apoxy.dev/oauth/token\n      scopes:\n        mcp:query: Query the MCP server\n  pkce: S256\n  registration_endpoint: https://api.apoxy.dev/oauth/register\n  applies_to:\n  - https://api.apoxy.dev/mcp\n  source: https://api.apoxy.dev/.well-known/oauth-authorization-server\n  method: probed\nunauthenticated_response: 401 Unauthorized\noauth: true\n"
source_yaml_url: https://artifacts.apis.io/apoxy/authentication/apoxy-authentication.yml
summary_line: 4 schemes
tags:
- Company
- API Gateway
- Edge Computing
- Envoy
- Kubernetes
- Networking
- Tunneling
- MCP
- Observability
---
