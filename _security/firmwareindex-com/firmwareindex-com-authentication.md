---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: firmwareindex-com-open-data-api-openapi.yml
  format: yaml
  label: FirmwareIndex Open data API
  slug: firmwareindex-com-open-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmwareindex-com/openapi/firmwareindex-com-open-data-api-openapi.yml
- filename: firmwareindex-com-paid-plans-api-openapi.yml
  format: yaml
  label: FirmwareIndex Paid plans API
  slug: firmwareindex-com-paid-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmwareindex-com/openapi/firmwareindex-com-paid-plans-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: FirmwareIndex Authentication
name_suffix: Authentication
oauth_flows: []
overview: FirmwareIndex secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FirmwareIndex
provider_slug: firmwareindex-com
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/firmwareindex-com-openapi.json
  - openapi/firmwareindex-com-openapi.yml
  type: apiKey
- in: query
  name: ApiKeyQuery
  parameter: api_key
  sources:
  - openapi/firmwareindex-com-openapi.json
  - openapi/firmwareindex-com-openapi.yml
  type: apiKey
slug: firmwareindex-com-authentication
source_filename: firmwareindex-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/firmwareindex-com-openapi.json, openapi/firmwareindex-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/firmwareindex-com-openapi.json\n  - openapi/firmwareindex-com-openapi.yml\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  sources:\n  - openapi/firmwareindex-com-openapi.json\n  - openapi/firmwareindex-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/firmwareindex-com/authentication/firmwareindex-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Firmware
- Samsung
- Metadata
- API
---
