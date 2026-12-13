---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qrcodly-de-analytics-api-openapi.yml
  format: yaml
  label: QRcodly Analytics API
  slug: qrcodly-de-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-analytics-api-openapi.yml
- filename: qrcodly-de-public-api-openapi.yml
  format: yaml
  label: QRcodly Public API
  slug: qrcodly-de-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-public-api-openapi.yml
- filename: qrcodly-de-qr-code-sharing-api-openapi.yml
  format: yaml
  label: QRcodly QR Code Sharing API
  slug: qrcodly-de-qr-code-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-qr-code-sharing-api-openapi.yml
- filename: qrcodly-de-qr-codes-api-openapi.yml
  format: yaml
  label: QRcodly QR Codes API
  slug: qrcodly-de-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-qr-codes-api-openapi.yml
- filename: qrcodly-de-short-urls-api-openapi.yml
  format: yaml
  label: QRcodly Short URLs API
  slug: qrcodly-de-short-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-short-urls-api-openapi.yml
- filename: qrcodly-de-tags-api-openapi.yml
  format: yaml
  label: QRcodly Tags API
  slug: qrcodly-de-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-tags-api-openapi.yml
- filename: qrcodly-de-templates-api-openapi.yml
  format: yaml
  label: QRcodly Templates API
  slug: qrcodly-de-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-templates-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: QRcodly Authentication
name_suffix: Authentication
oauth_flows: []
overview: QRcodly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: QRcodly
provider_slug: qrcodly-de
scheme_count: 1
schemes:
- bearerFormat: API_KEY
  description: 'Authenticate with a Bearer token. Pass your API key in the Authorization header: `Authorization: Bearer <your-api-key>`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/qrcodly-de-openapi.json
  type: http
slug: qrcodly-de-authentication
source_filename: qrcodly-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qrcodly-de-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API_KEY\n  description: 'Authenticate with a Bearer token. Pass your API key in the Authorization header:\n    `Authorization: Bearer <your-api-key>`'\n  sources:\n  - openapi/qrcodly-de-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/qrcodly-de/authentication/qrcodly-de-authentication.yml
summary_line: http · 1 scheme
tags:
- QR Codes
- URL Shorteners
- Analytics
- Open Source
---
