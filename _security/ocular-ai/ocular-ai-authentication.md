---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ocular AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ocular AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ocular AI
provider_slug: ocular-ai
scheme_count: 1
schemes:
- description: All API requests require an API key, generated from the Ocular developer settings page (Workspace settings / developers console / API keys in Ocular Foundry).
  env_var: OCULAR_API_KEY
  env_var_source: https://docs.useocular.com/getting-started/quickstart.md
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  name: API key
  scheme: bearer
  type: http
slug: ocular-ai-authentication
source_filename: ocular-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Ocular AI authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.useocular.com/api-sdk/ocular-api/overview.md\ndocs: https://docs.useocular.com/api-sdk/ocular-api/overview.md\nschemes:\n- type: http\n  scheme: bearer\n  name: API key\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  description: All API requests require an API key, generated from the Ocular developer settings page (Workspace settings / developers console / API keys in Ocular Foundry).\n  env_var: OCULAR_API_KEY\n  env_var_source: https://docs.useocular.com/getting-started/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/ocular-ai/authentication/ocular-ai-authentication.yml
summary_line: 1 scheme
tags:
- Training Data
- Data Annotation
- Computer Vision
- AI Benchmarks
- Datasets
- Machine Learning
---
