---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: tachlestools-com-account-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Account API
  slug: tachlestools-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-account-api-openapi.yml
- filename: tachlestools-com-holidays-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Holidays API
  slug: tachlestools-com-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-holidays-api-openapi.yml
- filename: tachlestools-com-working-days-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Working days API
  slug: tachlestools-com-working-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-working-days-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Business Days API (Tachles Tools) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Business Days API (Tachles Tools) secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Business Days API (Tachles Tools)
provider_slug: tachlestools-com
scheme_count: 2
schemes:
- description: Your key, as it arrived by email (it starts with `TT1-`). "Send the key in the X-Api-Key header with every call."
  in: header
  name: ApiKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/_original/tachlestools-com-openapi.json
  - https://tachlestools.com/en/business-days-api/free/
  type: apiKey
- description: The same key in the address, for places where a header can't be set. The header is safer.
  in: query
  name: ApiKeyQuery
  parameter: key
  sources:
  - openapi/_original/tachlestools-com-openapi.json
  type: apiKey
slug: tachlestools-com-authentication
source_filename: tachlestools-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: searched\nsource: https://tachlestools.com/en/business-days-api/free/\ndocs: https://tachlestools.com/en/business-days-api/\nnote: Provider correction 2026-11-29 confirmed against the provider's own pages on 2026-12-06 -- authentication is an API key sent in the X-Api-Key header (or the key query parameter), not a bearer token. \"Send the key in the X-Api-Key header with every call.\" (free and buy pages). Free keys are self-serve and shown on screen at the free page.\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\n  bearer: false\n  self_serve: true\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your key, as it arrived by email (it starts with `TT1-`). \"Send the key in the X-Api-Key header with every call.\"\n  sources:\n  - openapi/_original/tachlestools-com-openapi.json\n  - https://tachlestools.com/en/business-days-api/free/\n- name: ApiKeyQuery\n  type: apiKey\n\
  \  in: query\n  parameter: key\n  description: The same key in the address, for places where a header can't be set. The header is safer.\n  sources:\n  - openapi/_original/tachlestools-com-openapi.json\nkey_issuance:\n  free: https://tachlestools.com/en/business-days-api/free/\n  paid: https://tachlestools.com/en/business-days-api/buy/\n"
source_yaml_url: https://artifacts.apis.io/tachlestools-com/authentication/tachlestools-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Business Days
- Holiday Calendar
- Developer Tools
- Date Calculation
- Working Days
---
