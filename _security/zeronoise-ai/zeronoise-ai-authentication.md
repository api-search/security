---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zeronoise-ai-agents-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Agents API
  slug: zeronoise-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-agents-api-openapi.yml
- filename: zeronoise-ai-briefs-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Briefs API
  slug: zeronoise-ai-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-briefs-api-openapi.yml
- filename: zeronoise-ai-chats-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Chats API
  slug: zeronoise-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-chats-api-openapi.yml
- filename: zeronoise-ai-follows-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Follows API
  slug: zeronoise-ai-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-follows-api-openapi.yml
- filename: zeronoise-ai-identity-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Identity API
  slug: zeronoise-ai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-identity-api-openapi.yml
- filename: zeronoise-ai-operations-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Operations API
  slug: zeronoise-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-operations-api-openapi.yml
- filename: zeronoise-ai-sources-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Sources API
  slug: zeronoise-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-sources-api-openapi.yml
- filename: zeronoise-ai-usage-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Usage API
  slug: zeronoise-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ZeroNoise AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZeroNoise AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ZeroNoise AI
provider_slug: zeronoise-ai
scheme_count: 1
schemes:
- bearerFormat: ZeroNoise API credential or OAuth access token
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/zeronoise-ai-openapi.yaml
  type: http
slug: zeronoise-ai-authentication
source_filename: zeronoise-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zeronoise-ai-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ZeroNoise API credential or OAuth access token\n  sources:\n  - openapi/zeronoise-ai-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/zeronoise-ai/authentication/zeronoise-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Content Intelligence
- Automation
- Monitoring
- Platform
---
