---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
- http-bearer
description: Authentication for SpeedyHub MCP API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Speedy Hub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Speedy Hub secures its APIs with apiKey and http-bearer across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Speedy Hub
provider_slug: speedyhub-io
scheme_count: 2
schemes:
- evidence: The hosted server runs at https://speedyhub.io/api/mcp (Streamable HTTP) and authenticates with an x-api-key header.
  header: x-api-key
  how_to_obtain: Get your API key from the SpeedyHub Dashboard → MCP tab; the key starts with shk_.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Header: x-api-key: shk_YOUR_API_KEY ( Authorization: Bearer shk_... is also accepted)'
  header: Authorization
  how_to_obtain: Use the same API key (shk_…) obtained from the SpeedyHub Dashboard as a Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: speedyhub-io-authentication
source_filename: speedyhub-io-authentication.yml
source_heading: Authentication Profile
source_url: https://speedyhub.io/guides/mcp-residential-proxy-claude-cursor
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://speedyhub.io/guides/mcp-residential-proxy-claude-cursor\nsources:\n- https://speedyhub.io/guides/mcp-residential-proxy-claude-cursor\ndescription: Authentication for SpeedyHub MCP API\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: The hosted server runs at https://speedyhub.io/api/mcp (Streamable HTTP) and authenticates with an x-api-key header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Get your API key from the SpeedyHub Dashboard → MCP tab; the key starts with shk_.\n- type: http-bearer\n  name: Bearer\n  evidence: 'Header: x-api-key: shk_YOUR_API_KEY ( Authorization: Bearer shk_... is also accepted)'\n  location: header\n  header: Authorization\n  how_to_obtain: Use the same API key (shk_…) obtained from the SpeedyHub Dashboard as a Bearer token.\ndocs: https://speedyhub.io/guides/mcp-residential-proxy-claude-cursor\n"
source_yaml_url: https://artifacts.apis.io/speedyhub-io/authentication/speedyhub-io-authentication.yml
summary_line: apiKey/http-bearer · 2 schemes
tags:
- Residential Proxy
- API
- AI Agents
- Sneaker Bots
- NFT
- Shopping Sites
---
