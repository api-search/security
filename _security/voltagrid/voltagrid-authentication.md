---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voltagrid-telemetry-api-openapi.yml
  format: yaml
  label: Voltagrid Telemetry API
  slug: voltagrid-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltagrid/openapi/voltagrid-telemetry-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Voltagrid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voltagrid secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Voltagrid
provider_slug: voltagrid
scheme_count: 1
schemes:
- description: API Token issued by VoltaGrid
  name: API_TOKEN
  scheme: bearer
  sources:
  - openapi/voltagrid-telemetry-api-v1-api-openapi.yml
  type: http
slug: voltagrid-authentication
source_filename: voltagrid-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/voltagrid-telemetry-api-v1-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: API_TOKEN\n  type: http\n  scheme: bearer\n  description: API Token issued by VoltaGrid\n  sources:\n  - openapi/voltagrid-telemetry-api-v1-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/voltagrid/authentication/voltagrid-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Energy
- IoT
- Sustainability
- Grid
---
