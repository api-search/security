---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pdfshift-account-api-openapi.yml
  format: yaml
  label: PDFShift Account API
  slug: pdfshift-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-account-api-openapi.yml
- filename: pdfshift-convert-api-openapi.yml
  format: yaml
  label: PDFShift Convert API
  slug: pdfshift-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-convert-api-openapi.yml
- filename: pdfshift-credits-api-openapi.yml
  format: yaml
  label: PDFShift Credits API
  slug: pdfshift-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-credits-api-openapi.yml
- filename: pdfshift-details-api-openapi.yml
  format: yaml
  label: PDFShift Details API
  slug: pdfshift-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-details-api-openapi.yml
- filename: pdfshift-invoices-api-openapi.yml
  format: yaml
  label: PDFShift Invoices API
  slug: pdfshift-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-invoices-api-openapi.yml
- filename: pdfshift-logs-api-openapi.yml
  format: yaml
  label: PDFShift Logs API
  slug: pdfshift-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-logs-api-openapi.yml
- filename: pdfshift-templates-api-openapi.yml
  format: yaml
  label: PDFShift Templates API
  slug: pdfshift-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-templates-api-openapi.yml
- filename: pdfshift-usage-api-openapi.yml
  format: yaml
  label: PDFShift Usage API
  slug: pdfshift-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-usage-api-openapi.yml
- filename: pdfshift-api-keys-api-openapi.yml
  format: yaml
  label: PDFShift API Keys API
  slug: pdfshift-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-api-keys-api-openapi.yml
- filename: pdfshift-pricing-api-openapi.yml
  format: yaml
  label: PDFShift Pricing API
  slug: pdfshift-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-pricing-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PDFShift Authentication
name_suffix: Authentication
oauth_flows: []
overview: PDFShift secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PDFShift
provider_slug: pdfshift
scheme_count: 1
schemes:
- description: 'Authenticate your account by including your secret key in API requests.

    You can manage your API keys in the [Dashboard](https://app.pdfshift.io/dashboard/).


    Authentication to the API is performed by using the HTTP Header X-API-Key.'
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/pdfshift-openapi.json
  type: apiKey
slug: pdfshift-authentication
source_filename: pdfshift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/pdfshift-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: |-\n    Authenticate your account by including your secret key in API requests.\n    You can manage your API keys in the [Dashboard](https://app.pdfshift.io/dashboard/).\n\n    Authentication to the API is performed by using the HTTP Header X-API-Key.\n  sources:\n  - openapi/pdfshift-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pdfshift/authentication/pdfshift-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- PDF
- HTML to PDF
- Document Conversion
- Screenshots
- Chromium
- REST API
---
