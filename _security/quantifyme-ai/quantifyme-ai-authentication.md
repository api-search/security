---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: quantifyme-ai-ai-agents-api-openapi.yml
  format: yaml
  label: QuantifyMe AI agents API
  slug: quantifyme-ai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-ai-agents-api-openapi.yml
- filename: quantifyme-ai-auth-api-openapi.yml
  format: yaml
  label: QuantifyMe Auth API
  slug: quantifyme-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-auth-api-openapi.yml
- filename: quantifyme-ai-community-api-openapi.yml
  format: yaml
  label: QuantifyMe Community API
  slug: quantifyme-ai-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-community-api-openapi.yml
- filename: quantifyme-ai-data-api-openapi.yml
  format: yaml
  label: QuantifyMe Data API
  slug: quantifyme-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-data-api-openapi.yml
- filename: quantifyme-ai-deploy-api-openapi.yml
  format: yaml
  label: QuantifyMe Deploy API
  slug: quantifyme-ai-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-deploy-api-openapi.yml
- filename: quantifyme-ai-discovery-api-openapi.yml
  format: yaml
  label: QuantifyMe Discovery API
  slug: quantifyme-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-discovery-api-openapi.yml
- filename: quantifyme-ai-models-api-openapi.yml
  format: yaml
  label: QuantifyMe Models API
  slug: quantifyme-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-models-api-openapi.yml
- filename: quantifyme-ai-prediction-api-openapi.yml
  format: yaml
  label: QuantifyMe Prediction API
  slug: quantifyme-ai-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-prediction-api-openapi.yml
- filename: quantifyme-ai-strategy-api-openapi.yml
  format: yaml
  label: QuantifyMe Strategy API
  slug: quantifyme-ai-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-strategy-api-openapi.yml
- filename: quantifyme-ai-training-api-openapi.yml
  format: yaml
  label: QuantifyMe Training API
  slug: quantifyme-ai-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-training-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: QuantifyMe Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuantifyMe secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: QuantifyMe
provider_slug: quantifyme-ai
scheme_count: 1
schemes:
- description: Get a key via POST /api/v1/key/trial (anonymous) or sign in at quantifyme.ai. If you cannot set this header — ChatGPT Actions store one static credential and have no per-user header short of OAuth — send the key as the `api_key` request field instead (body on POST, query on GET). The header wins when both are sent.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/quantifyme-ai-openapi.json
  type: apiKey
slug: quantifyme-ai-authentication
source_filename: quantifyme-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quantifyme-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Get a key via POST /api/v1/key/trial (anonymous) or sign in at quantifyme.ai.\n    If you cannot set this header — ChatGPT Actions store one static credential and have no\n    per-user header short of OAuth — send the key as the `api_key` request field instead (body\n    on POST, query on GET). The header wins when both are sent.\n  sources:\n  - openapi/quantifyme-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/quantifyme-ai/authentication/quantifyme-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Trading
- Foreign Exchange
- Cryptocurrency
- Platform
---
