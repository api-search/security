---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: query-vary-qv1-api-openapi.yml
  format: yaml
  label: Query Vary Qv1 API
  slug: query-vary-qv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/query-vary/openapi/query-vary-qv1-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Query Vary Authentication
name_suffix: Authentication
oauth_flows: []
overview: Query Vary secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Query Vary
provider_slug: query-vary
scheme_count: 1
schemes:
- format: Token <key>
  in: header
  name: sec0
  note: 'The provider''s own Python code sample on the Standard API Integration reference page sends `''Authorization'': ''Token ''` with a per-template key obtained from the Playground "Connect to App" > Standard API pop-up (https://docs.queryvary.com/reference/standard-apis). The embedded OpenAPI marks x-bearer-format token.'
  parameter: Authorization
  sources:
  - openapi/query-vary-queryvary-public-api-openapi.yml
  - https://docs.queryvary.com/reference/python-integration.md
  type: apiKey
slug: query-vary-authentication
source_filename: query-vary-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.queryvary.com/reference/python-integration.md\ndocs: https://docs.queryvary.com/reference/python-integration\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: sec0\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: \"Token <key>\"\n  note: >-\n    The provider's own Python code sample on the Standard API Integration reference page sends `'Authorization': 'Token '` with a per-template key obtained from the Playground \"Connect to App\" > Standard API pop-up (https://docs.queryvary.com/reference/standard-apis). The embedded OpenAPI marks x-bearer-format token.\n  sources:\n  - openapi/query-vary-queryvary-public-api-openapi.yml\n  - https://docs.queryvary.com/reference/python-integration.md\n"
source_yaml_url: https://artifacts.apis.io/query-vary/authentication/query-vary-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- LLM
- Prompt Engineering
- LLM Evaluation
- Developer Tools
---
