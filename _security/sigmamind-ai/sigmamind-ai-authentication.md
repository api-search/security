---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sigmamind-ai-agents-api-openapi.yml
  format: yaml
  label: SigmaMind AI Agents API
  slug: sigmamind-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-agents-api-openapi.yml
- filename: sigmamind-ai-batch-runs-api-openapi.yml
  format: yaml
  label: SigmaMind AI Batch Runs API
  slug: sigmamind-ai-batch-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-batch-runs-api-openapi.yml
- filename: sigmamind-ai-calls-api-openapi.yml
  format: yaml
  label: SigmaMind AI Calls API
  slug: sigmamind-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-calls-api-openapi.yml
- filename: sigmamind-ai-campaigns-api-openapi.yml
  format: yaml
  label: SigmaMind AI Campaigns API
  slug: sigmamind-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-campaigns-api-openapi.yml
- filename: sigmamind-ai-chats-api-openapi.yml
  format: yaml
  label: SigmaMind AI Chats API
  slug: sigmamind-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-chats-api-openapi.yml
- filename: sigmamind-ai-conversational-agents-api-openapi.yml
  format: yaml
  label: SigmaMind AI Conversational Agents API
  slug: sigmamind-ai-conversational-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-conversational-agents-api-openapi.yml
- filename: sigmamind-ai-integration-auth-api-openapi.yml
  format: yaml
  label: SigmaMind AI Integration Auth API
  slug: sigmamind-ai-integration-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-integration-auth-api-openapi.yml
- filename: sigmamind-ai-integration-tools-api-openapi.yml
  format: yaml
  label: SigmaMind AI Integration Tools API
  slug: sigmamind-ai-integration-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-integration-tools-api-openapi.yml
- filename: sigmamind-ai-integrations-api-openapi.yml
  format: yaml
  label: SigmaMind AI Integrations API
  slug: sigmamind-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-integrations-api-openapi.yml
- filename: sigmamind-ai-knowledge-bases-api-openapi.yml
  format: yaml
  label: SigmaMind AI Knowledge bases API
  slug: sigmamind-ai-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-knowledge-bases-api-openapi.yml
- filename: sigmamind-ai-mock-tool-data-api-openapi.yml
  format: yaml
  label: SigmaMind AI Mock Tool Data API
  slug: sigmamind-ai-mock-tool-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-mock-tool-data-api-openapi.yml
- filename: sigmamind-ai-phone-numbers-api-openapi.yml
  format: yaml
  label: SigmaMind AI Phone Numbers API
  slug: sigmamind-ai-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-phone-numbers-api-openapi.yml
- filename: sigmamind-ai-platform-api-openapi.yml
  format: yaml
  label: SigmaMind AI Platform API
  slug: sigmamind-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-platform-api-openapi.yml
- filename: sigmamind-ai-qa-issues-api-openapi.yml
  format: yaml
  label: SigmaMind AI QA Issues API
  slug: sigmamind-ai-qa-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-qa-issues-api-openapi.yml
- filename: sigmamind-ai-qa-rules-api-openapi.yml
  format: yaml
  label: SigmaMind AI QA Rules API
  slug: sigmamind-ai-qa-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-qa-rules-api-openapi.yml
- filename: sigmamind-ai-single-prompt-agents-api-openapi.yml
  format: yaml
  label: SigmaMind AI Single Prompt Agents API
  slug: sigmamind-ai-single-prompt-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-single-prompt-agents-api-openapi.yml
- filename: sigmamind-ai-test-cases-api-openapi.yml
  format: yaml
  label: SigmaMind AI Test Cases API
  slug: sigmamind-ai-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-test-cases-api-openapi.yml
- filename: sigmamind-ai-test-runs-api-openapi.yml
  format: yaml
  label: SigmaMind AI Test Runs API
  slug: sigmamind-ai-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-test-runs-api-openapi.yml
- filename: sigmamind-ai-webhooks-api-openapi.yml
  format: yaml
  label: SigmaMind AI Webhooks API
  slug: sigmamind-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigmamind-ai/openapi/sigmamind-ai-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SigmaMind AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SigmaMind AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SigmaMind AI
provider_slug: sigmamind-ai
scheme_count: 1
schemes:
- description: Authenticate every request by passing your API key in the `X-API-Key` header. To get your key, go to Dashboard → API Keys and create or copy your Production API key.
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/sigmamind-ai-openapi.yml
  type: apiKey
slug: sigmamind-ai-authentication
source_filename: sigmamind-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.sigmamind.ai/documentation/api-keys/overview\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Authenticate every request by passing your API key in the `X-API-Key`\n    header. To get your key, go to Dashboard → API Keys and create or copy your Production\n    API key.\n  sources:\n  - openapi/sigmamind-ai-openapi.yml\ndocs: https://docs.sigmamind.ai/documentation/api-keys/overview\nderived_from: openapi/sigmamind-ai-openapi.yml\nkey_management:\n  issued_in: Dashboard -> API Keys (Deploy section)\n  shown_once: true\n  rotation: Delete the existing key, create a new API key, and update integrations\n    (no in-place rotation documented).\n  docs: https://docs.sigmamind.ai/documentation/api-keys/overview\nmcp:\n  endpoint: https://api.sigmamind.ai/mcp\n  header: X-API-KEY\n  docs: https://docs.sigmamind.ai/mcp/server\n\
  webhooks:\n  signing: HMAC SHA256 per-webhook secret, header x-webhook-signature\n  docs: https://docs.sigmamind.ai/documentation/agents/agent-webhooks\n"
source_yaml_url: https://artifacts.apis.io/sigmamind-ai/authentication/sigmamind-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Voice AI
- AI Agents
- Contact Center
- Conversational AI
- Telephony
- Chatbots
---
