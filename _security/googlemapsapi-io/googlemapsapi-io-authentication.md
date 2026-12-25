---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: googlemapsapi-io-b2b-contact-enrichment-api-openapi.yml
  format: yaml
  label: PlacesData B2B Contact Enrichment API
  slug: googlemapsapi-io-b2b-contact-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-b2b-contact-enrichment-api-openapi.yml
- filename: googlemapsapi-io-business-details-media-api-openapi.yml
  format: yaml
  label: PlacesData Business Details & Media API
  slug: googlemapsapi-io-business-details-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-business-details-media-api-openapi.yml
- filename: googlemapsapi-io-geocoding-autocomplete-api-openapi.yml
  format: yaml
  label: PlacesData Geocoding & Autocomplete API
  slug: googlemapsapi-io-geocoding-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-geocoding-autocomplete-api-openapi.yml
- filename: googlemapsapi-io-place-search-discovery-api-openapi.yml
  format: yaml
  label: PlacesData Place Search & Discovery API
  slug: googlemapsapi-io-place-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-place-search-discovery-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
- x402
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: PlacesData Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlacesData secures its APIs with apiKey, http, oauth2, and x402 across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PlacesData
provider_slug: googlemapsapi-io
scheme_count: 5
schemes:
- description: PlacesData API key (claim 1,500 Free Credits / $0.15 at https://placesdataapi.com/signup)
  in: header
  key_prefix: pd_live_
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/googlemapsapi-io-openapi.yml
  - https://placesdataapi.com/llms-full.txt
  type: apiKey
- description: PlacesData API key or MCP OAuth 2.1 access token
  docs_quote: 'Pass either `x-api-key: pd_live_your_api_key` OR `Authorization: Bearer pd_live_your_api_key` on every request'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/googlemapsapi-io-openapi.yml
  - https://placesdataapi.com/llms-full.txt
  type: http
- description: Documented only for the drop-in Google Places compatibility routes (/maps/api/place/*), "authenticate via x-api-key or key=pd_live_...". Not declared in the OpenAPI.
  in: query
  name: QueryKey (Google-compatible routes)
  parameter: key
  sources:
  - https://placesdataapi.com/llms-full.txt
  type: apiKey
- description: 1-Click OAuth 2.1 with Dynamic Client Registration and PKCE S256 for the remote MCP connector at https://mcp.placesdataapi.com/v1/mcp, read-only scope mcp:tools:read; protected-resource metadata at https://mcp.placesdataapi.com/.well-known/oauth-protected-resource. Applies to the MCP connector, not declared for the REST API in the OpenAPI.
  name: MCP OAuth 2.1
  sources:
  - https://placesdataapi.com/llms-full.txt
  type: oauth2
- description: Keyless access to any /v1/* or /x402/v1/* endpoint via Base Mainnet USDC x402 micropayments ($0.002 / call on eip155:8453; $0.003 with enrichContacts=true). Unpaid calls return HTTP 402 per the OpenAPI.
  name: x402
  sources:
  - https://placesdataapi.com/llms-full.txt
  - https://placesdataapi.com/pricing
  type: payment
slug: googlemapsapi-io-authentication
source_filename: googlemapsapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://placesdataapi.com/llms-full.txt\ndocs: https://placesdataapi.com/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  - x402\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  key_prefix: pd_live_\n  description: PlacesData API key (claim 1,500 Free Credits / $0.15 at https://placesdataapi.com/signup)\n  sources:\n  - openapi/googlemapsapi-io-openapi.yml\n  - https://placesdataapi.com/llms-full.txt\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: PlacesData API key or MCP OAuth 2.1 access token\n  docs_quote: \"Pass either `x-api-key: pd_live_your_api_key` OR `Authorization: Bearer pd_live_your_api_key` on every request\"\n  sources:\n  - openapi/googlemapsapi-io-openapi.yml\n  - https://placesdataapi.com/llms-full.txt\n- name: QueryKey (Google-compatible routes)\n  type: apiKey\n  in: query\n  parameter: key\n  description:\
  \ Documented only for the drop-in Google Places compatibility routes (/maps/api/place/*), \"authenticate via x-api-key or key=pd_live_...\". Not declared in the OpenAPI.\n  sources:\n  - https://placesdataapi.com/llms-full.txt\n- name: MCP OAuth 2.1\n  type: oauth2\n  description: 1-Click OAuth 2.1 with Dynamic Client Registration and PKCE S256 for the remote MCP connector at https://mcp.placesdataapi.com/v1/mcp, read-only scope mcp:tools:read; protected-resource metadata at https://mcp.placesdataapi.com/.well-known/oauth-protected-resource. Applies to the MCP connector, not declared for the REST API in the OpenAPI.\n  sources:\n  - https://placesdataapi.com/llms-full.txt\n- name: x402\n  type: payment\n  description: Keyless access to any /v1/* or /x402/v1/* endpoint via Base Mainnet USDC x402 micropayments ($0.002 / call on eip155:8453; $0.003 with enrichContacts=true). Unpaid calls return HTTP 402 per the OpenAPI.\n  sources:\n  - https://placesdataapi.com/llms-full.txt\n  - https://placesdataapi.com/pricing\n\
  note: Account login/signup endpoints were not called (probe-safety rules); this profile is read from the docs and the OpenAPI.\n"
source_yaml_url: https://artifacts.apis.io/googlemapsapi-io/authentication/googlemapsapi-io-authentication.yml
summary_line: apiKey/http/oauth2/x402 · 5 schemes
tags:
- Company
- Google Maps
- Places
- Local Business Data
- Reviews
- Lead Generation
- Geocoding
- MCP
---
