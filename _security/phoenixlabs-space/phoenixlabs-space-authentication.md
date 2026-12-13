---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phoenixlabs-space-agents-api-openapi.yml
  format: yaml
  label: Phoenix Labs Agents API
  slug: phoenixlabs-space-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-agents-api-openapi.yml
- filename: phoenixlabs-space-balance-api-openapi.yml
  format: yaml
  label: Phoenix Labs Balance API
  slug: phoenixlabs-space-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-balance-api-openapi.yml
- filename: phoenixlabs-space-cloud-restore-api-openapi.yml
  format: yaml
  label: Phoenix Labs Cloud Restore API
  slug: phoenixlabs-space-cloud-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-cloud-restore-api-openapi.yml
- filename: phoenixlabs-space-connect-api-openapi.yml
  format: yaml
  label: Phoenix Labs Connect API
  slug: phoenixlabs-space-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-connect-api-openapi.yml
- filename: phoenixlabs-space-motion-api-openapi.yml
  format: yaml
  label: Phoenix Labs Motion API
  slug: phoenixlabs-space-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-motion-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Phoenix Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phoenix Labs secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Phoenix Labs
provider_slug: phoenixlabs-space
scheme_count: 1
schemes:
- description: A wallet key (pmk_…) or an agent key (pak_…).
  name: walletKey
  scheme: bearer
  sources:
  - openapi/phoenixlabs-space-openapi.json
  type: http
slug: phoenixlabs-space-authentication
source_filename: phoenixlabs-space-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/phoenixlabs-space-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: walletKey\n  type: http\n  scheme: bearer\n  description: A wallet key (pmk_…) or an agent key (pak_…).\n  sources:\n  - openapi/phoenixlabs-space-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/phoenixlabs-space/authentication/phoenixlabs-space-authentication.yml
summary_line: http · 1 scheme
tags:
- Video Restoration
- Video Upscaling
- Private AI Chat
---
