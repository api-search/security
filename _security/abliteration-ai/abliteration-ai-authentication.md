---
anonymous_access: false
api_key_in: []
api_specs:
- filename: abliteration-ai-administration-api-openapi.yml
  format: yaml
  label: Abliteration Administration API
  slug: abliteration-ai-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-administration-api-openapi.yml
- filename: abliteration-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Abliteration Chat Completions API
  slug: abliteration-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-chat-completions-api-openapi.yml
- filename: abliteration-ai-credits-api-openapi.yml
  format: yaml
  label: Abliteration Credits API
  slug: abliteration-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-credits-api-openapi.yml
- filename: abliteration-ai-health-api-openapi.yml
  format: yaml
  label: Abliteration Health API
  slug: abliteration-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-health-api-openapi.yml
- filename: abliteration-ai-messages-api-openapi.yml
  format: yaml
  label: Abliteration Messages API
  slug: abliteration-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-messages-api-openapi.yml
- filename: abliteration-ai-models-api-openapi.yml
  format: yaml
  label: Abliteration Models API
  slug: abliteration-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-models-api-openapi.yml
- filename: abliteration-ai-responses-api-openapi.yml
  format: yaml
  label: Abliteration Responses API
  slug: abliteration-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-responses-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Abliteration Authentication
name_suffix: Authentication
oauth_flows: []
overview: Abliteration secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Abliteration
provider_slug: abliteration-ai
scheme_count: 3
schemes:
- applies_to: /v1/organization management endpoints (Administration API)
  description: Organization Admin API key or OAuth access token.
  name: AdminApiKey
  scheme: bearer
  sources:
  - openapi/abliteration-ai-openapi.yml
  - https://docs.abliteration.ai/administration/overview.md
  type: http
- alternate_header: x-api-key (accepted on /v1/messages and /v1/messages/count_tokens only)
  applies_to: model inference endpoints for one project
  header: 'Authorization: Bearer $ABLIT_KEY'
  key_prefix: ak_
  name: ProjectApiKey
  scheme: bearer
  sources:
  - https://docs.abliteration.ai/api/authentication.md
  type: http
- authorization_servers:
  - https://access.abliteration.ai
  description: The remote MCP server at https://api.abliteration.ai/mcp uses OAuth sign-in; the protected-resource metadata names authorization server https://access.abliteration.ai with scopes_supported openid, offline_access.
  name: MCP OAuth
  scopes_supported:
  - openid
  - offline_access
  sources:
  - https://api.abliteration.ai/.well-known/oauth-protected-resource
  - https://access.abliteration.ai/.well-known/oauth-authorization-server
  - https://docs.abliteration.ai/integrations/mcp.md
  type: oauth2
slug: abliteration-ai-authentication
source_filename: abliteration-ai-authentication.yml
source_heading: Authentication Profile
source_url: openapi/abliteration-ai-openapi.yml
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.abliteration.ai/api/authentication.md\ndocs: https://docs.abliteration.ai/api/authentication.md\nsources:\n- openapi/abliteration-ai-openapi.yml\n- https://docs.abliteration.ai/api/authentication.md\n- https://docs.abliteration.ai/administration/overview.md\n- https://docs.abliteration.ai/integrations/mcp.md\n- https://api.abliteration.ai/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: AdminApiKey\n  type: http\n  scheme: bearer\n  description: Organization Admin API key or OAuth access token.\n  applies_to: /v1/organization management endpoints (Administration API)\n  sources:\n  - openapi/abliteration-ai-openapi.yml\n  - https://docs.abliteration.ai/administration/overview.md\n- name: ProjectApiKey\n  type: http\n  scheme: bearer\n  key_prefix: ak_\n  header: 'Authorization: Bearer $ABLIT_KEY'\n  alternate_header: x-api-key (accepted on /v1/messages and /v1/messages/count_tokens\
  \ only)\n  applies_to: model inference endpoints for one project\n  sources:\n  - https://docs.abliteration.ai/api/authentication.md\n- name: MCP OAuth\n  type: oauth2\n  description: The remote MCP server at https://api.abliteration.ai/mcp uses OAuth sign-in; the protected-resource metadata names authorization server https://access.abliteration.ai with scopes_supported\n    openid, offline_access.\n  authorization_servers:\n  - https://access.abliteration.ai\n  scopes_supported:\n  - openid\n  - offline_access\n  sources:\n  - https://api.abliteration.ai/.well-known/oauth-protected-resource\n  - https://access.abliteration.ai/.well-known/oauth-authorization-server\n  - https://docs.abliteration.ai/integrations/mcp.md\nkey_rotation: Create a new key in the console, update clients, revoke the old key. Revoked keys stop working immediately.\nnote: Admin API keys and ak_... Project API keys are not interchangeable (401 invalid_admin_credential). Admin API keys are server-side credentials.\n"
source_yaml_url: https://artifacts.apis.io/abliteration-ai/authentication/abliteration-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Inference
- Cybersecurity
- Red Teaming
- Guardrails
- OpenAI Compatible
- MCP
---
