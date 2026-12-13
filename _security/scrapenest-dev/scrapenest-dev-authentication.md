---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scrapenest-dev-account-api-openapi.yml
  format: yaml
  label: ScrapeNest Account API
  slug: scrapenest-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-account-api-openapi.yml
- filename: scrapenest-dev-audio-api-openapi.yml
  format: yaml
  label: ScrapeNest Audio API
  slug: scrapenest-dev-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-audio-api-openapi.yml
- filename: scrapenest-dev-gas-prices-api-openapi.yml
  format: yaml
  label: ScrapeNest Gas prices API
  slug: scrapenest-dev-gas-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-gas-prices-api-openapi.yml
- filename: scrapenest-dev-google-maps-api-openapi.yml
  format: yaml
  label: ScrapeNest Google Maps API
  slug: scrapenest-dev-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-google-maps-api-openapi.yml
- filename: scrapenest-dev-runs-api-openapi.yml
  format: yaml
  label: ScrapeNest Runs API
  slug: scrapenest-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-runs-api-openapi.yml
- filename: scrapenest-dev-scrape-api-openapi.yml
  format: yaml
  label: ScrapeNest Scrape API
  slug: scrapenest-dev-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-scrape-api-openapi.yml
- filename: scrapenest-dev-search-api-openapi.yml
  format: yaml
  label: ScrapeNest Search API
  slug: scrapenest-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-search-api-openapi.yml
- filename: scrapenest-dev-translate-api-openapi.yml
  format: yaml
  label: ScrapeNest Translate API
  slug: scrapenest-dev-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-translate-api-openapi.yml
auth_types: []
description: One bearer token for web scraping, multi-engine web search, cited AI answers, Google Maps reviews, gas prices, audio transcripts, screenshots, PDFs and translation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ScrapeNest Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScrapeNest declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ScrapeNest
provider_slug: scrapenest-dev
scheme_count: 1
schemes:
- evidence: One bearer token for web scraping, multi-engine web search, cited AI answers, Google Maps reviews, gas prices, audio transcripts, screenshots, PDFs and translation.
  header: Authorization
  how_to_obtain: Mint an API key on /dashboard/keys and use it as the Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: scrapenest-dev-authentication
source_filename: scrapenest-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://scrapenest.dev/docs#mcp
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scrapenest.dev/docs#mcp\nsources:\n- https://scrapenest.dev/docs#mcp\ndescription: One bearer token for web scraping, multi-engine web search, cited AI answers, Google Maps reviews, gas prices, audio transcripts,\n  screenshots, PDFs and translation.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: One bearer token for web scraping, multi-engine web search, cited AI answers, Google Maps reviews, gas prices, audio transcripts,\n    screenshots, PDFs and translation.\n  location: header\n  header: Authorization\n  how_to_obtain: Mint an API key on /dashboard/keys and use it as the Bearer token.\nnote: No other authentication schemes (apiKey, oauth2, etc.) are documented on the page.\ndocs: https://scrapenest.dev/docs#mcp\n"
source_yaml_url: https://artifacts.apis.io/scrapenest-dev/authentication/scrapenest-dev-authentication.yml
summary_line: 1 scheme
tags:
- Web Scraping
- SERP
- AI Agents
- Maps Reviews
- Audio Transcripts
- Translation
---
