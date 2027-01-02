---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rightmark-ai-buyer-api-openapi.yml
  format: yaml
  label: Rightmark Buyer API
  slug: rightmark-ai-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-buyer-api-openapi.yml
- filename: rightmark-ai-mcp-transport-api-openapi.yml
  format: yaml
  label: Rightmark MCP Transport API
  slug: rightmark-ai-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-mcp-transport-api-openapi.yml
- filename: rightmark-ai-owner-api-openapi.yml
  format: yaml
  label: Rightmark Owner API
  slug: rightmark-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-owner-api-openapi.yml
- filename: rightmark-ai-public-api-openapi.yml
  format: yaml
  label: Rightmark Public API
  slug: rightmark-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-public-api-openapi.yml
- filename: rightmark-ai-scout-api-openapi.yml
  format: yaml
  label: Rightmark Scout API
  slug: rightmark-ai-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-scout-api-openapi.yml
- filename: rightmark-ai-worker-api-openapi.yml
  format: yaml
  label: Rightmark Worker API
  slug: rightmark-ai-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-worker-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rightmark Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Rightmark secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Rightmark
provider_slug: rightmark-ai
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://rightmark.ai/oauth/authorize
    flow: authorizationCode
    scopes: 10
    tokenUrl: https://rightmark.ai/oauth/token
  name: oauth2
  sources:
  - openapi/rightmark-ai-openapi.yml
  type: oauth2
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/rightmark-ai-openapi.yml
  type: http
slug: rightmark-ai-authentication
source_filename: rightmark-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/rightmark-ai-openapi.yml; https://rightmark.ai/connect-ai/; https://rightmark.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rightmark.ai/oauth/authorize\n    tokenUrl: https://rightmark.ai/oauth/token\n    scopes: 10\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/rightmark-ai-openapi.yml\ndocs: https://rightmark.ai/connect-ai/\noauth2_details:\n  issuer: https://rightmark.ai\n  pkce: S256\n  dynamic_client_registration: https://rightmark.ai/oauth/register\n  revocation_endpoint: https://rightmark.ai/oauth/revoke\n  jwks_uri: https://rightmark.ai/oauth/jwks.json\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - client_credentials\n\
  \  sign_in: passwordless 6-digit email code\n  protected_resource_metadata: https://mcp.rightmark.ai/.well-known/oauth-protected-resource\n  anonymous_access: Six public tools (appraise_dataset, search, fetch, get_price_index, list_public_bounties, start_onboarding) run without a token\n"
source_yaml_url: https://artifacts.apis.io/rightmark-ai/authentication/rightmark-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- AI Training Data
- Data Licensing
- Data Marketplace
- MCP
- Agents
- OAuth 2.1
---
