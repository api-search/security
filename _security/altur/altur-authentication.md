---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: altur-call-api-openapi.yml
  format: yaml
  label: Altur Call API
  slug: altur-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-call-api-openapi.yml
- filename: altur-calls-api-openapi.yml
  format: yaml
  label: Altur Calls API
  slug: altur-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-calls-api-openapi.yml
- filename: altur-campaigns-api-openapi.yml
  format: yaml
  label: Altur Campaigns API
  slug: altur-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-campaigns-api-openapi.yml
- filename: altur-enduser-api-openapi.yml
  format: yaml
  label: Altur Enduser API
  slug: altur-enduser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-enduser-api-openapi.yml
- filename: altur-message-api-openapi.yml
  format: yaml
  label: Altur Message API
  slug: altur-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-message-api-openapi.yml
- filename: altur-thread-api-openapi.yml
  format: yaml
  label: Altur Thread API
  slug: altur-thread-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-thread-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Altur Authentication
name_suffix: Authentication
oauth_flows: []
overview: Altur secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Altur
provider_slug: altur
scheme_count: 1
schemes:
- description: Organization API key generated in the Altur dashboard (API Keys section, https://app.altur.io/dashboard/api). "Copy it and save it securely, as it will not be displayed again." HTTPS only; "HTTP requests are not supported."
  format: 'Authorization: api-key YOUR_API_SECRET_KEY'
  in: header
  key_management:
    issuance: dashboard
    revocation: '"revoke it immediately and generate a new one" if compromised'
    rotation: manual regenerate ("Periodically regenerate your API key")
  name: apiKeyAuth
  parameter: Authorization
  sources:
  - openapi/altur-openapi.yml
  - https://docs.altur.io/en/api-reference/authentication
  type: apiKey
slug: altur-authentication
source_filename: altur-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.altur.io/en/api-reference/authentication\ndocs: https://docs.altur.io/en/api-reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Authorization: api-key YOUR_API_SECRET_KEY'\n  description: Organization API key generated in the Altur dashboard (API Keys section, https://app.altur.io/dashboard/api).\n    \"Copy it and save it securely, as it will not be displayed again.\" HTTPS only; \"HTTP requests are not supported.\"\n  key_management:\n    issuance: dashboard\n    rotation: manual regenerate (\"Periodically regenerate your API key\")\n    revocation: '\"revoke it immediately and generate a new one\" if compromised'\n  sources:\n  - openapi/altur-openapi.yml\n  - https://docs.altur.io/en/api-reference/authentication\nwebhook_authentication:\n  header: X-Altur-Signature\n  scheme:\
  \ HMAC signature over the compact JSON payload with a shared secret\n  docs: https://docs.altur.io/en/api-reference/webhooks/overview\n"
source_yaml_url: https://artifacts.apis.io/altur/authentication/altur-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Voice AI
- AI Agents
- Debt Collection
- Payments
- Sales
- Conversational AI
- WhatsApp
---
