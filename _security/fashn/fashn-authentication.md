---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fashn-account-api-openapi.yml
  format: yaml
  label: FASHN AI Account API
  slug: fashn-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fashn/openapi/fashn-account-api-openapi.yml
- filename: fashn-agent-api-openapi.yml
  format: yaml
  label: FASHN AI Agent API
  slug: fashn-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fashn/openapi/fashn-agent-api-openapi.yml
- filename: fashn-predictions-api-openapi.yml
  format: yaml
  label: FASHN AI Predictions API
  slug: fashn-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fashn/openapi/fashn-predictions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FASHN AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: FASHN AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FASHN AI
provider_slug: fashn
scheme_count: 1
schemes:
- bearerFormat: API Key
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/fashn-openapi.yml
  type: http
slug: fashn-authentication
source_filename: fashn-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/fashn-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  sources:\n  - openapi/fashn-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fashn/authentication/fashn-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Clothing
- Fashion
- Virtual Try-On
- Generative AI
---
