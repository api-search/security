---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flipzi-io-cards-api-openapi.yml
  format: yaml
  label: Flipzi Cards API
  slug: flipzi-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-cards-api-openapi.yml
- filename: flipzi-io-catalog-api-openapi.yml
  format: yaml
  label: Flipzi Catalog API
  slug: flipzi-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-catalog-api-openapi.yml
- filename: flipzi-io-market-api-openapi.yml
  format: yaml
  label: Flipzi Market API
  slug: flipzi-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-market-api-openapi.yml
- filename: flipzi-io-meta-api-openapi.yml
  format: yaml
  label: Flipzi Meta API
  slug: flipzi-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-meta-api-openapi.yml
- filename: flipzi-io-scanning-api-openapi.yml
  format: yaml
  label: Flipzi Scanning API
  slug: flipzi-io-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-scanning-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flipzi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flipzi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flipzi
provider_slug: flipzi-io
scheme_count: 1
schemes:
- evidence: Send your API key in the X-API-Key header (e.g. fz_live_... ).
  header: X-API-Key
  how_to_obtain: Create an account at flipzi.io/account, verify email, and issue a key.
  location: header
  name: API Key
  type: apiKey
slug: flipzi-io-authentication
source_filename: flipzi-io-authentication.yml
source_heading: Authentication Profile
source_url: https://flipzi.io/docs/data/guides/authentication/
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://flipzi.io/docs/data/guides/authentication/\nsources:\n- https://flipzi.io/docs/data/guides/authentication/\n- https://flipzi.io/docs/data/guides/quickstart/\n- https://flipzi.io/docs/mcp/guides/setup/\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send your API key in the X-API-Key header (e.g. fz_live_... ).\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an account at flipzi.io/account, verify email, and issue a key.\ndocs: https://flipzi.io/docs/data/guides/authentication/\n"
source_yaml_url: https://artifacts.apis.io/flipzi-io/authentication/flipzi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trading Cards
- Market Data
- Pricing
---
