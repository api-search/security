---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Aurabeat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aurabeat declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Aurabeat
provider_slug: aurabeat
scheme_count: 3
schemes:
- endpoint: https://devices.aurabeattech.com/api/ucp/mcp
  evidence:
    http_status: 200
    request: POST tools/list with no Authorization header
    result: 14 tools with inputSchema
  id: none
  surface: Aurabeat Commerce MCP API
  type: none
  verified: probed
- authorization_servers:
  - https://shopify.com/authentication/46512242838
  bearer_methods_supported:
  - header
  evidence:
    http_status: 200
    url: https://devices.aurabeattech.com/.well-known/oauth-protected-resource
  id: shopify-oauth-bearer
  surface: devices.aurabeattech.com
  type: oauth2
  verified: probed
- docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth
  evidence:
    http_status: 200
    url: https://devices.aurabeattech.com/llms.txt
  id: web-bot-auth
  note: Server-to-server requests and hosted or remote browsers must use Web Bot Auth.
  type: http-message-signatures
  verified: searched
slug: aurabeat-authentication
source_filename: aurabeat-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: >-\n  POST tools/list to https://devices.aurabeattech.com/api/ucp/mcp with no Authorization header (HTTP 200);\n  https://devices.aurabeattech.com/.well-known/oauth-protected-resource (HTTP 200);\n  https://devices.aurabeattech.com/llms.txt\nname: Aurabeat authentication\nslug: aurabeat\nsummary: >-\n  Tool discovery on the UCP MCP endpoint is anonymous. The store publishes OAuth 2.0 protected resource\n  metadata naming a Shopify authorization server and bearer tokens in the header; llms.txt asks\n  server-to-server agents to identify with Web Bot Auth. Orders require buyer authorization.\nschemes:\n- id: none\n  type: none\n  surface: Aurabeat Commerce MCP API\n  endpoint: https://devices.aurabeattech.com/api/ucp/mcp\n  verified: probed\n  evidence: {request: POST tools/list with no Authorization header, http_status: 200, result: 14 tools with inputSchema}\n- id: shopify-oauth-bearer\n  type: oauth2\n  surface: devices.aurabeattech.com\n\
  \  verified: probed\n  authorization_servers: ['https://shopify.com/authentication/46512242838']\n  bearer_methods_supported: [header]\n  evidence: {url: 'https://devices.aurabeattech.com/.well-known/oauth-protected-resource', http_status: 200}\n- id: web-bot-auth\n  type: http-message-signatures\n  verified: searched\n  note: Server-to-server requests and hosted or remote browsers must use Web Bot Auth.\n  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\n  evidence: {url: 'https://devices.aurabeattech.com/llms.txt', http_status: 200}\nprotected_resource:\n  url: https://devices.aurabeattech.com/.well-known/oauth-protected-resource\n  resource: https://devices.aurabeattech.com\n"
source_yaml_url: https://artifacts.apis.io/aurabeat/authentication/aurabeat-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Air Purification
- HVAC
- Energy Efficiency
- Hardware
- Commerce
- Agentic Commerce
- MCP
---
