---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: qeaas-eu-admin-api-openapi.yml
  format: yaml
  label: Q-EaaS Admin API
  slug: qeaas-eu-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-admin-api-openapi.yml
- filename: qeaas-eu-developer-api-openapi.yml
  format: yaml
  label: Q-EaaS Developer API
  slug: qeaas-eu-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-developer-api-openapi.yml
- filename: qeaas-eu-kem-api-openapi.yml
  format: yaml
  label: Q-EaaS Kem API
  slug: qeaas-eu-kem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-kem-api-openapi.yml
- filename: qeaas-eu-public-api-openapi.yml
  format: yaml
  label: Q-EaaS Public API
  slug: qeaas-eu-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-public-api-openapi.yml
- filename: qeaas-eu-verify-api-openapi.yml
  format: yaml
  label: Q-EaaS Verify API
  slug: qeaas-eu-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-verify-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Q-EaaS Authentication
name_suffix: Authentication
oauth_flows: []
overview: Q-EaaS secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Q-EaaS
provider_slug: qeaas-eu
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/qeaas-eu-openapi.yml
  type: apiKey
- in: header
  name: AdminTokenAuth
  parameter: X-Admin-Token
  sources:
  - openapi/qeaas-eu-openapi.yml
  type: apiKey
slug: qeaas-eu-authentication
source_filename: qeaas-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qeaas-eu-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/qeaas-eu-openapi.yml\n- name: AdminTokenAuth\n  type: apiKey\n  in: header\n  parameter: X-Admin-Token\n  sources:\n  - openapi/qeaas-eu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qeaas-eu/authentication/qeaas-eu-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Quantum
- Entropy
- Randomness
- QRNG
- Cryptography
---
