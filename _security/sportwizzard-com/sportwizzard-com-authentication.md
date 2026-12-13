---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sportwizzard-com-account-api-openapi.yml
  format: yaml
  label: SportWizzard Account API
  slug: sportwizzard-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-account-api-openapi.yml
- filename: sportwizzard-com-edges-arbitrage-api-openapi.yml
  format: yaml
  label: SportWizzard Edges & Arbitrage API
  slug: sportwizzard-com-edges-arbitrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-edges-arbitrage-api-openapi.yml
- filename: sportwizzard-com-events-api-openapi.yml
  format: yaml
  label: SportWizzard Events API
  slug: sportwizzard-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-events-api-openapi.yml
- filename: sportwizzard-com-historical-api-openapi.yml
  format: yaml
  label: SportWizzard Historical API
  slug: sportwizzard-com-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-historical-api-openapi.yml
- filename: sportwizzard-com-odds-api-openapi.yml
  format: yaml
  label: SportWizzard Odds API
  slug: sportwizzard-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-odds-api-openapi.yml
- filename: sportwizzard-com-players-competitors-api-openapi.yml
  format: yaml
  label: SportWizzard Players & Competitors API
  slug: sportwizzard-com-players-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-players-competitors-api-openapi.yml
- filename: sportwizzard-com-reference-api-openapi.yml
  format: yaml
  label: SportWizzard Reference API
  slug: sportwizzard-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-reference-api-openapi.yml
- filename: sportwizzard-com-snapshot-api-openapi.yml
  format: yaml
  label: SportWizzard Snapshot API
  slug: sportwizzard-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-snapshot-api-openapi.yml
- filename: sportwizzard-com-stats-api-openapi.yml
  format: yaml
  label: SportWizzard Stats API
  slug: sportwizzard-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-stats-api-openapi.yml
auth_types: []
description: SportWizzard uses an API key that can be sent either as a custom header or as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SportWizzard Authentication
name_suffix: Authentication
oauth_flows: []
overview: SportWizzard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SportWizzard
provider_slug: sportwizzard-com
scheme_count: 1
schemes:
- evidence: 'Authenticate with the X-Api-Key header — Authorization: Bearer <api_key> also works, if that''s what your tooling defaults to.'
  header: Authorization
  how_to_obtain: Get an API key from your account (API Keys tab, requires sign‑in).
  location: header
  name: Authorization
  type: http-bearer
slug: sportwizzard-com-authentication
source_filename: sportwizzard-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sportwizzard.com/developers
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sportwizzard.com/developers\nsources:\n- https://sportwizzard.com/developers\n- https://sportwizzard.com/developers/agents\ndescription: SportWizzard uses an API key that can be sent either as a custom header or as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authenticate with the X-Api-Key header — Authorization: Bearer <api_key> also works, if that''s what your tooling defaults to.'\n  location: header\n  header: Authorization\n  how_to_obtain: Get an API key from your account (API Keys tab, requires sign‑in).\nnote: No OAuth2, http-basic, JWT, HMAC, MTLS, or other schemes are documented. 1 extracted row(s) were dropped because their quote was not on\n  the page.\ndocs: https://sportwizzard.com/developers\n"
source_yaml_url: https://artifacts.apis.io/sportwizzard-com/authentication/sportwizzard-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sports
- Betting
- Data
- DFS
---
