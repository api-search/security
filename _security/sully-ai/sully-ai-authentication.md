---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sully-ai-openapi-generated.yml
  format: yaml
  label: Sully AI API
  slug: scribe
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sully-ai/openapi/_ae-authored/sully-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sully AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sully AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sully AI
provider_slug: sully-ai
scheme_count: 3
schemes:
- companion_headers:
  - X-Account-Id
  description: REST requests require `X-Account-Id` and `X-Api-Key` (docs.sully.ai/llms.txt). API keys are issued from the dashboard at https://dashboard.api.sully.ai/.
  in: header
  name: X-Api-Key
  type: apiKey
- applies_to: Sully M1 (OpenAI-compatible Chat Completions)
  description: 'Sully M1 also supports `Authorization: Bearer account-id:api-key` through its OpenAI-compatible endpoint (https://api.sully.ai/openai/v1).'
  scheme: bearer
  type: http
- description: Short-lived streaming token created with POST /v1/audio/transcriptions/stream/token (body expiresIn, e.g. 300) for browser WebSocket connections to wss://api.sully.ai/v1/audio/transcriptions/stream; server-side clients may authenticate the WebSocket with headers instead.
  in: query
  name: token
  source: https://docs.sully.ai/sdk-reference.md
  type: apiKey
slug: sully-ai-authentication
source_filename: sully-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Sully AI authentication\ngenerated: '2026-12-06'\nmethod: searched\nsource: https://docs.sully.ai/llms.txt\ndocs: https://docs.sully.ai/index\nschemes:\n  - type: apiKey\n    in: header\n    name: X-Api-Key\n    description: REST requests require `X-Account-Id` and `X-Api-Key` (docs.sully.ai/llms.txt). API keys are issued from the dashboard at https://dashboard.api.sully.ai/.\n    companion_headers:\n      - X-Account-Id\n  - type: http\n    scheme: bearer\n    description: 'Sully M1 also supports `Authorization: Bearer account-id:api-key` through its OpenAI-compatible endpoint (https://api.sully.ai/openai/v1).'\n    applies_to: Sully M1 (OpenAI-compatible Chat Completions)\n  - type: apiKey\n    in: query\n    name: token\n    description: Short-lived streaming token created with POST /v1/audio/transcriptions/stream/token (body expiresIn, e.g. 300) for browser WebSocket connections to wss://api.sully.ai/v1/audio/transcriptions/stream; server-side clients may authenticate\
  \ the WebSocket with headers instead.\n    source: https://docs.sully.ai/sdk-reference.md\n"
source_yaml_url: https://artifacts.apis.io/sully-ai/authentication/sully-ai-authentication.yml
summary_line: 3 schemes
tags:
- Healthcare
- Health Tech
- Medical AI
- Clinical AI
- AI Scribe
- Ambient Scribe
- Clinical Documentation
- SOAP Notes
- Medical Coding
- ICD-10
- CPT
- SNOMED
- Speech-to-Text
- Audio Transcription
- Real-Time Streaming
- WebSocket
- Webhook
- EHR Integration
- Epic
- Cerner
- HIPAA
- AI Agents
- Workflow Automation
- Healthcare Automation
---
