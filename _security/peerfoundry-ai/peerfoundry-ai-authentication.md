---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: peerfoundry-ai-feedback-api-openapi.yml
  format: yaml
  label: PeerFoundry Feedback API
  slug: peerfoundry-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-feedback-api-openapi.yml
- filename: peerfoundry-ai-keys-api-openapi.yml
  format: yaml
  label: PeerFoundry Keys API
  slug: peerfoundry-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-keys-api-openapi.yml
- filename: peerfoundry-ai-run-api-openapi.yml
  format: yaml
  label: PeerFoundry Run API
  slug: peerfoundry-ai-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-run-api-openapi.yml
- filename: peerfoundry-ai-to-markdown-api-openapi.yml
  format: yaml
  label: PeerFoundry To Markdown API
  slug: peerfoundry-ai-to-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-to-markdown-api-openapi.yml
- filename: peerfoundry-ai-transcribe-api-openapi.yml
  format: yaml
  label: PeerFoundry Transcribe API
  slug: peerfoundry-ai-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-transcribe-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: PeerFoundry Authentication
name_suffix: Authentication
oauth_flows: []
overview: PeerFoundry secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PeerFoundry
provider_slug: peerfoundry-ai
scheme_count: 2
schemes:
- description: pf_ key or pfw_ workspace token.
  name: bearer
  scheme: bearer
  sources:
  - openapi/peerfoundry-ai-run-openapi.yml
  type: http
- in: header
  name: callerKey
  parameter: X-Caller-Key
  sources:
  - openapi/peerfoundry-ai-run-openapi.yml
  type: apiKey
slug: peerfoundry-ai-authentication
source_filename: peerfoundry-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/peerfoundry-ai-run-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: pf_ key or pfw_ workspace token.\n  sources:\n  - openapi/peerfoundry-ai-run-openapi.yml\n- name: callerKey\n  type: apiKey\n  in: header\n  parameter: X-Caller-Key\n  sources:\n  - openapi/peerfoundry-ai-run-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/peerfoundry-ai/authentication/peerfoundry-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- AI Agents
- Code Execution
- Sandbox
- MCP
- Agent Coordination
- Idempotency
- Document Conversion
- Speech-to-Text
---
