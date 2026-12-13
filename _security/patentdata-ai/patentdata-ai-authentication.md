---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: patentdata-ai-billing-api-openapi.yml
  format: yaml
  label: Patent Data Billing API
  slug: patentdata-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-billing-api-openapi.yml
- filename: patentdata-ai-meta-api-openapi.yml
  format: yaml
  label: Patent Data Meta API
  slug: patentdata-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-meta-api-openapi.yml
- filename: patentdata-ai-monitors-api-openapi.yml
  format: yaml
  label: Patent Data Monitors API
  slug: patentdata-ai-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-monitors-api-openapi.yml
- filename: patentdata-ai-patent-status-api-openapi.yml
  format: yaml
  label: Patent Data patent status API
  slug: patentdata-ai-patent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-patent-status-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Patent Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Patent Data secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Patent Data
provider_slug: patentdata-ai
scheme_count: 2
schemes:
- in: header
  name: ApiKey
  parameter: X-API-KEY
  sources:
  - openapi/patentdata-ai-openapi.json
  type: apiKey
- name: Bearer
  scheme: bearer
  sources:
  - openapi/patentdata-ai-openapi.json
  type: http
slug: patentdata-ai-authentication
source_filename: patentdata-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/patentdata-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/patentdata-ai-openapi.json\n- name: Bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/patentdata-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/patentdata-ai/authentication/patentdata-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Patents
- Data
- Artificial Intelligence
- US
- Technology
---
