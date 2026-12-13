---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skysay-ai-account-api-openapi.yml
  format: yaml
  label: Skysay Account API
  slug: skysay-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-account-api-openapi.yml
- filename: skysay-ai-agents-api-openapi.yml
  format: yaml
  label: Skysay Agents API
  slug: skysay-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-agents-api-openapi.yml
- filename: skysay-ai-billing-api-openapi.yml
  format: yaml
  label: Skysay Billing API
  slug: skysay-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-billing-api-openapi.yml
- filename: skysay-ai-calls-api-openapi.yml
  format: yaml
  label: Skysay Calls API
  slug: skysay-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-calls-api-openapi.yml
- filename: skysay-ai-campaigns-api-openapi.yml
  format: yaml
  label: Skysay Campaigns API
  slug: skysay-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-campaigns-api-openapi.yml
- filename: skysay-ai-integrations-api-openapi.yml
  format: yaml
  label: Skysay Integrations API
  slug: skysay-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-integrations-api-openapi.yml
- filename: skysay-ai-knowledge-api-openapi.yml
  format: yaml
  label: Skysay Knowledge API
  slug: skysay-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-knowledge-api-openapi.yml
- filename: skysay-ai-mcp-api-openapi.yml
  format: yaml
  label: Skysay MCP API
  slug: skysay-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-mcp-api-openapi.yml
- filename: skysay-ai-messages-api-openapi.yml
  format: yaml
  label: Skysay Messages API
  slug: skysay-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-messages-api-openapi.yml
- filename: skysay-ai-numbers-api-openapi.yml
  format: yaml
  label: Skysay Numbers API
  slug: skysay-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-numbers-api-openapi.yml
- filename: skysay-ai-self-hosting-api-openapi.yml
  format: yaml
  label: Skysay Self Hosting API
  slug: skysay-ai-self-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-self-hosting-api-openapi.yml
- filename: skysay-ai-text-to-speech-api-openapi.yml
  format: yaml
  label: Skysay Text to speech API
  slug: skysay-ai-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-text-to-speech-api-openapi.yml
- filename: skysay-ai-verification-api-openapi.yml
  format: yaml
  label: Skysay Verification API
  slug: skysay-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-verification-api-openapi.yml
auth_types: []
description: Authentication & keys
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skysay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skysay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Skysay
provider_slug: skysay-ai
scheme_count: 1
schemes:
- evidence: Every agent request authenticates with one scoped sky_ API key passed as a Bearer token.
  header: Authorization
  how_to_obtain: Create a scoped API key on the workspace's API keys page; the response returns the token once.
  location: header
  name: Bearer auth
  type: http-bearer
slug: skysay-ai-authentication
source_filename: skysay-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://skysay.ai/docs/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://skysay.ai/docs/authentication\nsources:\n- https://skysay.ai/docs/authentication\n- https://skysay.ai/docs/claude-code\n- https://skysay.ai/solutions/customer-onboarding.md\n- https://skysay.ai/docs/quickstart-curl\ndescription: Authentication & keys\nschemes:\n- type: http-bearer\n  name: Bearer auth\n  evidence: Every agent request authenticates with one scoped sky_ API key passed as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a scoped API key on the workspace's API keys page; the response returns the token once.\ndocs: https://skysay.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/skysay-ai/authentication/skysay-ai-authentication.yml
summary_line: 1 scheme
tags:
- Telephony
- Artificial Intelligence
- Voice
- Software-as-a-Service
- Communications
---
