---
anonymous_access: true
api_key_in: []
api_specs:
- filename: fastgen-openapi-generated.yml
  format: yaml
  label: Fastgen User Management API
  slug: fastgen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgen/openapi/_ae-authored/fastgen-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Fastgen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fastgen declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Fastgen
provider_slug: fastgen
scheme_count: 4
schemes:
- description: The Public option allows open access to the API endpoint, making it accessible to anyone on the internet.
  name: public
  source: https://docs.fastgen.com/api-routes/authentication.md
  type: none
- description: 'Requests must include one of your API tokens in the `Authorization` header, formatted as `Authorization: Bearer `.'
  expiry: optional, set per token at creation ("Define the duration for the token based on your security needs")
  header: Authorization
  in: header
  issued_at: Settings -> Project -> API Tokens (https://app.fastgen.com/settings/api/)
  name: api-token
  scheme: bearer
  source: https://docs.fastgen.com/api-routes/api-tokens.md
  type: http
- description: '"Access for Authenticated Users" - only users with an active session from the project domain (''Default User'' group is the only available option). Sessions use an access token (refreshed every hour of inactivity) and a refresh token (default 100 days), carried by cookies, or by header/body when the st-auth-mode / fg-auth-mode header is set. Renewal endpoint: POST /auth/session/refresh.'
  modes:
  - cookie
  - header
  - body
  name: user-session
  source: https://docs.fastgen.com/user-management/api/session-refresh.md
  type: session
- description: Integration Tokens are essential for granting third-party tools and systems broad access to your Fastgen project resources.
  issued_at: Settings -> Project -> Integration Tokens (https://app.fastgen.com/settings/integrationToken/)
  name: integration-token
  source: https://docs.fastgen.com/external-tools/integration-tokens.md
  type: apiKey
slug: fastgen-authentication
source_filename: fastgen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Fastgen authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://docs.fastgen.com/api-routes/authentication.md\ndocs: https://docs.fastgen.com/api-routes/authentication\nsummary: >-\n  Each Fastgen API route is configured with one of three access modes: Public, API Token protection, or\n  User Authentication (logged-in users of the project's User Management Hub). Integration Tokens are a\n  separate, broader credential for third-party tools.\nschemes:\n- name: public\n  type: none\n  description: \"The Public option allows open access to the API endpoint, making it accessible to anyone on the internet.\"\n  source: https://docs.fastgen.com/api-routes/authentication.md\n- name: api-token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: \"Requests must include one of your API tokens in the `Authorization` header, formatted as `Authorization: Bearer `.\"\n  issued_at: Settings -> Project -> API Tokens (https://app.fastgen.com/settings/api/)\n\
  \  expiry: optional, set per token at creation (\"Define the duration for the token based on your security needs\")\n  source: https://docs.fastgen.com/api-routes/api-tokens.md\n- name: user-session\n  type: session\n  description: >-\n    \"Access for Authenticated Users\" - only users with an active session from the project domain\n    ('Default User' group is the only available option). Sessions use an access token (refreshed every\n    hour of inactivity) and a refresh token (default 100 days), carried by cookies, or by header/body when\n    the st-auth-mode / fg-auth-mode header is set. Renewal endpoint: POST /auth/session/refresh.\n  modes: [cookie, header, body]\n  source: https://docs.fastgen.com/user-management/api/session-refresh.md\n- name: integration-token\n  type: apiKey\n  description: \"Integration Tokens are essential for granting third-party tools and systems broad access to your Fastgen project resources.\"\n  issued_at: Settings -> Project -> Integration Tokens (https://app.fastgen.com/settings/integrationToken/)\n\
  \  source: https://docs.fastgen.com/external-tools/integration-tokens.md\noauth2: false\nnote: No OAuth 2.0 authorization server or scopes are documented; no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/fastgen/authentication/fastgen-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Low-Code
- API Builder
- Workflow Automation
- Backend as a Service
- PostgreSQL
- Developer Tools
---
