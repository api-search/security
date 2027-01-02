---
anonymous_access: false
api_key_in: []
api_specs:
- filename: packetstream-io-search-openapi-generated.yml
  format: yaml
  label: PacketStream Search API
  slug: search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetstream-io/openapi/_ae-authored/packetstream-io-search-openapi-generated.yml
- filename: packetstream-io-fetch-openapi-generated.yml
  format: yaml
  label: PacketStream Fetch API
  slug: fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetstream-io/openapi/_ae-authored/packetstream-io-fetch-openapi-generated.yml
- filename: packetstream-io-reseller-openapi-generated.yml
  format: yaml
  label: PacketStream Reseller API
  slug: reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetstream-io/openapi/_ae-authored/packetstream-io-reseller-openapi-generated.yml
- filename: packetstream-io-mcp-openapi-generated.yml
  format: yaml
  label: PacketStream MCP Server
  slug: mcp-server
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetstream-io/openapi/_ae-authored/packetstream-io-mcp-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: PacketStream Authentication
name_suffix: Authentication
oauth_flows: []
overview: PacketStream declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: PacketStream
provider_slug: packetstream-io
scheme_count: 4
schemes:
- applies_to:
  - Search API
  - Fetch API
  - MCP /v1/mcp
  description: 'Send the key in an Authorization: Bearer header on every request. Keys start with ps_, followed by 64 hexadecimal characters. One active key per account; rotating revokes the old key immediately.'
  name: API key (bearer)
  scheme: bearer
  type: http
- applies_to:
  - Reseller API
  description: 'Reseller token created on the dashboard after reseller access is approved, sent as Authorization: Bearer. A new token can take up to five minutes to start working.'
  name: Reseller API token
  scheme: bearer
  type: http
- applies_to:
  - MCP /v1/mcp/oauth
  description: Clients that support MCP sign-in use https://api.packetstream.io/v1/mcp/oauth; the protected-resource document names authorization server https://api.packetstream.io and scope mcp. A signed-in app can use MCP tools only, not the REST API.
  name: MCP sign-in (OAuth)
  scopes:
  - mcp
  type: oauth2
- applies_to:
  - Residential proxy gateway proxy.packetstream.io
  description: Proxy username and auth key from the dashboard, used as proxy credentials on the gateway (HTTPS port 31111, SOCKS5, compatibility HTTP).
  name: Proxy credentials
  type: basic
slug: packetstream-io-authentication
source_filename: packetstream-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PacketStream authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://packetstream.io/docs/search-api/ ; https://packetstream.io/docs/reseller-api/authentication/ ; https://packetstream.io/docs/mcp/ ; https://packetstream.io/docs/endpoints-authentication/ ; https://api.packetstream.io/.well-known/oauth-protected-resource (HTTP 200)\ndocs: https://packetstream.io/docs/search-api/#authentication\nschemes:\n- name: API key (bearer)\n  type: http\n  scheme: bearer\n  applies_to:\n  - Search API\n  - Fetch API\n  - MCP /v1/mcp\n  description: 'Send the key in an Authorization: Bearer header on every request. Keys start with ps_, followed by 64 hexadecimal characters. One active key per account; rotating revokes the old key immediately.'\n- name: Reseller API token\n  type: http\n  scheme: bearer\n  applies_to:\n  - Reseller API\n  description: 'Reseller token created on the dashboard after reseller access is approved, sent as Authorization: Bearer. A new\
  \ token can take up to five minutes to start working.'\n- name: MCP sign-in (OAuth)\n  type: oauth2\n  applies_to:\n  - MCP /v1/mcp/oauth\n  description: Clients that support MCP sign-in use https://api.packetstream.io/v1/mcp/oauth; the protected-resource document names authorization server https://api.packetstream.io and scope mcp. A signed-in app can use MCP tools only, not the REST API.\n  scopes:\n  - mcp\n- name: Proxy credentials\n  type: basic\n  applies_to:\n  - Residential proxy gateway proxy.packetstream.io\n  description: Proxy username and auth key from the dashboard, used as proxy credentials on the gateway (HTTPS port 31111, SOCKS5, compatibility HTTP).\nsummary: Bearer API keys for Search, Fetch and MCP; a separate bearer token for the Reseller API; OAuth sign-in for the MCP /oauth endpoint; username + auth key for the proxy gateway. The API sends no CORS headers.\n"
source_yaml_url: https://artifacts.apis.io/packetstream-io/authentication/packetstream-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Residential Proxies
- Proxies
- Web Search
- Web Scraping
- SERP
- MCP
- AI Agents
- Web Data
---
