---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: remoshift-com-gated-api-openapi.yml
  format: yaml
  label: RemoShift Gated API
  slug: remoshift-com-gated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoshift-com/openapi/remoshift-com-gated-api-openapi.yml
- filename: remoshift-com-open-api-openapi.yml
  format: yaml
  label: RemoShift Open API
  slug: remoshift-com-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoshift-com/openapi/remoshift-com-open-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RemoShift Authentication
name_suffix: Authentication
oauth_flows: []
overview: RemoShift secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RemoShift
provider_slug: remoshift-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: DATA_API_KEY
  sources:
  - openapi/remoshift-com-openapi.yml
  type: apiKey
slug: remoshift-com-authentication
source_filename: remoshift-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/remoshift-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: DATA_API_KEY\n  sources:\n  - openapi/remoshift-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/remoshift-com/authentication/remoshift-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Remote Jobs
- Job Aggregator
- Open Data
- MCP
---
