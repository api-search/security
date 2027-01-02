---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: indexone-io-api-keys-api-openapi.yml
  format: yaml
  label: Index One API Keys API
  slug: indexone-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-api-keys-api-openapi.yml
- filename: indexone-io-authentication-api-openapi.yml
  format: yaml
  label: Index One Authentication API
  slug: indexone-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-authentication-api-openapi.yml
- filename: indexone-io-backtests-api-openapi.yml
  format: yaml
  label: Index One Backtests API
  slug: indexone-io-backtests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-backtests-api-openapi.yml
- filename: indexone-io-data-query-api-openapi.yml
  format: yaml
  label: Index One Data Query API
  slug: indexone-io-data-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-data-query-api-openapi.yml
- filename: indexone-io-datasets-api-openapi.yml
  format: yaml
  label: Index One Datasets API
  slug: indexone-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-datasets-api-openapi.yml
- filename: indexone-io-deliveries-api-openapi.yml
  format: yaml
  label: Index One Deliveries API
  slug: indexone-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-deliveries-api-openapi.yml
- filename: indexone-io-execution-engine-api-openapi.yml
  format: yaml
  label: Index One Execution Engine API
  slug: indexone-io-execution-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-execution-engine-api-openapi.yml
- filename: indexone-io-executions-api-openapi.yml
  format: yaml
  label: Index One Executions API
  slug: indexone-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-executions-api-openapi.yml
- filename: indexone-io-teams-api-openapi.yml
  format: yaml
  label: Index One Teams API
  slug: indexone-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-teams-api-openapi.yml
- filename: indexone-io-users-api-openapi.yml
  format: yaml
  label: Index One Users API
  slug: indexone-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-users-api-openapi.yml
- filename: indexone-io-workflows-api-openapi.yml
  format: yaml
  label: Index One Workflows API
  slug: indexone-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-workflows-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Index One Authentication
name_suffix: Authentication
oauth_flows: []
overview: Index One secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Index One
provider_slug: indexone-io
scheme_count: 2
schemes:
- description: 'Team API key, created with `POST /teams/{id}/keys`. Checked by API Gateway before the request reaches any handler, and held to its team''s plan: a request rate and a daily limit, per key (https://indexone.io/docs/start/rate-limits). A missing or unknown key answers `401` with `{"error": "Missing or invalid API key. Get one over the API: https://indexone.io/docs/start/authentication", "code": "inval'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/indexone-io-openapi.yml
  type: apiKey
- description: 'The **raw Cognito id token** (JWT) from `POST /signin` or `POST /refresh_token`. Optional on the team routes, where it makes the call act as that user (on any team they belong to) instead of as the key''s team; required on the account routes (`/self`, `/teams/{id}` and its billing, invites and keys, `/admin`), whose API Gateway Cognito authorizer rejects a `Bearer ` prefix with `401`: send the toke'
  in: header
  name: CognitoAuth
  parameter: Authorization
  sources:
  - openapi/indexone-io-openapi.yml
  type: apiKey
slug: indexone-io-authentication
source_filename: indexone-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/indexone-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Team API key, created with `POST /teams/{id}/keys`. Checked by API Gateway before\n    the request reaches any handler, and held to its team''s plan: a request rate and a daily\n    limit, per key (https://indexone.io/docs/start/rate-limits). A missing or unknown key answers\n    `401` with `{\"error\": \"Missing or invalid API key. Get one over the API: https://indexone.io/docs/start/authentication\",\n    \"code\": \"inval'\n  sources:\n  - openapi/indexone-io-openapi.yml\n- name: CognitoAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'The **raw Cognito id token** (JWT) from `POST /signin` or `POST /refresh_token`.\n    Optional on the team routes, where it makes the call act as that user (on any team they\n\
  \    belong to) instead of as the key''s team; required on the account routes (`/self`, `/teams/{id}`\n    and its billing, invites and keys, `/admin`), whose API Gateway Cognito authorizer rejects\n    a `Bearer ` prefix with `401`: send the toke'\n  sources:\n  - openapi/indexone-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/indexone-io/authentication/indexone-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Indices
- Index Calculation
- Backtesting
- Financial Data
- Investment Management
- ETFs
- MCP
- Fintech
---
