---
anonymous_access: false
api_key_in: []
api_specs:
- filename: obsideo-io-account-api-openapi.yml
  format: yaml
  label: Obsideo Account API
  slug: obsideo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-account-api-openapi.yml
- filename: obsideo-io-auth-api-openapi.yml
  format: yaml
  label: Obsideo Auth API
  slug: obsideo-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-auth-api-openapi.yml
- filename: obsideo-io-billing-api-openapi.yml
  format: yaml
  label: Obsideo Billing API
  slug: obsideo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-billing-api-openapi.yml
- filename: obsideo-io-health-api-openapi.yml
  format: yaml
  label: Obsideo Health API
  slug: obsideo-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-health-api-openapi.yml
- filename: obsideo-io-import-api-openapi.yml
  format: yaml
  label: Obsideo Import API
  slug: obsideo-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-import-api-openapi.yml
- filename: obsideo-io-notices-api-openapi.yml
  format: yaml
  label: Obsideo Notices API
  slug: obsideo-io-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-notices-api-openapi.yml
- filename: obsideo-io-shares-api-openapi.yml
  format: yaml
  label: Obsideo Shares API
  slug: obsideo-io-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-shares-api-openapi.yml
- filename: obsideo-io-trial-api-openapi.yml
  format: yaml
  label: Obsideo Trial API
  slug: obsideo-io-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-trial-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Obsideo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Obsideo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Obsideo
provider_slug: obsideo-io
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/obsideo-io-openapi.yml
  type: http
slug: obsideo-io-authentication
source_filename: obsideo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/obsideo-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/obsideo-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/obsideo-io/authentication/obsideo-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Storage
- Object Storage
- S3 Compatible
- Encryption
- Backups
- Decentralized Storage
- MCP
---
