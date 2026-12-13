---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rampify-dev-action-items-api-openapi.yml
  format: yaml
  label: Rampify Action Items API
  slug: rampify-dev-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rampify-dev/openapi/rampify-dev-action-items-api-openapi.yml
- filename: rampify-dev-clients-api-openapi.yml
  format: yaml
  label: Rampify Clients API
  slug: rampify-dev-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rampify-dev/openapi/rampify-dev-clients-api-openapi.yml
- filename: rampify-dev-sites-api-openapi.yml
  format: yaml
  label: Rampify Sites API
  slug: rampify-dev-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rampify-dev/openapi/rampify-dev-sites-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rampify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rampify secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rampify
provider_slug: rampify-dev
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: 'API key from Settings → API Keys.


    Format: `Authorization: Bearer sk_live_your_api_key`'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/rampify-dev-openapi.yml
  type: http
slug: rampify-dev-authentication
source_filename: rampify-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/rampify-dev-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: |-\n    API key from Settings → API Keys.\n\n    Format: `Authorization: Bearer sk_live_your_api_key`\n  sources:\n  - openapi/rampify-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rampify-dev/authentication/rampify-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- SEO
- Developer Tools
- Marketing
- Automation
---
