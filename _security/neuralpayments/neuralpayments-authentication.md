---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: neuralpayments-account-api-openapi.yml
  format: yaml
  label: Neural Payments Account API
  slug: neuralpayments-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-account-api-openapi.yml
- filename: neuralpayments-card-api-openapi.yml
  format: yaml
  label: Neural Payments Card API
  slug: neuralpayments-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-card-api-openapi.yml
- filename: neuralpayments-fiuicustomization-api-openapi.yml
  format: yaml
  label: Neural Payments Fi UI Customization API
  slug: neuralpayments-fiuicustomization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-fiuicustomization-api-openapi.yml
- filename: neuralpayments-identifier-api-openapi.yml
  format: yaml
  label: Neural Payments Identifier API
  slug: neuralpayments-identifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-identifier-api-openapi.yml
- filename: neuralpayments-notification-api-openapi.yml
  format: yaml
  label: Neural Payments Notification API
  slug: neuralpayments-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-notification-api-openapi.yml
- filename: neuralpayments-request-for-pay-api-openapi.yml
  format: yaml
  label: Neural Payments Request for Pay API
  slug: neuralpayments-request-for-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-request-for-pay-api-openapi.yml
- filename: neuralpayments-scheduler-api-openapi.yml
  format: yaml
  label: Neural Payments Scheduler API
  slug: neuralpayments-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-scheduler-api-openapi.yml
- filename: neuralpayments-session-api-openapi.yml
  format: yaml
  label: Neural Payments Session API
  slug: neuralpayments-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-session-api-openapi.yml
- filename: neuralpayments-transfer-api-openapi.yml
  format: yaml
  label: Neural Payments Transfer API
  slug: neuralpayments-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-transfer-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Neural Payments Authentication
name_suffix: Authentication
oauth_flows: []
overview: Neural Payments secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Neural Payments
provider_slug: neuralpayments
scheme_count: 2
schemes:
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/neuralpayments-openapi.json
  type: http
- in: cookie
  name: CookieAuth
  parameter: np-sending
  sources:
  - openapi/neuralpayments-openapi.json
  type: apiKey
slug: neuralpayments-authentication
source_filename: neuralpayments-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/neuralpayments-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/neuralpayments-openapi.json\n- name: CookieAuth\n  type: apiKey\n  in: cookie\n  parameter: np-sending\n  sources:\n  - openapi/neuralpayments-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/neuralpayments/authentication/neuralpayments-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Payments
- Banking
- Fintech
- ACH
- RTP
---
