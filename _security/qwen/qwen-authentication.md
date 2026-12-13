---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qwen-embeddings-api-openapi.yml
  format: yaml
  label: Qwen Embeddings API
  slug: qwen-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-embeddings-api-openapi.yml
- filename: qwen-models-api-openapi.yml
  format: yaml
  label: Qwen Models API
  slug: qwen-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-models-api-openapi.yml
- filename: qwen-compatible-mode-api-openapi.yml
  format: yaml
  label: Qwen Compatible Mode API
  slug: qwen-compatible-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-compatible-mode-api-openapi.yml
- filename: qwen-entitlement-api-openapi.yml
  format: yaml
  label: Qwen Entitlement API
  slug: qwen-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-entitlement-api-openapi.yml
- filename: qwen-health-api-openapi.yml
  format: yaml
  label: Qwen Health API
  slug: qwen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-health-api-openapi.yml
- filename: qwen-mcp-api-openapi.yml
  format: yaml
  label: Qwen MCP API
  slug: qwen-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-mcp-api-openapi.yml
- filename: qwen-oss-api-openapi.yml
  format: yaml
  label: Qwen Oss API
  slug: qwen-oss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-oss-api-openapi.yml
- filename: qwen-plugin-auth-api-openapi.yml
  format: yaml
  label: Qwen Plugin Auth API
  slug: qwen-plugin-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-auth-api-openapi.yml
- filename: qwen-plugin-hub-api-openapi.yml
  format: yaml
  label: Qwen Plugin Hub API
  slug: qwen-plugin-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-hub-api-openapi.yml
- filename: qwen-plugin-mcp-api-openapi.yml
  format: yaml
  label: Qwen Plugin Mcp API
  slug: qwen-plugin-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-mcp-api-openapi.yml
- filename: qwen-protocol-api-openapi.yml
  format: yaml
  label: Qwen Protocol API
  slug: qwen-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-protocol-api-openapi.yml
- filename: qwen-services-api-openapi.yml
  format: yaml
  label: Qwen Services API
  slug: qwen-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-services-api-openapi.yml
- filename: qwen-status-taobao-api-openapi.yml
  format: yaml
  label: Qwen Status.taobao API
  slug: qwen-status-taobao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-status-taobao-api-openapi.yml
- filename: qwen-tasks-api-openapi.yml
  format: yaml
  label: Qwen Tasks API
  slug: qwen-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-tasks-api-openapi.yml
- filename: qwen-chat-completions-api-openapi.yml
  format: yaml
  label: Qwen Chat Completions API
  slug: qwen-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Qwen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qwen secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Qwen
provider_slug: qwen
scheme_count: 1
schemes:
- description: 'Bearer API key from the DashScope key management page. Pass as `Authorization: Bearer <DASHSCOPE_API_KEY>`.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/qwen-openapi.yml
  type: http
slug: qwen-authentication
source_filename: qwen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/qwen-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Bearer API key from the DashScope key management page. Pass as `Authorization:\n    Bearer <DASHSCOPE_API_KEY>`.'\n  sources:\n  - openapi/qwen-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qwen/authentication/qwen-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- LLM
- Inference
- Open Source
- Alibaba
- Multi-Modal
- Foundation Models
---
