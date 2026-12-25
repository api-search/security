---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tracer-decisions-api-openapi.yml
  format: yaml
  label: Tracer Decisions API
  slug: tracer-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-decisions-api-openapi.yml
- filename: tracer-models-api-openapi.yml
  format: yaml
  label: Tracer Models API
  slug: tracer-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-models-api-openapi.yml
- filename: tracer-privacy-api-openapi.yml
  format: yaml
  label: Tracer Privacy API
  slug: tracer-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-privacy-api-openapi.yml
- filename: tracer-sbrain-api-openapi.yml
  format: yaml
  label: Tracer Sbrain API
  slug: tracer-sbrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-sbrain-api-openapi.yml
- filename: tracer-chat-completions-api-openapi.yml
  format: yaml
  label: Tracer Chat Completions API
  slug: tracer-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tracer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tracer secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tracer
provider_slug: tracer
scheme_count: 1
schemes:
- description: Workspace API key, beginning sb_live_. "The prefix identifies the key format; it does not indicate whether a workspace's payment environment is live or test."
  env_var_in_examples: TRACER_API_KEY
  failure: A revoked, expired or inaccessible key returns 401.
  format: 'Authorization: Bearer YOUR_TRACER_API_KEY'
  header: Authorization
  key_prefix: sb_live_
  lifecycle: Create, rotate and revoke keys in API access; secrets are shown only when created or rotated. Keys can carry expiry and usage limits.
  name: BearerKey
  restrictions: Keys cannot be used to manage other keys. Never put a secret API key in browser code or a public repository.
  scheme: bearer
  scope: workspace (the key selects its workspace automatically)
  sources:
  - openapi/tracer-openapi.yml
  - https://app.tracerml.ai/docs/api.md
  type: http
slug: tracer-authentication
source_filename: tracer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.tracerml.ai/docs/api.md\ndocs: https://app.tracerml.ai/docs/api.md#authentication-and-models\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_TRACER_API_KEY'\n  key_prefix: sb_live_\n  description: Workspace API key, beginning sb_live_. \"The prefix identifies the key format; it does not indicate whether a workspace's payment environment is live or test.\"\n  scope: workspace (the key selects its workspace automatically)\n  lifecycle: Create, rotate and revoke keys in API access; secrets are shown only when created or rotated. Keys can carry expiry and usage limits.\n  failure: A revoked, expired or inaccessible key returns 401.\n  restrictions: Keys cannot be used to manage other keys. Never put a secret API key in browser code or a public repository.\n  env_var_in_examples: TRACER_API_KEY\n  sources:\n  -\
  \ openapi/tracer-openapi.yml\n  - https://app.tracerml.ai/docs/api.md\nunauthenticated_operations:\n- operationId: getPublicModelDetails\n  note: GET /v1/sbrain/public/model-library/detail \"returns the public record for an exact catalog ID, without authentication.\"\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/tracer/authentication/tracer-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Large Language Models
- Knowledge Distillation
- Privacy
- OpenAI Compatible
- Research
---
