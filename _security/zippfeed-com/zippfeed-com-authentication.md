---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zippfeed-com-openapi-generated.yml
  format: yaml
  label: Zipp API
  slug: zippfeed-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippfeed-com/openapi/_ae-authored/zippfeed-com-openapi-generated.yml
auth_types: []
description: Zipp uses workspace‑scoped API keys that are sent as a Bearer token in the Authorization header for HTTP requests, and as a query parameter named key for WebSocket connections.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zipp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zipp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zipp
provider_slug: zippfeed-com
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer zk_xxxxxxxxxxxxxxxx'
  header: Authorization
  how_to_obtain: Keys mint via /developer/keys UI in Phase 3.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: 'URL query: ?key=zk_xxxxxxxxxxxxxxxx (browser WS API can''t set headers)'
  how_to_obtain: Keys mint via /developer/keys UI in Phase 3.
  location: query
  name: WebSocket query key
  type: apiKey
slug: zippfeed-com-authentication
source_filename: zippfeed-com-authentication.yml
source_heading: Authentication Profile
source_url: https://zippfeed.com/developer/docs/authentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://zippfeed.com/developer/docs/authentication\nsources:\n- https://zippfeed.com/developer/docs/authentication\n- https://zippfeed.com/developer/docs/endpoints/tokens-flat-list\n- https://zippfeed.com/developer/docs/endpoints/tokens-single-token\ndescription: Zipp uses workspace‑scoped API keys that are sent as a Bearer token in the Authorization header for HTTP requests, and as a query\n  parameter named key for WebSocket connections.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authorization: Bearer zk_xxxxxxxxxxxxxxxx'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys mint via /developer/keys UI in Phase 3.\n- type: apiKey\n  name: WebSocket query key\n  evidence: 'URL query: ?key=zk_xxxxxxxxxxxxxxxx (browser WS API can''t set headers)'\n  location: query\n  how_to_obtain: Keys mint via /developer/keys UI in Phase 3.\nnote: OAuth flows\
  \ are not described on the pages.\ndocs: https://zippfeed.com/developer/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/zippfeed-com/authentication/zippfeed-com-authentication.yml
summary_line: 2 schemes
tags:
- Cryptocurrency
- News
- Market Intelligence
- Real-Time
- Company
---
