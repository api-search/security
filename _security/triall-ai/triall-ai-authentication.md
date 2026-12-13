---
anonymous_access: false
api_key_in: []
api_specs:
- filename: triall-ai-admin-api-openapi.yml
  format: yaml
  label: Triall Admin API
  slug: triall-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-admin-api-openapi.yml
- filename: triall-ai-analyze-task-api-openapi.yml
  format: yaml
  label: Triall Analyze Task API
  slug: triall-ai-analyze-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-analyze-task-api-openapi.yml
- filename: triall-ai-auth-api-openapi.yml
  format: yaml
  label: Triall Auth API
  slug: triall-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-auth-api-openapi.yml
- filename: triall-ai-best-models-api-openapi.yml
  format: yaml
  label: Triall Best Models API
  slug: triall-ai-best-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-best-models-api-openapi.yml
- filename: triall-ai-config-api-openapi.yml
  format: yaml
  label: Triall Config API
  slug: triall-ai-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-config-api-openapi.yml
- filename: triall-ai-contact-api-openapi.yml
  format: yaml
  label: Triall Contact API
  slug: triall-ai-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-contact-api-openapi.yml
- filename: triall-ai-credits-api-openapi.yml
  format: yaml
  label: Triall Credits API
  slug: triall-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-credits-api-openapi.yml
- filename: triall-ai-example-videos-api-openapi.yml
  format: yaml
  label: Triall Example Videos API
  slug: triall-ai-example-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-example-videos-api-openapi.yml
- filename: triall-ai-health-api-openapi.yml
  format: yaml
  label: Triall Health API
  slug: triall-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-health-api-openapi.yml
- filename: triall-ai-keys-api-openapi.yml
  format: yaml
  label: Triall Keys API
  slug: triall-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-keys-api-openapi.yml
- filename: triall-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Triall Leaderboard API
  slug: triall-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-leaderboard-api-openapi.yml
- filename: triall-ai-mcp-api-openapi.yml
  format: yaml
  label: Triall MCP API
  slug: triall-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-mcp-api-openapi.yml
- filename: triall-ai-models-api-openapi.yml
  format: yaml
  label: Triall Models API
  slug: triall-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-models-api-openapi.yml
- filename: triall-ai-oauth-api-openapi.yml
  format: yaml
  label: Triall OAuth API
  slug: triall-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-oauth-api-openapi.yml
- filename: triall-ai-reasoning-api-openapi.yml
  format: yaml
  label: Triall Reasoning API
  slug: triall-ai-reasoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-reasoning-api-openapi.yml
- filename: triall-ai-run-api-openapi.yml
  format: yaml
  label: Triall Run API
  slug: triall-ai-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-run-api-openapi.yml
- filename: triall-ai-sessions-api-openapi.yml
  format: yaml
  label: Triall Sessions API
  slug: triall-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-sessions-api-openapi.yml
- filename: triall-ai-stats-api-openapi.yml
  format: yaml
  label: Triall Stats API
  slug: triall-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-stats-api-openapi.yml
- filename: triall-ai-subscription-api-openapi.yml
  format: yaml
  label: Triall Subscription API
  slug: triall-ai-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-subscription-api-openapi.yml
- filename: triall-ai-usage-api-openapi.yml
  format: yaml
  label: Triall Usage API
  slug: triall-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-usage-api-openapi.yml
- filename: triall-ai-webhooks-api-openapi.yml
  format: yaml
  label: Triall Webhooks API
  slug: triall-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Triall Authentication
name_suffix: Authentication
oauth_flows: []
overview: Triall secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Triall
provider_slug: triall-ai
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/triall-ai-openapi.json
  type: http
slug: triall-ai-authentication
source_filename: triall-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/triall-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/triall-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/triall-ai/authentication/triall-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Verification
- Multi-Model
- Developer Tools
- Triall
---
