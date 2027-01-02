---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: phonely-webhooks-asyncapi.yml
  format: yaml
  label: Phonely Webhooks API
  slug: phonely-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/phonely/asyncapi/phonely-webhooks-asyncapi.yml
- filename: phonely-agent-block-list-api-openapi.yml
  format: yaml
  label: Phonely Agent Block List API
  slug: phonely-agent-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-block-list-api-openapi.yml
- filename: phonely-agent-documents-api-openapi.yml
  format: yaml
  label: Phonely Agent Documents API
  slug: phonely-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-documents-api-openapi.yml
- filename: phonely-agent-generations-api-openapi.yml
  format: yaml
  label: Phonely Agent Generations API
  slug: phonely-agent-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-generations-api-openapi.yml
- filename: phonely-agent-websites-api-openapi.yml
  format: yaml
  label: Phonely Agent Websites API
  slug: phonely-agent-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-websites-api-openapi.yml
- filename: phonely-calls-api-openapi.yml
  format: yaml
  label: Phonely Calls API
  slug: phonely-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-calls-api-openapi.yml
- filename: phonely-duplicate-agent-api-openapi.yml
  format: yaml
  label: Phonely Duplicate Agent API
  slug: phonely-duplicate-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-duplicate-agent-api-openapi.yml
- filename: phonely-get-agent-api-openapi.yml
  format: yaml
  label: Phonely Get Agent API
  slug: phonely-get-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-agent-api-openapi.yml
- filename: phonely-get-agents-api-openapi.yml
  format: yaml
  label: Phonely Get Agents API
  slug: phonely-get-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-agents-api-openapi.yml
- filename: phonely-get-call-api-openapi.yml
  format: yaml
  label: Phonely Get Call API
  slug: phonely-get-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-call-api-openapi.yml
- filename: phonely-get-orgs-api-openapi.yml
  format: yaml
  label: Phonely Get Orgs API
  slug: phonely-get-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-orgs-api-openapi.yml
- filename: phonely-import-number-api-openapi.yml
  format: yaml
  label: Phonely Import Number API
  slug: phonely-import-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-import-number-api-openapi.yml
- filename: phonely-list-voices-api-openapi.yml
  format: yaml
  label: Phonely List Voices API
  slug: phonely-list-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-list-voices-api-openapi.yml
- filename: phonely-report-call-error-api-openapi.yml
  format: yaml
  label: Phonely Report Call Error API
  slug: phonely-report-call-error-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-report-call-error-api-openapi.yml
- filename: phonely-update-agent-api-openapi.yml
  format: yaml
  label: Phonely Update Agent API
  slug: phonely-update-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-update-agent-api-openapi.yml
- filename: phonely-agents-api-openapi.yml
  format: yaml
  label: Phonely Agents API
  slug: phonely-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agents-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Phonely Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phonely secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Phonely
provider_slug: phonely
scheme_count: 1
schemes:
- description: API key issued from the Phonely app. Send the raw key value as the header.
  in: header
  name: ApiKeyAuth
  parameter: X-Authorization
  sources:
  - openapi/phonely-agents-api-openapi.yml
  type: apiKey
slug: phonely-authentication
source_filename: phonely-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/phonely-agents-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Authorization\n  description: API key issued from the Phonely app. Send the raw key value as the header.\n  sources:\n  - openapi/phonely-agents-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/phonely/authentication/phonely-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Voice AI
- Voice Agents
- Conversational AI
- Telephony
- Phone
- Call Center
- Contact Center
- SMS
- Webhook
- Workflow Automation
- Scheduling
- CRM
---
