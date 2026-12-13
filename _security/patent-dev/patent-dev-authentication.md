---
anonymous_access: false
api_key_in: []
api_specs:
- filename: patent-dev-tools-api-openapi.yml
  format: yaml
  label: Patent Connector Tools API
  slug: patent-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patent-dev/openapi/patent-dev-tools-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Patent Connector Authentication
name_suffix: Authentication
oauth_flows: []
overview: Patent Connector secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Patent Connector
provider_slug: patent-dev
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/patent-dev-openapi.json
  type: http
slug: patent-dev-authentication
source_filename: patent-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/patent-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/patent-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/patent-dev/authentication/patent-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Patents
- Trademarks
- Design
- CLI
---
