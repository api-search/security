---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apix402data-com-census402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data census402 · Paid Intelligence API
  slug: apix402data-com-census402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-census402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-demand402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data demand402 · Paid Intelligence API
  slug: apix402data-com-demand402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-demand402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-discovery-api-openapi.yml
  format: yaml
  label: apix402data Discovery API
  slug: apix402data-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-discovery-api-openapi.yml
- filename: apix402data-com-gateway402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data gateway402 · Free Highway API
  slug: apix402data-com-gateway402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-gateway402-free-highway-api-openapi.yml
- filename: apix402data-com-intel402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data intel402 · Paid Intelligence API
  slug: apix402data-com-intel402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-intel402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-market-intelligence-api-openapi.yml
  format: yaml
  label: apix402data Market Intelligence API
  slug: apix402data-com-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-market-intelligence-api-openapi.yml
- filename: apix402data-com-pilot402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data pilot402 · Free Highway API
  slug: apix402data-com-pilot402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-pilot402-free-highway-api-openapi.yml
- filename: apix402data-com-root-api-openapi.yml
  format: yaml
  label: apix402data Root API
  slug: apix402data-com-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-root-api-openapi.yml
- filename: apix402data-com-routing-api-openapi.yml
  format: yaml
  label: apix402data Routing API
  slug: apix402data-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-routing-api-openapi.yml
- filename: apix402data-com-subscriptions-api-openapi.yml
  format: yaml
  label: apix402data Subscriptions API
  slug: apix402data-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-subscriptions-api-openapi.yml
- filename: apix402data-com-verify402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data verify402 · Free Highway API
  slug: apix402data-com-verify402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-verify402-free-highway-api-openapi.yml
auth_types: []
description: Client authentication uses a Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: apix402data Authentication
name_suffix: Authentication
oauth_flows: []
overview: apix402data declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: apix402data
provider_slug: apix402data-com
scheme_count: 1
schemes:
- evidence: 'headers: { "Content-Type": "application/json", "Authorization": `Bearer ${process.env.X402_SESSION_TOKEN}` }'
  header: Authorization
  location: header
  name: Bearer Token
  type: http-bearer
slug: apix402data-com-authentication
source_filename: apix402data-com-authentication.yml
source_heading: Authentication Profile
source_url: https://apix402data.com/mcp-docs
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apix402data.com/mcp-docs\nsources:\n- https://apix402data.com/mcp-docs\ndescription: Client authentication uses a Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'headers: { \"Content-Type\": \"application/json\", \"Authorization\": `Bearer ${process.env.X402_SESSION_TOKEN}` }'\n  location: header\n  header: Authorization\ndocs: https://apix402data.com/mcp-docs\n"
source_yaml_url: https://artifacts.apis.io/apix402data-com/authentication/apix402data-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- x402
- HTTP 402
- MCP
- AI Agents
- Payments
- Stablecoins
- Market Intelligence
- API Discovery
---
