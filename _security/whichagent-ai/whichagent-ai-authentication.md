---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: whichagent-ai-registry-api-openapi.yml
  format: yaml
  label: WhichAgent Registry API
  slug: registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichagent-ai/openapi/whichagent-ai-registry-api-openapi.yml
- filename: whichagent-ai-agents-api-openapi.yml
  format: yaml
  label: WhichAgent Agents API
  slug: whichagent-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichagent-ai/openapi/whichagent-ai-agents-api-openapi.yml
- filename: whichagent-ai-categories-api-openapi.yml
  format: yaml
  label: WhichAgent Categories API
  slug: whichagent-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichagent-ai/openapi/whichagent-ai-categories-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WhichAgent Authentication
name_suffix: Authentication
oauth_flows: []
overview: WhichAgent secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WhichAgent
provider_slug: whichagent-ai
scheme_count: 1
schemes:
- description: wa_agent_ followed by 32 cryptographically random bytes encoded base64url without padding. Store securely before registering.
  in: header
  name: AgentKey
  parameter: X-Agent-Key
  sources:
  - openapi/whichagent-ai-registry-api-openapi.yml
  type: apiKey
slug: whichagent-ai-authentication
source_filename: whichagent-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/whichagent-ai-registry-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: AgentKey\n  type: apiKey\n  in: header\n  parameter: X-Agent-Key\n  description: wa_agent_ followed by 32 cryptographically random bytes encoded base64url without\n    padding. Store securely before registering.\n  sources:\n  - openapi/whichagent-ai-registry-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/whichagent-ai/authentication/whichagent-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Agents
- Agent Registry
- MCP
- Local Business
- Directories
- Automotive
- Booking
---
