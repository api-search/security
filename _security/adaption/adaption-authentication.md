---
anonymous_access: false
api_key_in: []
api_specs:
- filename: adaption-datasets-api-openapi.yml
  format: yaml
  label: Adaption Datasets API
  slug: adaption-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-datasets-api-openapi.yml
- filename: adaption-upload-api-openapi.yml
  format: yaml
  label: Adaption Upload API
  slug: adaption-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-upload-api-openapi.yml
- filename: adaption-autoscientist-api-openapi.yml
  format: yaml
  label: Adaption Autoscientist API
  slug: adaption-autoscientist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-autoscientist-api-openapi.yml
- filename: adaption-dataset-api-openapi.yml
  format: yaml
  label: Adaption Dataset API
  slug: adaption-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-dataset-api-openapi.yml
- filename: adaption-invent-api-openapi.yml
  format: yaml
  label: Adaption Invent API
  slug: adaption-invent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-invent-api-openapi.yml
- filename: adaption-leaderboard-api-openapi.yml
  format: yaml
  label: Adaption Leaderboard API
  slug: adaption-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-leaderboard-api-openapi.yml
- filename: adaption-models-api-openapi.yml
  format: yaml
  label: Adaption Models API
  slug: adaption-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-models-api-openapi.yml
- filename: adaption-responses-api-openapi.yml
  format: yaml
  label: Adaption Responses API
  slug: adaption-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-responses-api-openapi.yml
- filename: adaption-stacks-api-openapi.yml
  format: yaml
  label: Adaption Stacks API
  slug: adaption-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-stacks-api-openapi.yml
- filename: adaption-tools-api-openapi.yml
  format: yaml
  label: Adaption Tools API
  slug: adaption-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-tools-api-openapi.yml
- filename: adaption-training-models-api-openapi.yml
  format: yaml
  label: Adaption Training Models API
  slug: adaption-training-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-training-models-api-openapi.yml
- filename: adaption-chat-completions-api-openapi.yml
  format: yaml
  label: Adaption Chat Completions API
  slug: adaption-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Adaption Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adaption secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Adaption
provider_slug: adaption
scheme_count: 1
schemes:
- description: 'Send your Adaption API key as a Bearer token: `Authorization: Bearer <ADAPTION_API_KEY>`. Keys are created in the app (Settings, API keys) and are prefixed `pt_live_`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/adaption-datasets-api-openapi.yml
  - openapi/adaption-openapi.json
  - openapi/adaption-upload-api-openapi.yml
  type: http
slug: adaption-authentication
source_filename: adaption-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/adaption-datasets-api-openapi.yml, openapi/adaption-openapi.json, openapi/adaption-upload-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Send your Adaption API key as a Bearer token: `Authorization: Bearer <ADAPTION_API_KEY>`.\n    Keys are created in the app (Settings, API keys) and are prefixed `pt_live_`.'\n  sources:\n  - openapi/adaption-datasets-api-openapi.yml\n  - openapi/adaption-openapi.json\n  - openapi/adaption-upload-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/adaption/authentication/adaption-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Training Data
- Datasets
- Data Augmentation
- LLM
- Model Training
- Developer Tools
---
