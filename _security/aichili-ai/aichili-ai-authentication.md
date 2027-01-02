---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aichili-ai-account-api-openapi.yml
  format: yaml
  label: AI Chili Account API
  slug: aichili-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-account-api-openapi.yml
- filename: aichili-ai-agent-api-openapi.yml
  format: yaml
  label: AI Chili Agent API
  slug: aichili-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-agent-api-openapi.yml
- filename: aichili-ai-assets-api-openapi.yml
  format: yaml
  label: AI Chili Assets API
  slug: aichili-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-assets-api-openapi.yml
- filename: aichili-ai-audio-api-openapi.yml
  format: yaml
  label: AI Chili Audio API
  slug: aichili-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-audio-api-openapi.yml
- filename: aichili-ai-llm-api-openapi.yml
  format: yaml
  label: AI Chili Llm API
  slug: aichili-ai-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-llm-api-openapi.yml
- filename: aichili-ai-router-jobs-api-openapi.yml
  format: yaml
  label: AI Chili Router Jobs API
  slug: aichili-ai-router-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-router-jobs-api-openapi.yml
- filename: aichili-ai-token-gateway-api-openapi.yml
  format: yaml
  label: AI Chili Token Gateway API
  slug: aichili-ai-token-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-token-gateway-api-openapi.yml
- filename: aichili-ai-uploads-api-openapi.yml
  format: yaml
  label: AI Chili Uploads API
  slug: aichili-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-uploads-api-openapi.yml
- filename: aichili-ai-credits-api-openapi.yml
  format: yaml
  label: AI Chili Credits API
  slug: aichili-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-credits-api-openapi.yml
- filename: aichili-ai-generations-api-openapi.yml
  format: yaml
  label: AI Chili Generations API
  slug: aichili-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-generations-api-openapi.yml
- filename: aichili-ai-registry-api-openapi.yml
  format: yaml
  label: AI Chili Registry API
  slug: aichili-ai-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-registry-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AI Chili Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Chili secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AI Chili
provider_slug: aichili-ai
scheme_count: 2
schemes:
- bearerFormat: chili_sk_*
  description: Self-serve API key prefixed with chili_sk_, created in Account Settings at https://videoplatform.aichili.ai.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/aichili-ai-openapi.yml
  - openapi/aichili-ai-platform-api-openapi.yml
  type: http
- description: A console session token. Key management refuses an API key.
  name: SessionAuth
  scheme: bearer
  sources:
  - openapi/aichili-ai-platform-api-openapi.yml
  type: http
slug: aichili-ai-authentication
source_filename: aichili-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aichili.ai/developers\ndocs: https://aichili.ai/developers\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: chili_sk_*\n  description: Self-serve API key prefixed with chili_sk_, created in Account Settings at https://videoplatform.aichili.ai.\n  sources:\n  - openapi/aichili-ai-openapi.yml\n  - openapi/aichili-ai-platform-api-openapi.yml\n- name: SessionAuth\n  type: http\n  scheme: bearer\n  description: A console session token. Key management refuses an API key.\n  sources:\n  - openapi/aichili-ai-platform-api-openapi.yml\nkey_management:\n  create: Sign in at https://videoplatform.aichili.ai and open Account Settings -> API Keys.\n  rotation: POST /v1/me/api-key/rotate requires an authenticated browser console session — a chili_sk_* API key cannot rotate itself.\nenv_vars:\n- AICHILI_API_KEY\nunauthenticated_operations:\n- listVideoModels\n"
source_yaml_url: https://artifacts.apis.io/aichili-ai/authentication/aichili-ai-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Generative AI
- Talking Avatars
- MCP
- Media
---
