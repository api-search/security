---
anonymous_access: true
api_key_in: []
api_specs:
- filename: oaio-io-sentiment-api-openapi.yml
  format: yaml
  label: OAIO Sentiment API
  slug: oaio-io-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oaio-io/openapi/oaio-io-sentiment-api-openapi.yml
- filename: oaio-io-tape-api-openapi.yml
  format: yaml
  label: OAIO Tape API
  slug: oaio-io-tape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oaio-io/openapi/oaio-io-tape-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: OAIO Authentication
name_suffix: Authentication
oauth_flows: []
overview: OAIO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OAIO
provider_slug: oaio-io
scheme_count: 1
schemes:
- applies_to:
  - getSentiment
  - getTape
  description: No credentials of any kind; access is limited by a per-IP fair-use rate limit (100 requests a minute).
  name: keyless
  type: none
slug: oaio-io-authentication
source_filename: oaio-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://oaio.io/developers\n- openapi/oaio-io-openapi.yml\ndocs: https://oaio.io/developers\nsummary: 'The OAIO API is unauthenticated. The developers page states \"The API is free and keyless: no signup, no API key.\" The OpenAPI declares no securitySchemes and no security requirement. The MCP server at https://oaio.io/mcp is advertised as free and keyless as well.'\nschemes:\n- type: none\n  name: keyless\n  description: No credentials of any kind; access is limited by a per-IP fair-use rate limit (100 requests a minute).\n  applies_to:\n  - getSentiment\n  - getTape\n"
source_yaml_url: https://artifacts.apis.io/oaio-io/authentication/oaio-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Market Sentiment
- Stocks
- Cryptocurrency
- Fear and Greed Index
- Financial Data
- MCP
- Free API
---
