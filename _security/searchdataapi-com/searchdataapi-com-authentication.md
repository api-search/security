---
anonymous_access: false
api_key_in: []
api_specs:
- filename: searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
  format: yaml
  label: SearchData API Bluesky Public XRPC API
  slug: searchdataapi-com-bluesky-public-xrpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
- filename: searchdataapi-com-duckduckgo-direct-api-openapi.yml
  format: yaml
  label: SearchData API DuckDuckGo Direct API
  slug: searchdataapi-com-duckduckgo-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-duckduckgo-direct-api-openapi.yml
- filename: searchdataapi-com-google-trends-api-openapi.yml
  format: yaml
  label: SearchData API Google Trends API
  slug: searchdataapi-com-google-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-google-trends-api-openapi.yml
- filename: searchdataapi-com-real-time-news-wire-api-openapi.yml
  format: yaml
  label: SearchData API Real-Time News Wire API
  slug: searchdataapi-com-real-time-news-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-real-time-news-wire-api-openapi.yml
- filename: searchdataapi-com-search-trends-velocity-api-openapi.yml
  format: yaml
  label: SearchData API Search Trends & Velocity API
  slug: searchdataapi-com-search-trends-velocity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-search-trends-velocity-api-openapi.yml
- filename: searchdataapi-com-typeahead-autocomplete-api-openapi.yml
  format: yaml
  label: SearchData API Typeahead Autocomplete API
  slug: searchdataapi-com-typeahead-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-typeahead-autocomplete-api-openapi.yml
- filename: searchdataapi-com-web-search-serp-api-openapi.yml
  format: yaml
  label: SearchData API Web Search & SERP API
  slug: searchdataapi-com-web-search-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-web-search-serp-api-openapi.yml
auth_types: []
description: Authentication methods as published on the SearchDataAPI documentation page.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SearchData API Authentication
name_suffix: Authentication
oauth_flows: []
overview: SearchData API declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SearchData API
provider_slug: searchdataapi-com
scheme_count: 3
schemes:
- evidence: 'Pass your key in Authorization: Bearer sr_live_... or x-api-key: sr_live_... .'
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Pass your key in Authorization: Bearer sr_live_... or x-api-key: sr_live_... .'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
- evidence: OAuth 2.1 · PKCE S256 · Read-Only Scope (mcp:tools:read)
  name: OAuth 2.1
  scopes:
  - mcp:tools:read
  type: oauth2
slug: searchdataapi-com-authentication
source_filename: searchdataapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://searchdataapi.com/docs
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://searchdataapi.com/docs\nsources:\n- https://searchdataapi.com/docs\ndescription: Authentication methods as published on the SearchDataAPI documentation page.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Pass your key in Authorization: Bearer sr_live_... or x-api-key: sr_live_... .'\n  location: header\n  header: x-api-key\n- type: http-bearer\n  name: Authorization\n  evidence: 'Pass your key in Authorization: Bearer sr_live_... or x-api-key: sr_live_... .'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 · PKCE S256 · Read-Only Scope (mcp:tools:read)\n  scopes:\n  - mcp:tools:read\ndocs: https://searchdataapi.com/docs\n"
source_yaml_url: https://artifacts.apis.io/searchdataapi-com/authentication/searchdataapi-com-authentication.yml
summary_line: 3 schemes
tags:
- Search
- SERP
- Google Trends
- News
- Autocomplete
- MCP
- AI Agents
- RAG
- SEO
- x402
---
