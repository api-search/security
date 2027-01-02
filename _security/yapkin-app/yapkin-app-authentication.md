---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yapkin-app-account-api-openapi.yml
  format: yaml
  label: Yapkin Account API
  slug: yapkin-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-account-api-openapi.yml
- filename: yapkin-app-flashcards-api-openapi.yml
  format: yaml
  label: Yapkin Flashcards API
  slug: yapkin-app-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-flashcards-api-openapi.yml
- filename: yapkin-app-meanings-api-openapi.yml
  format: yaml
  label: Yapkin Meanings API
  slug: yapkin-app-meanings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-meanings-api-openapi.yml
- filename: yapkin-app-practice-api-openapi.yml
  format: yaml
  label: Yapkin Practice API
  slug: yapkin-app-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-practice-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Yapkin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yapkin secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Yapkin
provider_slug: yapkin-app
scheme_count: 1
schemes:
- bearerFormat: yk_live_…
  description: 'Make a key in the Yapkin app: Settings, then API keys.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/yapkin-app-openapi.json
  type: http
slug: yapkin-app-authentication
source_filename: yapkin-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/yapkin-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: yk_live_…\n  description: 'Make a key in the Yapkin app: Settings, then API keys.'\n  sources:\n  - openapi/yapkin-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/yapkin-app/authentication/yapkin-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Education
- Artificial Intelligence
- Language Learning
- Flashcards
- Mobile App
---
