---
anonymous_access: false
api_key_in: []
api_specs:
- filename: patchwell-io-account-api-openapi.yml
  format: yaml
  label: Patchwell Account API
  slug: patchwell-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-account-api-openapi.yml
- filename: patchwell-io-batches-api-openapi.yml
  format: yaml
  label: Patchwell Batches API
  slug: patchwell-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-batches-api-openapi.yml
- filename: patchwell-io-clean-data-api-openapi.yml
  format: yaml
  label: Patchwell Clean Data API
  slug: patchwell-io-clean-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clean-data-api-openapi.yml
- filename: patchwell-io-clip-api-openapi.yml
  format: yaml
  label: Patchwell Clip API
  slug: patchwell-io-clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clip-api-openapi.yml
- filename: patchwell-io-credits-api-openapi.yml
  format: yaml
  label: Patchwell Credits API
  slug: patchwell-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-credits-api-openapi.yml
- filename: patchwell-io-export-api-openapi.yml
  format: yaml
  label: Patchwell Export API
  slug: patchwell-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-export-api-openapi.yml
- filename: patchwell-io-jobs-api-openapi.yml
  format: yaml
  label: Patchwell Jobs API
  slug: patchwell-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-jobs-api-openapi.yml
- filename: patchwell-io-me-api-openapi.yml
  format: yaml
  label: Patchwell Me API
  slug: patchwell-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-me-api-openapi.yml
- filename: patchwell-io-presets-api-openapi.yml
  format: yaml
  label: Patchwell Presets API
  slug: patchwell-io-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-presets-api-openapi.yml
- filename: patchwell-io-quotes-api-openapi.yml
  format: yaml
  label: Patchwell Quotes API
  slug: patchwell-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-quotes-api-openapi.yml
- filename: patchwell-io-rename-api-openapi.yml
  format: yaml
  label: Patchwell Rename API
  slug: patchwell-io-rename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-rename-api-openapi.yml
- filename: patchwell-io-research-api-openapi.yml
  format: yaml
  label: Patchwell Research API
  slug: patchwell-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-research-api-openapi.yml
- filename: patchwell-io-run-api-openapi.yml
  format: yaml
  label: Patchwell Run API
  slug: patchwell-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-run-api-openapi.yml
- filename: patchwell-io-status-api-openapi.yml
  format: yaml
  label: Patchwell Status API
  slug: patchwell-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-status-api-openapi.yml
- filename: patchwell-io-tools-api-openapi.yml
  format: yaml
  label: Patchwell Tools API
  slug: patchwell-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-tools-api-openapi.yml
- filename: patchwell-io-transcribe-api-openapi.yml
  format: yaml
  label: Patchwell Transcribe API
  slug: patchwell-io-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-transcribe-api-openapi.yml
- filename: patchwell-io-webhooks-api-openapi.yml
  format: yaml
  label: Patchwell Webhooks API
  slug: patchwell-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
- x402
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Patchwell Authentication
name_suffix: Authentication
oauth_flows: []
overview: Patchwell secures its APIs with http, oauth2, and x402 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Patchwell
provider_slug: patchwell-io
scheme_count: 3
schemes:
- description: 'Your key: Authorization: Bearer pw_live_... A free one with $1 of credit is one POST to /v1/credits/trial.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/patchwell-io-openapi.yml
  - https://patchwell.io/quickstart
  type: http
- description: OAuth sign-in for chat-app connectors at https://patchwell.io/connect/; dynamic registration at https://patchwell.io/oauth/register; the sign-in page takes or issues an API key.
  flows:
    authorizationCode:
      authorizationUrl: https://patchwell.io/oauth/authorize
      pkce: S256
      scopes:
      - tools
      - catalog
      tokenUrl: https://patchwell.io/oauth/token
  name: mcp-connector-oauth
  sources:
  - https://patchwell.io/.well-known/oauth-authorization-server
  - https://patchwell.io/.well-known/oauth-protected-resource
  type: oauth2
- description: 'No key: send the call without a key; the 402 answer carries terms in PAYMENT-REQUIRED (v2) and the body (v1); resend with PAYMENT-SIGNATURE or X-PAYMENT. USDC on Base, for transcribe, research, clean_data.'
  name: x402
  sources:
  - https://patchwell.io/quickstart
  type: x402
slug: patchwell-io-authentication
source_filename: patchwell-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://patchwell.io/quickstart\ndocs: https://patchwell.io/quickstart\nsummary:\n  types:\n  - http\n  - oauth2\n  - x402\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your key: Authorization: Bearer pw_live_... A free one with $1 of credit is one POST to /v1/credits/trial.'\n  sources:\n  - openapi/patchwell-io-openapi.yml\n  - https://patchwell.io/quickstart\n- name: mcp-connector-oauth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://patchwell.io/oauth/authorize\n      tokenUrl: https://patchwell.io/oauth/token\n      pkce: S256\n      scopes:\n      - tools\n      - catalog\n  description: OAuth sign-in for chat-app connectors at https://patchwell.io/connect/; dynamic registration at https://patchwell.io/oauth/register; the sign-in page takes or issues an API key.\n  sources:\n  - https://patchwell.io/.well-known/oauth-authorization-server\n  - https://patchwell.io/.well-known/oauth-protected-resource\n\
  - name: x402\n  type: x402\n  description: 'No key: send the call without a key; the 402 answer carries terms in PAYMENT-REQUIRED (v2) and the body (v1); resend with PAYMENT-SIGNATURE or X-PAYMENT. USDC on Base, for transcribe, research, clean_data.'\n  sources:\n  - https://patchwell.io/quickstart\n"
source_yaml_url: https://artifacts.apis.io/patchwell-io/authentication/patchwell-io-authentication.yml
summary_line: http/oauth2/x402 · 3 schemes
tags:
- Company
- Transcription
- Speech-to-Text
- Research
- Data Cleaning
- MCP
- AI Agents
- x402
- Pay-per-call
---
