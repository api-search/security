---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ezkielyna-store-images-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Images API
  slug: ezkielyna-store-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-images-api-openapi.yml
- filename: ezkielyna-store-messages-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Messages API
  slug: ezkielyna-store-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-messages-api-openapi.yml
- filename: ezkielyna-store-models-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Models API
  slug: ezkielyna-store-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-models-api-openapi.yml
- filename: ezkielyna-store-responses-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Responses API
  slug: ezkielyna-store-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-responses-api-openapi.yml
- filename: ezkielyna-store-chat-completions-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Chat Completions API
  slug: ezkielyna-store-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-chat-completions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Ezkielyna Free Models Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ezkielyna Free Models secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ezkielyna Free Models
provider_slug: ezkielyna-store
scheme_count: 2
schemes:
- description: Ezkielyna API key. See https://ezkielyna.store/auth.md
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ezkielyna-store-openapi.json
  type: http
- in: header
  name: apiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/ezkielyna-store-openapi.json
  type: apiKey
slug: ezkielyna-store-authentication
source_filename: ezkielyna-store-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/ezkielyna-store-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Ezkielyna API key. See https://ezkielyna.store/auth.md\n  sources:\n  - openapi/ezkielyna-store-openapi.json\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/ezkielyna-store-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ezkielyna-store/authentication/ezkielyna-store-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- API credit
- AI models
- Digital products
- VPS
- QRIS payment
---
