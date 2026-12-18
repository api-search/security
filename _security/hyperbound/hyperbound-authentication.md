---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperbound-activity-api-openapi.yml
  format: yaml
  label: Hyperbound Activity API
  slug: hyperbound-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-activity-api-openapi.yml
- filename: hyperbound-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Calls API
  slug: hyperbound-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-calls-api-openapi.yml
- filename: hyperbound-deals-api-openapi.yml
  format: yaml
  label: Hyperbound Deals API
  slug: hyperbound-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-deals-api-openapi.yml
- filename: hyperbound-learning-modules-api-openapi.yml
  format: yaml
  label: Hyperbound Learning Modules API
  slug: hyperbound-learning-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-learning-modules-api-openapi.yml
- filename: hyperbound-lms-api-openapi.yml
  format: yaml
  label: Hyperbound LMS API
  slug: hyperbound-lms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-lms-api-openapi.yml
- filename: hyperbound-organization-api-openapi.yml
  format: yaml
  label: Hyperbound Organization API
  slug: hyperbound-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-organization-api-openapi.yml
- filename: hyperbound-real-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Real Calls API
  slug: hyperbound-real-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-real-calls-api-openapi.yml
- filename: hyperbound-simulated-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Simulated calls API
  slug: hyperbound-simulated-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-simulated-calls-api-openapi.yml
- filename: hyperbound-users-api-openapi.yml
  format: yaml
  label: Hyperbound Users API
  slug: hyperbound-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-users-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hyperbound Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Hyperbound secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Hyperbound
provider_slug: hyperbound
scheme_count: 2
schemes:
- bearerFormat: API key
  description: An organization API key.
  name: bearer
  scheme: bearer
  sources:
  - openapi/hyperbound-external-legacy-openapi.yml
  - openapi/hyperbound-openapi.yml
  type: http
- description: OAuth 2.0 authorization code flow with PKCE (S256), for apps the Hyperbound team sets up on request. A workspace Admin approves the connection; see the [OAuth guide](/legacy/oauth).
  flows:
  - authorizationUrl: https://api.hyperbound.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://api.hyperbound.ai/oauth/token
  name: oauth2
  sources:
  - openapi/hyperbound-external-legacy-openapi.yml
  type: oauth2
slug: hyperbound-authentication
source_filename: hyperbound-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource:\n- https://developers.hyperbound.ai/authentication/\n- https://developers.hyperbound.ai/oauth/\n- https://developers.hyperbound.ai/headers/\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: An organization API key.\n  sources:\n  - openapi/hyperbound-external-legacy-openapi.yml\n  - openapi/hyperbound-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.hyperbound.ai/oauth/authorize\n    tokenUrl: https://api.hyperbound.ai/oauth/token\n    scopes: 1\n  description: OAuth 2.0 authorization code flow with PKCE (S256), for apps the Hyperbound team sets up\n    on request. A workspace Admin approves the connection; see the [OAuth guide](/legacy/oauth).\n  sources:\n  - openapi/hyperbound-external-legacy-openapi.yml\ndocs: https://developers.hyperbound.ai/authentication/\n\
  derived_from: openapi/hyperbound-external-legacy-openapi.yml, openapi/hyperbound-openapi.yml\nnotes:\n- 'Every request takes \"Authorization: Bearer YOUR_CREDENTIAL\" with a Hyperbound organization API key.'\n- 'OAuth 2.0 is not self-service: apps are registered by the Hyperbound team. An OAuth access token is\n  accepted only by GET /real-calls/{id} (scope recordings:read); every other endpoint takes the organization\n  API key.'\n- Authorization code flow, PKCE required with S256; client auth client_secret_basic or client_secret_post.\n  Access tokens last 15 minutes; refresh tokens last 30 days and rotate (single use, 30-second reuse grace).\n- Revocation at POST https://api.hyperbound.ai/oauth/revoke (RFC 7009). RFC 9728 protected resource metadata\n  at https://api.hyperbound.ai/.well-known/oauth-protected-resource/external.\n- Optional Hyperbound-Organization header acts on a child organization; a non-child returns 403 organization_forbidden.\n- Missing/revoked/expired credential\
  \ -> 401 authentication_error; OAuth token without scope -> 403 insufficient_scope.\ntoken_lifetimes:\n  access_token: 15 minutes\n  refresh_token: 30 days, rotating\n  authorization_code: one minute, single use\n"
source_yaml_url: https://artifacts.apis.io/hyperbound/authentication/hyperbound-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Sales Enablement
- Sales Coaching
- Artificial Intelligence
- Conversational Intelligence
- Roleplay
- Webhooks
---
