---
anonymous_access: false
api_key_in: []
api_specs:
- filename: neckrez-tech-catalogue-api-openapi.yml
  format: yaml
  label: Neckrez Catalogue API
  slug: neckrez-tech-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neckrez-tech/openapi/neckrez-tech-catalogue-api-openapi.yml
- filename: neckrez-tech-public-api-api-openapi.yml
  format: yaml
  label: Neckrez Public API
  slug: neckrez-tech-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neckrez-tech/openapi/neckrez-tech-public-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Neckrez Authentication
name_suffix: Authentication
oauth_flows: []
overview: Neckrez secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Neckrez
provider_slug: neckrez-tech
scheme_count: 1
schemes:
- bearerFormat: nek_...
  description: Personal API key from https://neckrez.tech/dashboard/api-keys
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/neckrez-tech-openapi.json
  type: http
slug: neckrez-tech-authentication
source_filename: neckrez-tech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/neckrez-tech-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: nek_...\n  description: Personal API key from https://neckrez.tech/dashboard/api-keys\n  sources:\n  - openapi/neckrez-tech-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/neckrez-tech/authentication/neckrez-tech-authentication.yml
summary_line: http · 1 scheme
tags:
- Hosting
- VPS
- Crypto Payments
- Cloud
---
