---
anonymous_access: false
api_key_in: []
api_specs:
- filename: serpwiz-com-account-api-openapi.yml
  format: yaml
  label: SerpWiz Account API
  slug: serpwiz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-account-api-openapi.yml
- filename: serpwiz-com-batches-api-openapi.yml
  format: yaml
  label: SerpWiz Batches API
  slug: serpwiz-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-batches-api-openapi.yml
- filename: serpwiz-com-google-api-openapi.yml
  format: yaml
  label: SerpWiz Google API
  slug: serpwiz-com-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-api-openapi.yml
- filename: serpwiz-com-rank-tracker-api-openapi.yml
  format: yaml
  label: SerpWiz Rank Tracker API
  slug: serpwiz-com-rank-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-tracker-api-openapi.yml
- filename: serpwiz-com-google-maps-api-openapi.yml
  format: yaml
  label: SerpWiz Google Maps API
  slug: serpwiz-com-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-maps-api-openapi.yml
- filename: serpwiz-com-google-search-api-openapi.yml
  format: yaml
  label: SerpWiz Google Search API
  slug: serpwiz-com-google-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-search-api-openapi.yml
- filename: serpwiz-com-payments-api-openapi.yml
  format: yaml
  label: SerpWiz Payments API
  slug: serpwiz-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-payments-api-openapi.yml
- filename: serpwiz-com-rank-api-openapi.yml
  format: yaml
  label: SerpWiz Rank API
  slug: serpwiz-com-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-api-openapi.yml
auth_types:
- apiKey
description: Authentication schemes for SerpWiz API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SerpWiz Authentication
name_suffix: Authentication
oauth_flows: []
overview: SerpWiz secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SerpWiz
provider_slug: serpwiz-com
scheme_count: 3
schemes:
- evidence: Every request needs an API key.
  header: X-API-Key
  how_to_obtain: Create and revoke keys in Dashboard → API keys.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Bearer token | `Authorization: Bearer sw_live_…` | Handy for HTTP clients and agent frameworks that only support bearer auth.'
  header: Authorization
  how_to_obtain: Create and revoke keys in Dashboard → API keys.
  location: header
  name: Bearer token
  type: apiKey
- evidence: Query parameter | `?api_key=sw_live_…` | Convenient for quick tests and spreadsheets.
  how_to_obtain: Create and revoke keys in Dashboard → API keys.
  location: query
  name: Query parameter
  type: apiKey
slug: serpwiz-com-authentication
source_filename: serpwiz-com-authentication.yml
source_heading: Authentication Profile
source_url: https://serpwiz.com/docs/authentication.md
source_yaml: "generated: '2026-12-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://serpwiz.com/docs/authentication.md\nsources:\n- https://serpwiz.com/docs/authentication.md\n- https://serpwiz.com/docs/authentication\n- https://serpwiz.com/docs/quickstart.md\n- https://serpwiz.com/docs/quickstart\ndescription: Authentication schemes for SerpWiz API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request needs an API key.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create and revoke keys in Dashboard → API keys.\n- type: apiKey\n  name: Bearer token\n  evidence: 'Bearer token | `Authorization: Bearer sw_live_…` | Handy for HTTP clients and agent frameworks that only support bearer auth.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys in Dashboard → API keys.\n- type: apiKey\n  name: Query parameter\n  evidence: Query parameter | `?api_key=sw_live_…` | Convenient for quick tests and spreadsheets.\n\
  \  location: query\n  how_to_obtain: Create and revoke keys in Dashboard → API keys.\nnote: No OAuth2, HTTP basic, JWT, HMAC, or mTLS schemes are documented.\ndocs: https://serpwiz.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/serpwiz-com/authentication/serpwiz-com-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Search
- Google
- Real-Time
- SERP
- Search API
- Maps API
- Real‑time Data
- Developer Tools
- AI Agents
- Pricing
---
