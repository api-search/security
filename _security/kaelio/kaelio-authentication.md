---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kaelio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kaelio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Kaelio
provider_slug: kaelio
scheme_count: 2
schemes:
- applies_to: self-hosted ktx MCP HTTP server (`ktx mcp start`)
  description: The default host is loopback-only. If you bind to a non-loopback host, configure a bearer token with `--token <token>` or `KTX_MCP_TOKEN` and restrict allowed hosts and origins for browser clients.
  env_var: KTX_MCP_TOKEN
  name: ktx MCP bearer token
  scheme: bearer
  type: http
- applies_to: ktx MCP server on 127.0.0.1 (default)
  description: Default binding is 127.0.0.1:7878; token auth is required only before binding beyond localhost.
  name: loopback (no auth)
  type: none
slug: kaelio-authentication
source_filename: kaelio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://docs.kaelio.com/ktx/docs/cli-reference/ktx-mcp\ndocs: https://docs.kaelio.com/ktx/docs/cli-reference/ktx-mcp\nschemes:\n- name: ktx MCP bearer token\n  type: http\n  scheme: bearer\n  applies_to: self-hosted ktx MCP HTTP server (`ktx mcp start`)\n  description: The default host is loopback-only. If you bind to a non-loopback host, configure a bearer token with `--token\n    <token>` or `KTX_MCP_TOKEN` and restrict allowed hosts and origins for browser clients.\n  env_var: KTX_MCP_TOKEN\n- name: loopback (no auth)\n  type: none\n  applies_to: ktx MCP server on 127.0.0.1 (default)\n  description: Default binding is 127.0.0.1:7878; token auth is required only before binding beyond localhost.\nnote: Kaelio publishes no hosted API and no OAuth. Upstream warehouse / context-source / LLM credentials are the user's own,\n  referenced in ktx.yaml (e.g. env:DATABASE_URL, env:METABASE_API_KEY, ANTHROPIC_API_KEY). A remote https://dev.kaelio.com/mcp\n\
  \  answered 401 to pre-flight but is not documented, so no scheme is recorded for it.\n"
source_yaml_url: https://artifacts.apis.io/kaelio/authentication/kaelio-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Data Agents
- Context Layer
- Semantic Layer
- Data Warehouse
- Open Source
- Analytics
---
