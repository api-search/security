---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vouched0c75-aml-api-openapi.yml
  format: yaml
  label: Vouched Aml API
  slug: vouched0c75-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-aml-api-openapi.yml
- filename: vouched0c75-crosscheck-api-openapi.yml
  format: yaml
  label: Vouched Crosscheck API
  slug: vouched0c75-crosscheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-crosscheck-api-openapi.yml
- filename: vouched0c75-dob-api-openapi.yml
  format: yaml
  label: Vouched Dob API
  slug: vouched0c75-dob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-dob-api-openapi.yml
- filename: vouched0c75-documents-api-openapi.yml
  format: yaml
  label: Vouched Documents API
  slug: vouched0c75-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-documents-api-openapi.yml
- filename: vouched0c75-invites-api-openapi.yml
  format: yaml
  label: Vouched Invites API
  slug: vouched0c75-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-invites-api-openapi.yml
- filename: vouched0c75-jobs-api-openapi.yml
  format: yaml
  label: Vouched Jobs API
  slug: vouched0c75-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-jobs-api-openapi.yml
- filename: vouched0c75-ssn-api-openapi.yml
  format: yaml
  label: Vouched Ssn API
  slug: vouched0c75-ssn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-ssn-api-openapi.yml
- filename: vouched0c75-tin-api-openapi.yml
  format: yaml
  label: Vouched Tin API
  slug: vouched0c75-tin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-tin-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vouched Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vouched secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vouched
provider_slug: vouched0c75
scheme_count: 1
schemes:
- description: The authentication private key
  in: header
  name: X-API-Key
  parameter: X-API-Key
  sources:
  - openapi/vouched0c75-vouched-api-openapi.yml
  type: apiKey
slug: vouched0c75-authentication
source_filename: vouched0c75-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/vouched0c75-vouched-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-API-Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: The authentication private key\n  sources:\n  - openapi/vouched0c75-vouched-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vouched0c75/authentication/vouched0c75-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Identity
- Verification
- KYA
- Platform
---
