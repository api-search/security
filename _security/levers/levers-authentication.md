---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: levers-ai-features-api-openapi.yml
  format: yaml
  label: Levers AI Features API
  slug: levers-ai-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-ai-features-api-openapi.yml
- filename: levers-call-data-api-openapi.yml
  format: yaml
  label: Levers Call Data API
  slug: levers-call-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-call-data-api-openapi.yml
- filename: levers-contact-api-openapi.yml
  format: yaml
  label: Levers Contact API
  slug: levers-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-contact-api-openapi.yml
- filename: levers-invoice-api-openapi.yml
  format: yaml
  label: Levers Invoice API
  slug: levers-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-invoice-api-openapi.yml
- filename: levers-nhc-api-openapi.yml
  format: yaml
  label: Levers Nhc API
  slug: levers-nhc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-nhc-api-openapi.yml
- filename: levers-phone-calls-api-openapi.yml
  format: yaml
  label: Levers Phone Calls API
  slug: levers-phone-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-phone-calls-api-openapi.yml
- filename: levers-public-api-openapi.yml
  format: yaml
  label: Levers Public API
  slug: levers-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-public-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Levers Authentication
name_suffix: Authentication
oauth_flows: []
overview: Levers secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Levers
provider_slug: levers
scheme_count: 2
schemes:
- bearerFormat: JWT
  credentials: client_id and client_secret created in the Levers app under Settings > API keys ("Add API key")
  description: 'Enter JWT token obtained from authentication endpoint. Format: Bearer <your_token>'
  name: JWTAuth
  note: This is a proprietary client-credential exchange documented in prose, not an OAuth 2.0 token endpoint; the token endpoint is not part of the OpenAPI contract.
  oauth2: false
  rotation_note: Issuing a new token will invalidate all existing tokens for the same client.
  scheme: bearer
  sources:
  - openapi/levers-openapi.yml
  - https://docs.uselevers.com/quickstart
  token_endpoint: https://api.dev.uselevers.com/auth/v1/api-key/auth
  token_lifetime:
    dev: Tokens are valid for 24 hours
    production: Tokens are valid for 5 minutes
  token_request: 'POST JSON {"clientId": ..., "clientSecret": ...}; response {"access_token": ...}'
  type: http
- description: Declared in the served OpenAPI; not described in the public docs.
  in: header
  name: APIKeyHeader
  parameter: x-inbound-service-key
  sources:
  - openapi/levers-openapi.yml
  type: apiKey
slug: levers-authentication
source_filename: levers-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.uselevers.com/api-reference/introduction\ndocs: https://docs.uselevers.com/api-reference/introduction\ndocs_additional:\n- https://docs.uselevers.com/quickstart\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: JWTAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Enter JWT token obtained from authentication endpoint. Format: Bearer <your_token>'\n  token_endpoint: https://api.dev.uselevers.com/auth/v1/api-key/auth\n  token_request: 'POST JSON {\"clientId\": ..., \"clientSecret\": ...}; response {\"access_token\": ...}'\n  credentials: client_id and client_secret created in the Levers app under Settings > API keys (\"Add API key\")\n  token_lifetime:\n    dev: Tokens are valid for 24 hours\n    production: Tokens are valid for 5 minutes\n  rotation_note: Issuing a new token will invalidate all existing tokens for the same client.\n  oauth2: false\n \
  \ note: This is a proprietary client-credential exchange documented in prose, not an OAuth 2.0 token endpoint; the token endpoint is not part of the OpenAPI contract.\n  sources:\n  - openapi/levers-openapi.yml\n  - https://docs.uselevers.com/quickstart\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-inbound-service-key\n  description: Declared in the served OpenAPI; not described in the public docs.\n  sources:\n  - openapi/levers-openapi.yml\npermissions:\n- name: call_data:read\n  evidence: 'openapi/levers-openapi.yml 403 on /calls: \"Valid token, but its user lacks `call_data:read` or belongs to no tenant.\"'\nwebhook_auth:\n  scheme: Svix signatures (svix-id, svix-timestamp, svix-signature headers) with a per-endpoint signing secret\n  docs: https://docs.uselevers.com/webhooks/verification\n"
source_yaml_url: https://artifacts.apis.io/levers/authentication/levers-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Accounts Receivable
- Collection
- B2B Payments
- Fintech
- Bank Reconciliation
- Webhook
- Artificial Intelligence
---
