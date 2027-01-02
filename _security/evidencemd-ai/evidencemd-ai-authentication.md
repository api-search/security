---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: evidencemd-ai-openapi.json
  format: json
  label: EvidenceMD API
  slug: evidencemd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidencemd-ai/openapi/evidencemd-ai-openapi.json
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: EvidenceMD Authentication
name_suffix: Authentication
oauth_flows: []
overview: EvidenceMD secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: EvidenceMD
provider_slug: evidencemd-ai
scheme_count: 3
schemes:
- description: EvidenceMD API key from the developer dashboard.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/evidencemd-ai-openapi.json
  type: apiKey
- description: 'The same API key, as Authorization: Bearer. This is what the OpenAI SDKs send.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/evidencemd-ai-openapi.json
  type: http
- description: User sign-in with an EvidenceMD account for the remote MCP server; authorization server https://evidencemd.ai.
  name: MCP OAuth 2.1
  sources:
  - https://evidencemd.ai/.well-known/oauth-protected-resource
  - https://evidencemd.ai/medical-mcp-server
  type: oauth2
slug: evidencemd-ai-authentication
source_filename: evidencemd-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://evidencemd.ai/developers/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: EvidenceMD API key from the developer dashboard.\n  sources:\n  - openapi/evidencemd-ai-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The same API key, as Authorization: Bearer. This is what the OpenAI SDKs send.'\n  sources:\n  - openapi/evidencemd-ai-openapi.json\n- name: MCP OAuth 2.1\n  type: oauth2\n  description: User sign-in with an EvidenceMD account for the remote MCP server; authorization server https://evidencemd.ai.\n  sources:\n  - https://evidencemd.ai/.well-known/oauth-protected-resource\n  - https://evidencemd.ai/medical-mcp-server\ndocs: https://evidencemd.ai/developers/docs\nnote: 'Docs: \"Send your key in the x-api-key header, or as Authorization: Bearer YOUR_API_KEY\"\
  . Keys are created in the developer dashboard. The MCP server at https://evidencemd.ai/mcp uses OAuth 2.1 (protected-resource metadata at https://evidencemd.ai/.well-known/oauth-protected-resource, scopes openid profile email offline_access).'\n"
source_yaml_url: https://artifacts.apis.io/evidencemd-ai/authentication/evidencemd-ai-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Healthcare
- Clinical Reasoning
- Clinical Decision Support
- Medical AI
- Citations
- OpenAI-Compatible
- MCP
---
