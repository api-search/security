---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dinglebear-ai-admin-api-openapi.yml
  format: yaml
  label: dingleBEAR Admin API
  slug: dinglebear-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-admin-api-openapi.yml
- filename: dinglebear-ai-artifacts-api-openapi.yml
  format: yaml
  label: dingleBEAR Artifacts API
  slug: dinglebear-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-artifacts-api-openapi.yml
- filename: dinglebear-ai-codex-control-api-openapi.yml
  format: yaml
  label: dingleBEAR Codex Control API
  slug: dinglebear-ai-codex-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-codex-control-api-openapi.yml
- filename: dinglebear-ai-discovery-api-openapi.yml
  format: yaml
  label: dingleBEAR Discovery API
  slug: dinglebear-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-discovery-api-openapi.yml
- filename: dinglebear-ai-exploration-api-openapi.yml
  format: yaml
  label: dingleBEAR Exploration API
  slug: dinglebear-ai-exploration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-exploration-api-openapi.yml
- filename: dinglebear-ai-graph-api-openapi.yml
  format: yaml
  label: dingleBEAR Graph API
  slug: dinglebear-ai-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-graph-api-openapi.yml
- filename: dinglebear-ai-jobs-api-openapi.yml
  format: yaml
  label: dingleBEAR Jobs API
  slug: dinglebear-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-jobs-api-openapi.yml
- filename: dinglebear-ai-memory-api-openapi.yml
  format: yaml
  label: dingleBEAR Memory API
  slug: dinglebear-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-memory-api-openapi.yml
- filename: dinglebear-ai-mobile-api-openapi.yml
  format: yaml
  label: dingleBEAR Mobile API
  slug: dinglebear-ai-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-mobile-api-openapi.yml
- filename: dinglebear-ai-projections-api-openapi.yml
  format: yaml
  label: dingleBEAR Projections API
  slug: dinglebear-ai-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-projections-api-openapi.yml
- filename: dinglebear-ai-providers-api-openapi.yml
  format: yaml
  label: dingleBEAR Providers API
  slug: dinglebear-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-providers-api-openapi.yml
- filename: dinglebear-ai-rag-api-openapi.yml
  format: yaml
  label: dingleBEAR Rag API
  slug: dinglebear-ai-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-rag-api-openapi.yml
- filename: dinglebear-ai-sources-api-openapi.yml
  format: yaml
  label: dingleBEAR Sources API
  slug: dinglebear-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-sources-api-openapi.yml
- filename: dinglebear-ai-system-api-openapi.yml
  format: yaml
  label: dingleBEAR System API
  slug: dinglebear-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-system-api-openapi.yml
- filename: dinglebear-ai-uploads-api-openapi.yml
  format: yaml
  label: dingleBEAR Uploads API
  slug: dinglebear-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-uploads-api-openapi.yml
- filename: dinglebear-ai-watch-api-openapi.yml
  format: yaml
  label: dingleBEAR Watch API
  slug: dinglebear-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-watch-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: dingleBEAR Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: dingleBEAR secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: dingleBEAR
provider_slug: dinglebear-ai
scheme_count: 3
schemes:
- applies_to: Axon REST API (/v1/*) and /mcp
  bearerFormat: JWT or static token
  description: 'Axon README: "HTTP auth: static bearer token (AXON_HTTP_TOKEN) or OAuth/lab-auth (AXON_AUTH_MODE=oauth). Tokenless HTTP is allowed only for loopback development binds; non-loopback binds require OAuth or a static token. /mcp and /v1/* share the same auth policy."'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/dinglebear-ai-axon-openapi.yml
  - https://github.com/dinglebear-ai/axon/blob/main/README.md
  type: http
- flows:
  - authorizationUrl: /authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: /token
  name: oauth2
  note: URLs are relative to the operator's own self-hosted deployment; there is no hosted authorization server.
  sources:
  - openapi/dinglebear-ai-axon-openapi.yml
  type: oauth2
- applies_to: Apprise RMCP Streamable HTTP transport (/mcp)
  name: apprise-rmcp-http
  policies:
  - 'Stdio (rapprise mcp): local process trust; HTTP auth does not apply.'
  - 'Loopback dev: loopback plus no-auth permits unauthenticated local HTTP.'
  - 'Non-loopback no-auth: invalid; startup must reject it.'
  - 'Static bearer: bearer plus APPRISE_MCP_TOKEN; require exact bearer token.'
  - 'OAuth (APPRISE_MCP_AUTH_MODE=oauth): Google OAuth through lab-auth; require OAuth/JWT. APPRISE_MCP_DISABLE_STATIC_TOKEN_WITH_OAUTH (default true) forbids the static token from bypassing OAuth.'
  scheme: bearer
  sources:
  - https://github.com/dinglebear-ai/rapprise/blob/main/README.md
  token_lifetimes:
    access_token_ttl_secs: 3600
    auth_code_ttl_secs: 300
    refresh_token_ttl_secs: 2592000
  token_lifetimes_source: https://github.com/dinglebear-ai/rapprise/blob/main/docs/INVENTORY.md
  type: http
slug: dinglebear-ai-authentication
source_filename: dinglebear-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/dinglebear-ai/rapprise/blob/main/README.md#authentication\ndocs: https://github.com/dinglebear-ai/rapprise/blob/main/README.md#authentication\ndocs_additional:\n- https://github.com/dinglebear-ai/axon/blob/main/README.md#mcp\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT or static token\n  applies_to: Axon REST API (/v1/*) and /mcp\n  description: 'Axon README: \"HTTP auth: static bearer token (AXON_HTTP_TOKEN) or OAuth/lab-auth (AXON_AUTH_MODE=oauth). Tokenless HTTP is allowed only for loopback development binds; non-loopback binds require OAuth or a static token. /mcp and /v1/* share the same auth policy.\"'\n  sources:\n  - openapi/dinglebear-ai-axon-openapi.yml\n  - https://github.com/dinglebear-ai/axon/blob/main/README.md\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n\
  \    authorizationUrl: /authorize\n    tokenUrl: /token\n    scopes: 3\n  note: URLs are relative to the operator's own self-hosted deployment; there is no hosted authorization server.\n  sources:\n  - openapi/dinglebear-ai-axon-openapi.yml\n- name: apprise-rmcp-http\n  type: http\n  scheme: bearer\n  applies_to: Apprise RMCP Streamable HTTP transport (/mcp)\n  policies:\n  - 'Stdio (rapprise mcp): local process trust; HTTP auth does not apply.'\n  - 'Loopback dev: loopback plus no-auth permits unauthenticated local HTTP.'\n  - 'Non-loopback no-auth: invalid; startup must reject it.'\n  - 'Static bearer: bearer plus APPRISE_MCP_TOKEN; require exact bearer token.'\n  - 'OAuth (APPRISE_MCP_AUTH_MODE=oauth): Google OAuth through lab-auth; require OAuth/JWT. APPRISE_MCP_DISABLE_STATIC_TOKEN_WITH_OAUTH (default true) forbids the static token from bypassing OAuth.'\n  token_lifetimes:\n    access_token_ttl_secs: 3600\n    refresh_token_ttl_secs: 2592000\n    auth_code_ttl_secs: 300\n  token_lifetimes_source:\
  \ https://github.com/dinglebear-ai/rapprise/blob/main/docs/INVENTORY.md\n  sources:\n  - https://github.com/dinglebear-ai/rapprise/blob/main/README.md\n"
source_yaml_url: https://artifacts.apis.io/dinglebear-ai/authentication/dinglebear-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- MCP
- Model Context Protocol
- Notifications
- Apprise
- Rust
- CLI
- Homelab
- Open Source
---
