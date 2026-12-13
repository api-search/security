---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ribqa-com-admin-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Admin API
  slug: ribqa-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-admin-api-openapi.yml
- filename: ribqa-com-auth-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Auth API
  slug: ribqa-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-auth-api-openapi.yml
- filename: ribqa-com-billing-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Billing API
  slug: ribqa-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-billing-api-openapi.yml
- filename: ribqa-com-health-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Health API
  slug: ribqa-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-health-api-openapi.yml
- filename: ribqa-com-market-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Market API
  slug: ribqa-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-market-api-openapi.yml
- filename: ribqa-com-ml-api-openapi.yml
  format: yaml
  label: Sentinel Aleph ML API
  slug: ribqa-com-ml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-ml-api-openapi.yml
- filename: ribqa-com-preferences-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Preferences API
  slug: ribqa-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-preferences-api-openapi.yml
- filename: ribqa-com-scanner-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Scanner API
  slug: ribqa-com-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-scanner-api-openapi.yml
- filename: ribqa-com-signals-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Signals API
  slug: ribqa-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-signals-api-openapi.yml
- filename: ribqa-com-strategies-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Strategies API
  slug: ribqa-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-strategies-api-openapi.yml
- filename: ribqa-com-stream-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Stream API
  slug: ribqa-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-stream-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sentinel Aleph Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sentinel Aleph secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sentinel Aleph
provider_slug: ribqa-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/ribqa-com-openapi.yaml
  type: http
slug: ribqa-com-authentication
source_filename: ribqa-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/ribqa-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/ribqa-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/ribqa-com/authentication/ribqa-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cryptocurrency
- Market Intelligence
- Trading Tools
- Open Source
---
