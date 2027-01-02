---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: remi-bid-request-api-openapi.yml
  format: yaml
  label: Remi Bid Request API
  slug: remi-bid-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-bid-request-api-openapi.yml
- filename: remi-claim-api-openapi.yml
  format: yaml
  label: Remi Claim API
  slug: remi-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-claim-api-openapi.yml
- filename: remi-health-api-openapi.yml
  format: yaml
  label: Remi Health API
  slug: remi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-health-api-openapi.yml
- filename: remi-hic-api-openapi.yml
  format: yaml
  label: Remi HIC API
  slug: remi-hic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-hic-api-openapi.yml
- filename: remi-ntp-api-openapi.yml
  format: yaml
  label: Remi NTP API
  slug: remi-ntp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-ntp-api-openapi.yml
- filename: remi-project-api-openapi.yml
  format: yaml
  label: Remi Project API
  slug: remi-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-project-api-openapi.yml
- filename: remi-quote-api-openapi.yml
  format: yaml
  label: Remi Quote API
  slug: remi-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-quote-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Remi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remi secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Remi
provider_slug: remi
scheme_count: 1
schemes:
- description: Include this header in all authenticated requests.
  in: header
  name: ApiKeyAuth
  parameter: x-remi-key
  sources:
  - openapi/remi-openapi.yml
  type: apiKey
slug: remi-authentication
source_filename: remi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/remi-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-remi-key\n  description: Include this header in all authenticated requests.\n  sources:\n  - openapi/remi-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/remi/authentication/remi-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Roofing
- Home Improvement
- Construction
- Solar
- Insurance Claims
- Partner API
---
