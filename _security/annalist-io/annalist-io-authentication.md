---
anonymous_access: true
api_key_in: []
api_specs:
- filename: annalist-io-atlas-api-openapi.yml
  format: yaml
  label: Annalist Atlas API
  slug: annalist-io-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-atlas-api-openapi.yml
- filename: annalist-io-atlas-json-api-openapi.yml
  format: yaml
  label: Annalist Atlas.json API
  slug: annalist-io-atlas-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-atlas-json-api-openapi.yml
- filename: annalist-io-atlas-matrices-json-api-openapi.yml
  format: yaml
  label: Annalist Atlas Matrices.json API
  slug: annalist-io-atlas-matrices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-atlas-matrices-json-api-openapi.yml
- filename: annalist-io-benchmarks-json-api-openapi.yml
  format: yaml
  label: Annalist Benchmarks.json API
  slug: annalist-io-benchmarks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-benchmarks-json-api-openapi.yml
- filename: annalist-io-changes-json-api-openapi.yml
  format: yaml
  label: Annalist Changes.json API
  slug: annalist-io-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-changes-json-api-openapi.yml
- filename: annalist-io-companies-api-openapi.yml
  format: yaml
  label: Annalist Companies API
  slug: annalist-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-companies-api-openapi.yml
- filename: annalist-io-companies-json-api-openapi.yml
  format: yaml
  label: Annalist Companies.json API
  slug: annalist-io-companies-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-companies-json-api-openapi.yml
- filename: annalist-io-deal-lab-api-openapi.yml
  format: yaml
  label: Annalist Deal Lab API
  slug: annalist-io-deal-lab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-deal-lab-api-openapi.yml
- filename: annalist-io-loan-book-api-openapi.yml
  format: yaml
  label: Annalist Loan Book API
  slug: annalist-io-loan-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-loan-book-api-openapi.yml
- filename: annalist-io-loan-book-json-api-openapi.yml
  format: yaml
  label: Annalist Loan Book.json API
  slug: annalist-io-loan-book-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-loan-book-json-api-openapi.yml
- filename: annalist-io-overview-json-api-openapi.yml
  format: yaml
  label: Annalist Overview.json API
  slug: annalist-io-overview-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-overview-json-api-openapi.yml
- filename: annalist-io-ownership-json-api-openapi.yml
  format: yaml
  label: Annalist Ownership.json API
  slug: annalist-io-ownership-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-ownership-json-api-openapi.yml
- filename: annalist-io-panel-api-openapi.yml
  format: yaml
  label: Annalist Panel API
  slug: annalist-io-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-panel-api-openapi.yml
- filename: annalist-io-quality-json-api-openapi.yml
  format: yaml
  label: Annalist Quality.json API
  slug: annalist-io-quality-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-quality-json-api-openapi.yml
- filename: annalist-io-screener-banks-json-api-openapi.yml
  format: yaml
  label: Annalist Screener Banks.json API
  slug: annalist-io-screener-banks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-screener-banks-json-api-openapi.yml
- filename: annalist-io-screener-json-api-openapi.yml
  format: yaml
  label: Annalist Screener.json API
  slug: annalist-io-screener-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-screener-json-api-openapi.yml
- filename: annalist-io-search-api-openapi.yml
  format: yaml
  label: Annalist Search API
  slug: annalist-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Annalist Authentication
name_suffix: Authentication
oauth_flows: []
overview: Annalist declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Annalist
provider_slug: annalist-io
scheme_count: 1
schemes:
- applies_to:
  - https://annalist.io/api/v1
  - https://annalist.io/mcp
  evidence: Read-only; no account or key is needed.
  type: none
slug: annalist-io-authentication
source_filename: annalist-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Annalist authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- 'https://annalist.io/api/v1/openapi.json (info.description: \"Read-only, no authentication.\")'\n- https://annalist.io/llms.txt\n- 'https://annalist.io/.well-known/mcp/server-card.json (authentication.required: false)'\ndocs: https://annalist.io/llms.txt\nschemes:\n- type: none\n  applies_to:\n  - https://annalist.io/api/v1\n  - https://annalist.io/mcp\n  evidence: Read-only; no account or key is needed.\nsummary: 'Both the static REST API and the MCP server are anonymous. The docs ask clients to send their own User-Agent: the hosting service answers HTTP 403 (Cloudflare error 1010) to User-Agents starting with Python-urllib or libwww-perl.'\n"
source_yaml_url: https://artifacts.apis.io/annalist-io/authentication/annalist-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Financial Data
- Financial Statements
- Fundamentals
- SEC Filings
- Credit
- MCP
- Open Data
---
