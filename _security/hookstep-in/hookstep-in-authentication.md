---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: hookstep-in-applications-api-openapi.yml
  format: yaml
  label: Hookpost Applications API
  slug: hookstep-in-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-applications-api-openapi.yml
- filename: hookstep-in-company-api-openapi.yml
  format: yaml
  label: Hookpost Company API
  slug: hookstep-in-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-company-api-openapi.yml
- filename: hookstep-in-jobs-api-openapi.yml
  format: yaml
  label: Hookpost Jobs API
  slug: hookstep-in-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-jobs-api-openapi.yml
- filename: hookstep-in-profile-api-openapi.yml
  format: yaml
  label: Hookpost Profile API
  slug: hookstep-in-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-profile-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Hookpost Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hookpost secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Hookpost
provider_slug: hookstep-in
scheme_count: 1
schemes:
- description: NextAuth session cookie (sign in via the app)
  in: cookie
  name: session
  parameter: next-auth.session-token
  sources:
  - openapi/hookstep-in-openapi.yaml
  type: apiKey
slug: hookstep-in-authentication
source_filename: hookstep-in-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: derived\nsource: openapi/hookstep-in-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - cookie\nschemes:\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: next-auth.session-token\n  description: NextAuth session cookie (sign in via the app)\n  sources:\n  - openapi/hookstep-in-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/hookstep-in/authentication/hookstep-in-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI
- Hiring
- RemoteWork
- SoftwareEngineering
---
