---
anonymous_access: false
api_key_in: []
api_specs:
- filename: animatecaptions-com-openapi-generated.yml
  format: yaml
  label: AnimateCaptions REST API
  slug: animatecaptions-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animatecaptions-com/openapi/_ae-authored/animatecaptions-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AnimateCaptions Authentication
name_suffix: Authentication
oauth_flows: []
overview: AnimateCaptions declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AnimateCaptions
provider_slug: animatecaptions-com
scheme_count: 2
schemes:
- applies_to:
  - REST API https://animatecaptions.com/api/v1
  - MCP tools/call at https://animatecaptions.com/api/mcp
  format: Bearer ac_live_…
  header: Authorization
  key_prefix: ac_live_
  name: Personal API key
  obtain: Create a free personal API key at https://animatecaptions.com/developers (requires an AnimateCaptions account; sign-in is by emailed one-time code).
  scheme: bearer
  type: http
- in: header
  name: X-API-Key
  note: Alternative header accepted by the MCP server, per its server card (https://animatecaptions.com/.well-known/mcp/server-card.json).
  type: apiKey
slug: animatecaptions-com-authentication
source_filename: animatecaptions-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://animatecaptions.com/developers\ndocs: https://animatecaptions.com/developers\nschemes:\n- type: http\n  scheme: bearer\n  name: Personal API key\n  header: Authorization\n  format: 'Bearer ac_live_…'\n  key_prefix: ac_live_\n  obtain: Create a free personal API key at https://animatecaptions.com/developers (requires an AnimateCaptions account; sign-in is by emailed one-time code).\n  applies_to: [REST API https://animatecaptions.com/api/v1, MCP tools/call at https://animatecaptions.com/api/mcp]\n- type: apiKey\n  in: header\n  name: X-API-Key\n  note: Alternative header accepted by the MCP server, per its server card (https://animatecaptions.com/.well-known/mcp/server-card.json).\nunauthenticated:\n- GET /api/v1/styles (docs say \"no key needed\")\n- MCP initialize, ping and tools/list\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/animatecaptions-com/authentication/animatecaptions-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video
- Captions
- Subtitles
- Transcription
- Artificial Intelligence
- MCP
- Creator Tools
---
