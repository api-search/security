---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taanai-files-api-openapi.yml
  format: yaml
  label: Taan.ai Files API
  slug: taanai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taanai/openapi/taanai-files-api-openapi.yml
- filename: taanai-generations-api-openapi.yml
  format: yaml
  label: Taan.ai Generations API
  slug: taanai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taanai/openapi/taanai-generations-api-openapi.yml
- filename: taanai-identity-api-openapi.yml
  format: yaml
  label: Taan.ai Identity API
  slug: taanai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taanai/openapi/taanai-identity-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Taan.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taan.ai secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Taan.ai
provider_slug: taanai
scheme_count: 2
schemes:
- bearerFormat: API key
  description: Caller-specific Taan API key; never a model/provider credential.
  handling: 'Keep it server-side: never in browser code, app bundles or logs.'
  header: 'Authorization: Bearer YOUR_API_KEY'
  issued: Create an API key in Taan Studio under Profile and credits -> API keys. Keys start with sk_taan_ and are shown once.
  key_prefix: sk_taan_
  name: bearerAuth
  rotation: To rotate, create a new key, deploy it, then revoke the old one. Jobs started with a revoked key still finish.
  scheme: bearer
  sources:
  - openapi/taanai-openapi.yml
  type: http
- description: The remote MCP server uses OAuth browser sign-in; protected-resource metadata names authorization server https://clerk.taan.ai and scope profile.
  name: mcp-oauth
  sources:
  - https://mcp.taan.ai/.well-known/oauth-protected-resource/mcp
  - https://taan.ai/docs/
  surface: https://mcp.taan.ai/mcp
  type: oauth2
slug: taanai-authentication
source_filename: taanai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://taan.ai/docs/api/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: Caller-specific Taan API key; never a model/provider credential.\n  sources:\n  - openapi/taanai-openapi.yml\n  key_prefix: sk_taan_\n  issued: Create an API key in Taan Studio under Profile and credits -> API keys. Keys start with sk_taan_ and are shown once.\n  header: 'Authorization: Bearer YOUR_API_KEY'\n  rotation: To rotate, create a new key, deploy it, then revoke the old one. Jobs started with a revoked key still finish.\n  handling: 'Keep it server-side: never in browser code, app bundles or logs.'\n- name: mcp-oauth\n  type: oauth2\n  surface: https://mcp.taan.ai/mcp\n  description: The remote MCP server uses OAuth browser sign-in; protected-resource metadata names authorization server https://clerk.taan.ai and scope profile.\n  sources:\n  - https://mcp.taan.ai/.well-known/oauth-protected-resource/mcp\n\
  \  - https://taan.ai/docs/\ndocs: https://taan.ai/docs/api/\n"
source_yaml_url: https://artifacts.apis.io/taanai/authentication/taanai-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Music
- Audio
- Generative AI
- MCP
---
