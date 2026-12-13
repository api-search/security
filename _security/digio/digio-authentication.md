---
anonymous_access: false
api_key_in: []
api_specs:
- filename: digio-documents-api-openapi.yml
  format: yaml
  label: Digio Documents API
  slug: digio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-documents-api-openapi.yml
- filename: digio-emandate-api-openapi.yml
  format: yaml
  label: Digio eMandate API
  slug: digio-emandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-emandate-api-openapi.yml
- filename: digio-kyc-api-openapi.yml
  format: yaml
  label: Digio KYC API
  slug: digio-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-kyc-api-openapi.yml
- filename: digio-client-api-openapi.yml
  format: yaml
  label: Digio Client API
  slug: digio-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-client-api-openapi.yml
- filename: digio-form-api-openapi.yml
  format: yaml
  label: Digio Form API
  slug: digio-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-form-api-openapi.yml
- filename: digio-sign-api-openapi.yml
  format: yaml
  label: Digio Sign API
  slug: digio-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-sign-api-openapi.yml
- filename: digio-user-api-openapi.yml
  format: yaml
  label: Digio User API
  slug: digio-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-user-api-openapi.yml
- filename: digio-e-sign-api-openapi.yml
  format: yaml
  label: Digiotech Solutions Private Limited e Sign API
  slug: digio-e-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-e-sign-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Digiotech Solutions Private Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: Digiotech Solutions Private Limited secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Digiotech Solutions Private Limited
provider_slug: digio
scheme_count: 1
schemes:
- bearerFormat: null
  name: basicAuth
  note: 'HTTP Basic authentication. Send Authorization: Basic Base64(client_id:client_secret) with Content-Type application/json. The client_id and client_secret are issued per environment (sandbox ext.digio.in and production api.digio.in) from the Digio dashboard.'
  scheme: basic
  sources:
  - openapi/digio-openapi.yml
  - https://documentation.digio.in/
  type: http
slug: digio-authentication
source_filename: digio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-17'\nmethod: derived\nsource: openapi/digio-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  bearerFormat: null\n  note: >-\n    HTTP Basic authentication. Send Authorization: Basic\n    Base64(client_id:client_secret) with Content-Type application/json. The\n    client_id and client_secret are issued per environment (sandbox\n    ext.digio.in and production api.digio.in) from the Digio dashboard.\n  sources:\n  - openapi/digio-openapi.yml\n  - https://documentation.digio.in/\n"
source_yaml_url: https://artifacts.apis.io/digio/authentication/digio-authentication.yml
summary_line: http · 1 scheme
tags:
- E-Signature
- KYC
- eNACH
- E Mandate
- Digital Signature
- India
- Fintech
- Identity Verification
---
