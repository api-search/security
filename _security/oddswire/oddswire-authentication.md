---
anonymous_access: false
api_key_in: []
api_specs:
- filename: oddswire-account-api-openapi.yml
  format: yaml
  label: Oddswire Account API
  slug: oddswire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-account-api-openapi.yml
- filename: oddswire-bookmakers-api-openapi.yml
  format: yaml
  label: Oddswire Bookmakers API
  slug: oddswire-bookmakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-bookmakers-api-openapi.yml
- filename: oddswire-competitions-api-openapi.yml
  format: yaml
  label: Oddswire Competitions API
  slug: oddswire-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-competitions-api-openapi.yml
- filename: oddswire-fair-api-openapi.yml
  format: yaml
  label: Oddswire Fair API
  slug: oddswire-fair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-fair-api-openapi.yml
- filename: oddswire-fixtures-api-openapi.yml
  format: yaml
  label: Oddswire Fixtures API
  slug: oddswire-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-fixtures-api-openapi.yml
- filename: oddswire-mappings-api-openapi.yml
  format: yaml
  label: Oddswire Mappings API
  slug: oddswire-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-mappings-api-openapi.yml
- filename: oddswire-markets-api-openapi.yml
  format: yaml
  label: Oddswire Markets API
  slug: oddswire-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-markets-api-openapi.yml
- filename: oddswire-odds-api-openapi.yml
  format: yaml
  label: Oddswire Odds API
  slug: oddswire-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-odds-api-openapi.yml
- filename: oddswire-participants-api-openapi.yml
  format: yaml
  label: Oddswire Participants API
  slug: oddswire-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-participants-api-openapi.yml
- filename: oddswire-sports-api-openapi.yml
  format: yaml
  label: Oddswire Sports API
  slug: oddswire-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-sports-api-openapi.yml
auth_types: []
description: Authentication uses an account-owned API key sent in the X-API-Key header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Oddswire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oddswire declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Oddswire
provider_slug: oddswire
scheme_count: 1
schemes:
- evidence: Send exactly one `X-API-Key` header to `https://api.oddswire.io`.
  header: X-API-Key
  how_to_obtain: Create, rotate, or revoke keys in the workspace’s API keys page; a new raw key is shown once.
  location: header
  name: API Key
  type: apiKey
slug: oddswire-authentication
source_filename: oddswire-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.oddswire.io/authentication.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.oddswire.io/authentication.md\nsources:\n- https://docs.oddswire.io/authentication.md\n- https://docs.oddswire.io/quickstart-curl.md\n- https://docs.oddswire.io/quickstart-python.md\n- https://docs.oddswire.io/quickstart-typescript.md\ndescription: Authentication uses an account-owned API key sent in the X-API-Key header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send exactly one `X-API-Key` header to `https://api.oddswire.io`.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create, rotate, or revoke keys in the workspace’s API keys page; a new raw key is shown once.\ndocs: https://docs.oddswire.io/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/oddswire/authentication/oddswire-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sports
- Odds
- Data
- Analytics
---
