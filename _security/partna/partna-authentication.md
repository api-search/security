---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: partna-account-api-openapi.yml
  format: yaml
  label: Partna Account API
  slug: partna-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-account-api-openapi.yml
- filename: partna-admin-api-openapi.yml
  format: yaml
  label: Partna Admin API
  slug: partna-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-admin-api-openapi.yml
- filename: partna-bank-api-openapi.yml
  format: yaml
  label: Partna Bank API
  slug: partna-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-bank-api-openapi.yml
- filename: partna-discount-api-openapi.yml
  format: yaml
  label: Partna Discount API
  slug: partna-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-discount-api-openapi.yml
- filename: partna-kyc-api-openapi.yml
  format: yaml
  label: Partna KYC API
  slug: partna-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-kyc-api-openapi.yml
- filename: partna-mfa-api-openapi.yml
  format: yaml
  label: Partna MFA API
  slug: partna-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-mfa-api-openapi.yml
- filename: partna-mock-api-openapi.yml
  format: yaml
  label: Partna Mock API
  slug: partna-mock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-mock-api-openapi.yml
- filename: partna-pricing-api-openapi.yml
  format: yaml
  label: Partna Pricing API
  slug: partna-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-pricing-api-openapi.yml
- filename: partna-ramp-api-openapi.yml
  format: yaml
  label: Partna Ramp API
  slug: partna-ramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-ramp-api-openapi.yml
- filename: partna-rate-api-openapi.yml
  format: yaml
  label: Partna Rate API
  slug: partna-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-rate-api-openapi.yml
- filename: partna-state-api-openapi.yml
  format: yaml
  label: Partna State API
  slug: partna-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-state-api-openapi.yml
- filename: partna-supported-api-openapi.yml
  format: yaml
  label: Partna Supported API
  slug: partna-supported-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-supported-api-openapi.yml
- filename: partna-transfer-api-openapi.yml
  format: yaml
  label: Partna Transfer API
  slug: partna-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-transfer-api-openapi.yml
- filename: partna-user-api-openapi.yml
  format: yaml
  label: Partna User API
  slug: partna-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-user-api-openapi.yml
- filename: partna-users-api-openapi.yml
  format: yaml
  label: Partna Users API
  slug: partna-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-users-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Partna Authentication
name_suffix: Authentication
oauth_flows: []
overview: Partna secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Partna
provider_slug: partna
scheme_count: 3
schemes:
- bearerFormat: JWT
  name: authorization
  note: Declared in the OpenAPI as an alternative bearer (JWT) scheme; the documentation describes only the x-api-key + x-api-user header pair.
  scheme: bearer
  sources:
  - openapi/partna-openapi.yml
  type: http
- description: Your API key. Provided during onboarding for both staging and production.
  in: header
  name: x-api-key
  parameter: x-api-key
  sources:
  - openapi/partna-openapi.yml
  type: apiKey
- description: Your merchant username. Provided during onboarding.
  in: header
  name: x-api-user
  parameter: x-api-user
  sources:
  - openapi/partna-openapi.yml
  type: apiKey
slug: partna-authentication
source_filename: partna-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.getpartna.com/v4/documentation/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: authorization\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/partna-openapi.yml\n  note: Declared in the OpenAPI as an alternative bearer (JWT) scheme; the documentation describes only the x-api-key + x-api-user header pair.\n- name: x-api-key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/partna-openapi.yml\n  description: Your API key. Provided during onboarding for both staging and production.\n- name: x-api-user\n  type: apiKey\n  in: header\n  parameter: x-api-user\n  sources:\n  - openapi/partna-openapi.yml\n  description: Your merchant username. Provided during onboarding.\ndocs: https://docs.getpartna.com/v4/documentation/authentication\nderived_from: openapi/partna-openapi.yml\ncombination: 'Every request to\
  \ the Partna API must include two headers: `x-api-key` and `x-api-user`.'\nkey_management:\n  operations:\n  - post-user-apikey\n  - get-user-apikeys\n  - get-user-apikey-scope\n  - post-user-invalidate-apikey\n  - delete-user-apikey\n  rotation: Use the Generate API Key endpoint to create a new key, update your integration, then invalidate the old key.\nenvironments:\n  separate_credentials: true\n  note: Your staging credentials only work against the staging environment and vice versa.\nip_allowlist:\n  operations:\n  - get-user-ip-whitelist\n  - post-user-ip-whitelist\n  - delete-user-ip-whitelist\nonboarding: Credentials (x-api-key and x-api-user) are provided during onboarding; no self-serve key issuance is documented.\n"
source_yaml_url: https://artifacts.apis.io/partna/authentication/partna-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- On-Ramp
- Off-Ramp
- Cross-Border Payments
- Africa
- KYC
- Fintech
---
