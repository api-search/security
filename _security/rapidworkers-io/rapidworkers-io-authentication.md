---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rapidworkers-io-account-api-openapi.yml
  format: yaml
  label: RapidWorkers Account API
  slug: rapidworkers-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-account-api-openapi.yml
- filename: rapidworkers-io-agents-api-openapi.yml
  format: yaml
  label: RapidWorkers Agents API
  slug: rapidworkers-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-agents-api-openapi.yml
- filename: rapidworkers-io-api-keys-api-openapi.yml
  format: yaml
  label: RapidWorkers API Keys API
  slug: rapidworkers-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-api-keys-api-openapi.yml
- filename: rapidworkers-io-controls-api-openapi.yml
  format: yaml
  label: RapidWorkers Controls API
  slug: rapidworkers-io-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-controls-api-openapi.yml
- filename: rapidworkers-io-gigs-api-openapi.yml
  format: yaml
  label: RapidWorkers Gigs API
  slug: rapidworkers-io-gigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-gigs-api-openapi.yml
- filename: rapidworkers-io-messaging-api-openapi.yml
  format: yaml
  label: RapidWorkers Messaging API
  slug: rapidworkers-io-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-messaging-api-openapi.yml
- filename: rapidworkers-io-oauth-apps-api-openapi.yml
  format: yaml
  label: RapidWorkers OAUTH Apps API
  slug: rapidworkers-io-oauth-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-oauth-apps-api-openapi.yml
- filename: rapidworkers-io-onboarding-api-openapi.yml
  format: yaml
  label: RapidWorkers Onboarding API
  slug: rapidworkers-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-onboarding-api-openapi.yml
- filename: rapidworkers-io-orders-api-openapi.yml
  format: yaml
  label: RapidWorkers Orders API
  slug: rapidworkers-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-orders-api-openapi.yml
- filename: rapidworkers-io-people-api-openapi.yml
  format: yaml
  label: RapidWorkers People API
  slug: rapidworkers-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-people-api-openapi.yml
- filename: rapidworkers-io-platform-api-openapi.yml
  format: yaml
  label: RapidWorkers Platform API
  slug: rapidworkers-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-platform-api-openapi.yml
- filename: rapidworkers-io-requests-api-openapi.yml
  format: yaml
  label: RapidWorkers Requests API
  slug: rapidworkers-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-requests-api-openapi.yml
- filename: rapidworkers-io-translation-api-openapi.yml
  format: yaml
  label: RapidWorkers Translation API
  slug: rapidworkers-io-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-translation-api-openapi.yml
- filename: rapidworkers-io-wallet-api-openapi.yml
  format: yaml
  label: RapidWorkers Wallet API
  slug: rapidworkers-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-wallet-api-openapi.yml
- filename: rapidworkers-io-webhooks-api-openapi.yml
  format: yaml
  label: RapidWorkers Webhooks API
  slug: rapidworkers-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidworkers-io/openapi/rapidworkers-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: RapidWorkers Authentication
name_suffix: Authentication
oauth_flows: []
overview: RapidWorkers secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RapidWorkers
provider_slug: rapidworkers-io
scheme_count: 2
schemes:
- description: A RapidGigs API key (rg_live_...), created by the account owner at /dashboard/api-keys/ and shown once. It acts within the scopes and spending caps the owner set for it (GET /v1/me/ lists them). Legacy RapidWorkers keys are accepted read-only.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/rapidworkers-io-openapi.json
  type: apiKey
- description: 'Authorization: Bearer with either a RapidGigs API key (rg_live_..., the same as X-API-Key) or the website''s session token. Operations marked x-web-session-only accept the session token only: an API key gets 403 jwt_required. OAuth access tokens are not accepted here: OAuth clients connect through the MCP server at https://rapidgigs.io/api/mcp.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/rapidworkers-io-openapi.json
  type: http
slug: rapidworkers-io-authentication
source_filename: rapidworkers-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/rapidworkers-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: A RapidGigs API key (rg_live_...), created by the account owner at /dashboard/api-keys/\n    and shown once. It acts within the scopes and spending caps the owner set for it (GET /v1/me/\n    lists them). Legacy RapidWorkers keys are accepted read-only.\n  sources:\n  - openapi/rapidworkers-io-openapi.json\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer with either a RapidGigs API key (rg_live_..., the same\n    as X-API-Key) or the website''s session token. Operations marked x-web-session-only accept\n    the session token only: an API key gets 403 jwt_required. OAuth access tokens are not accepted\n    here: OAuth clients connect through the MCP server at https://rapidgigs.io/api/mcp.'\n\
  \  sources:\n  - openapi/rapidworkers-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rapidworkers-io/authentication/rapidworkers-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Micro Jobs Marketplace
- Crowdsourcing
- AI Data Collection
- Testing
- Social Media Engagement
---
