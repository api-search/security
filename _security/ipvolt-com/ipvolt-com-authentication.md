---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ipvolt-com-beta-api-openapi.yml
  format: yaml
  label: ipvolt Beta API
  slug: ipvolt-com-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipvolt-com/openapi/ipvolt-com-beta-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ipvolt Authentication
name_suffix: Authentication
oauth_flows: []
overview: ipvolt secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ipvolt
provider_slug: ipvolt-com
scheme_count: 1
schemes:
- description: API key (ipvolt_…) or agent access token (ipvolt_at_…), or the invoice ID of an order without an account (IPV-…)
  name: bearer
  scheme: bearer
  sources:
  - openapi/ipvolt-com-openapi.yml
  type: http
slug: ipvolt-com-authentication
source_filename: ipvolt-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/ipvolt-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key (ipvolt_…) or agent access token (ipvolt_at_…), or the invoice ID of\n    an order without an account (IPV-…)\n  sources:\n  - openapi/ipvolt-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ipvolt-com/authentication/ipvolt-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Proxy
- Developer Tools
- Infrastructure
- Networking
- Data
---
