---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: matchaudit-io-admin-api-openapi.yml
  format: yaml
  label: MatchAudit Admin API
  slug: matchaudit-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-admin-api-openapi.yml
- filename: matchaudit-io-analytics-api-openapi.yml
  format: yaml
  label: MatchAudit Analytics API
  slug: matchaudit-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-analytics-api-openapi.yml
- filename: matchaudit-io-audit-api-openapi.yml
  format: yaml
  label: MatchAudit Audit API
  slug: matchaudit-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-audit-api-openapi.yml
- filename: matchaudit-io-cases-api-openapi.yml
  format: yaml
  label: MatchAudit Cases API
  slug: matchaudit-io-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-cases-api-openapi.yml
- filename: matchaudit-io-core-api-openapi.yml
  format: yaml
  label: MatchAudit Core API
  slug: matchaudit-io-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-core-api-openapi.yml
- filename: matchaudit-io-cross-border-risk-api-openapi.yml
  format: yaml
  label: MatchAudit Cross-Border Risk API
  slug: matchaudit-io-cross-border-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-cross-border-risk-api-openapi.yml
- filename: matchaudit-io-directory-api-openapi.yml
  format: yaml
  label: MatchAudit Directory API
  slug: matchaudit-io-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-directory-api-openapi.yml
- filename: matchaudit-io-export-api-openapi.yml
  format: yaml
  label: MatchAudit Export API
  slug: matchaudit-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-export-api-openapi.yml
- filename: matchaudit-io-integrations-api-openapi.yml
  format: yaml
  label: MatchAudit Integrations API
  slug: matchaudit-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-integrations-api-openapi.yml
- filename: matchaudit-io-ownership-api-openapi.yml
  format: yaml
  label: MatchAudit Ownership API
  slug: matchaudit-io-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-ownership-api-openapi.yml
- filename: matchaudit-io-rescreen-api-openapi.yml
  format: yaml
  label: MatchAudit Rescreen API
  slug: matchaudit-io-rescreen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-rescreen-api-openapi.yml
- filename: matchaudit-io-sanctions-api-api-openapi.yml
  format: yaml
  label: MatchAudit Sanctions API
  slug: matchaudit-io-sanctions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-sanctions-api-api-openapi.yml
- filename: matchaudit-io-screening-api-openapi.yml
  format: yaml
  label: MatchAudit Screening API
  slug: matchaudit-io-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-screening-api-openapi.yml
- filename: matchaudit-io-teams-api-openapi.yml
  format: yaml
  label: MatchAudit Teams API
  slug: matchaudit-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-teams-api-openapi.yml
- filename: matchaudit-io-usage-billing-api-openapi.yml
  format: yaml
  label: MatchAudit Usage & Billing API
  slug: matchaudit-io-usage-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-usage-billing-api-openapi.yml
- filename: matchaudit-io-webhooks-api-openapi.yml
  format: yaml
  label: MatchAudit Webhooks API
  slug: matchaudit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: MatchAudit Authentication
name_suffix: Authentication
oauth_flows: []
overview: MatchAudit secures its APIs with apiKey and http across 7 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MatchAudit
provider_slug: matchaudit-io
scheme_count: 7
schemes:
- description: Separately issued standalone Sanctions API key; organization workspace keys are not interchangeable.
  in: header
  name: sanctionsApiKey
  parameter: x-api-key
  sources:
  - openapi/matchaudit-io-sanctions-api-openapi.yml
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: apiKey
- bearerFormat: Sanctions API key
  description: Alternative header for the same separately issued Sanctions API key.
  name: sanctionsBearerAuth
  scheme: bearer
  sources:
  - openapi/matchaudit-io-sanctions-api-openapi.yml
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: http
- in: query
  name: apiKeyQuery
  parameter: api_key
  sources:
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: apiKey
- in: header
  name: apiAuthSecret
  parameter: Authorization
  sources:
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: apiKey
- in: header
  name: webhookSignature
  parameter: x-matchaudit-signature
  sources:
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: apiKey
- in: header
  name: internalKey
  parameter: x-internal-key
  sources:
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: apiKey
- in: header
  name: cronToken
  parameter: x-cron-key
  sources:
  - openapi/matchaudit-io-workspace-api-openapi.yml
  type: apiKey
slug: matchaudit-io-authentication
source_filename: matchaudit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://matchaudit.io/docs/authentication\n- https://matchaudit.io/sanctions/api/docs\n- openapi/matchaudit-io-workspace-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: sanctionsApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Separately issued standalone Sanctions API key; organization workspace keys are not interchangeable.\n  sources:\n  - openapi/matchaudit-io-sanctions-api-openapi.yml\n  - openapi/matchaudit-io-workspace-api-openapi.yml\n- name: sanctionsBearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Sanctions API key\n  description: Alternative header for the same separately issued Sanctions API key.\n  sources:\n  - openapi/matchaudit-io-sanctions-api-openapi.yml\n  - openapi/matchaudit-io-workspace-api-openapi.yml\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  sources:\n  - openapi/matchaudit-io-workspace-api-openapi.yml\n\
  - name: apiAuthSecret\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/matchaudit-io-workspace-api-openapi.yml\n- name: webhookSignature\n  type: apiKey\n  in: header\n  parameter: x-matchaudit-signature\n  sources:\n  - openapi/matchaudit-io-workspace-api-openapi.yml\n- name: internalKey\n  type: apiKey\n  in: header\n  parameter: x-internal-key\n  sources:\n  - openapi/matchaudit-io-workspace-api-openapi.yml\n- name: cronToken\n  type: apiKey\n  in: header\n  parameter: x-cron-key\n  sources:\n  - openapi/matchaudit-io-workspace-api-openapi.yml\ndocs: https://matchaudit.io/docs/authentication\nkey_format:\n  sanctions_api: Keys start with ma_live_ followed by 64 hexadecimal characters.\n  rotation: Generate, rotate or revoke your key in the workspace. The full secret is shown once.\nnotes:\n- Sanctions API keys are separately issued; organization workspace keys are not interchangeable.\n- Query-string credentials are not accepted by the Sanctions API,\
  \ /api/v1/screen or the usage-summary route.\n- The ChatGPT MCP connector uses OAuth sign-in (https://matchaudit.io/api/mcp/chatgpt).\n"
source_yaml_url: https://artifacts.apis.io/matchaudit-io/authentication/matchaudit-io-authentication.yml
summary_line: apiKey/http · 7 schemes
tags:
- Company
- Sanctions Screening
- Compliance
- KYC
- Restricted Party Screening
- Fintech
- MCP
- RegTech
---
