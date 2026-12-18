---
anonymous_access: false
api_key_in: []
api_specs:
- filename: design-arena-discovery-api-openapi.yml
  format: yaml
  label: Design Arena Discovery API
  slug: design-arena-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/design-arena/openapi/design-arena-discovery-api-openapi.yml
- filename: design-arena-leaderboard-api-openapi.yml
  format: yaml
  label: Design Arena Leaderboard API
  slug: design-arena-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/design-arena/openapi/design-arena-leaderboard-api-openapi.yml
- filename: design-arena-models-api-openapi.yml
  format: yaml
  label: Design Arena Models API
  slug: design-arena-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/design-arena/openapi/design-arena-models-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Design Arena Authentication
name_suffix: Authentication
oauth_flows: []
overview: Design Arena secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Design Arena
provider_slug: design-arena
scheme_count: 1
schemes:
- description: API key (starts with sk_live_). "All API requests require authentication using a Bearer token."
  format: 'Authorization: Bearer sk_live_...'
  header: Authorization
  key_prefix: sk_live_
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/design-arena-openapi.yml
  - https://docs.designarena.ai/api-reference/overview
  - https://docs.designarena.ai/quickstart
  type: http
slug: design-arena-authentication
source_filename: design-arena-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.designarena.ai/api-reference/overview\ndocs: https://docs.designarena.ai/api-reference/overview\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer sk_live_...'\n  key_prefix: sk_live_\n  description: API key (starts with sk_live_). \"All API requests require authentication using a Bearer token.\"\n  sources:\n  - openapi/design-arena-openapi.yml\n  - https://docs.designarena.ai/api-reference/overview\n  - https://docs.designarena.ai/quickstart\nkey_issuance:\n  self_serve: false\n  process: Apply at designarena.ai/developers/apply, describe your use case and agree to the attribution requirements; keys are\n    reviewed and emailed (\"usually 1-2 business days\").\n  apply_url: https://designarena.ai/developers/apply\n  test_keys: none documented (only the sk_live_ prefix is published)\nfailure_responses:\n- status:\
  \ 401\n  meaning: Missing API key (no `Authorization` header)\n- status: 403\n  meaning: Invalid or revoked API key\n  error_code: INVALID_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/design-arena/authentication/design-arena-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Generative AI
- Benchmarking
- Leaderboards
- Model Evaluation
- Crowdsourcing
---
