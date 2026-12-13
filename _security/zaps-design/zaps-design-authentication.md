---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zaps-design-agentic-api-openapi.yml
  format: yaml
  label: Zaps Agentic API
  slug: zaps-design-agentic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaps-design/openapi/zaps-design-agentic-api-openapi.yml
- filename: zaps-design-make-api-openapi.yml
  format: yaml
  label: Zaps Make API
  slug: zaps-design-make-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaps-design/openapi/zaps-design-make-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zaps Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zaps secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zaps
provider_slug: zaps-design
scheme_count: 1
schemes:
- description: A Zaps API key (prefix zak_) or an OAuth access token.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/zaps-design-openapi.json
  type: http
slug: zaps-design-authentication
source_filename: zaps-design-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zaps-design-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A Zaps API key (prefix zak_) or an OAuth access token.\n  sources:\n  - openapi/zaps-design-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zaps-design/authentication/zaps-design-authentication.yml
summary_line: http · 1 scheme
tags:
- Mobile
- Creative
- Social Media
- Templates
- Photo Editing
---
