---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: workonit-ai-approvals-api-openapi.yml
  format: yaml
  label: workonit Approvals API
  slug: workonit-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-approvals-api-openapi.yml
- filename: workonit-ai-companies-api-openapi.yml
  format: yaml
  label: workonit Companies API
  slug: workonit-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-companies-api-openapi.yml
- filename: workonit-ai-connection-api-openapi.yml
  format: yaml
  label: workonit Connection API
  slug: workonit-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-connection-api-openapi.yml
- filename: workonit-ai-customers-api-openapi.yml
  format: yaml
  label: workonit Customers API
  slug: workonit-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-customers-api-openapi.yml
- filename: workonit-ai-issues-api-openapi.yml
  format: yaml
  label: workonit Issues API
  slug: workonit-ai-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-issues-api-openapi.yml
- filename: workonit-ai-links-api-openapi.yml
  format: yaml
  label: workonit Links API
  slug: workonit-ai-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-links-api-openapi.yml
- filename: workonit-ai-payments-api-openapi.yml
  format: yaml
  label: workonit Payments API
  slug: workonit-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-payments-api-openapi.yml
- filename: workonit-ai-presenter-api-openapi.yml
  format: yaml
  label: workonit Presenter API
  slug: workonit-ai-presenter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-presenter-api-openapi.yml
- filename: workonit-ai-recruiting-api-openapi.yml
  format: yaml
  label: workonit Recruiting API
  slug: workonit-ai-recruiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-recruiting-api-openapi.yml
- filename: workonit-ai-requests-api-openapi.yml
  format: yaml
  label: workonit Requests API
  slug: workonit-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-requests-api-openapi.yml
- filename: workonit-ai-social-api-openapi.yml
  format: yaml
  label: workonit Social API
  slug: workonit-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-social-api-openapi.yml
- filename: workonit-ai-state-api-openapi.yml
  format: yaml
  label: workonit State API
  slug: workonit-ai-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-state-api-openapi.yml
- filename: workonit-ai-subscriptions-api-openapi.yml
  format: yaml
  label: workonit Subscriptions API
  slug: workonit-ai-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-subscriptions-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: workonit Authentication
name_suffix: Authentication
oauth_flows: []
overview: workonit secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: workonit
provider_slug: workonit-ai
scheme_count: 2
schemes:
- description: המפתח של החשבון, ועם כל בקשה גם X-Woi-Timestamp, ‏X-Woi-Request-Id ו-X-Woi-Signature. לכל פעולה תחום (payments, ‏issues, ‏customers, ‏approvals, ‏recruiting, ‏state, ‏presenter, social.write, links), ומפתח בלי התחום מקבל 403 SCOPE_DENIED. התחומים של המפתח ב-GET /v1/connection.
  in: header
  key_format: ^woik_[0-9a-f]{24}$
  name: woiKey
  parameter: X-Woi-Key
  request_signing:
    algorithm: HMAC-SHA256, hex, prefixed v1=
    clock_skew_seconds: 300
    headers:
    - X-Woi-Timestamp
    - X-Woi-Request-Id
    - X-Woi-Signature
  sources:
  - openapi/workonit-ai-openapi.yml
  type: apiKey
- applies_to: https://www.workonit.ai/mcp/account
  authorization_server: https://pkhrquzwvcbvtfjjbfoy.supabase.co/auth/v1
  dynamic_client_registration: true
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  name: mcp-account-oauth
  scopes:
  - openid
  - email
  - profile
  sources:
  - https://www.workonit.ai/.well-known/oauth-protected-resource
  - https://www.workonit.ai/.well-known/oauth-authorization-server
  type: oauth2
slug: workonit-ai-authentication
source_filename: workonit-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/workonit-ai-openapi.yml\n- https://www.workonit.ai/developers\n- https://www.workonit.ai/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: woiKey\n  type: apiKey\n  in: header\n  parameter: X-Woi-Key\n  description: המפתח של החשבון, ועם כל בקשה גם X-Woi-Timestamp, ‏X-Woi-Request-Id ו-X-Woi-Signature. לכל פעולה תחום (payments, ‏issues, ‏customers, ‏approvals, ‏recruiting, ‏state, ‏presenter, social.write, links), ומפתח בלי התחום מקבל 403 SCOPE_DENIED. התחומים של המפתח ב-GET /v1/connection.\n  sources:\n  - openapi/workonit-ai-openapi.yml\n  key_format: ^woik_[0-9a-f]{24}$\n  request_signing:\n    headers:\n    - X-Woi-Timestamp\n    - X-Woi-Request-Id\n    - X-Woi-Signature\n    algorithm: HMAC-SHA256, hex, prefixed v1=\n    clock_skew_seconds: 300\n- name: mcp-account-oauth\n  type: oauth2\n  applies_to: https://www.workonit.ai/mcp/account\n\
  \  authorization_server: https://pkhrquzwvcbvtfjjbfoy.supabase.co/auth/v1\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  dynamic_client_registration: true\n  scopes:\n  - openid\n  - email\n  - profile\n  sources:\n  - https://www.workonit.ai/.well-known/oauth-protected-resource\n  - https://www.workonit.ai/.well-known/oauth-authorization-server\ndocs: https://www.workonit.ai/developers\n"
source_yaml_url: https://artifacts.apis.io/workonit-ai/authentication/workonit-ai-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- AI Agents
- AI Workers
- Business Operations
- Human Resources
- Payroll
- CRM
- Payments
- MCP
- Israel
---
