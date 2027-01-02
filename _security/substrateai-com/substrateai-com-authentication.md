---
anonymous_access: false
api_key_in: []
api_specs:
- filename: substrateai-com-eligibility-checks-api-openapi.yml
  format: yaml
  label: Substrate AI Eligibility Checks API
  slug: substrateai-com-eligibility-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-eligibility-checks-api-openapi.yml
- filename: substrateai-com-encounters-api-openapi.yml
  format: yaml
  label: Substrate AI Encounters API
  slug: substrateai-com-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-encounters-api-openapi.yml
- filename: substrateai-com-prescreens-api-openapi.yml
  format: yaml
  label: Substrate AI Prescreens API
  slug: substrateai-com-prescreens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-prescreens-api-openapi.yml
- filename: substrateai-com-webhook-settings-api-openapi.yml
  format: yaml
  label: Substrate AI Webhook Settings API
  slug: substrateai-com-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-webhook-settings-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Substrate AI Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Substrate AI secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Substrate AI
provider_slug: substrateai-com
scheme_count: 2
schemes:
- bearerFormat: API token (`sub_live_*` in production, `sub_test_*` outside production)
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/substrateai-com-openapi.yml
  type: http
- description: 'Account access for Personal Agents (Personal Agent Protocol) and other OAuth clients,

    issued by `https://app.substrateai.com`. Personal Agents sign in once without `resource`

    and send the default access token here with their `Poppy-Session` header. Each operation

    lists the scope it needs; a write scope includes its read scope.'
  flows:
  - authorizationUrl: https://app.substrateai.com/oauth/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://app.substrateai.com/oauth/token
  name: oauth2
  sources:
  - openapi/substrateai-com-openapi.yml
  type: oauth2
slug: substrateai-com-authentication
source_filename: substrateai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.substrateai.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API token (`sub_live_*` in production, `sub_test_*` outside production)\n  sources:\n  - openapi/substrateai-com-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.substrateai.com/oauth/authorize\n    tokenUrl: https://app.substrateai.com/oauth/token\n    scopes: 5\n  description: 'Account access for Personal Agents (Personal Agent Protocol) and other OAuth clients,\n\n    issued by `https://app.substrateai.com`. Personal Agents sign in once without `resource`\n\n    and send the default access token here with their `Poppy-Session` header. Each operation\n\n    lists the scope it needs; a write scope includes its read scope.'\n  sources:\n\
  \  - openapi/substrateai-com-openapi.yml\ndocs: https://docs.substrateai.com/mcp/claim-status/\nauthorization_server:\n  issuer: https://app.substrateai.com\n  metadata: https://app.substrateai.com/.well-known/oauth-authorization-server\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - private_key_jwt\n  dynamic_client_registration: https://app.substrateai.com/oauth/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://app.substrateai.com/oauth/revoke\n  protected_resources:\n  - https://www.substrateai.com\n  - https://mcp.substrateai.com/claim-status\nkey_prefixes:\n  live: sub_live_\n  test: sub_test_\n  webhook_signing_secret: sub_wh_\nmcp:\n  payers:\n    endpoint: https://mcp.substrateai.com/payers\n    auth: none\n  claim_status:\n    endpoint: https://mcp.substrateai.com/claim-status\n    auth: OAuth 2.1 authorization code with PKCE\n    protected_resource_metadata: https://mcp.substrateai.com/.well-known/oauth-protected-resource/claim-status\n\
  \    probe: unauthenticated initialize returned 401 with WWW-Authenticate Bearer resource_metadata and\n      scope (2026-12-24)\nheaders:\n  Poppy-Session: sent by Personal Agents (Personal Agent Protocol) on every request\n  Substrate-Caller: optional self-declared caller identification; never treated as authorization\n"
source_yaml_url: https://artifacts.apis.io/substrateai-com/authentication/substrateai-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Healthcare
- Revenue Cycle Management
- Claims
- Eligibility
- Payers
- MCP
- A2A
- Agent-Native
- AI Agents
- Webhook
---
