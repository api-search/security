---
anonymous_access: false
api_key_in: []
api_specs:
- filename: upgrowth-dz-activities-api-openapi.yml
  format: yaml
  label: UpGrowth Activities API
  slug: upgrowth-dz-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-activities-api-openapi.yml
- filename: upgrowth-dz-anae-api-openapi.yml
  format: yaml
  label: UpGrowth ANAE API
  slug: upgrowth-dz-anae-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-anae-api-openapi.yml
- filename: upgrowth-dz-business-rules-api-openapi.yml
  format: yaml
  label: UpGrowth Business rules API
  slug: upgrowth-dz-business-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-business-rules-api-openapi.yml
- filename: upgrowth-dz-calculators-api-openapi.yml
  format: yaml
  label: UpGrowth Calculators API
  slug: upgrowth-dz-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-calculators-api-openapi.yml
- filename: upgrowth-dz-communes-and-post-offices-api-openapi.yml
  format: yaml
  label: UpGrowth Communes and post offices API
  slug: upgrowth-dz-communes-and-post-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-communes-and-post-offices-api-openapi.yml
- filename: upgrowth-dz-company-creation-api-openapi.yml
  format: yaml
  label: UpGrowth Company creation API
  slug: upgrowth-dz-company-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-company-creation-api-openapi.yml
- filename: upgrowth-dz-countries-api-openapi.yml
  format: yaml
  label: UpGrowth Countries API
  slug: upgrowth-dz-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-countries-api-openapi.yml
- filename: upgrowth-dz-customs-tariff-api-openapi.yml
  format: yaml
  label: UpGrowth Customs tariff API
  slug: upgrowth-dz-customs-tariff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-customs-tariff-api-openapi.yml
- filename: upgrowth-dz-institutions-api-openapi.yml
  format: yaml
  label: UpGrowth Institutions API
  slug: upgrowth-dz-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-institutions-api-openapi.yml
- filename: upgrowth-dz-journal-officiel-api-openapi.yml
  format: yaml
  label: UpGrowth Journal Officiel API
  slug: upgrowth-dz-journal-officiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-journal-officiel-api-openapi.yml
- filename: upgrowth-dz-meta-api-openapi.yml
  format: yaml
  label: UpGrowth Meta API
  slug: upgrowth-dz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-meta-api-openapi.yml
- filename: upgrowth-dz-social-contributions-api-openapi.yml
  format: yaml
  label: UpGrowth Social contributions API
  slug: upgrowth-dz-social-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-social-contributions-api-openapi.yml
- filename: upgrowth-dz-tax-codes-api-openapi.yml
  format: yaml
  label: UpGrowth Tax codes API
  slug: upgrowth-dz-tax-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-tax-codes-api-openapi.yml
- filename: upgrowth-dz-tax-rates-api-openapi.yml
  format: yaml
  label: UpGrowth Tax rates API
  slug: upgrowth-dz-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-tax-rates-api-openapi.yml
- filename: upgrowth-dz-wilayas-api-openapi.yml
  format: yaml
  label: UpGrowth Wilayas API
  slug: upgrowth-dz-wilayas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-wilayas-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: UpGrowth Authentication
name_suffix: Authentication
oauth_flows: []
overview: UpGrowth secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: UpGrowth
provider_slug: upgrowth-dz
scheme_count: 1
schemes:
- bearerFormat: ugk_...
  description: 'An UpGrowth API key, which starts with ugk_. Optional: without it the free tier applies (20 calls per UTC day per IP address, Algeria only). A malformed or revoked key is refused with 401 invalid_key.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/upgrowth-dz-openapi.yml
  type: http
slug: upgrowth-dz-authentication
source_filename: upgrowth-dz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/upgrowth-dz-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ugk_...\n  description: 'An UpGrowth API key, which starts with ugk_. Optional: without it the free tier\n    applies (20 calls per UTC day per IP address, Algeria only). A malformed or revoked key\n    is refused with 401 invalid_key.'\n  sources:\n  - openapi/upgrowth-dz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/upgrowth-dz/authentication/upgrowth-dz-authentication.yml
summary_line: http · 1 scheme
tags:
- Algeria
- Entrepreneurship
- Platform
- Services
- Business
- Support
---
