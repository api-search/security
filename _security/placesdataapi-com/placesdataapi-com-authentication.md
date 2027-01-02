---
anonymous_access: false
api_key_in: []
api_specs:
- filename: placesdataapi-com-b2b-contact-enrichment-api-openapi.yml
  format: yaml
  label: PlacesData API B2B Contact Enrichment API
  slug: placesdataapi-com-b2b-contact-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-b2b-contact-enrichment-api-openapi.yml
- filename: placesdataapi-com-business-details-media-api-openapi.yml
  format: yaml
  label: PlacesData API Business Details & Media API
  slug: placesdataapi-com-business-details-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-business-details-media-api-openapi.yml
- filename: placesdataapi-com-geocoding-autocomplete-api-openapi.yml
  format: yaml
  label: PlacesData API Geocoding & Autocomplete API
  slug: placesdataapi-com-geocoding-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-geocoding-autocomplete-api-openapi.yml
- filename: placesdataapi-com-place-search-discovery-api-openapi.yml
  format: yaml
  label: PlacesData API Place Search & Discovery API
  slug: placesdataapi-com-place-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-place-search-discovery-api-openapi.yml
- filename: placesdataapi-com-places-api-openapi.yml
  format: yaml
  label: PlacesData API Places API
  slug: placesdataapi-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-places-api-openapi.yml
auth_types: []
description: Authentication methods as published on the documentation page.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: PlacesData API Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlacesData API declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: PlacesData API
provider_slug: placesdataapi-com
scheme_count: 4
schemes:
- evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pd_live_... .'
  header: x-api-key
  how_to_obtain: Your first API key (pd_live_...) is generated automatically after signing up.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pd_live_... .'
  header: Authorization
  how_to_obtain: Your first API key (pd_live_...) is generated automatically after signing up.
  location: header
  name: Authorization
  type: http-bearer
- applies_to: https://api.placesdataapi.com/mcp
  evidence: 'Probed 2026-12-23: protected-resource metadata names authorization server https://api.placesdataapi.com, scopes_supported [mcp:tools:read]; AS metadata lists authorization_code and refresh_token grants with S256 PKCE.'
  flows:
  - authorization_code
  - refresh_token
  header: Authorization
  location: header
  metadata: https://api.placesdataapi.com/.well-known/oauth-authorization-server
  name: MCP OAuth 2.1
  pkce: S256
  protected_resource: https://api.placesdataapi.com/.well-known/oauth-protected-resource
  scopes:
  - mcp:tools:read
  type: oauth2
- evidence: Call https://api.placesdataapi.com/v1/* (or /x402/v1/*) without an API key and pay $0.002 USDC / call on Base Mainnet eip155:8453 (https://placesdataapi.com/llms.txt); the OpenAPI documents HTTP 402 Payment Required on every operation.
  location: header
  name: Keyless x402 micropayment
  type: x402
slug: placesdataapi-com-authentication
source_filename: placesdataapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://placesdataapi.com/docs
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://placesdataapi.com/docs\nsources:\n- https://placesdataapi.com/docs\n- https://api.placesdataapi.com/.well-known/oauth-authorization-server\n- https://placesdataapi.com/llms.txt\ndescription: Authentication methods as published on the documentation page.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pd_live_... .'\n  location: header\n  header: x-api-key\n  how_to_obtain: Your first API key (pd_live_...) is generated automatically after signing up.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pd_live_... .'\n  location: header\n  header: Authorization\n  how_to_obtain: Your first API key (pd_live_...) is generated automatically after signing up.\n- type: oauth2\n  name: MCP OAuth 2.1\n  location: header\n \
  \ header: Authorization\n  applies_to: https://api.placesdataapi.com/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  scopes:\n  - mcp:tools:read\n  metadata: https://api.placesdataapi.com/.well-known/oauth-authorization-server\n  protected_resource: https://api.placesdataapi.com/.well-known/oauth-protected-resource\n  evidence: 'Probed 2026-12-23: protected-resource metadata names authorization server https://api.placesdataapi.com, scopes_supported [mcp:tools:read]; AS metadata lists authorization_code and refresh_token grants with S256 PKCE.'\n- type: x402\n  name: Keyless x402 micropayment\n  location: header\n  evidence: Call https://api.placesdataapi.com/v1/* (or /x402/v1/*) without an API key and pay $0.002 USDC / call on Base Mainnet eip155:8453 (https://placesdataapi.com/llms.txt); the OpenAPI documents HTTP 402 Payment Required on every operation.\nnote: OAuth 2.1 applies to the MCP server; details from probed well-known metadata. The REST API uses pd_live_\
  \ keys or x402.\ndocs: https://placesdataapi.com/docs\n"
source_yaml_url: https://artifacts.apis.io/placesdataapi-com/authentication/placesdataapi-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Geocoding
- Local Business Data
- Maps
- Places
- Reviews
- Lead Generation
- Data Enrichment
- MCP
- x402
---
