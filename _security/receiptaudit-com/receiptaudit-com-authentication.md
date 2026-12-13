---
anonymous_access: false
api_key_in: []
api_specs:
- filename: receiptaudit-com-account-api-openapi.yml
  format: yaml
  label: Receipt Audit Account API
  slug: receiptaudit-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-account-api-openapi.yml
- filename: receiptaudit-com-feedback-api-openapi.yml
  format: yaml
  label: Receipt Audit Feedback API
  slug: receiptaudit-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-feedback-api-openapi.yml
- filename: receiptaudit-com-keys-api-openapi.yml
  format: yaml
  label: Receipt Audit Keys API
  slug: receiptaudit-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-keys-api-openapi.yml
- filename: receiptaudit-com-receipts-api-openapi.yml
  format: yaml
  label: Receipt Audit Receipts API
  slug: receiptaudit-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-receipts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Receipt Audit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Receipt Audit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Receipt Audit
provider_slug: receiptaudit-com
scheme_count: 1
schemes:
- name: bearer
  scheme: Bearer
  sources:
  - openapi/receiptaudit-com-openapi.json
  type: http
slug: receiptaudit-com-authentication
source_filename: receiptaudit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/receiptaudit-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: Bearer\n  sources:\n  - openapi/receiptaudit-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/receiptaudit-com/authentication/receiptaudit-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Fraud Prevention
- Receipts
- OpenAPI
---
