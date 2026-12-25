---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Gramps MCP Server Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gramps MCP Server declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Gramps MCP Server
provider_slug: ghcr-io
scheme_count: 2
schemes:
- applies_to: The server's own sse / streamable-http transport (MCP_TRANSPORT), not stdio
  description: 'When MCP_API_KEY is set, HTTP requests must include Authorization: Bearer <key>. If MCP_API_KEY is not set, HTTP endpoints are unauthenticated.'
  name: mcp-http-bearer
  optional: true
  scheme: bearer
  type: http
- applies_to: Calls the server makes to the wrapped Gramps Web API instance(s)
  bearerFormat: JWT
  description: Username/password (GRAMPS_MCP_USERNAME / GRAMPS_MCP_PASSWORD) exchanged lazily on first use per instance via the Gramps Web API's api/token/ endpoint, refreshed on demand; or pre-issued JWTs seeded via GRAMPS_MCP_TOKENS aligned with GRAMPS_MCP_INSTANCES.
  env_vars:
  - GRAMPS_MCP_INSTANCES
  - GRAMPS_MCP_USERNAME
  - GRAMPS_MCP_PASSWORD
  - GRAMPS_MCP_TOKENS
  name: upstream-gramps-web-jwt
  scheme: bearer
  type: http
slug: ghcr-io-authentication
source_filename: ghcr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://github.com/oliverhruby/gramps-mcp#readme\ndocs: https://github.com/oliverhruby/gramps-mcp#2-configure-credentials\nschemes:\n- name: mcp-http-bearer\n  type: http\n  scheme: bearer\n  applies_to: The server's own sse / streamable-http transport (MCP_TRANSPORT), not stdio\n  description: \"When MCP_API_KEY is set, HTTP requests must include Authorization: Bearer <key>. If MCP_API_KEY is not set, HTTP endpoints are unauthenticated.\"\n  optional: true\n- name: upstream-gramps-web-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: Calls the server makes to the wrapped Gramps Web API instance(s)\n  description: Username/password (GRAMPS_MCP_USERNAME / GRAMPS_MCP_PASSWORD) exchanged lazily on first use per instance via the Gramps Web API's api/token/ endpoint, refreshed on demand; or pre-issued JWTs seeded via GRAMPS_MCP_TOKENS aligned with GRAMPS_MCP_INSTANCES.\n  env_vars: [GRAMPS_MCP_INSTANCES, GRAMPS_MCP_USERNAME,\
  \ GRAMPS_MCP_PASSWORD, GRAMPS_MCP_TOKENS]\nnote: Local stdio is the default transport and carries no auth of its own. The README advises terminating TLS and authenticating via a reverse proxy for production HTTP deployments.\n"
source_yaml_url: https://artifacts.apis.io/ghcr-io/authentication/ghcr-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Model Context Protocol
- Genealogy
- Gramps
- Family History
- Open Source
---
