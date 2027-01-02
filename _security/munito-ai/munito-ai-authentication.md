---
anonymous_access: false
api_key_in: []
api_specs:
- filename: munito-ai-audio-api-openapi.yml
  format: yaml
  label: Munito AI Audio API
  slug: munito-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-audio-api-openapi.yml
- filename: munito-ai-completions-api-openapi.yml
  format: yaml
  label: Munito AI Completions API
  slug: munito-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-completions-api-openapi.yml
- filename: munito-ai-decisions-api-openapi.yml
  format: yaml
  label: Munito AI Decisions API
  slug: munito-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-decisions-api-openapi.yml
- filename: munito-ai-embeddings-api-openapi.yml
  format: yaml
  label: Munito AI Embeddings API
  slug: munito-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-embeddings-api-openapi.yml
- filename: munito-ai-messages-api-openapi.yml
  format: yaml
  label: Munito AI Messages API
  slug: munito-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-messages-api-openapi.yml
- filename: munito-ai-models-api-openapi.yml
  format: yaml
  label: Munito AI Models API
  slug: munito-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-models-api-openapi.yml
- filename: munito-ai-ocr-api-openapi.yml
  format: yaml
  label: Munito AI OCR API
  slug: munito-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-ocr-api-openapi.yml
- filename: munito-ai-responses-api-openapi.yml
  format: yaml
  label: Munito AI Responses API
  slug: munito-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-responses-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Munito AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Munito AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Munito AI
provider_slug: munito-ai
scheme_count: 2
schemes:
- example: 'Authorization: Bearer munitoai_...'
  header: Authorization
  name: BearerAuth
  scheme: bearer
  source: openapi securitySchemes.BearerAuth
  type: http
- example: 'X-API-Key: munitoai_...'
  header: X-API-Key
  in: header
  name: ApiKeyAuth
  source: openapi securitySchemes.ApiKeyAuth
  type: apiKey
slug: munito-ai-authentication
source_filename: munito-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.munito.ai/security\ndocs: https://docs.munito.ai/security#api-keys-and-permissions\nsummary: |\n  Munito AI authenticates every inference, sandbox and admin request with a\n  single API key minted in the console. The key may be sent either as an HTTP\n  Bearer token in the `Authorization` header or verbatim in the `X-API-Key`\n  header. Keys carry fine-grained permissions (`inference`, `admin:read`,\n  `secrets:manage`, `secrets:use`) and are declared in the OpenAPI document as\n  two complementary security schemes (`BearerAuth` http/bearer, `ApiKeyAuth`\n  apiKey/header/x-api-key).\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  example: 'Authorization: Bearer munitoai_...'\n  source: openapi securitySchemes.BearerAuth\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-API-Key\n  example: 'X-API-Key: munitoai_...'\n  source: openapi securitySchemes.ApiKeyAuth\n\
  key_prefix: munitoai_\nenv_var: MUNITO_API_KEY\npermissions:\n- name: inference\n  description: Use the inference API at https://api.munito.ai/inference/v1. Create and use sandboxes.\n- name: admin:read\n  description: Read the organization, members, keys, usage, spend limits and models through the Admin API. Owners and admins only.\n- name: secrets:manage\n  description: Add, replace, delete and list the secrets of the workspace. Read their history.\n- name: secrets:use\n  description: List the secrets of the workspace. Give them to sandboxes and to commands.\nconsole_accounts:\n  methods: [email+password, Google, GitHub, passkey]\n  second_factor: [authenticator app, security key, passkey, recovery codes]\n  organization_enforcement: Owner or admin can require 2FA on every member from the Organization page\nunauthenticated_response:\n  status: 401\n  www_authenticate: Bearer\n  body: '{\"error\": {\"message\": \"Invalid API key\", \"type\": \"invalid_request_error\", \"param\": null,\
  \ \"code\": \"invalid_api_key\"}}'\nnotes:\n- 'Each 401 response carries `WWW-Authenticate: Bearer`.'\n- OAuth is used ONLY by the remote MCP server at https://api.munito.ai/mcp/v1 (Streamable HTTP + OAuth); the REST API accepts no OAuth tokens.\n- Owners and admins can revoke every key of the workspace; a non-admin member can revoke only keys they created.\nevidence:\n- url: https://docs.munito.ai/security\n  quotes:\n  - 'Send the key in the `Authorization: Bearer` header or the `X-API-Key` header.'\n  - 'Keep it in the environment variable `MUNITO_API_KEY`.'\n- url: https://docs.munito.ai/errors\n  quotes:\n  - 'Each `401` response has `WWW-Authenticate: Bearer`.'\n- url: https://docs.munito.ai/mcp\n  quotes:\n  - 'The server uses the Streamable HTTP transport and OAuth.'\n"
source_yaml_url: https://artifacts.apis.io/munito-ai/authentication/munito-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- Open Source
- GDPR
- LLM
- Sandbox
- Europe
- GPU
- Y Combinator
---
