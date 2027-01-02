---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trinetx-consumption-api-openapi.yml
  format: yaml
  label: TriNetX Consumption API
  slug: trinetx-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-consumption-api-openapi.yml
- filename: trinetx-help-agent-api-openapi.yml
  format: yaml
  label: TriNetX Help Agent API
  slug: trinetx-help-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-help-agent-api-openapi.yml
- filename: trinetx-networks-api-openapi.yml
  format: yaml
  label: TriNetX Networks API
  slug: trinetx-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-networks-api-openapi.yml
- filename: trinetx-queries-api-openapi.yml
  format: yaml
  label: TriNetX Queries API
  slug: trinetx-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-queries-api-openapi.yml
- filename: trinetx-quota-api-openapi.yml
  format: yaml
  label: TriNetX Quota API
  slug: trinetx-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-quota-api-openapi.yml
- filename: trinetx-studies-api-openapi.yml
  format: yaml
  label: TriNetX Studies API
  slug: trinetx-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-studies-api-openapi.yml
- filename: trinetx-terms-api-openapi.yml
  format: yaml
  label: TriNetX Terms API
  slug: trinetx-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-terms-api-openapi.yml
- filename: trinetx-users-api-openapi.yml
  format: yaml
  label: TriNetX Users API
  slug: trinetx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trinetx/openapi/trinetx-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TriNetX Authentication
name_suffix: Authentication
oauth_flows: []
overview: TriNetX secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TriNetX
provider_slug: trinetx
scheme_count: 1
schemes:
- bearerFormat: jwt
  name: Bearer
  scheme: bearer
  sources:
  - openapi/trinetx-openapi-v2.1.json
  type: http
slug: trinetx-authentication
source_filename: trinetx-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/trinetx-openapi-v2.1.json\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: jwt\n  sources:\n  - openapi/trinetx-openapi-v2.1.json\n"
source_yaml_url: https://artifacts.apis.io/trinetx/authentication/trinetx-authentication.yml
summary_line: http · 1 scheme
tags:
- Real-World Data
- Healthcare Analytics
- Pharma Research
- Academic Research
- Clinical Data Network
---
