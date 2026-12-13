---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: prijsprofeet-nl-deals-api-openapi.yml
  format: yaml
  label: PrijsProfeet Deals API
  slug: prijsprofeet-nl-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-deals-api-openapi.yml
- filename: prijsprofeet-nl-health-api-openapi.yml
  format: yaml
  label: PrijsProfeet Health API
  slug: prijsprofeet-nl-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-health-api-openapi.yml
- filename: prijsprofeet-nl-matching-api-openapi.yml
  format: yaml
  label: PrijsProfeet Matching API
  slug: prijsprofeet-nl-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-matching-api-openapi.yml
- filename: prijsprofeet-nl-partners-api-openapi.yml
  format: yaml
  label: PrijsProfeet Partners API
  slug: prijsprofeet-nl-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-partners-api-openapi.yml
- filename: prijsprofeet-nl-private-label-api-openapi.yml
  format: yaml
  label: PrijsProfeet Private Label API
  slug: prijsprofeet-nl-private-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-private-label-api-openapi.yml
- filename: prijsprofeet-nl-products-api-openapi.yml
  format: yaml
  label: PrijsProfeet Products API
  slug: prijsprofeet-nl-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-products-api-openapi.yml
- filename: prijsprofeet-nl-reports-api-openapi.yml
  format: yaml
  label: PrijsProfeet Reports API
  slug: prijsprofeet-nl-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-reports-api-openapi.yml
- filename: prijsprofeet-nl-search-api-openapi.yml
  format: yaml
  label: PrijsProfeet Search API
  slug: prijsprofeet-nl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-search-api-openapi.yml
- filename: prijsprofeet-nl-shelf-prices-api-openapi.yml
  format: yaml
  label: PrijsProfeet Shelf Prices API
  slug: prijsprofeet-nl-shelf-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-shelf-prices-api-openapi.yml
- filename: prijsprofeet-nl-sla-api-openapi.yml
  format: yaml
  label: PrijsProfeet Sla API
  slug: prijsprofeet-nl-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-sla-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PrijsProfeet Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrijsProfeet secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PrijsProfeet
provider_slug: prijsprofeet-nl
scheme_count: 1
schemes:
- description: Partner key, sent as the `X-API-Key` header. Required on the endpoints marked with a lock; most of those also need a paid plan (trial, pro or business). Optional everywhere else — the Gratis tier needs no key — but sending it raises your rate limit from the anonymous per-endpoint caps to your plan's. An unknown key on an optional endpoint is served as keyless, with an `X-PrijsProfeet-Notice` heade
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/prijsprofeet-nl-openapi.json
  type: apiKey
slug: prijsprofeet-nl-authentication
source_filename: prijsprofeet-nl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prijsprofeet-nl-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Partner key, sent as the `X-API-Key` header. Required on the endpoints marked\n    with a lock; most of those also need a paid plan (trial, pro or business). Optional everywhere\n    else — the Gratis tier needs no key — but sending it raises your rate limit from the anonymous\n    per-endpoint caps to your plan's. An unknown key on an optional endpoint is served as keyless,\n    with an `X-PrijsProfeet-Notice` heade\n  sources:\n  - openapi/prijsprofeet-nl-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/prijsprofeet-nl/authentication/prijsprofeet-nl-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Price Comparison
- Supermarket Deals
- Dutch
- E-Commerce
- Retail
---
