---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: themeparks-wiki-destinations-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Destinations API
  slug: themeparks-wiki-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-destinations-api-openapi.yml
- filename: themeparks-wiki-entities-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Entities API
  slug: themeparks-wiki-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-entities-api-openapi.yml
- filename: themeparks-wiki-entity-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Entity API
  slug: themeparks-wiki-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-entity-api-openapi.yml
- filename: themeparks-wiki-me-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Me API
  slug: themeparks-wiki-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-me-api-openapi.yml
- filename: themeparks-wiki-search-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Search API
  slug: themeparks-wiki-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-search-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ThemeParks.wiki Authentication
name_suffix: Authentication
oauth_flows: []
overview: ThemeParks.wiki secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ThemeParks.wiki
provider_slug: themeparks-wiki
scheme_count: 1
schemes:
- description: 'Optional on the data endpoints and required for GET /v1/me. Without a key you get the anonymous allowance; with one, you get your plan''s. The pricing page lists every limit for each plan: https://www.themeparks.wiki/pricing'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/dev.json
  type: apiKey
slug: themeparks-wiki-authentication
source_filename: themeparks-wiki-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/dev.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Optional on the data endpoints and required for GET /v1/me. Without a key you\n    get the anonymous allowance; with one, you get your plan''s. The pricing page lists every\n    limit for each plan: https://www.themeparks.wiki/pricing'\n  sources:\n  - openapi/dev.json\n"
source_yaml_url: https://artifacts.apis.io/themeparks-wiki/authentication/themeparks-wiki-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Entertainment
- Real-Time
- Theme Parks
- Wait Times
- Travel
---
