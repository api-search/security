---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zindex-ai-account-api-openapi.yml
  format: yaml
  label: Zindex Account API
  slug: zindex-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-account-api-openapi.yml
- filename: zindex-ai-auth-api-openapi.yml
  format: yaml
  label: Zindex Auth API
  slug: zindex-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-auth-api-openapi.yml
- filename: zindex-ai-diagrams-api-openapi.yml
  format: yaml
  label: Zindex Diagrams API
  slug: zindex-ai-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-diagrams-api-openapi.yml
- filename: zindex-ai-feedback-api-openapi.yml
  format: yaml
  label: Zindex Feedback API
  slug: zindex-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-feedback-api-openapi.yml
- filename: zindex-ai-published-diagrams-api-openapi.yml
  format: yaml
  label: Zindex Published diagrams API
  slug: zindex-ai-published-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-published-diagrams-api-openapi.yml
- filename: zindex-ai-system-api-openapi.yml
  format: yaml
  label: Zindex System API
  slug: zindex-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-system-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Zindex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zindex secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zindex
provider_slug: zindex-ai
scheme_count: 2
schemes:
- description: 'API key as Bearer token: `Authorization: Bearer dsp_sk_...`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/zindex-ai-openapi.json
  type: http
- description: 'API key via header: `X-API-Key: dsp_sk_...`'
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/zindex-ai-openapi.json
  type: apiKey
slug: zindex-ai-authentication
source_filename: zindex-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zindex-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key as Bearer token: `Authorization: Bearer dsp_sk_...`'\n  sources:\n  - openapi/zindex-ai-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key via header: `X-API-Key: dsp_sk_...`'\n  sources:\n  - openapi/zindex-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zindex-ai/authentication/zindex-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Diagramming
- Immutable
- Platform
- Storage
---
