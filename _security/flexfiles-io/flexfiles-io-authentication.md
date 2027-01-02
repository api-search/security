---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: flexfiles-io-auth-check-api-openapi.yml
  format: yaml
  label: FlexFiles Auth Check API
  slug: flexfiles-io-auth-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-auth-check-api-openapi.yml
- filename: flexfiles-io-contacts-api-openapi.yml
  format: yaml
  label: FlexFiles Contacts API
  slug: flexfiles-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-contacts-api-openapi.yml
- filename: flexfiles-io-conversions-api-openapi.yml
  format: yaml
  label: FlexFiles Conversions API
  slug: flexfiles-io-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-conversions-api-openapi.yml
- filename: flexfiles-io-document-requests-api-openapi.yml
  format: yaml
  label: FlexFiles Document requests API
  slug: flexfiles-io-document-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-document-requests-api-openapi.yml
- filename: flexfiles-io-tools-api-openapi.yml
  format: yaml
  label: FlexFiles Tools API
  slug: flexfiles-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: FlexFiles Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlexFiles secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FlexFiles
provider_slug: flexfiles-io
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/flexfiles-io-openapi.json
  type: apiKey
- description: The same ff_ API key.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/flexfiles-io-openapi.json
  type: http
slug: flexfiles-io-authentication
source_filename: flexfiles-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/flexfiles-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/flexfiles-io-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: The same ff_ API key.\n  sources:\n  - openapi/flexfiles-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/flexfiles-io/authentication/flexfiles-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Document Conversion
- AI Document Assistant
- E-Signature
---
