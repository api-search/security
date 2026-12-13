---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pigi-finance-account-api-openapi.yml
  format: yaml
  label: pigi.finance Account API
  slug: pigi-finance-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-account-api-openapi.yml
- filename: pigi-finance-auth-api-openapi.yml
  format: yaml
  label: pigi.finance Auth API
  slug: pigi-finance-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-auth-api-openapi.yml
- filename: pigi-finance-hacks-api-openapi.yml
  format: yaml
  label: pigi.finance Hacks API
  slug: pigi-finance-hacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-hacks-api-openapi.yml
- filename: pigi-finance-meta-api-openapi.yml
  format: yaml
  label: pigi.finance Meta API
  slug: pigi-finance-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-meta-api-openapi.yml
- filename: pigi-finance-protocols-api-openapi.yml
  format: yaml
  label: pigi.finance Protocols API
  slug: pigi-finance-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-protocols-api-openapi.yml
- filename: pigi-finance-rates-api-openapi.yml
  format: yaml
  label: pigi.finance Rates API
  slug: pigi-finance-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-rates-api-openapi.yml
- filename: pigi-finance-vaults-api-openapi.yml
  format: yaml
  label: pigi.finance Vaults API
  slug: pigi-finance-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-vaults-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: pigi.finance Authentication
name_suffix: Authentication
oauth_flows: []
overview: pigi.finance secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: pigi.finance
provider_slug: pigi-finance
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pigi-finance-openapi.yml
  type: http
slug: pigi-finance-authentication
source_filename: pigi-finance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pigi-finance-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/pigi-finance-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pigi-finance/authentication/pigi-finance-authentication.yml
summary_line: http · 1 scheme
tags:
- DeFi
- Vault
- Analytics
- Finance
---
