---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lecto-ai-account-api-openapi.yml
  format: yaml
  label: Lecto Account API
  slug: lecto-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lecto-ai/openapi/lecto-ai-account-api-openapi.yml
- filename: lecto-ai-json-api-openapi.yml
  format: yaml
  label: Lecto JSON API
  slug: lecto-ai-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lecto-ai/openapi/lecto-ai-json-api-openapi.yml
- filename: lecto-ai-text-api-openapi.yml
  format: yaml
  label: Lecto Text API
  slug: lecto-ai-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lecto-ai/openapi/lecto-ai-text-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Lecto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lecto secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Lecto
provider_slug: lecto-ai
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/lecto-ai-openapi.yaml
  type: apiKey
slug: lecto-ai-authentication
source_filename: lecto-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/lecto-ai-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/lecto-ai-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/lecto-ai/authentication/lecto-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Translation
- LLM
- Multilingual
---
