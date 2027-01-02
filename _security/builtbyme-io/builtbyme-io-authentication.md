---
anonymous_access: true
api_key_in: []
api_specs:
- filename: builtbyme-io-categories-api-openapi.yml
  format: yaml
  label: BuiltByMe Categories API
  slug: builtbyme-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-categories-api-openapi.yml
- filename: builtbyme-io-discovery-api-openapi.yml
  format: yaml
  label: BuiltByMe Discovery API
  slug: builtbyme-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-discovery-api-openapi.yml
- filename: builtbyme-io-leaderboard-api-openapi.yml
  format: yaml
  label: BuiltByMe Leaderboard API
  slug: builtbyme-io-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-leaderboard-api-openapi.yml
- filename: builtbyme-io-makers-api-openapi.yml
  format: yaml
  label: BuiltByMe Makers API
  slug: builtbyme-io-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-makers-api-openapi.yml
- filename: builtbyme-io-products-api-openapi.yml
  format: yaml
  label: BuiltByMe Products API
  slug: builtbyme-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-products-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: BuiltByMe Authentication
name_suffix: Authentication
oauth_flows: []
overview: BuiltByMe declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BuiltByMe
provider_slug: builtbyme-io
scheme_count: 2
schemes:
- note: All discovery endpoints are GET, unauthenticated and UTF-8.
  surface: REST API https://builtbyme.io/v1
  type: none
- note: '"authentication":{"required":false,"type":"none"} in /.well-known/mcp.json'
  surface: MCP https://builtbyme.io/api/mcp
  type: none
slug: builtbyme-io-authentication
source_filename: builtbyme-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://builtbyme.io/ai.txt\n- https://builtbyme.io/.well-known/mcp.json\ndocs: https://builtbyme.io/ai.txt\nschemes:\n- type: none\n  surface: REST API https://builtbyme.io/v1\n  note: All discovery endpoints are GET, unauthenticated and UTF-8.\n- type: none\n  surface: MCP https://builtbyme.io/api/mcp\n  note: '\"authentication\":{\"required\":false,\"type\":\"none\"} in /.well-known/mcp.json'\nsummary: No authentication on the public API or MCP server. Makers sign in with Google on the website to finish a prepared submission.\n"
source_yaml_url: https://artifacts.apis.io/builtbyme-io/authentication/builtbyme-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Product Directory
- Indie Makers
- Startups
- Leaderboards
- MCP
- Public APIs
- Read Only
---
