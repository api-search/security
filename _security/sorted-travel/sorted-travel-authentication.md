---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sorted-travel-api-keys-api-openapi.yml
  format: yaml
  label: Sorted Travel Api Keys API
  slug: sorted-travel-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-api-keys-api-openapi.yml
- filename: sorted-travel-batch-api-openapi.yml
  format: yaml
  label: Sorted Travel Batch API
  slug: sorted-travel-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-batch-api-openapi.yml
- filename: sorted-travel-destinations-api-openapi.yml
  format: yaml
  label: Sorted Travel Destinations API
  slug: sorted-travel-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-destinations-api-openapi.yml
- filename: sorted-travel-jobs-api-openapi.yml
  format: yaml
  label: Sorted Travel Jobs API
  slug: sorted-travel-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-jobs-api-openapi.yml
- filename: sorted-travel-mcp-api-openapi.yml
  format: yaml
  label: Sorted Travel MCP API
  slug: sorted-travel-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-mcp-api-openapi.yml
- filename: sorted-travel-sandbox-api-openapi.yml
  format: yaml
  label: Sorted Travel Sandbox API
  slug: sorted-travel-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-sandbox-api-openapi.yml
- filename: sorted-travel-status-api-openapi.yml
  format: yaml
  label: Sorted Travel Status API
  slug: sorted-travel-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-status-api-openapi.yml
auth_types:
- other
- http-bearer
- oauth2
description: Authentication methods published by Sorted Travel
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sorted Travel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sorted Travel secures its APIs with other, http-bearer, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sorted Travel
provider_slug: sorted-travel
scheme_count: 3
schemes:
- evidence: Destination tools are zero-auth and work with an empty credential.
  how_to_obtain: No credential required; calls can be made without any authentication header.
  name: Zero‑Auth
  type: other
- evidence: 'If a host still requires a key, send Authorization: Bearer <api_key>.'
  header: 'Authorization: Bearer <api_key>'
  how_to_obtain: Self‑serve API key generation via POST https://sorted.travel/api/v1/api-keys (no signup required).
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://sorted.travel/oauth/authorize
  evidence: Use OAuth 2.0 authorization code + PKCE at https://sorted.travel/oauth/authorize
  header: 'Authorization: Bearer <access_token>'
  how_to_obtain: Register a client and perform the standard authorization‑code flow with PKCE as described in the OAuth 2.0 documentation.
  location: header
  name: OAuth 2.0 Authorization Code + PKCE
  scopes:
  - openid
  - email
  - profile.read
  - profile.write
  token_url: https://sorted.travel/oauth/token
  type: oauth2
slug: sorted-travel-authentication
source_filename: sorted-travel-authentication.yml
source_heading: Authentication Profile
source_url: https://sorted.travel/api/v1/api-keys
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sorted.travel/api/v1/api-keys\nsources:\n- https://sorted.travel/api/v1/api-keys\n- https://sorted.travel/.well-known/oauth-authorization-server\n- https://sorted.travel/.well-known/oauth-protected-resource\n- https://sorted.travel/auth.md\ndescription: Authentication methods published by Sorted Travel\nschemes:\n- type: other\n  name: Zero‑Auth\n  evidence: Destination tools are zero-auth and work with an empty credential.\n  how_to_obtain: No credential required; calls can be made without any authentication header.\n- type: http-bearer\n  name: API Key\n  evidence: 'If a host still requires a key, send Authorization: Bearer <api_key>.'\n  location: header\n  header: 'Authorization: Bearer <api_key>'\n  how_to_obtain: Self‑serve API key generation via POST https://sorted.travel/api/v1/api-keys (no signup required).\n- type: oauth2\n  name: OAuth 2.0 Authorization Code +\
  \ PKCE\n  evidence: Use OAuth 2.0 authorization code + PKCE at https://sorted.travel/oauth/authorize\n  location: header\n  header: 'Authorization: Bearer <access_token>'\n  token_url: https://sorted.travel/oauth/token\n  authorize_url: https://sorted.travel/oauth/authorize\n  scopes:\n  - openid\n  - email\n  - profile.read\n  - profile.write\n  how_to_obtain: Register a client and perform the standard authorization‑code flow with PKCE as described in the OAuth 2.0 documentation.\ndocs: https://sorted.travel/api/v1/api-keys\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/sorted-travel/authentication/sorted-travel-authentication.yml
summary_line: other/http-bearer/oauth2 · 3 schemes
tags:
- Travel
- PersonalPlanner
- DestinationRanking
- Weather
- Visa
---
