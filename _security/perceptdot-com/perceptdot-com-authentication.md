---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: perceptdot-com-eye-api-openapi.yml
  format: yaml
  label: perceptdot Eye API
  slug: perceptdot-com-eye-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perceptdot-com/openapi/perceptdot-com-eye-api-openapi.yml
- filename: perceptdot-com-free-key-api-openapi.yml
  format: yaml
  label: perceptdot Free Key API
  slug: perceptdot-com-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perceptdot-com/openapi/perceptdot-com-free-key-api-openapi.yml
- filename: perceptdot-com-quota-api-openapi.yml
  format: yaml
  label: perceptdot Quota API
  slug: perceptdot-com-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perceptdot-com/openapi/perceptdot-com-quota-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: perceptdot Authentication
name_suffix: Authentication
oauth_flows: []
overview: perceptdot secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: perceptdot
provider_slug: perceptdot-com
scheme_count: 1
schemes:
- in: header
  name: PerceptKey
  parameter: X-Percept-Key
  sources:
  - openapi/perceptdot-com-openapi.json
  type: apiKey
slug: perceptdot-com-authentication
source_filename: perceptdot-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/perceptdot-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: PerceptKey\n  type: apiKey\n  in: header\n  parameter: X-Percept-Key\n  sources:\n  - openapi/perceptdot-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/perceptdot-com/authentication/perceptdot-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Visual QA
- CI/CD
- Screenshots
- Automation
---
