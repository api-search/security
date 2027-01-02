---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uplift-ai-assistants-api-openapi.yml
  format: yaml
  label: Uplift AI Assistants API
  slug: uplift-ai-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-assistants-api-openapi.yml
- filename: uplift-ai-authoring-an-assistant-api-openapi.yml
  format: yaml
  label: Uplift AI Authoring an assistant API
  slug: uplift-ai-authoring-an-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-authoring-an-assistant-api-openapi.yml
- filename: uplift-ai-campaign-outcomes-api-openapi.yml
  format: yaml
  label: Uplift AI Campaign outcomes API
  slug: uplift-ai-campaign-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-campaign-outcomes-api-openapi.yml
- filename: uplift-ai-campaigns-api-openapi.yml
  format: yaml
  label: Uplift AI Campaigns API
  slug: uplift-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-campaigns-api-openapi.yml
- filename: uplift-ai-contacts-api-openapi.yml
  format: yaml
  label: Uplift AI Contacts API
  slug: uplift-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-contacts-api-openapi.yml
- filename: uplift-ai-google-sheet-sources-api-openapi.yml
  format: yaml
  label: Uplift AI Google Sheet sources API
  slug: uplift-ai-google-sheet-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-google-sheet-sources-api-openapi.yml
- filename: uplift-ai-integrations-delivery-health-api-openapi.yml
  format: yaml
  label: Uplift AI Integrations & delivery health API
  slug: uplift-ai-integrations-delivery-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-integrations-delivery-health-api-openapi.yml
- filename: uplift-ai-sessions-call-records-api-openapi.yml
  format: yaml
  label: Uplift AI Sessions & call records API
  slug: uplift-ai-sessions-call-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-sessions-call-records-api-openapi.yml
- filename: uplift-ai-starting-a-conversation-api-openapi.yml
  format: yaml
  label: Uplift AI Starting a conversation API
  slug: uplift-ai-starting-a-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-starting-a-conversation-api-openapi.yml
- filename: uplift-ai-synthesis-api-openapi.yml
  format: yaml
  label: Uplift AI Synthesis API
  slug: uplift-ai-synthesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-synthesis-api-openapi.yml
- filename: uplift-ai-transcribe-api-openapi.yml
  format: yaml
  label: Uplift AI Transcribe API
  slug: uplift-ai-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-transcribe-api-openapi.yml
auth_types: []
description: Uplift AI uses a bearer API key for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Uplift AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Uplift AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Uplift AI
provider_slug: uplift-ai
scheme_count: 2
schemes:
- env_var: UPLIFTAI_API_KEY
  evidence: Project API key (`sk_api_…`).
  header: Authorization
  how_to_obtain: Generate a key in the API Keys section of the Uplift AI console.
  location: header
  name: apiKey
  type: http-bearer
- evidence: Dashboard session token. [`/connections`](/voice-agents/api-reference/integration/list-connections) routes accept only this — a project API key always gets a 403.
  header: Authorization
  location: header
  name: portalToken
  type: http-bearer
slug: uplift-ai-authentication
source_filename: uplift-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.upliftai.org/api-reference/starting-a-conversation/open-a-session-without-an-api-key.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.upliftai.org/api-reference/starting-a-conversation/open-a-session-without-an-api-key.md\nsources:\n- https://docs.upliftai.org/api-reference/starting-a-conversation/open-a-session-without-an-api-key.md\n- https://docs.upliftai.org/api-reference/starting-a-conversation/create-a-web-session-token.md\n- https://docs.upliftai.org/orator.md\n- https://docs.upliftai.org/sdk/nodejs/overview.md\ndescription: Uplift AI uses a bearer API key for authentication.\nschemes:\n- type: http-bearer\n  name: apiKey\n  evidence: Project API key (`sk_api_…`).\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a key in the API Keys section of the Uplift AI console.\n  env_var: UPLIFTAI_API_KEY\n- type: http-bearer\n  name: portalToken\n  location: header\n  header: Authorization\n  evidence: Dashboard session token. [`/connections`](/voice-agents/api-reference/integration/list-connections)\
  \ routes accept only this — a project API key always gets a 403.\nnote: 'No OAuth2 is documented. Two bearer schemes in the OpenAPI: a project API key (sk_api_…) and a dashboard session token used only by /connections.'\ndocs: https://docs.upliftai.org/api-reference/starting-a-conversation/open-a-session-without-an-api-key.md\npublic_sessions:\n  operation: createPublicSession\n  docs: https://docs.upliftai.org/api-reference/starting-a-conversation/open-a-session-without-an-api-key.md\n  note: Browser clients can open an assistant session without an API key; server code mints web session tokens with createAssistantSession.\n"
source_yaml_url: https://artifacts.apis.io/uplift-ai/authentication/uplift-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Text-to-Speech
- Voice AI
- AI Calling
- Urdu
- Speech-to-Text
- Voice Agents
- Pakistan
---
