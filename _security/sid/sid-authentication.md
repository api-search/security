---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sid-openapi-generated.yml
  format: yaml
  label: SID API
  slug: sid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sid/openapi/_ae-authored/sid-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SID AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SID AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SID AI
provider_slug: sid
scheme_count: 1
schemes:
- applies_to:
  - https://api.sid-1.com/v1/responses
  - https://api.sid-1.com/v1/chat/completions
  - wss://api.sid-1.com/v1/responses
  env_var: SID_API_KEY
  format: 'Authorization: Bearer sid-sk-...'
  header: Authorization
  in: header
  key_prefix: sid-sk-
  name: SID_API_KEY
  obtain: https://platform.sid.ai/api-keys
  scheme: bearer
  type: http
slug: sid-authentication
source_filename: sid-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SID AI authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://platform.sid.ai/docs/sid-2/making-a-request\ndocs: https://platform.sid.ai/docs/sid-2/installation\nschemes:\n- type: http\n  scheme: bearer\n  name: SID_API_KEY\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer sid-sk-...'\n  key_prefix: sid-sk-\n  obtain: https://platform.sid.ai/api-keys\n  env_var: SID_API_KEY\n  applies_to:\n  - https://api.sid-1.com/v1/responses\n  - https://api.sid-1.com/v1/chat/completions\n  - wss://api.sid-1.com/v1/responses\nnote: API keys are created on the API keys page of the platform dashboard and belong to a workspace or personal account; keys in the same workspace share rate limits and a prompt-prefix cache namespace. Baseten and SageMaker deployments use those platforms' own credentials.\n"
source_yaml_url: https://artifacts.apis.io/sid/authentication/sid-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Search
- Retrieval
- Agents
- LLM
- RAG
---
