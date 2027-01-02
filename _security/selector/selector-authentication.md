---
anonymous_access: false
api_key_in: []
api_specs:
- filename: selector-labs-api-openapi.yml
  format: yaml
  label: Selector Labs API
  slug: selector-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selector/openapi/selector-labs-api-openapi.yml
- filename: selector-limits-api-openapi.yml
  format: yaml
  label: Selector Limits API
  slug: selector-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selector/openapi/selector-limits-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Selector Authentication
name_suffix: Authentication
oauth_flows: []
overview: Selector secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Selector
provider_slug: selector
scheme_count: 1
schemes:
- description: Service-account API key (a UUID)
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/selector-openapi.json
  type: http
slug: selector-authentication
source_filename: selector-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/selector-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: Service-account API key (a UUID)\n  sources:\n  - openapi/selector-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/selector/authentication/selector-authentication.yml
summary_line: http · 1 scheme
tags:
- Networks
- Observability
- Artificial Intelligence
- AIOps
- Automation
- Company
---
