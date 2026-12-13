---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: safetydatasheetapi-v1-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI v1 API
  slug: safetydatasheetapi-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-v1-api-openapi.yml
- filename: safetydatasheetapi-account-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Account API
  slug: safetydatasheetapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-account-api-openapi.yml
- filename: safetydatasheetapi-bulk-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Bulk API
  slug: safetydatasheetapi-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-bulk-api-openapi.yml
- filename: safetydatasheetapi-extraction-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Extraction API
  slug: safetydatasheetapi-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-extraction-api-openapi.yml
- filename: safetydatasheetapi-website-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Website API
  slug: safetydatasheetapi-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-website-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SafetyDataSheetAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SafetyDataSheetAPI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SafetyDataSheetAPI
provider_slug: safetydatasheetapi
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'API key sent as `Authorization: Bearer <api_key>`. Never send keys in the query string.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/safetydatasheetapi-openapi.yaml
  type: http
- description: Alternative to the Bearer header. Send the same API key as `X-API-Key`.
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/safetydatasheetapi-openapi.yaml
  type: apiKey
slug: safetydatasheetapi-authentication
source_filename: safetydatasheetapi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-25'\nmethod: derived\nsource: openapi/safetydatasheetapi-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'API key sent as `Authorization: Bearer <api_key>`. Never send keys in the query\n    string.'\n  sources:\n  - openapi/safetydatasheetapi-openapi.yaml\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Alternative to the Bearer header. Send the same API key as `X-API-Key`.\n  sources:\n  - openapi/safetydatasheetapi-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/safetydatasheetapi/authentication/safetydatasheetapi-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Safety Data Sheets
- msds
- Ghs Classification
- Chemical Compliance
- EHS
- Regulatory Compliance
- Document Extraction
- OCR
- Pdf to Json
- Data Normalization
- ERP Integration
- PLM
- Supply Chain
- Chemicals
---
