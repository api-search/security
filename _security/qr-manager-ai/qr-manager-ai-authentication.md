---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qr-manager-ai-analytics-api-openapi.yml
  format: yaml
  label: QR Manager Analytics API
  slug: qr-manager-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-analytics-api-openapi.yml
- filename: qr-manager-ai-folders-api-openapi.yml
  format: yaml
  label: QR Manager Folders API
  slug: qr-manager-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-folders-api-openapi.yml
- filename: qr-manager-ai-notifications-api-openapi.yml
  format: yaml
  label: QR Manager Notifications API
  slug: qr-manager-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-notifications-api-openapi.yml
- filename: qr-manager-ai-qr-codes-api-openapi.yml
  format: yaml
  label: QR Manager QR Codes API
  slug: qr-manager-ai-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qr-manager-ai/openapi/qr-manager-ai-qr-codes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: QR Manager Authentication
name_suffix: Authentication
oauth_flows: []
overview: QR Manager secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: QR Manager
provider_slug: qr-manager-ai
scheme_count: 1
schemes:
- description: API key from Settings → API Keys. Keys are prefixed with `qrm_`.
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/qr-manager-ai-openapi.yml
  type: http
slug: qr-manager-ai-authentication
source_filename: qr-manager-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qr-manager-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  description: API key from Settings → API Keys. Keys are prefixed with `qrm_`.\n  sources:\n  - openapi/qr-manager-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qr-manager-ai/authentication/qr-manager-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
