---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: codecarbon-auth-api-openapi.yml
  format: yaml
  label: CodeCarbon Auth API
  slug: codecarbon-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-auth-api-openapi.yml
- filename: codecarbon-codecarbon-api-api-openapi.yml
  format: yaml
  label: CodeCarbon CodeCarbon API
  slug: codecarbon-codecarbon-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-codecarbon-api-api-openapi.yml
- filename: codecarbon-emissions-api-openapi.yml
  format: yaml
  label: CodeCarbon Emissions API
  slug: codecarbon-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-emissions-api-openapi.yml
- filename: codecarbon-experiments-api-openapi.yml
  format: yaml
  label: CodeCarbon Experiments API
  slug: codecarbon-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-experiments-api-openapi.yml
- filename: codecarbon-fastapi-api-openapi.yml
  format: yaml
  label: CodeCarbon Fast API
  slug: codecarbon-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-fastapi-api-openapi.yml
- filename: codecarbon-organizations-api-openapi.yml
  format: yaml
  label: CodeCarbon Organizations API
  slug: codecarbon-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-organizations-api-openapi.yml
- filename: codecarbon-project-tokens-api-openapi.yml
  format: yaml
  label: CodeCarbon Project tokens API
  slug: codecarbon-project-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-project-tokens-api-openapi.yml
- filename: codecarbon-projects-api-openapi.yml
  format: yaml
  label: CodeCarbon Projects API
  slug: codecarbon-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-projects-api-openapi.yml
- filename: codecarbon-runs-api-openapi.yml
  format: yaml
  label: CodeCarbon Runs API
  slug: codecarbon-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-runs-api-openapi.yml
- filename: codecarbon-telemetry-api-openapi.yml
  format: yaml
  label: CodeCarbon Telemetry API
  slug: codecarbon-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-telemetry-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: CodeCarbon Authentication
name_suffix: Authentication
oauth_flows: []
overview: CodeCarbon secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CodeCarbon
provider_slug: codecarbon
scheme_count: 2
schemes:
- in: cookie
  name: APIKeyCookie
  parameter: user_session
  sources:
  - openapi/codecarbon-openapi.yml
  type: apiKey
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/codecarbon-openapi.yml
  type: http
slug: codecarbon-authentication
source_filename: codecarbon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/codecarbon-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: APIKeyCookie\n  type: apiKey\n  in: cookie\n  parameter: user_session\n  sources:\n  - openapi/codecarbon-openapi.yml\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/codecarbon-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/codecarbon/authentication/codecarbon-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Carbon Emissions
- Sustainability
- Machine Learning
- Open Source
- Python
- Green Software
---
