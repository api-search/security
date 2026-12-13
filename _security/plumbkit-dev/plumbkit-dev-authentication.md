---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plumbkit-dev-tools-api-openapi.yml
  format: yaml
  label: Plumbkit Tools API
  slug: plumbkit-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbkit-dev/openapi/plumbkit-dev-tools-api-openapi.yml
- filename: plumbkit-dev-usage-api-openapi.yml
  format: yaml
  label: Plumbkit Usage API
  slug: plumbkit-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbkit-dev/openapi/plumbkit-dev-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Plumbkit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plumbkit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Plumbkit
provider_slug: plumbkit-dev
scheme_count: 1
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/plumbkit-dev-openapi.yml
  type: http
slug: plumbkit-dev-authentication
source_filename: plumbkit-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/plumbkit-dev-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/plumbkit-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/plumbkit-dev/authentication/plumbkit-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Utilities
- Date/Time
- Math
- Conversion
---
