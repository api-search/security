---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lithosai-models-api-openapi.yml
  format: yaml
  label: LithosAI Models API
  slug: lithosai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lithosai/openapi/lithosai-models-api-openapi.yml
- filename: lithosai-chat-completions-api-openapi.yml
  format: yaml
  label: LithosAI Chat Completions API
  slug: lithosai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lithosai/openapi/lithosai-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LithosAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: LithosAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: LithosAI
provider_slug: lithosai
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: 'A key created on the API Keys console page, sent as `Authorization: Bearer <key>`.'
  env_var: LITHOSAI_API_KEY
  key_management: https://console.lithosai.cloud/keys
  name: BearerAuth
  notes:
  - A key is shown only at its creation.
  - A key is associated with its organization, not the user who created it.
  - Every key in an organization draws on the same rate limits and the same credit balance, so adding keys separates attribution, not budget.
  scheme: bearer
  sources:
  - openapi/lithosai-openapi.yml
  - https://docs.lithosai.com/authentication
  type: http
slug: lithosai-authentication
source_filename: lithosai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.lithosai.com/authentication\ndocs: https://docs.lithosai.com/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'A key created on the API Keys console page, sent as `Authorization: Bearer <key>`.'\n  key_management: https://console.lithosai.cloud/keys\n  env_var: LITHOSAI_API_KEY\n  notes:\n  - A key is shown only at its creation.\n  - A key is associated with its organization, not the user who created it.\n  - Every key in an organization draws on the same rate limits and the same credit balance, so adding keys separates attribution, not budget.\n  sources:\n  - openapi/lithosai-openapi.yml\n  - https://docs.lithosai.com/authentication\noauth: false\nnote: No OAuth, OIDC or scoped keys are documented; keys are organization-wide bearer tokens.\n"
source_yaml_url: https://artifacts.apis.io/lithosai/authentication/lithosai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Inference
- LLM
- OpenAI Compatible
- Sandboxes
- Infrastructure
---
