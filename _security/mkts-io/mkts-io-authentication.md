---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: mkts-io-archive-api-openapi.yml
  format: yaml
  label: mkts Archive API
  slug: mkts-io-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-archive-api-openapi.yml
- filename: mkts-io-ask-api-openapi.yml
  format: yaml
  label: mkts Ask API
  slug: mkts-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-ask-api-openapi.yml
- filename: mkts-io-asset-api-openapi.yml
  format: yaml
  label: mkts Asset API
  slug: mkts-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-asset-api-openapi.yml
- filename: mkts-io-assets-api-openapi.yml
  format: yaml
  label: mkts Assets API
  slug: mkts-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-assets-api-openapi.yml
- filename: mkts-io-brief-api-openapi.yml
  format: yaml
  label: mkts Brief API
  slug: mkts-io-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-brief-api-openapi.yml
- filename: mkts-io-changelog-api-openapi.yml
  format: yaml
  label: mkts Changelog API
  slug: mkts-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-changelog-api-openapi.yml
- filename: mkts-io-compare-api-openapi.yml
  format: yaml
  label: mkts Compare API
  slug: mkts-io-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-compare-api-openapi.yml
- filename: mkts-io-earnings-api-openapi.yml
  format: yaml
  label: mkts Earnings API
  slug: mkts-io-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-earnings-api-openapi.yml
- filename: mkts-io-filings-api-openapi.yml
  format: yaml
  label: mkts Filings API
  slug: mkts-io-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-filings-api-openapi.yml
- filename: mkts-io-fundamentals-api-openapi.yml
  format: yaml
  label: mkts Fundamentals API
  slug: mkts-io-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-fundamentals-api-openapi.yml
- filename: mkts-io-journal-api-openapi.yml
  format: yaml
  label: mkts Journal API
  slug: mkts-io-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-journal-api-openapi.yml
- filename: mkts-io-macro-api-openapi.yml
  format: yaml
  label: mkts Macro API
  slug: mkts-io-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-macro-api-openapi.yml
- filename: mkts-io-market-api-openapi.yml
  format: yaml
  label: mkts Market API
  slug: mkts-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-market-api-openapi.yml
- filename: mkts-io-movers-api-openapi.yml
  format: yaml
  label: mkts Movers API
  slug: mkts-io-movers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-movers-api-openapi.yml
- filename: mkts-io-news-api-openapi.yml
  format: yaml
  label: mkts News API
  slug: mkts-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-news-api-openapi.yml
- filename: mkts-io-ping-api-openapi.yml
  format: yaml
  label: mkts Ping API
  slug: mkts-io-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-ping-api-openapi.yml
- filename: mkts-io-portfolio-api-openapi.yml
  format: yaml
  label: mkts Portfolio API
  slug: mkts-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-portfolio-api-openapi.yml
- filename: mkts-io-register-api-openapi.yml
  format: yaml
  label: mkts Register API
  slug: mkts-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-register-api-openapi.yml
- filename: mkts-io-screen-api-openapi.yml
  format: yaml
  label: mkts Screen API
  slug: mkts-io-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-screen-api-openapi.yml
- filename: mkts-io-sectors-api-openapi.yml
  format: yaml
  label: mkts Sectors API
  slug: mkts-io-sectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-sectors-api-openapi.yml
- filename: mkts-io-trending-api-openapi.yml
  format: yaml
  label: mkts Trending API
  slug: mkts-io-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-trending-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: mkts Authentication
name_suffix: Authentication
oauth_flows: []
overview: mkts secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: mkts
provider_slug: mkts-io
scheme_count: 2
schemes:
- description: Optional API key. Keyless works for public market data; a valid key applies authenticated-tier limits and is required for portfolio, watchlist, journal and POST /ask.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/mkts-io-market-data-api-openapi.yml
  type: apiKey
- description: 'The same mk_live_ key sent as Authorization: Bearer (documented on the developers page; not declared in the OpenAPI).'
  name: BearerKey
  scheme: bearer
  sources:
  - https://mkts.io/developers
  type: http
slug: mkts-io-authentication
source_filename: mkts-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mkts.io/developers#authentication; openapi/mkts-io-market-data-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/mkts-io-market-data-api-openapi.yml\n  description: Optional API key. Keyless works for public market data; a valid key applies authenticated-tier limits and is required for portfolio,\n    watchlist, journal and POST /ask.\n- name: BearerKey\n  type: http\n  scheme: bearer\n  description: 'The same mk_live_ key sent as Authorization: Bearer (documented on the developers page; not declared in the OpenAPI).'\n  sources:\n  - https://mkts.io/developers\ndocs: https://mkts.io/developers\nkey_issuance:\n  operation: postRegister\n  note: 'POST /api/v1/register issues one free key per real email; repeat returns 409; rotate: true replaces the key.'\nanonymous_access: true\n"
source_yaml_url: https://artifacts.apis.io/mkts-io/authentication/mkts-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Market Data
- Financial Data
- Stocks
- Cryptocurrency
- ETFs
- SEC Filings
- MCP
- AI Agents
---
