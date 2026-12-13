---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: voicelogica-ai-agentic-agents-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Agents API
  slug: voicelogica-ai-agentic-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-agents-api-openapi.yml
- filename: voicelogica-ai-agentic-campaign-leads-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Campaign Leads API
  slug: voicelogica-ai-agentic-campaign-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-campaign-leads-api-openapi.yml
- filename: voicelogica-ai-agentic-campaign-results-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Campaign Results API
  slug: voicelogica-ai-agentic-campaign-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-campaign-results-api-openapi.yml
- filename: voicelogica-ai-agentic-campaigns-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Campaigns API
  slug: voicelogica-ai-agentic-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-campaigns-api-openapi.yml
- filename: voicelogica-ai-agentic-work-flows-api-openapi.yml
  format: yaml
  label: Voice Logica Agentic - Work Flows API
  slug: voicelogica-ai-agentic-work-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-agentic-work-flows-api-openapi.yml
- filename: voicelogica-ai-mcp-connections-api-openapi.yml
  format: yaml
  label: Voice Logica MCP Connections API
  slug: voicelogica-ai-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-connections-api-openapi.yml
- filename: voicelogica-ai-mcp-connections-authorize-api-openapi.yml
  format: yaml
  label: Voice Logica Mcp-connections - Authorize API
  slug: voicelogica-ai-mcp-connections-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-connections-authorize-api-openapi.yml
- filename: voicelogica-ai-mcp-connections-list-tools-api-openapi.yml
  format: yaml
  label: Voice Logica Mcp-connections - List Tools API
  slug: voicelogica-ai-mcp-connections-list-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-connections-list-tools-api-openapi.yml
- filename: voicelogica-ai-mcp-settings-api-openapi.yml
  format: yaml
  label: Voice Logica MCP Settings API
  slug: voicelogica-ai-mcp-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-mcp-settings-api-openapi.yml
- filename: voicelogica-ai-phones-calls-api-openapi.yml
  format: yaml
  label: Voice Logica Phones - Calls API
  slug: voicelogica-ai-phones-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-phones-calls-api-openapi.yml
- filename: voicelogica-ai-phones-sip-trunks-api-openapi.yml
  format: yaml
  label: Voice Logica Phones - Sip Trunks API
  slug: voicelogica-ai-phones-sip-trunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-phones-sip-trunks-api-openapi.yml
- filename: voicelogica-ai-sms-api-openapi.yml
  format: yaml
  label: Voice Logica SMS API
  slug: voicelogica-ai-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-sms-api-openapi.yml
- filename: voicelogica-ai-whats-app-api-openapi.yml
  format: yaml
  label: Voice Logica Whats App API
  slug: voicelogica-ai-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelogica-ai/openapi/voicelogica-ai-whats-app-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Voice Logica Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voice Logica secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Voice Logica
provider_slug: voicelogica-ai
scheme_count: 1
schemes:
- description: Your API key for authentication. Required for all protected endpoints.
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/voicelogica-ai-openapi.json
  type: apiKey
slug: voicelogica-ai-authentication
source_filename: voicelogica-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/voicelogica-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your API key for authentication. Required for all protected endpoints.\n  sources:\n  - openapi/voicelogica-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/voicelogica-ai/authentication/voicelogica-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Voice
- Telephony
- Enterprise
---
