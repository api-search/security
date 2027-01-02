---
anonymous_access: false
api_key_in: []
api_specs:
- filename: damistudio-io-run-actor-api-openapi.yml
  format: yaml
  label: Dami's Studio Run Actor API
  slug: damistudio-io-run-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damistudio-io/openapi/damistudio-io-run-actor-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dami's Studio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dami's Studio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dami's Studio
provider_slug: damistudio-io
scheme_count: 2
schemes:
- alternative: ?token= query parameter
  format: Bearer {apify_token}
  header: Authorization
  in: header
  name: Apify API token
  obtain: Apify Console under Settings, API & Integrations
  scheme: bearer
  type: http
- authorization_endpoint: https://console.apify.com/authorize/oauth
  evidence: https://dami-studio--research-mcp-server.apify.actor/.well-known/oauth-authorization-server
  issuer: https://console-backend.apify.com
  name: Apify OAuth (advertised by the MCP host)
  note: Authorization server metadata served (HTTP 200) by the MCP host; operated by Apify.
  type: oauth2
slug: damistudio-io-authentication
source_filename: damistudio-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Research MCP Server authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://registry.modelcontextprotocol.io/v0/servers?search=damistudio\n- https://api.apify.com/v2/acts/dami_studio~research-mcp-server/builds/default\nschemes:\n- name: Apify API token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer {apify_token}\n  obtain: Apify Console under Settings, API & Integrations\n  alternative: ?token= query parameter\n- name: Apify OAuth (advertised by the MCP host)\n  type: oauth2\n  evidence: https://dami-studio--research-mcp-server.apify.actor/.well-known/oauth-authorization-server\n  issuer: https://console-backend.apify.com\n  authorization_endpoint: https://console.apify.com/authorize/oauth\n  note: Authorization server metadata served (HTTP 200) by the MCP host; operated by Apify.\nbilling_note: The server and every tool call run on, and are billed to, the Apify account that owns the token.\n"
source_yaml_url: https://artifacts.apis.io/damistudio-io/authentication/damistudio-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Research
- Web Scraping
- Apify
- Open Data
- Public Records
- AI Agents
---
