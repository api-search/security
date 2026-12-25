---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Momor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Momor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Momor
provider_slug: momor-ai
scheme_count: 2
schemes:
- applies_to:
  - POST /models, /models/chat, /models/two, /models/decision, /models/transcribe, /models/ocr, /models/guard
  - GET /models/requests/{requestId}
  - POST /v1/chat/completions, /models/completions, /v1/audio/transcriptions
  expiry: optional expiresAt; otherwise valid until deleted
  format: 'Authorization: Bearer $MOMOR_API_KEY'
  header: Authorization
  issuance: Created by the owner or an admin of a Gateway organization while signed in (Settings > API keys or POST /organization/apikeys); shown only once, Momor keeps a hash and the last four characters.
  key_format: '`momor_sk_` followed by 96 letters and digits'
  key_prefix: momor_sk_
  name: bearerApiKey
  scheme: bearer
  scope: one Gateway organization; calls are paid from that organization's credits. Workflow organization keys and Search accounts are refused with 403 on Gateway routes.
  type: http
- name: oauth-mcp
  note: apis.yml records that workflows can be offered as tools through Momor's MCP server at https://api.momor.ai/mcp (OAuth); the endpoint answered 401 unauthenticated in pre-flight. Flows and scopes are not documented on the pages read.
  type: oauth2
slug: momor-ai-authentication
source_filename: momor-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://momor.ai/docs/gateway/authentication.md\ndocs: https://momor.ai/docs/gateway/authentication/\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer $MOMOR_API_KEY'\n  key_prefix: momor_sk_\n  key_format: '`momor_sk_` followed by 96 letters and digits'\n  applies_to:\n  - POST /models, /models/chat, /models/two, /models/decision, /models/transcribe, /models/ocr, /models/guard\n  - GET /models/requests/{requestId}\n  - POST /v1/chat/completions, /models/completions, /v1/audio/transcriptions\n  issuance: Created by the owner or an admin of a Gateway organization while signed in (Settings > API keys or POST /organization/apikeys); shown only once, Momor keeps a hash and the last four characters.\n  expiry: optional expiresAt; otherwise valid until deleted\n  scope: one Gateway organization; calls are paid from that organization's credits. Workflow organization\
  \ keys and Search accounts are refused with 403 on Gateway routes.\n- name: oauth-mcp\n  type: oauth2\n  note: apis.yml records that workflows can be offered as tools through Momor's MCP server at https://api.momor.ai/mcp (OAuth); the endpoint answered 401 unauthenticated in pre-flight. Flows and scopes are not documented on the pages read.\nunauthenticated:\n- GET /models\n- GET /models/performance\n- GET /v1/models\nfailure:\n  status: 401\n  note: Missing, revoked, expired or non-Momor key is refused with 401 before routing; OpenAI-compatible routes return OpenAI's error object with code invalid_api_key.\n"
source_yaml_url: https://artifacts.apis.io/momor-ai/authentication/momor-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Gateway
- LLM Router
- AI Workflows
- Workflow Automation
- Large Language Models
- OpenAI Compatible
---
