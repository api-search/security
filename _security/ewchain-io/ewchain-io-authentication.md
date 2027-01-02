---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ewchain-io-account-api-openapi.yml
  format: yaml
  label: ewchain.io Account API
  slug: ewchain-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-account-api-openapi.yml
- filename: ewchain-io-auth-api-openapi.yml
  format: yaml
  label: ewchain.io Auth API
  slug: ewchain-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-auth-api-openapi.yml
- filename: ewchain-io-data-api-openapi.yml
  format: yaml
  label: ewchain.io Data API
  slug: ewchain-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-data-api-openapi.yml
- filename: ewchain-io-health-api-openapi.yml
  format: yaml
  label: ewchain.io Health API
  slug: ewchain-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-health-api-openapi.yml
- filename: ewchain-io-mcp-api-openapi.yml
  format: yaml
  label: ewchain.io MCP API
  slug: ewchain-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-mcp-api-openapi.yml
- filename: ewchain-io-oauth-api-openapi.yml
  format: yaml
  label: ewchain.io OAuth API
  slug: ewchain-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-oauth-api-openapi.yml
- filename: ewchain-io-safc-v1-api-openapi.yml
  format: yaml
  label: ewchain.io SAFc v1 API
  slug: ewchain-io-safc-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-safc-v1-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ewchain.io Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: ewchain.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: ewchain.io
provider_slug: ewchain-io
scheme_count: 2
schemes:
- bearerFormat: ewc_live_...
  description: Personal API key created in the ewchain.io dashboard. Prefix `ewc_live_`.
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/ewchain-io-openapi.yml
  type: http
- description: OAuth 2.1 access token obtained via authorization_code + PKCE. AI clients can register dynamically using RFC 7591.
  flows:
  - authorizationUrl: https://ewchain.io/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://ewchain.io/oauth/token
  name: bearerOAuth
  sources:
  - openapi/ewchain-io-openapi.yml
  type: oauth2
slug: ewchain-io-authentication
source_filename: ewchain-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ewchain.io/mcp\n- https://ewchain.io/.well-known/oauth-authorization-server\n- https://ewchain.io/.well-known/oauth-protected-resource\n- openapi/ewchain-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: ewc_live_...\n  description: Personal API key created in the ewchain.io dashboard. Prefix `ewc_live_`.\n  sources:\n  - openapi/ewchain-io-openapi.yml\n- name: bearerOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ewchain.io/oauth/authorize\n    tokenUrl: https://ewchain.io/oauth/token\n    scopes: 1\n  description: OAuth 2.1 access token obtained via authorization_code + PKCE. AI clients\n    can register dynamically using RFC 7591.\n  sources:\n  - openapi/ewchain-io-openapi.yml\ndocs: https://ewchain.io/mcp\noauth:\n  authorization_server_metadata:\
  \ https://ewchain.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://ewchain.io/.well-known/oauth-protected-resource\n  pkce_required: true\n  code_challenge_methods:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  dynamic_client_registration: https://ewchain.io/oauth/register\n  client_id_metadata_document_supported: true\n  token_lifetime_text: the client stores its own access token for 30 days\napi_key:\n  prefix: ewc_live_\n  header: 'Authorization: Bearer ewc_live_…'\n  created_at: https://ewchain.io/account/keys\nunauthenticated:\n- GET /api\n- GET /api/health\n- GET /api/health/live\n- GET /api/health/ready\n- GET /api/openapi.json\nchallenge:\n  status: 401\n  www_authenticate: Bearer realm=\"ewchain.io\", resource_metadata=\"https://ewchain.io/.well-known/oauth-protected-resource\"\n  observed: POST https://ewchain.io/api/mcp (tools/list, no credential) 2026-12-25\n"
source_yaml_url: https://artifacts.apis.io/ewchain-io/authentication/ewchain-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Energy
- Blockchain
- Web3
- Staking
- Tokenomics
- Sustainability
- MCP
- Open Data
---
