---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orla-finance-agent-api-openapi.yml
  format: yaml
  label: Orla Agent API
  slug: orla-finance-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orla-finance/openapi/orla-finance-agent-api-openapi.yml
- filename: orla-finance-integration-api-openapi.yml
  format: yaml
  label: Orla Integration API
  slug: orla-finance-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orla-finance/openapi/orla-finance-integration-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Orla Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orla secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Orla
provider_slug: orla-finance
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/orla-finance-openapi.json
  type: http
slug: orla-finance-authentication
source_filename: orla-finance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/orla-finance-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/orla-finance-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/orla-finance/authentication/orla-finance-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Payments
- Automation
- Artificial Intelligence
- Banking
---
