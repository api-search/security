---
anonymous_access: false
api_key_in: []
api_specs:
- filename: veridu-io-account-api-openapi.yml
  format: yaml
  label: Veridu Account API
  slug: veridu-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-account-api-openapi.yml
- filename: veridu-io-auth-api-openapi.yml
  format: yaml
  label: Veridu Auth API
  slug: veridu-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-auth-api-openapi.yml
- filename: veridu-io-health-api-openapi.yml
  format: yaml
  label: Veridu Health API
  slug: veridu-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-health-api-openapi.yml
- filename: veridu-io-reviews-api-openapi.yml
  format: yaml
  label: Veridu Reviews API
  slug: veridu-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-reviews-api-openapi.yml
- filename: veridu-io-status-api-openapi.yml
  format: yaml
  label: Veridu Status API
  slug: veridu-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-status-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Veridu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veridu secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Veridu
provider_slug: veridu-io
scheme_count: 1
schemes:
- bearerFormat: veridu_...
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/veridu-io-openapi.json
  type: http
slug: veridu-io-authentication
source_filename: veridu-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/veridu-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: veridu_...\n  sources:\n  - openapi/veridu-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/veridu-io/authentication/veridu-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Code Review
- Automation
- Developer Tools
- Open Source
---
