---
anonymous_access: false
api_key_in: []
api_specs:
- filename: storeradar-io-discovery-api-openapi.yml
  format: yaml
  label: StoreRadar Discovery API
  slug: storeradar-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-discovery-api-openapi.yml
- filename: storeradar-io-enrichment-api-openapi.yml
  format: yaml
  label: StoreRadar Enrichment API
  slug: storeradar-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-enrichment-api-openapi.yml
- filename: storeradar-io-exports-api-openapi.yml
  format: yaml
  label: StoreRadar Exports API
  slug: storeradar-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-exports-api-openapi.yml
auth_types: []
description: Authentication methods for StoreRadar MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: StoreRadar Authentication
name_suffix: Authentication
oauth_flows: []
overview: StoreRadar declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: StoreRadar
provider_slug: storeradar-io
scheme_count: 2
schemes:
- authorize_url: https://www.storeradar.io/oauth/authorize
  evidence: 'Method 1: OAuth 2.1 authorization code with PKCE'
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Client registration is CIMD. Serve a client‑ID metadata document at your client_id URL; the server provisions the client on first use. No dynamic registration endpoint is provided.
  name: OAuth 2.1 authorization code with PKCE
  scopes:
  - mcp
  type: oauth2
- evidence: 'Method 2: static bearer token'
  header: Authorization
  how_to_obtain: The user mints the token at https://www.storeradar.io/api_tokens from a signed‑in browser and pastes it into your configuration.
  location: header
  name: static bearer token
  type: http-bearer
slug: storeradar-io-authentication
source_filename: storeradar-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.storeradar.io/auth.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.storeradar.io/auth.md\nsources:\n- https://www.storeradar.io/auth.md\ndescription: Authentication methods for StoreRadar MCP\nschemes:\n- type: oauth2\n  name: OAuth 2.1 authorization code with PKCE\n  evidence: 'Method 1: OAuth 2.1 authorization code with PKCE'\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://www.storeradar.io/oauth/authorize\n  scopes:\n  - mcp\n  how_to_obtain: Client registration is CIMD. Serve a client‑ID metadata document at your client_id URL; the server provisions the client on first\n    use. No dynamic registration endpoint is provided.\n- type: http-bearer\n  name: static bearer token\n  evidence: 'Method 2: static bearer token'\n  location: header\n  header: Authorization\n  how_to_obtain: The user mints the token at https://www.storeradar.io/api_tokens from a signed‑in browser and pastes it into your configuration.\n\
  docs: https://www.storeradar.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/storeradar-io/authentication/storeradar-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Shopify
- Leads
- Data
- CSV
---
