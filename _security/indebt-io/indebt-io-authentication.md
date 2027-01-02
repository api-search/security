---
anonymous_access: false
api_key_in: []
api_specs:
- filename: indebt-io-account-api-openapi.yml
  format: yaml
  label: Indebtio Account API
  slug: indebt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-account-api-openapi.yml
- filename: indebt-io-briefing-api-openapi.yml
  format: yaml
  label: Indebtio Briefing API
  slug: indebt-io-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-briefing-api-openapi.yml
- filename: indebt-io-debts-api-openapi.yml
  format: yaml
  label: Indebtio Debts API
  slug: indebt-io-debts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-debts-api-openapi.yml
- filename: indebt-io-export-api-openapi.yml
  format: yaml
  label: Indebtio Export API
  slug: indebt-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-export-api-openapi.yml
- filename: indebt-io-nudges-api-openapi.yml
  format: yaml
  label: Indebtio Nudges API
  slug: indebt-io-nudges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-nudges-api-openapi.yml
- filename: indebt-io-payments-api-openapi.yml
  format: yaml
  label: Indebtio Payments API
  slug: indebt-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-payments-api-openapi.yml
- filename: indebt-io-reminders-api-openapi.yml
  format: yaml
  label: Indebtio Reminders API
  slug: indebt-io-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-reminders-api-openapi.yml
- filename: indebt-io-webhooks-api-openapi.yml
  format: yaml
  label: Indebtio Webhooks API
  slug: indebt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Indebtio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Indebtio secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Indebtio
provider_slug: indebt-io
scheme_count: 2
schemes:
- description: Make an API key on your account page. Choose whether it may only read, or also make changes. You see the key once.
  header: 'Authorization: Bearer $INDEBTIO_API_KEY'
  key_page: https://indebt.io/account
  name: apiKey
  scheme: bearer
  sources:
  - openapi/indebt-io-openapi.yml
  type: http
- authorization_endpoint: https://indebt.io/authorize
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://indebt.io/oauth/register
  scopes:
  - read
  - write
  - offline_access
  sources:
  - https://indebt.io/.well-known/oauth-authorization-server
  - https://indebt.io/.well-known/oauth-protected-resource/mcp
  surface: https://indebt.io/mcp
  token_endpoint: https://indebt.io/oauth/token
  type: oauth2
slug: indebt-io-authentication
source_filename: indebt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://indebtio.com/docs/ + openapi/indebt-io-openapi.yml + https://indebt.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/indebt-io-openapi.yml\n  description: Make an API key on your account page. Choose whether it may only read, or also make changes. You see the key once.\n  header: 'Authorization: Bearer $INDEBTIO_API_KEY'\n  key_page: https://indebt.io/account\n- name: mcpOAuth\n  type: oauth2\n  surface: https://indebt.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://indebt.io/authorize\n  token_endpoint: https://indebt.io/oauth/token\n  registration_endpoint: https://indebt.io/oauth/register\n  scopes:\n  - read\n  - write\n  - offline_access\n  client_id_metadata_document_supported: true\n  sources:\n  - https://indebt.io/.well-known/oauth-authorization-server\n\
  \  - https://indebt.io/.well-known/oauth-protected-resource/mcp\ndocs: https://indebtio.com/docs/\n"
source_yaml_url: https://artifacts.apis.io/indebt-io/authentication/indebt-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Personal Finance
- IOU
- Debt Tracking
- Reminders
- MCP
- Open Source
- Webhook
---
